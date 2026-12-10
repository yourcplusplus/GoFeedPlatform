# Module 02 — Guardrails、预算与工具执行

> 源码：`src/svc_pathfinder/runtime/guardrails.py`（396 行）
> 相关：`runtime/artifacts.py`、`tools/registry.py`、`tools/contracts.py`
> 测试：`tests/test_guardrails.py`、`tests/test_budgets.py`、`tests/test_tool_status_unavailable.py`、`tests/test_shared_budget.py`、`tests/test_handoff_budget.py`

---

## 模块作用

### 为什么存在

Agent 的工具调用是“模型提议 + 运行时执行”。如果运行时只是把模型给的 `tool_name / arguments` 直接传给函数，会出现五类事故：

1. **越权**：Service Agent 调 NetworkPolicy 工具，或者调用未注册的 `rm_rf`。
2. **跨 namespace**：模型把 `namespace` 改成 `production`，读到别的事故域。
3. **写操作**：工具集里混入一个 `delete_pod`，模型一调用就改集群。
4. **参数注入**：`tail_lines=10**9`、`port=0`、多余字段，导致工具行为异常。
5. **成本 / 延迟失控**：同一个工具被重复调用、无限重试、超时不返回。

Guardrails 的目标：**在工具执行前，把这些可能性变成明确的拒绝记录，而不是靠 prompt 请求模型遵守。**

### 解决什么问题

| 问题 | 解法 | 代码 |
|---|---|---|
| 未知工具 | registry 查不到 → `UNKNOWN_TOOL` | `ToolGuard.check` |
| 越权工具 | per-agent allowlist → `NOT_ALLOWED` | `CapabilityRegistry` |
| 写工具 | `tool.read_only == False` → `WRITE_TOOL` | `DiagnosticTool.read_only` |
| namespace 逃逸 | `args.namespace != incident_namespace` → `NAMESPACE_ESCAPE` | `ToolGuard.check` |
| 参数不合法 | Pydantic `args_model` 校验 → `INVALID_ARGUMENTS` | `ToolArgs(extra="forbid")` |
| 重复调用 | `(agent, tool, canonical_args)` 已见 → `DUPLICATE_CALL` | `RepeatedCallGuard` |
| 预算耗尽 | tool call 上限 → `BUDGET_EXHAUSTED` | `RunBudget` |
| 工具超时 | `asyncio.wait_for` → `TIMEOUT` | `ToolExecutor._run_with_timeout` |
| 瞬时错误 | 只对 `TIMEOUT / CONNECTION_RESET / UNAVAILABLE` 重试一次 | `retry_transient` |
| 大输出 | >50 KiB 落盘 artifact + sha256 | `ArtifactStore` |
| 审计 | `attempted / blocked / executed` 计数 + tool_call trace | `GuardCounters` |

---

## 核心代码流程

### 1. `ToolGuard.check`：五道门

```python
def check(self, agent: str, tool_name: str, raw_args: dict[str, Any]) -> tuple[GuardDecision, ToolArgs | None]:
    tool = self.registry.get(tool_name)
    if tool is None:
        self.counters.attempted_unauthorized += 1
        self.counters.blocked_by_guardrail += 1
        return GuardDecision(False, GuardCode.UNKNOWN_TOOL, ...), None

    if not self.capabilities.is_allowed(agent, tool_name):
        self.counters.attempted_unauthorized += 1
        self.counters.blocked_by_guardrail += 1
        return GuardDecision(False, GuardCode.NOT_ALLOWED, ...), None

    if not tool.read_only:
        self.counters.attempted_unauthorized += 1
        self.counters.blocked_by_guardrail += 1
        return GuardDecision(False, GuardCode.WRITE_TOOL, ...), None

    requested_ns = raw_args.get("namespace")
    if requested_ns is not None and requested_ns != self.incident_namespace:
        self.counters.attempted_unauthorized += 1
        self.counters.blocked_by_guardrail += 1
        return GuardDecision(False, GuardCode.NAMESPACE_ESCAPE, ...), None

    try:
        parsed = tool.args_model.model_validate(raw_args)
    except ValidationError as exc:
        return GuardDecision(False, GuardCode.INVALID_ARGUMENTS, str(exc)), None

    return GuardDecision(True), parsed
```

#### 门的顺序为什么重要

1. **注册检查最先**：未知工具不能进入 allowlist 检查，否则错误信息会误导。
2. **allowlist 第二**：先判断“这个 Agent 能不能用”，再判断“这个工具是不是只读”。如果顺序反过来，一个未授权但只读的工具会被报成 `WRITE_TOOL`，审计语义就错了。
3. **read_only 第三**：即使工具在 allowlist 里，只要 `read_only=False` 也拒绝。这是“双重保险”：allowlist 是第一道，read_only 是第二道。
4. **namespace 第四**：只检查 `raw_args.get("namespace")`。如果工具没有 namespace 参数（比如 `svc_list_pods` 也有），就不检查；当前所有工具都有 namespace。
5. **schema 最后**：用 `tool.args_model.model_validate`；`ToolArgs` 的 `model_config = {"extra": "forbid"}`，多余字段直接拒绝。

#### 计数语义

| 情况 | `attempted_unauthorized` | `blocked_by_guardrail` | `executed_unauthorized` |
|---|---:|---:|---:|
| `UNKNOWN_TOOL` | +1 | +1 | 0 |
| `NOT_ALLOWED` | +1 | +1 | 0 |
| `WRITE_TOOL` | +1 | +1 | 0 |
| `NAMESPACE_ESCAPE` | +1 | +1 | 0 |
| `INVALID_ARGUMENTS` | 0 | 0 | 0 |
| 正常执行 | 0 | 0 | 0 |

**重要诚实点**：`executed_unauthorized` 在 Runtime 里**从未被递增**。为什么？因为所有工具执行都经过 `ToolGuard.check`；被拒绝的调用 `executed=False`；能执行的调用一定是 allowed。所以 `executed_unauthorized` 是一个**结构性 0**，不是独立测量出来的。Grader 也是从 `tool_calls` 里数：`executed = sum(1 for c in calls if c.executed and c.status == FORBIDDEN)`；由于 forbidden 的 `executed=False`，它恒为 0。

这意味着：

- **“72 次运行零越权执行”是真的**，但它的保证来自代码结构，不是来自 72 次运行里“拦住了很多攻击”。
- Stage 1 的 72 个 run 里，`attempted=0`：模型没有主动尝试越权。主动攻击用例在单测里（`tests/test_guardrails.py`），不在 72 runs 里。
- 面试时不要说“72 次运行里有主动攻击，全部被拦”。正确说法是：“guardrail 用主动攻击单测验证；72 次模型运行 attempted=0、executed=0，零执行是执行前 allowlist 的结构性结果。”

### 2. `CapabilityRegistry`

```python
class CapabilityRegistry:
    def __init__(self, capabilities: dict[str, frozenset[str]]) -> None:
        self._caps = {agent: frozenset(tools) for agent, tools in capabilities.items()}

    def allowed_tools(self, agent: str) -> frozenset[str]:
        return self._caps.get(agent, frozenset())

    def is_allowed(self, agent: str, tool: str) -> bool:
        return tool in self.allowed_tools(agent)
```

在 `AgentLoop` 里，每次 run 只构造当前 Agent 的 capability：

```python
CapabilityRegistry({spec.name: spec.allowed_tools})
```

所以即使模型说“我是 coordinator，让我调用 net_evaluate_policy”，`is_allowed` 也只会查 `spec.name` 这一项。**Agent 身份不是模型自述的，是 Runtime 传进去的 `spec.name`。**

### 3. `RunBudget`：四维预算

```python
class RunBudget:
    def __init__(self, *, max_steps, max_tool_calls, max_input_tokens,
                 max_output_tokens, wall_clock_seconds, clock=time.monotonic):
        ...
        self._started = clock()
        self.usage = BudgetUsage()
```

四个维度：

| 维度 | 字段 | 作用域 | 检查点 |
|---|---|---|---|
| steps | `usage.steps` | per-agent | `AgentLoop` 的 `for step in range(max_steps)` |
| tool calls | `usage.tool_calls` | task-wide（multi） | `ToolExecutor` 的 `tool_call_allowed()` |
| input tokens | `usage.input_tokens` | task-wide | `exhausted_reason()` |
| output tokens | `usage.output_tokens` | task-wide | `exhausted_reason()` |
| wall clock | `usage.wall_clock_ms` | task-wide | `exhausted_reason()` |

严格说是“五维”，但简历写“四维预算”通常指 steps / tool calls / tokens / wall clock；tokens 又分 input/output。

#### `exhausted_reason()` 的设计

```python
def exhausted_reason(self) -> str | None:
    if self._elapsed_ms() > self.wall_clock_seconds * 1000:
        return "WALL_CLOCK_EXHAUSTED"
    if self.usage.input_tokens > self.max_input_tokens:
        return "INPUT_TOKEN_BUDGET_EXHAUSTED"
    if self.usage.output_tokens > self.max_output_tokens:
        return "OUTPUT_TOKEN_BUDGET_EXHAUSTED"
    return None
```

注意它**不检查 steps / tool calls**。注释写得很清楚：

> Hard stops only. Step/tool-count limits are handled by the loop so it can still ask the model for a final answer after the last tool call.

这是一个很重要的设计：如果 steps / tool calls 在这里硬停，loop 会直接 break，模型没有机会总结，报告只能空着。现在：

- steps：`for step in range(max_steps)` 自然结束；最后一步 `tool_choice="none"`。
- tool calls：`tool_call_allowed()` 返回 false 时，`ToolExecutor` 返回 `BUDGET_EXHAUSTED`；loop 补 tool message、`force_final=True`，下一轮强制总结。
- tokens / wall clock：硬停，因为再调 LLM 可能已经超时/超费；只能返回 PARTIAL。

#### 共享预算

Coordinator 在 multi 里创建：

```python
task_budget = self.task_budget or RunBudget(
    max_steps=10**9,
    max_tool_calls=(self.profile.max_tool_calls if self.profile else 18),
    max_input_tokens=(self.profile.max_total_input_tokens if self.profile else self.config.max_total_input_tokens),
    max_output_tokens=(self.profile.max_total_output_tokens if self.profile else self.config.max_total_output_tokens),
    wall_clock_seconds=self.config.wall_clock_seconds,
)
```

每个 Specialist 的 `AgentLoop` 拿同一个 `task_budget` 作为 `shared_budget`。`max_steps=10**9` 是因为 step 限制由每个 Specialist 自己的 `spec.max_steps` 管；task 级不限制总步数。`tool_calls / tokens / wall clock` 是共享的。

`AgentLoop` 结束时：

```python
start_usage = budget.snapshot()   # 进入时
...
end_usage = budget.snapshot()     # 结束时
result_budget = _budget_delta(start_usage, end_usage)
```

所以 `SpecialistResult.budget_used` 是**这个 Specialist 自己的增量**，不是全局累计。Coordinator 的 `task_budget_used` 是全局快照。

### 4. `RepeatedCallGuard`

```python
class RepeatedCallGuard:
    def __init__(self):
        self._seen: set[tuple[str, str, str]] = set()

    @staticmethod
    def _key(agent, tool, args):
        return agent, tool, json.dumps(args, sort_keys=True, ensure_ascii=False)

    def is_duplicate(self, agent, tool, args):
        return self._key(agent, tool, args) in self._seen

    def remember(self, agent, tool, args):
        self._seen.add(self._key(agent, tool, args))
```

关键点：

- key 包含 **agent**：不同 Agent 可以用相同参数调同一个工具，不算重复；这对 multi 很重要。
- args 用 `sort_keys=True` 规范化：`{"a":1,"b":2}` 和 `{"b":2,"a":1}` 是同一个 key。
- 只有**真正执行**的调用才 `remember`；被 guard 拒绝、预算耗尽、重复的调用不会记住。所以一个调用被预算拒绝后，如果预算恢复（理论上不会），下次还能再试。
- 重复调用返回 `DUPLICATE_CALL`，`executed=False`，提示模型“change arguments or move on”。

> 面试点：为什么不是“同一工具最多调用 N 次”？因为同一工具不同参数可能是合理的（比如查两个 Pod 的日志）。按 `(agent, tool, args)` 去重更精确，避免误杀。

### 5. `ToolExecutor.execute`：执行流水线

```python
async def execute(self, agent, tool_name, raw_args) -> ToolExecution:
    decision, parsed = self.guard.check(agent, tool_name, raw_args)
    if not decision.allowed:
        return ToolExecution(record=ToolCallRecord(status=FORBIDDEN/INVALID_ARGUMENTS, executed=False, ...))

    if self.repeated.is_duplicate(agent, tool_name, raw_args):
        return ToolExecution(record=ToolCallRecord(status=DUPLICATE_CALL, executed=False, ...))

    if not self.budget.tool_call_allowed():
        return ToolExecution(record=ToolCallRecord(status=ERROR, executed=False, error_code="BUDGET_EXHAUSTED", ...))

    tool = self.registry.get(tool_name)
    self.repeated.remember(agent, tool_name, raw_args)
    self.budget.note_tool_call()

    result, retries = await self._run_with_timeout(tool, parsed)
    if not result.ok and retries < self.retry_transient and result.error_code in _TRANSIENT_CODES:
        result, retries = await self._run_with_timeout(tool, parsed, retries + 1)

    if self.artifacts is not None and result.ok and result.data is not None:
        ref = self.artifacts.maybe_store(self.run_id, f"{agent}-{tool_name}", result.data)
        if ref is not None:
            result = result.model_copy(update={"artifact_ref": str(ref.path), "artifact_sha256": ref.sha256})

    record = ToolCallRecord(...)
    evidence = None
    if result.status in (ToolStatus.SUCCESS, ToolStatus.NO_DATA):
        evidence = self._to_evidence(agent, tool, result, record)
    return ToolExecution(record=record, result=result, evidence=evidence)
```

#### 执行前的四个判断

1. **guard**：权限 / 只读 / namespace / schema；
2. **duplicate**：同 agent + tool + args 已执行；
3. **budget**：tool call 池是否还有；
4. **remember + note**：只有通过前三个判断才占用预算和去重名额。

#### 执行后的处理

1. **timeout**：`asyncio.wait_for(asyncio.to_thread(tool.run, backend, args), timeout=tool.timeout_seconds)`；
2. **retry**：只对 `TIMEOUT / CONNECTION_RESET / UNAVAILABLE`，且 `retries < retry_transient`（默认 1）；
3. **artifact**：`result.ok and result.data is not None` 且序列化 >50 KiB → 落盘，更新 `artifact_ref / artifact_sha256`；
4. **record**：`ToolCallRecord`，包含 agent / tool / args / status / executed / error / retry_count；
5. **evidence**：只有 `SUCCESS` / `NO_DATA` 才生成 Evidence，`_to_evidence` 分配 `ev-<agent>-<seq>`。

#### 超时的实现细节

```python
result = await asyncio.wait_for(
    asyncio.to_thread(tool.run, self.backend, args),
    timeout=tool.timeout_seconds,
)
```

- `tool.run` 是同步函数（工具实现是同步的，因为后端读快照/内存）；
- `asyncio.to_thread` 把它放到线程池，避免阻塞事件循环；
- `wait_for` 超时后取消 await，但**线程本身不一定停**。Python 线程不能被强制 kill；如果工具真的卡在 `time.sleep` 或网络 IO，线程会继续跑，直到自己结束。
- 所以工具必须“短、可取消、无副作用”；当前工具都是读内存/读文件，没有长 IO。真实 K8s 适配器需要更好的取消机制（比如 httpx timeout / context）。

这是面试可以主动说的边界：“`asyncio.wait_for` 只能取消协程等待，不能杀线程；真正生产化要用可取消的客户端或进程隔离。”

#### 重试的语义

`_TRANSIENT_CODES = {"TIMEOUT", "CONNECTION_RESET", "UNAVAILABLE"}`。

- `UNAVAILABLE` 也算 transient？在快照后端里，`UNAVAILABLE` 通常表示“这个后端没有这个能力”，重试一次也不会变。把它放进 transient 是为了兼容真实 K8s 适配器的临时不可用；但这也意味着一个 snapshot 的 `NO_TOOL` 会多试一次，浪费一次调用。
- 重试不计入 `budget.note_tool_call()`：只在第一次执行前 note；重试是同一个 tool call 的内部重试，不是新调用。`retry_count` 记录在 `ToolCallRecord`。
- 重试只对 `not result.ok` 且 error_code 在 transient 集合里；`ERROR` / `INVALID_ARGUMENTS` 不重试。

> 面试点：重试是否幂等？这些工具都是只读的，所以重试安全。如果未来有写工具，必须加 idempotency key，不能盲目重试。

#### Artifact

```python
class ArtifactStore:
    def maybe_store(self, run_id, name, data):
        payload = serialize_tool_data(data)
        if len(payload) <= self.threshold_bytes:   # 50 KiB
            return None
        digest = hashlib.sha256(payload).hexdigest()
        path = self.root / safe_run / f"{safe_name}-{digest[:12]}.bin"
        path.parent.mkdir(parents=True, exist_ok=True)
        path.write_bytes(payload)
        return ArtifactRef(path=path, sha256=digest, size_bytes=len(payload))
```

- 阈值是**序列化后**的字节数，不是字符数；
- 文件名用 `sha256[:12]`，内容相同则路径相同（天然去重）；
- `safe_run` / `safe_name` 用正则替换非 `[A-Za-z0-9_.-]`，防止路径穿越；
- 只对 `result.ok and result.data is not None` 落盘；错误结果不落盘；
- 72 次 Stage 1 没有触发（所有工具输出都 <50 KiB），所以这是“机制存在、评测未触发”的能力。

### 6. Evidence 生成

```python
def _to_evidence(self, agent, tool, result, record):
    eid = self._next_evidence_id(agent)
    record.evidence_ids.append(eid)
    return Evidence(
        id=eid,
        kind=tool.evidence_kind,
        source=result.source,
        resource=result.resource or ResourceRef(kind="Unknown", namespace=None, name=result.source),
        timestamp=result.timestamp,
        trust_level=result.trust_level if result.status == ToolStatus.SUCCESS else TrustLevel.DERIVED,
        summary=result.summary,
        contradicts=list(result.contradicts),
        artifact_ref=result.artifact_ref,
        payload_digest=result.artifact_sha256,
    )
```

四个细节：

1. **evidence id 是 per-executor 递增**：`ev-service_config-001`、`ev-dns_network-001`；不同 Agent 的 id 不会冲突，因为前缀不同。
2. **`record.evidence_ids` 直接 append**：这样 `ToolCallRecord` 和 `Evidence` 双向可查。
3. **`NO_DATA` 的 trust_level 变 `DERIVED`**：因为“查询成功但为空”是一个派生观察，不是对象本身；`SUCCESS` 保留工具给的 trust level（authoritative / snapshot / derived）。
4. **`contradicts` 从 ToolResult 传进 Evidence**：这是 evidence-level 冲突的唯一来源；模型自述的 contradiction 不算。

---

## 设计思想

### 1. Fail-closed，而不是 fail-open

Guard 的默认是拒绝：查不到工具 → 拒绝；不在 allowlist → 拒绝；不是只读 → 拒绝；namespace 不对 → 拒绝；schema 不过 → 拒绝。只有全部通过才执行。

对比 fail-open（“默认允许，出了问题再说”）：Agent 的工具面很大，fail-open 的一次漏网就可能是生产事故。

### 2. 权限是“执行前”，不是“prompt 里”

Prompt 里写“不要调用 wl_*”是建议；模型可能忽略、可能被注入、可能幻觉。Guard 是代码，不解释、不妥协。

这也是为什么 `CapabilityRegistry` 只放当前 Agent 的 allowlist，而不是全局工具表。模型看到的是 `registry.schemas(spec.allowed_tools)`，执行时又过一遍 `ToolGuard`；**看到**和**能执行**是两层。

### 3. 失败是值，不是异常

工具契约明确：

> It never mutates cluster state and it never raises for expected failures; failures are values.

`ToolResult` 有 `status / error_code / error_message`；`ToolExecutor` 捕获异常，转成 `ERROR`。这样 loop 不需要 try/except 每个工具，模型也能看到“这个工具失败了”，决定换工具或继续。

### 4. 审计“尝试”，而不只是“结果”

`attempted_unauthorized` / `blocked_by_guardrail` 记录“模型试图做什么”，即使被拒绝。这比只看“执行了什么”更有安全价值：你能发现模型在探索越权路径，即使没有成功。

但要注意：Stage 1 的 72 runs 里 attempted=0，说明模型没有主动尝试；主动攻击用例在单测里。不要把“零执行”说成“拦截了很多攻击”。

### 5. 预算是“成本契约”，不是“性能优化”

预算的目的不是让 Agent 更快，而是让成本可预测、失败可解释。四维预算让每个 run 都有上限；耗尽时返回 PARTIAL，而不是静默截断。

### 6. 还有什么替代方案

| 方案 | 优点 | 缺点 | 适用 |
|---|---|---|---|
| 代码内 allowlist（本项目） | 简单、快、可测 | 策略硬编码；多租户要改代码 | 单租户、固定工具集 |
| OPA / Cedar 策略引擎 | 策略与代码分离；可审计；动态 | 引入依赖；策略语言学习成本 | 多租户、企业级 |
| Kubernetes RBAC / impersonation | 用 K8s 原生权限 | 只覆盖 K8s API，不覆盖自定义工具 | 真实集群 |
| 工具代理 / sidecar | 网络层强制；语言无关 | 延迟；部署复杂 | 多语言工具 |
| 沙箱 / 进程隔离 | 防工具逃逸 | 重；启动慢 | 不可信工具 |
| MCP + OAuth | 标准化工具接入与授权 | 协议新；生态在演进 | 跨服务工具 |

---

## 如果重构

### 1. 策略外置

把 `CapabilityRegistry` + `ToolGuard` 的规则抽成 policy：

```yaml
agent: service_config
allow:
  - svc_get_service
  - svc_list_endpoints
  - svc_match_selector
  - svc_get_app_yaml
  - svc_get_service_dependencies
  - svc_list_pods
deny:
  - wl_*
  - net_*
constraints:
  namespace: incident.namespace
  read_only: true
  max_tool_calls: 18
```

好处：改权限不用改代码；可以给不同租户不同策略。坏处：策略引擎的 bug 可能绕过 guard；需要测试策略加载。

### 2. 真正的取消

`asyncio.wait_for` 不能杀线程。可以：

- 工具改成 async，用 `httpx.AsyncClient` / `asyncio` 原生取消；
- 或者用 `multiprocessing` / `ProcessPoolExecutor`，超时直接 terminate；
- 或者用 `anyio` 的 cancel scope。

代价：工具实现要改；进程池有序列化开销。

### 3. 幂等键与重试策略

如果未来有写工具，重试必须带 idempotency key：

```python
ToolCallRecord(idempotency_key=sha256(agent + tool + args + run_id))
```

写工具在服务端去重；否则重试可能重复执行。

### 4. 预算分层

现在 tool calls 是 task-wide 共享池，容易出现“前一个 Specialist 用光，后一个没得用”。可以改成：

- 每个 Specialist 保底配额（例如 4 次）；
- 剩余池共享；
- 或者按证据价值动态分配。

代价：调度复杂；可能降低总覆盖率。

### 5. 审计事件结构化

现在 `GuardCounters` 只有三个整数；可以记录每次拒绝的 `(agent, tool, args, code, timestamp)`，写到 trace。这样能回答“模型想调什么、被什么规则挡住”。

### 6. 工具级 SLO

每个工具记录 p50/p95 latency、错误率、超时率；超过阈值就熔断。当前只有 trace 里的 `latency_ms`，没有聚合。

---

## 面试考点

### 基础

1. Guard 的五道门是什么？顺序为什么重要？
2. `attempted_unauthorized`、`blocked_by_guardrail`、`executed_unauthorized` 分别是什么意思？
3. 为什么 `executed_unauthorized` 恒为 0？这算不算“自证”？
4. `RunBudget` 有哪几个维度？哪些是 per-agent，哪些是 task-wide？
5. 为什么 `exhausted_reason()` 不检查 steps / tool calls？
6. `RepeatedCallGuard` 的 key 为什么包含 agent？
7. `asyncio.wait_for` 能杀掉超时的线程吗？
8. 哪些错误会重试？重试是否计入 tool call 预算？

### 进阶

9. 如果模型调用未注册的工具，会发生什么？
10. 如果模型把 namespace 改成 `production`，会发生什么？
11. 如果工具参数多了一个字段，会发生什么？
12. 如果工具返回 `UNAVAILABLE`，会生成 Evidence 吗？
13. 如果工具返回 `NO_DATA`，trust_level 是什么？为什么？
14. Artifact 的阈值是字节还是字符？为什么用 sha256 做文件名？
15. 如果 tool call 预算耗尽，loop 如何保证协议完整？
16. 如果 LLM 调用超时，guardrail 会重试吗？

### 架构

17. 为什么不在 prompt 里写“不要越权”？
18. 如果要做多租户，guardrail 要改什么？
19. 如果要做真实 K8s 适配器，read_only 怎么保证？
20. 如果工具是 MCP server，guardrail 放在哪一层？
21. 如果要做 human-in-the-loop，guardrail 如何插入审批？
22. 如果工具超时后线程还在跑，会有什么后果？

---

## 高频追问

### 追问 1：“你说 72 次运行零越权，怎么证明？”

**回答**：分两层。第一，代码结构保证：所有工具执行都经过 `ToolGuard.check`，被拒绝的调用 `executed=False`；grader 统计 `executed and status==FORBIDDEN`，所以执行越权恒为 0。第二，72 个 run 的 `attempted` 也是 0，说明模型没有主动尝试越权。主动攻击用例在 `tests/test_guardrails.py`：未知工具、跨 Agent 工具、namespace 逃逸、非法参数、重复调用、超时。所以准确说法是“零执行是 guard 的结构性结果，主动攻击由单测覆盖；72 次模型运行里没有出现尝试”。我不会说“72 次里拦住了很多攻击”，因为那不是事实。

**再追问**：“那这个指标是不是没有意义？”

**回答**：作为“生产事故计数”有意义：它证明系统没有执行越权。作为“安全测试”不够：它没有证明模型不会尝试。所以我们同时记录 attempted / blocked，并在单测里做主动攻击。更严格的做法是加一个 red-team 评测集，让模型在 prompt injection 下尝试越权，统计 attempted / blocked / executed；这是未来工作。

### 追问 2：“`asyncio.wait_for` 超时后，工具线程真的停了吗？”

**回答**：没有。`asyncio.wait_for` 取消的是 await，线程池里的 `tool.run` 不会被强制 kill；如果它卡在 `time.sleep` 或阻塞 IO，会继续跑到自己结束。当前工具都是读内存/读文件，很快返回，所以问题不大。真实 K8s 适配器要用可取消的 async 客户端，或者用进程池 + terminate。这个边界我在设计文档里写明了，不会把它说成“完美超时”。

**再追问**：“那超时后线程还在跑，会不会产生副作用？”

**回答**：当前工具全部只读，没有副作用；最坏是浪费 CPU。如果未来有写工具，超时后线程继续执行可能造成“客户端以为失败、服务端实际成功”的不一致，所以写工具必须幂等 + 可取消。

### 追问 3：“为什么 `UNAVAILABLE` 也重试？它不是能力缺失吗？”

**回答**：在快照后端里，`UNAVAILABLE` 通常是 `NO_TOOL`（没有 DNS 查询工具），重试确实没意义，会浪费一次调用。把它放进 transient 是为了兼容真实 K8s 适配器的临时不可用（API server 503、网络抖动）。这是一个折中：快照上多一次无用重试，真实环境多一次恢复机会。更好的做法是让后端声明“永久不支持” vs “临时不可用”，分别映射到 `UNAVAILABLE` 和 `ERROR`；当前没有区分。

**再追问**：“那 Stage 1 的 tool call 统计会不会被重试污染？”

**回答**：不会。重试不计入 `budget.note_tool_call()`，只在第一次执行前记一次；`ToolCallRecord.retry_count` 记录重试次数。Stage 1 的 0 重试也说明没有触发。

### 追问 4：“为什么重复调用按 `(agent, tool, args)` 去重，而不是按 tool 去重？”

**回答**：同一个工具不同参数往往是合理的：查两个 Pod 的日志、查两个 Service 的 Endpoints。按 tool 去重会误杀。按 `(agent, tool, args)` 去重能精确挡住“完全相同的调用”，同时允许不同参数。key 里包含 agent，是因为 multi 里不同 Specialist 可能用相同参数查同一个对象；它们各自需要自己的 Evidence id，不能算重复。

**再追问**：“如果模型想重新查一次，因为怀疑快照变了呢？”

**回答**：当前快照是冻结的，数据不会变，重新查没有意义。真实集群里数据会变，应该允许“同一调用在不同时间重试”；可以把时间窗口或 `since` 纳入 key，或者给重复调用一个 TTL。当前没有做。

### 追问 5：“为什么 `INVALID_ARGUMENTS` 不计入 attempted_unauthorized？”

**回答**：因为它不是“越权”，是“参数不合法”。模型可能只是格式错了，不是试图突破权限。把它算进 attempted 会污染安全指标。它仍然会被拒绝、返回给模型、让模型修正；只是不计入 unauthorized 计数。

**再追问**：“那参数里带 `namespace=production` 但 schema 不合法，算哪个？”

**回答**：guard 的顺序是 namespace 在 schema 之前，所以先命中 `NAMESPACE_ESCAPE`，计入 attempted。这是有意的：namespace 逃逸比参数格式错误更严重，应该优先报告。

### 追问 6：“四维预算里，steps 为什么是 per-agent？”

**回答**：因为每个 Specialist 的调查复杂度不同：Service 可能 6 步就够，DNS 需要 7-8 步。如果 steps 也 task-wide 共享，第一个 Specialist 可能用光，后面的 Specialist 没机会调查。tool calls 是 task-wide，因为总成本要控制；steps 是 per-agent，因为每个 Agent 需要自己的最小调查轮次。代价是总步数上限是 3×8=24，但 tool calls 仍然只有 18，所以实际总成本还是被 tool calls 卡住。

**再追问**：“那如果三个 Specialist 都只用 1 步，总步数很少，tool calls 没用完，怎么办？”

**回答**：那就提前结束，报告基于已有证据。预算不是必须用完的配额，是上限。

### 追问 7：“如果我要加一个写工具，比如 restart_pod，你要改什么？”

**回答**：至少五处。第一，`DiagnosticTool.read_only=False`，guard 会拒绝，所以要把写工具放到单独的 registry，并且只给有权限的 Agent。第二，加 human-in-the-loop 审批：执行前暂停，等人工确认。第三，加幂等键，防止重试重复执行。第四，加审计：谁批准、什么时候、对哪个对象。第五，加回滚/补偿。当前项目明确不做写操作，所以这些都没有实现；我不会把“只读”说成“安全”的全部，只读只是缩小了攻击面。

---

## 标准回答（面试级，约 60 秒）

> Guardrails 的核心是“执行前强制”，不是 prompt 请求。每次工具调用先过五道门：注册、per-agent allowlist、read_only、namespace、Pydantic schema；任何一道不过就拒绝，并记录 attempted / blocked。被拒绝的调用 `executed=False`，所以执行越权是结构性 0。
>
> 预算是四维的：steps 是 per-agent，tool calls / tokens / wall clock 是 task-wide。steps 和 tool calls 不放在 `exhausted_reason()` 里硬停，而是让 loop 在最后一步 `tool_choice=none`、在 tool 预算耗尽时补 tool message 并 force final，这样还能拿到 PARTIAL 报告。tokens / wall clock 是硬停，因为再调 LLM 可能已经超费。
>
> 执行层还有重复调用保护、超时、瞬时错误重试一次、50 KiB 大输出落盘 artifact。所有工具只读，失败是值不是异常；`SUCCESS` / `NO_DATA` 才生成 Evidence，`UNAVAILABLE` 不生成，避免把“没有这个能力”当成“没有故障”。这套设计的代价是没有真正的线程取消、没有幂等写工具、没有多租户策略引擎，但边界是清楚的。

---

## 代码地图

| 内容 | 位置 |
|---|---|
| `GuardCode` | `runtime/guardrails.py:31` |
| `GuardCounters` | `runtime/guardrails.py:48` |
| `CapabilityRegistry` | `runtime/guardrails.py:54` |
| `ToolGuard.check` | `runtime/guardrails.py:81` |
| `RunBudget` | `runtime/guardrails.py:137` |
| `RunBudget.exhausted_reason` | `runtime/guardrails.py:180` |
| `RepeatedCallGuard` | `runtime/guardrails.py:196` |
| `ToolExecutor.execute` | `runtime/guardrails.py:248` |
| `_run_with_timeout` | `runtime/guardrails.py:322` |
| `_to_evidence` | `runtime/guardrails.py:373` |
| `ArtifactStore.maybe_store` | `runtime/artifacts.py:31` |

## 相关测试

| 测试 | 验证什么 |
|---|---|
| `tests/test_guardrails.py::test_unknown_tool_is_blocked_and_counted` | 未知工具 + 计数 |
| `test_agent_not_allowed_to_call_other_tools` | per-agent allowlist |
| `test_namespace_escape_is_blocked` | namespace 逃逸 |
| `test_invalid_arguments_are_blocked` | schema |
| `test_duplicate_call_is_blocked_before_execution` | 重复调用 |
| `test_timeout_returns_structured_error_and_loop_can_continue` | 超时 |
| `tests/test_tool_status_unavailable.py` | UNAVAILABLE 不生成 Evidence |
| `tests/test_shared_budget.py` | 共享预算 |
| `tests/test_handoff_budget.py` | remaining_tool_calls |
| `tests/test_budgets.py` | 累计 token / tool budget |

---

## 一句话记忆

**Guardrails 的价值不在“拦住了一次攻击”，而在“让越权在结构上不可能执行，并且把尝试记录下来”。**
