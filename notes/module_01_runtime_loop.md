# Module 01 — AgentLoop：唯一循环

> 源码：`src/svc_pathfinder/runtime/loop.py`（588 行）
> 相关：`llm.py`、`runtime/guardrails.py`、`runtime/context.py`、`runtime/memory.py`
> 测试：`tests/test_loop.py`、`tests/test_budgets.py`、`tests/test_llm_errors.py`、`tests/test_session_stream.py`

---

## 模块作用

### 为什么存在

Agent 系统最容易出现的工程问题是：**每个 Agent 各写一套循环**。

KubeIntellect v2 的 Coordinator 和 Subagent 都用 LangGraph `create_react_agent`，但所有 Subagent 共享 `ALL_TOOLS`，没有 per-agent tool scope；Session trim 是最近 20 条消息；Tool output trim 是单条 2000 字符。这些语义散落在框架配置里，很难针对本项目的要求精确控制。

SvcPathfinder 需要：

- 三个 Specialist（以及两个评测 baseline）共用同一套循环；Coordinator 不跑 loop；
- 每一步都能记录 context snapshot、tool call、evidence、budget；
- 工具调用协议严格符合 OpenAI-compatible API；
- 终止条件可解释、可测试；
- JSON 输出可修复；
- 证据引用可校验；
- 预算耗尽时仍能给出部分结论。

> **口径说明（重要）**：源码 `runtime/loop.py` 顶部 docstring 仍写着 “shared by the coordinator and all specialists”，`docs/RUNTIME_SLICES.md` 也写“Coordinator 与三个 Specialist 共用 Loop”。这是**历史设计表述**，不是当前实现。实际 `Coordinator.run()` 只创建并调用 Specialist Agent，`AgentLoop` 只在 `_loop_for()` 里为 Specialist / baseline 构造；Coordinator 自己没有 LLM 调用、没有 `AgentLoop.run()`。所以准确说法是：**3 个 Specialist 共用 AgentLoop；Coordinator 不跑 loop；2 个单 Agent baseline 只是评测对照。**
>
> 数量口径：
>
> | 口径 | 数量 |
> |---|---:|
> | Multi-Agent 运行时 LLM Agent | 3 |
> | 角色数（含 Coordinator） | 4 |
> | 使用 AgentLoop 的 spec | 5（3 Specialist + 2 baseline） |

所以它写了一个 588 行的 `AgentLoop`，把“模型调用 + 工具执行 + 证据更新 + 上下文更新”收成一个状态机。

### 解决什么问题

| 问题 | 不解决会怎样 | AgentLoop 的解法 |
|---|---|---|
| 循环不一致 | 三个 Specialist 的终止条件、预算、错误处理各不同 | 只有一份 `run()`，差异在 `AgentSpec` |
| tool_call 协议错误 | 漏回 tool message → 下次请求 HTTP 400 | 每个 `tool_call_id` 都补 tool message |
| 模型输出非法 JSON | run 直接失败 | 一次 repair 回合；仍失败 → `MODEL_OUTPUT_INVALID` |
| 无限调查 | 成本失控 | steps / tool calls / tokens / wall clock 四维预算 |
| 模型编造证据 | 报告不可审计 | finding 的 evidence id 必须能在 store 解析 |
| 越界结论 | Backend Agent 抢 Service 的根因 | `allowed_categories` 降级为 open question |
| 最后一步还在调工具 | 没有最终报告 | 最后一步 `tool_choice=none`，不传 tools |

---

## 核心代码流程

### 1. 入口：`AgentLoop.run(task, spec)`

```python
async def run(self, task: SpecialistTask, spec: AgentSpec) -> SpecialistResult:
```

`task` 是这次调查的任务（incident、namespace、symptom、target、target_port、handoff）；`spec` 是这个 Agent 的规格（name、system_prompt、allowed_tools、max_steps、max_tool_calls、allowed_categories）。

第一步决定预算（`loop.py:189-218`）：

```python
if self.profile is not None and self.profile.is_single:
    max_steps = self.profile.max_steps
else:
    max_steps = spec.max_steps
if self.shared_budget is not None:
    budget = self.shared_budget
    start_usage = budget.snapshot()
else:
    ...
    budget = RunBudget(...)
    start_usage = None
```

三个分支：

1. **single profile**：用 profile 的 `max_steps`（16）和 `max_tool_calls`（18），token 用 profile 的 200k/40k；
2. **multi + shared budget**：直接用 Coordinator 的 `RunBudget`，`start_usage` 记录起点，结束时算 delta；
3. **独立运行**：用 `spec.max_steps` + config 的 token / wall clock。

> 为什么 multi 的 `max_steps` 用 `spec.max_steps`（8）而不是 shared budget 的 `max_steps`？因为 shared budget 的 `max_steps` 是 `10**9`，step 限制是**每个 Specialist 自己的**；task 级只共享 tool calls / tokens / wall clock。这是一个容易讲错的细节：面试时说“四维预算”，要补一句“steps 是 per-agent，tool calls / tokens / wall clock 是 task-wide”。

### 2. 初始化

```python
counters = GuardCounters()
guard = ToolGuard(
    CapabilityRegistry({spec.name: spec.allowed_tools}),
    self.registry,
    incident_namespace=task.namespace,
    counters=counters,
)
executor = ToolExecutor(
    self.backend, self.registry, guard, budget,
    RepeatedCallGuard(),
    retry_transient=self.config.retry_transient,
    artifacts=self.artifact_store,
    run_id=task.incident_id,
)
assembler = ContextAssembler(...)
store = EvidenceStore()
working = WorkingMemory(objective=task.symptom)
history = []
tool_records = []
observations = []
```

几个设计点：

- **`CapabilityRegistry` 只放当前 Agent 的 allowlist**：`{spec.name: spec.allowed_tools}`。即使模型调用别的工具，guard 也查不到。
- **`EvidenceStore` 是每个 Agent 独立的**：不是全局共享。这决定了 Handoff 只能是文本。
- **`WorkingMemory.objective` 是 symptom**：不是完整 task；完整 task 由 `task_to_text` 注入。
- **`history` 是 OpenAI messages**：assistant / tool 消息都按协议构造。

### 3. 主循环

```python
for step in range(max_steps):
    if budget.exhausted_reason():
        error = budget.exhausted_reason()
        ...
        break
    budget.note_step()
    steps_taken += 1
    bundle = assembler.build(...)
    ...
    tool_choice = "none" if force_final or step == max_steps - 1 else "auto"
    tools = self.registry.schemas(spec.allowed_tools) if tool_choice == "auto" else []
    response = await self.llm.complete(bundle.messages, tools, tool_choice)
```

#### 3.1 预算检查

`budget.exhausted_reason()` 只看**硬停止**：

- wall clock 超过；
- input tokens 超过；
- output tokens 超过。

**不看 steps / tool calls**。为什么？因为如果在这里 break，模型就没有机会给最终 JSON，报告只能空着。steps / tool calls 的限制交给循环本身：最后一步强制 `tool_choice=none`；工具预算耗尽时 `force_final=True`，下一步强制总结。这样即使预算到了，也能拿到一个 PARTIAL 报告。

#### 3.2 上下文组装

```python
bundle = assembler.build(
    system_prompt=localized_system_prompt(spec.system_prompt, self.config.report_language),
    task_text=task_to_text(task),
    history=history,
    evidence=store.all(),
    working_memory=working if self.profile and self.profile.memory_mode == "digest" else None,
)
```

`localized_system_prompt` 在 `report_language="zh"` 时追加中文指令，要求 `explanation / analyst_notes / open_questions / recommended_actions` 用简体中文；工具名、K8s 标识符、evidence summary、日志原文保持原样。英文 run 的 prompt 保持字节不变，这是为了 prompt hash 可比。

`working_memory` 只在 `memory_mode="digest"` 时注入。Vanilla 的 `memory_mode="none"`，所以不注入；它只有普通 history。

#### 3.3 Context snapshot

每次 LLM 调用前都会追加一个 `context_snapshot` trace：

```python
self.session.append("context_snapshot", spec.name, {
    "step": step,
    "layers": snapshot.layers,
    "total_tokens": snapshot.total_tokens,
    "kept_evidence_ids": snapshot.kept_evidence_ids,
    "dropped_messages": snapshot.dropped_messages,
    "compacted": snapshot.compacted,
    "digest_hash": snapshot.digest_hash,
    ...
})
```

这是评测/审计的关键：你能看到每一步上下文由哪些层组成、压缩有没有发生、哪些 evidence 被保留。Stage 1 的 570 次 snapshot、0 次 compaction 就是从这里统计的。

#### 3.4 tool_choice

```python
tool_choice = "none" if force_final or step == max_steps - 1 else "auto"
tools = self.registry.schemas(spec.allowed_tools) if tool_choice == "auto" else []
```

两个触发条件：

- `force_final=True`：上一轮工具预算耗尽；
- `step == max_steps - 1`：最后一步。

`tool_choice="none"` 时不传 tools。这逼模型输出最终 JSON。注意：这是**请求**，不是硬保证；模型仍可能返回空内容或非法 JSON，所以后面还有 repair / error 分支。

#### 3.5 LLM 调用与错误

```python
try:
    response = await self.llm.complete(bundle.messages, tools, tool_choice)
except Exception as exc:
    error = f"LLM_ERROR: {type(exc).__name__}: {exc}"
    self.session.append("error", spec.name, {
        "error": error,
        "error_kind": getattr(exc, "kind", None) or _error_kind(type(exc).__name__),
        "http_status": getattr(exc, "http_status", None) or _http_status(str(exc)),
        "latency_ms": _elapsed_ms(call_started),
    })
    break
```

错误分成三类（`llm.py`）：

- `LLMTimeoutError` → `kind="timeout"`；
- `LLMConnectionError` → `kind="connection"`；
- `LLMHTTPError` → `kind="http"`，带 `http_status`。

这个分类给 Stage 1 的 runner 用：provider 的 5xx / timeout 是 INFRA，不是模型的错，不能算进主指标。`_error_kind` 是 fallback，兼容测试或 v1.x 的普通异常。

#### 3.6 Token 记账

```python
budget.note_llm_call(
    response.input_tokens or sum(estimate_tokens(str(m.get("content", ""))) for m in bundle.messages),
    response.output_tokens or estimate_tokens(response.content),
)
```

如果 provider 返回 usage，用真实值；否则用 `len(text)//4` 估算。估算只用于预算，不用于计费。这是一个重要的诚实点：**token 估算不是精确 tokenizer**。

#### 3.7 无 tool_calls：最终答案

```python
if not response.tool_calls:
    try:
        final = parse_final(response.content)
        break
    except (json.JSONDecodeError, ValidationError, IndexError) as exc:
        if repair_attempts < 1 and step + 1 < max_steps:
            repair_attempts += 1
            self.session.append("repair", spec.name, {"reason": str(exc)[:200]})
            history.append({"role": "assistant", "content": response.content})
            history.append({"role": "user", "content": "Your previous response was not valid JSON ..."})
            continue
        error = f"MODEL_OUTPUT_INVALID: {exc}"
        ...
        break
```

`parse_final` 做两件事：

1. `_strip_fences`：去掉 Markdown 的 json 代码围栏；
2. `SpecialistFinal.model_validate(json.loads(...))`：Pydantic 校验。

`SpecialistFinal` 的字段：

```python
class FinalFinding(BaseModel):
    hypothesis: RootCauseCategory
    confidence: float = Field(ge=0.0, le=1.0)
    explanation: str
    evidence_ids: list[str] = Field(min_length=1)

class SpecialistFinal(BaseModel):
    status: AgentStatus = AgentStatus.SUCCESS
    findings: list[FinalFinding] = Field(default_factory=list)
    open_questions: list[str] = Field(default_factory=list)
    contradictions: list[str] = Field(default_factory=list)
```

注意 `evidence_ids` 有 `min_length=1`：模型不能给一个没有证据的 finding。这是 schema 层的硬约束。

**repair 只做一次**，而且只有 `step + 1 < max_steps` 时才做。为什么？如果已经是最后一步，再 repair 也没有下一轮了；如果无限 repair，会烧预算。repair 的 user message 明确要求“只返回一个 JSON object，键是 status/findings/open_questions/contradictions，finding 必须有 hypothesis/confidence/explanation/非空 evidence_ids”。这比笼统说“fix your JSON”有效。

#### 3.8 有 tool_calls：追加 assistant message

```python
history.append({
    "role": "assistant",
    "content": response.content,
    "tool_calls": [
        {"id": c.id, "name": c.name, "arguments": c.arguments}
        for c in response.tool_calls
    ],
})
```

这里保留的是内部格式（name/arguments 是对象），`llm.py::_to_openai_messages` 会转成 OpenAI 的 `function.arguments` JSON 字符串。这个分层让内部代码不用关心 provider 的线格式。

#### 3.9 逐个执行工具

```python
for call in response.tool_calls:
    execution = await executor.execute(spec.name, call.name, call.arguments)
    tool_records.append(execution.record)
    self.session.append("tool_call", spec.name, {...}, evidence_ids=...)
    if execution.evidence is not None:
        store.add(execution.evidence)
        working.add_evidence(execution.evidence.id)
        self.session.add_evidence(execution.evidence)
    output_text = ...
    observations.append(ToolObservation(...))
    history.append({
        "role": "tool",
        "tool_call_id": call.id,
        "name": call.name,
        "content": self._tool_content(execution.result, execution.record),
    })
    if not execution.record.executed and execution.record.error_code == "BUDGET_EXHAUSTED":
        force_final = True
```

这段是整个 loop 最关键的 30 行，包含四个不变量：

1. **每个 tool_call 都有 record**：即使被拒绝、重复、预算耗尽。
2. **只有产生 Evidence 的调用才更新 store**：`UNAVAILABLE` / `ERROR` / `FORBIDDEN` 不产生。
3. **每个 tool_call_id 都有 tool message**：即使预算耗尽，也追加 `{"status": "ERROR", "error": "tool-call budget exhausted"}`。这就是 BC-003 的修复：不补的话，下一次 OpenAI 请求会因为“assistant 有 tool_call，但没有对应 tool 消息”返回 HTTP 400。
4. **不 break**：预算耗尽后继续处理本批剩余 tool_calls，保证协议完整；处理完设置 `force_final=True`，下一轮 `tool_choice=none`。

`_tool_content` 只返回 2000 字符以内的 JSON：

```python
payload = {
    "status": result.status.value,
    "summary": result.summary,
    "data": result.data,
    "error": result.error_message,
}
text = json.dumps(payload, ensure_ascii=False, default=str)
trimmed, _ = truncate_tool_output(text)
return trimmed
```

注意：完整 `data` 可能很大；这里先序列化再截断。超过 50 KiB 的 data 已经在 `ToolExecutor` 里落盘为 artifact，但 `_tool_content` 仍然只给模型截断后的文本。模型要看完整输出，需要 `artifact_ref`（当前没有“读回 artifact”的工具，这是已知缺口）。

### 4. 收尾

#### 4.1 没有 final 的错误

```python
if final is None and error is None:
    error = "STEP_BUDGET_EXHAUSTED" if steps_taken >= max_steps else "NO_FINAL_ANSWER"
```

如果循环正常结束但没有 final，说明最后一步没有给出合法 JSON。`STEP_BUDGET_EXHAUSTED` 和 `NO_FINAL_ANSWER` 的区别是：前者用完了步数，后者是其他原因（比如模型空响应）。

#### 4.2 Finding 校验

```python
allowed_categories = getattr(spec, "allowed_categories", None)
for raw in final.findings:
    if allowed_categories is not None and raw.hypothesis not in allowed_categories:
        open_questions.append(f"out-of-scope hypothesis ...")
        self.session.append("demoted_finding", spec.name, {...}, evidence_ids=...)
        continue
    known_ids = [i for i in raw.evidence_ids if store.maybe_get(i) is not None]
    if not known_ids:
        open_questions.append(f"finding {raw.hypothesis.value} cited unknown evidence ids")
        status = AgentStatus.PARTIAL
        continue
    findings.append(Finding(...))
```

两层校验：

1. **类别归属**：`allowed_categories` 不包含的 hypothesis → 降级为 open question，记录 `demoted_finding`。例如 Backend Agent 不能声称 `SERVICE_PORT_MISMATCH`；它只能把这个观察作为 open question 交给 Service Agent。
2. **证据存在性**：`evidence_ids` 必须能在本 Agent 的 `EvidenceStore` 里解析。全部未知 → 降级为 open question，status 变 `PARTIAL`。部分未知 → 只保留已知的（`known_ids`），不因为一个错 id 丢掉整个 finding。

> 面试点：为什么“部分未知”只保留已知，而不是整个丢弃？因为模型可能引用了一个拼错的 id 和一个正确的 id；丢掉整个 finding 会让正确结论消失。保留已知 id + 记录 open question 是更稳健的降级。

#### 4.3 Handoff

```python
handoff = HandoffBuilder.build(
    objective=task.symptom,
    findings=[(f.hypothesis, f.explanation, f.evidence_ids)
              for f in findings if f.confidence >= 0.7],
    open_questions=open_questions,
    contradictions=contradiction_strings,
    recommended_next_checks=[],
    evidence_ids=store.ids(),
)
```

只有 confidence >= 0.7 的 finding 进入 `confirmed_facts`。这是一个保守阈值：低置信度观察放在 open questions，不污染下游。

#### 4.4 返回

```python
result = SpecialistResult(
    agent=spec.name,
    status=status,
    findings=findings,
    evidence=store.all(),
    contradictions=contradiction_objects,
    open_questions=open_questions,
    tool_calls=tool_records,
    observations=observations,
    handoff=handoff,
    budget_used=result_budget,
    error=error,
)
```

`result_budget` 是 `end_usage - start_usage`（shared budget 时），否则是 `end_usage`。这样每个 Specialist 的 `budget_used` 是它自己的消耗，不是全局累计。

最后追加 `run_end` trace，包含 status、findings、tool_calls、error、context_snapshots、cited_evidence_ids、handoff_evidence_used、response_models、budget_used。

---

## 设计思想

### 1. 为什么是“一个循环”，不是“一个框架”

Agent 框架通常提供 `create_react_agent` / `Runner.run`，但它们的默认语义不一定适合这个项目：

- 预算：框架可能只支持 max_iterations，不区分 tool calls / tokens / wall clock；
- 工具权限：框架可能只在 prompt 里说“不要调用”，不强制 allowlist；
- 证据：框架不知道 Evidence 是什么；
- 报告：框架不知道 CONFIRMED / PROBABLE / INSUFFICIENT；
- 评测：框架的 trace 不一定包含 context snapshot / evidence id。

自研 loop 的代价是要自己处理协议细节（tool_call_id、JSON repair、错误分类），但收益是**每个语义都可测**。588 行换来 287 个测试里的 loop/budget/guardrail/context 覆盖，是划算的。

### 2. 为什么把“协议完整性”放在“智能”之前

LLM 再聪明，如果 tool_call 协议不完整，下一次请求就 400，整个 run 失败。所以 loop 的第一优先级是：

- 每个 assistant tool_call 都有 tool message；
- 每个 tool message 都有 tool_call_id；
- 最后一步不给工具；
- JSON 非法只 repair 一次，不无限循环。

这些是“工程地板”，不是“智能”。但 Agent 项目的失败往往发生在地板上。

### 3. 为什么状态是显式的

`SpecialistResult` 里有：

- `status`：SUCCESS / PARTIAL / FAILED；
- `findings`：结构化结论；
- `evidence`：证据；
- `contradictions`：模型自述冲突；
- `open_questions`：未决；
- `tool_calls`：审计；
- `observations`：Grader 用的输出；
- `handoff`：给下游；
- `budget_used`：成本；
- `error`：错误。

没有“隐藏状态”。这让 Coordinator / Verifier / Grader 都能只读这个对象，不需要知道 loop 内部发生了什么。

### 4. 为什么 `status` 由模型给，但会被 Runtime 改写

模型可以在最终 JSON 里写 `SUCCESS` / `PARTIAL` / `FAILED`。但 Runtime 会在两种情况下改写：

- 如果 `error` 存在且 `status == SUCCESS` → `PARTIAL`；
- 如果 finding 引用了全部未知 evidence → `PARTIAL`。

这是“模型自述 + Runtime 校验”的组合：模型可以表达自己的判断，但 Runtime 有最终否决权。

### 5. 还有什么替代方案

| 方案 | 优点 | 缺点 | 适用 |
|---|---|---|---|
| LangGraph `create_react_agent` | 快速搭图、checkpoint、interrupt、可视化 | 语义在框架里；预算/权限/证据需要额外节点 | 快速原型、需要 durable execution |
| OpenAI Agents SDK `Runner` | 官方、handoff/guardrails/session 内置 | 与 OpenAI 生态耦合；自定义 tool result 语义受限 | OpenAI 生态、标准 agent |
| 纯文本 ReAct（Thought/Action/Observation） | 不依赖 tool calling；模型兼容性好 | 解析脆弱；参数格式容易错；无法利用原生 tool schema | 模型不支持 tool calling |
| Code-as-Action（让模型写代码调工具） | 表达力强 | 安全风险高；需要沙箱；审计难 | 数据分析、沙箱环境 |
| Plan-and-Execute | 先计划再执行；适合长任务 | 计划可能错；需要 re-plan；延迟高 | 多步复杂任务 |
| 本项目的 shared loop | 语义可控、可测、证据原生 | 自研成本；没有 checkpoint/streaming | 垂域、可评测、安全敏感 |

---

## 如果重构

### 1. 把循环状态收成一个对象

现在 `run()` 里有 12 个局部变量：`history`、`tool_records`、`observations`、`final`、`error`、`snapshots`、`force_final`、`repair_attempts`、`steps_taken`、`response_models`、`store`、`working`。可以收成：

```python
@dataclass
class LoopState:
    task: SpecialistTask
    spec: AgentSpec
    history: list[Message]
    evidence: EvidenceStore
    working: WorkingMemory
    tool_records: list[ToolCallRecord]
    observations: list[ToolObservation]
    budget: RunBudget
    force_final: bool = False
    repair_attempts: int = 0
    final: SpecialistFinal | None = None
    error: str | None = None
```

好处：可测试、可序列化、可恢复（checkpoint）。坏处：多一层抽象，当前 588 行还没到必须拆的程度。

### 2. 事件总线 / 结构化 trace

现在 trace 是 `session.append(type, agent, payload)`，payload 是 dict。可以改成 typed events：

```python
class ContextSnapshotEvent(BaseModel): ...
class ToolCallEvent(BaseModel): ...
class LLMCallEvent(BaseModel): ...
```

好处：Grader / Viewer 不用猜 payload 结构；可以生成 JSON Schema。坏处：事件类型多，代码量大。

### 3. 取消与流式

当前 `AgentLoop.run` 没有 `CancellationToken`；viewer 的取消是杀掉 job。可以加：

```python
async def run(..., cancel: asyncio.Event | None = None):
    ...
    if cancel and cancel.is_set():
        error = "CANCELLED"
        break
```

流式：`LLMClient.complete` 可以加 `on_token` 回调，把 token 增量推到 SSE。代价是 tool call 的流式解析复杂（arguments 是增量 JSON）。

### 4. LLM 重试与退避

当前 LLM 调用失败直接 break，由上层 runner 决定是否重试整个 run。可以在 loop 内加：

```python
for attempt in range(max_retries):
    try:
        response = await llm.complete(...)
        break
    except LLMTimeoutError:
        await asyncio.sleep(backoff(attempt))
```

但要注意：重试会重复计费；如果第一次请求已经到达 provider 但超时，重试可能产生重复 tool call。需要 idempotency key 或只对 connection error 重试。

### 5. 结构化输出

现在依赖 prompt + JSON 修复。可以用 provider 的 `response_format={"type": "json_schema", ...}`（如果支持），把 schema 直接交给模型。好处：减少非法 JSON；坏处：不是所有 provider 支持，且 schema 可能很长。

### 6. 工具结果缓存

同一个 `(agent, tool, args)` 的重复调用会被 `RepeatedCallGuard` 拒绝，但不缓存结果。可以加一个 per-run cache：

```python
cache_key = (tool, canonical_json(args))
if cache_key in cache:
    return cache[cache_key]
```

好处：跨 Agent 共享同一观测，减少调用；坏处：证据 id 会重复，需要决定是否复用 Evidence 对象。

### 7. 跨 Agent evidence 共享

这是最重要的重构：把 `EvidenceStore` 提升到 `SessionMemory` 级，Handoff 携带 evidence 快照或引用，接收方可以解析上游 evidence id 并引用。这样 `handoff_relevance` 不再结构性为 0，citation coverage 也可能提升。代价：Evidence 生命周期、id 冲突、权限（下游能不能引用上游证据）需要设计。

---

## 面试考点

### 基础

1. `AgentLoop` 的输入和输出是什么？
2. 哪些 Agent 共用同一个 loop？Coordinator 为什么不跑 loop？
3. `tool_choice="none"` 在哪一步触发？为什么？
4. `SpecialistFinal` 的 schema 是什么？为什么 `evidence_ids` 不能为空？
5. `status` 是谁给的？Runtime 什么时候改写？
6. `max_steps` 和 `max_tool_calls` 的区别？
7. 为什么每个 Agent 有自己的 `EvidenceStore`？
8. `WorkingMemory` 什么时候注入？Vanilla 为什么不注入？

### 进阶

9. 预算耗尽时，为什么还要继续处理本批 tool_calls？
10. 如果模型返回非法 JSON，repair 回合具体做什么？为什么只做一次？
11. 如果模型引用了不存在的 evidence id，会发生什么？
12. 如果 Backend Agent 声称 `SERVICE_PORT_MISMATCH`，会发生什么？
13. `error` 存在时，`status` 为什么会被改成 `PARTIAL`？
14. 为什么 `budget.exhausted_reason()` 不检查 steps / tool calls？
15. `result_budget` 为什么是 delta，不是全局累计？
16. 如果最后一步模型仍然返回 tool_calls，会发生什么？

### 架构

17. 为什么不用 LangGraph / OpenAI Agents SDK？
18. 这个 loop 和 ReAct 的关系是什么？
19. 如果要做 checkpoint / resume，应该改哪里？
20. 如果要做并行 Specialist，共享预算会有什么问题？
21. 如果要做流式输出，tool call 解析会有什么挑战？
22. 如果要做 LLM 重试，哪些错误可以重试，哪些不能？

---

## 高频追问

### 追问 1：“你的 loop 和 LangGraph 的 create_react_agent 有什么区别？”

**回答**：LangGraph 的 `create_react_agent` 是一个通用的 ReAct 图，负责“模型 → 工具 → 模型”的循环；它不管 Evidence、预算四维、allowlist、报告三态。我的 loop 把这些垂域语义写进了循环：每次工具调用生成 Evidence，finding 必须引用 evidence id，预算耗尽要补 tool message 并强制总结，最后输出 `SpecialistResult` 而不是自由文本。换句话说，LangGraph 解决“怎么循环”，我解决“循环里每一步对诊断意味着什么”。

**再追问**：“那为什么不直接在 LangGraph 上加节点？”

**回答**：可以，但那样预算/权限/证据会散在多个节点和 edge condition 里，测试要跨图断言。自研 loop 让这些语义在一个函数里，单测可以直接构造 `ScriptedLLM` 驱动。代价是没有 checkpointer / interrupt / 可视化；如果项目需要 durable execution，我会考虑 LangGraph。

### 追问 2：“tool_call_id 为什么会 HTTP 400？你怎么修的？”

**回答**：OpenAI-compatible API 要求：assistant message 里的每个 `tool_calls[].id`，在下一条消息里必须有一个 `role="tool"`、`tool_call_id` 对应的消息。如果一批 tool calls 执行到一半预算耗尽，原实现直接 break，后面的 tool_call_id 没有 tool message；下一次请求就会被 provider 拒绝，返回 400。修复是：不 break，继续遍历本批所有 tool calls；对预算耗尽的调用也追加一条 tool message，内容是 `{"status": "ERROR", "error": "tool-call budget exhausted"}`；处理完设置 `force_final=True`，下一轮 `tool_choice="none"`。测试是 `tests/test_loop.py::test_every_tool_call_id_gets_a_message_when_budget_exhausts`。

**再追问**：“为什么不在 break 前把剩余 tool calls 丢掉？”

**回答**：不能丢。assistant message 已经包含这些 tool_call_id，历史已经写进 `history`；丢掉会让历史和协议不一致。必须补 message，哪怕内容是错误。

### 追问 3：“JSON 修复为什么只做一次？”

**回答**：两个原因。第一，修复回合本身要花一次 LLM 调用和 token；如果模型连续两次都输出非法 JSON，再修大概率还是非法，边际收益低。第二，loop 有 `max_steps`，无限修复会挤占调查预算。一次修复后仍失败，就标记 `MODEL_OUTPUT_INVALID`，status 变 `PARTIAL`，让报告如实反映“这次没有拿到合法结论”。这比假装成功好。

**再追问**：“修复 prompt 写了什么？”

**回答**：明确要求“只返回一个 JSON object，键是 status / findings / open_questions / contradictions；不要 prose，不要 markdown fence；每个 finding 必须有 hypothesis / confidence / explanation / 非空 evidence_ids，id 必须来自工具返回”。关键是给 schema，而不是说“fix it”。

### 追问 4：“如果模型引用了不存在的 evidence id，你怎么处理？”

**回答**：分两种情况。全部 id 都未知：这个 finding 降级为 open question，status 变 `PARTIAL`；部分未知：只保留已知 id，未知 id 不进 `Finding`，但不丢整个 finding。这样既防止编造证据，又不会因为一个拼写错误丢掉正确结论。报告只引用 `Finding.evidence_ids` 里的已知证据。

**再追问**：“模型能不能引用别的 Agent 的 evidence id？”

**回答**：在当前实现里不能。每个 Agent 有自己的 `EvidenceStore`，`store.maybe_get(id)` 只查自己的。Handoff digest 里可能有上游 evidence id，但接收方解析不到，只能当文本参考。这是 Handoff 的结构性限制，也是 `handoff_relevance=0` 的原因；第二批工作会把 evidence 共享提升到 Session 级。

### 追问 5：“预算四维具体怎么生效？”

**回答**：steps 是 per-agent：每个 Specialist 最多 8 步，single 最多 16 步；最后一步强制 `tool_choice=none`。tool calls 在 multi 里是 task-wide 共享池 18 次，single 也是 18 次；`ToolExecutor` 在每次执行前检查 `budget.tool_call_allowed()`，耗尽后补 tool message 并 force final。tokens 分 input/output，task-wide 200k/40k；每次 LLM 调用后记账，硬超限就 break。wall clock task-wide 180s（Stage 1），硬超限 break。注意 `RunBudget.exhausted_reason()` 只检查 tokens 和 wall clock，不检查 steps/tool calls；后者由循环自己处理，以便还能让模型总结。

**再追问**：“如果 tool calls 耗尽，但模型还有重要工具没调，怎么办？”

**回答**：它拿不到新证据了，只能基于已有 evidence 总结；如果证据不足，报告会降级为 `PROBABLE` 或 `INSUFFICIENT_EVIDENCE`。这是设计选择：预算优先保证成本和延迟可预测，不保证每个 run 都查全。

### 追问 6：“如果两个 Specialist 的 finding 冲突，loop 会处理吗？”

**回答**：loop 不处理跨 Agent 冲突。每个 Specialist 只负责自己的 findings；模型自述的 `contradictions` 会变成 `Contradiction` 对象，但在 Verifier 里只进 `analyst_notes`，不自动降级。只有 `Evidence.contradicts` 是证据级冲突，才会让 Verifier 把报告降级。跨 Agent 的 finding 冲突目前靠 `CAUSE_PRIORITY + confidence` 排序选 top，这是一个已知缺口；更合理的做法是加一个 cross-finding consistency check。

**再追问**：“那如果 Service Agent 说 selector 错，DNS Agent 说 DNS 错，怎么办？”

**回答**：Verifier 会按 `CAUSE_PRIORITY` 排序：selector / port / protocol / DNS / netpol 都是 6，`ENDPOINTS_NOT_READY` 是 4；同优先级看 confidence。如果两个都是 6，confidence 高的赢。另一个 finding 仍然在 `specialist result` 里，但不会进 top root cause。这个策略不完美，但至少是确定性的；未来可以加“证据覆盖度”或“冲突显式降级”。

### 追问 7：“最后一步模型还返回 tool_calls 怎么办？”

**回答**：`tool_choice="none"` 时 tools 不传，正常模型不会返回 tool_calls。如果它仍然返回（provider 不遵守或模型幻觉），loop 会走 tool_calls 分支，执行/拒绝这些调用；但 `step == max_steps - 1`，下一轮循环结束，`final` 仍为 None，最后标记 `STEP_BUDGET_EXHAUSTED`，status `PARTIAL`。也就是说，协议上不会崩，但这次没有最终报告。

**再追问**：“能不能在最后一步直接忽略 tool_calls，强制把 content 当 final？”

**回答**：可以，但风险是 content 可能是空或 prose，不是 JSON；直接当 final 会绕过 schema 校验。当前选择是让 schema 决定，不合法就报错，保持“没有合法结论就不假装有”的原则。

### 追问 8：“如果 LLM 调用超时，loop 会重试吗？”

**回答**：loop 不重试 LLM；它把异常转成 `LLM_ERROR`，记录 `kind=timeout` / `http_status`，然后 break。是否重试整个 run 由上层 runner 决定。Stage 1 的 runner 有 INFRA 分类和重试策略；如果 provider 5xx/timeout，算 INFRA，不进主指标。为什么不在 loop 内重试？因为重试会重复计费，而且如果请求已经到达 provider，可能产生重复 tool call；需要 idempotency 设计。当前选择是“失败即失败，上层决定”。

---

## 标准回答（面试级，约 60 秒）

> AgentLoop 是 SvcPathfinder 的唯一循环，三个 Specialist 都复用它，差异只在 `SpecialistSpec`；两个评测 baseline 也复用同一个 loop 做对照。Coordinator 不跑 loop，它只做路由、预算、Handoff 和聚合。Loop 做四件事：组装分层上下文、调用 OpenAI-compatible tool calling、在执行前过 guardrail、把工具结果变成 Evidence 并更新 working memory。
>
> 循环有几个关键设计。第一，预算是四维的：steps 是 per-agent，tool calls / tokens / wall clock 是 task-wide；最后一步强制 `tool_choice=none`，保证模型必须给最终 JSON。第二，工具调用协议必须完整：每个 tool_call_id 都要有 tool message，哪怕预算耗尽也要补一条错误消息，否则下一次请求会 HTTP 400。第三，模型输出非法 JSON 只 repair 一次，仍失败就 `MODEL_OUTPUT_INVALID` + PARTIAL，不无限重试。第四，finding 必须引用本 Agent EvidenceStore 里的 evidence id；类别越界会被降级为 open question，防止 Backend Agent 抢 Service 的根因。
>
> 这套 loop 的代价是没有 checkpoint / streaming / 并行，但换来了每个终止条件、每个错误分支都可测。287 个测试里，loop、budget、guardrail、context 的覆盖都围绕它。

---

## 代码地图

| 内容 | 位置 |
|---|---|
| `AgentLoop` 类 | `runtime/loop.py:166` |
| `run()` | `runtime/loop.py:188` |
| 预算初始化 | `runtime/loop.py:189-218` |
| 主循环 | `runtime/loop.py:262-452` |
| 上下文组装 | `runtime/loop.py:275-284` |
| tool_choice | `runtime/loop.py:305-306` |
| LLM 错误处理 | `runtime/loop.py:308-330` |
| JSON repair | `runtime/loop.py:345-370` |
| 工具执行 | `runtime/loop.py:386-452` |
| finding 校验 | `runtime/loop.py:470-510` |
| Handoff | `runtime/loop.py:520-535` |
| `SpecialistResult` | `runtime/loop.py:537-558` |
| `parse_final` | `runtime/loop.py:119` |
| `ScriptedLLM` | `runtime/loop.py:64` |

## 相关测试

| 测试 | 验证什么 |
|---|---|
| `tests/test_loop.py::test_finish_without_tool_calls` | 正常最终 JSON |
| `tests/test_loop.py::test_invalid_output_is_repaired_on_second_try` | 一次 repair |
| `tests/test_loop.py::test_every_tool_call_id_gets_a_message_when_budget_exhausts` | BC-003 |
| `tests/test_loop.py::test_max_steps_forces_finish` | 最后一步 tool_choice=none |
| `tests/test_budgets.py` | 累计 token / tool budget |
| `tests/test_category_ownership.py` | 类别越界降级 |
| `tests/test_llm_errors.py` | timeout / connection / http 分类 |
| `tests/test_session_stream.py` | trace 事件 |

---

## 一句话记忆

**AgentLoop 不是“让模型自由发挥”的地方，而是“用工程约束把模型的随机性收成可审计结果”的地方。**
