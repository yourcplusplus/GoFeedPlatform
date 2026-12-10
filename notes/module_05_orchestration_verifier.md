# Module 05 — Coordinator、Verifier、Report：三态结论是怎么来的

> 源码：`src/svc_pathfinder/orchestrator/coordinator.py`（233 行）、`verifier.py`（127 行）、`report.py`（210 行）
> 相关：`runtime/schema.py`、`specialists/*`、`runtime/guardrails.py`
> 测试：`tests/test_orchestrator.py`、`tests/test_verifier.py`、`tests/test_report_citation.py`、`tests/test_schema.py`、`tests/test_category_ownership.py`

---

## 模块作用

### 为什么存在

三个 Specialist 各自能产出 `SpecialistResult`，但一次事故需要一个统一答案：

- 先查谁？后查谁？
- 三个 Agent 的证据怎么合并？
- 哪个 finding 是根因？
- 证据够不够下结论？
- 结论应该多强？`CONFIRMED` 还是 `PROBABLE`？
- 报告里哪些证据算“支持”，哪些只是“收集过”？
- 如果某个 Agent 失败，还能不能给有限结论？

Coordinator / Verifier / Report 就是回答这些问题的三层：

| 层 | 问题 | 机制 |
|---|---|---|
| Coordinator | 怎么组织调查 | 规则路由 + 顺序执行 + 共享预算 + Handoff |
| Verifier | 结论够不够强 | 确定性证据校验 + 三态 |
| Report | 怎么呈现 | `DiagnosisReport` + 引用投影 + 一致性校验 |

### 解决什么问题

| 问题 | 解法 |
|---|---|
| 路由不确定 | 关键词规则；可复现、可解释 |
| 多 Agent 预算失控 | Coordinator 持有 `RunBudget`，所有 Specialist 共享 |
| 下游没有上下文 | `HandoffBuilder.from_results` 生成 HandoffPacket |
| 结论强度不可控 | Verifier 按 required kinds + conflict + partial 判三态 |
| 报告引用混乱 | `supporting_evidence` 只放 finding 引用的证据；`available_evidence` 只审计 |
| 报告自相矛盾 | Pydantic validator：CONFIRMED 不能有冲突；PROBABLE 必须说明未决；INSUFFICIENT 不能断言已知根因 |
| 某 Agent 失败 | owner partial → 降级；other partial → 只记录，不降级 |

---

## 核心代码流程

### 1. Coordinator.route：关键词规则

```python
_DNS_KEYWORDS = ("dns", "resolve", "resolution", "lookup", "name not known", "nxdomain")

def route(self, task: SpecialistTask) -> RouteDecision:
    symptom = task.symptom.lower()
    if any(k in symptom for k in _DNS_KEYWORDS):
        specialists = ["dns_network", "service_config"]
        reason = "symptom mentions name resolution, so DNS is checked first"
    else:
        specialists = ["service_config", "backend_workload"]
        reason = "routing faults usually start at the Service selector/port, then backend readiness"
    return RouteDecision(
        route="specialists",
        specialists=specialists,
        reason=reason,
        plan=[
            "read Service selector/ports/endpoints and compare with backend labels",
            "check backend Pod readiness, events, and logs",
            "check DNS resolution and NetworkPolicy only if the first two are clean",
        ],
    )
```

三个要点：

1. **路由是确定性的**：不调用 LLM；同样的 symptom 永远同样路由。
2. **两条默认路径**：
   - 症状提到 DNS / resolve / lookup / NXDOMAIN → 先 `dns_network`，再 `service_config`；
   - 否则 → 先 `service_config`，再 `backend_workload`。
3. **`plan` 是静态文本**：不是 LLM 生成的计划，也不是可执行的 PlanStep 列表；它只是 `RouteDecision` 里的说明字段。

> 面试时必须说清楚：**这个项目的 Coordinator 没有 LLM triage / planning**。`docs/RUNTIME_SLICES.md` 里描述的 `triage()` / `plan()` 是设计稿，实际代码只有 `route()`。不要把“规则路由”说成“LLM 分诊”。

### 2. Coordinator.run：顺序执行

```python
async def run(self, task: SpecialistTask, provenance: Provenance) -> CoordinatorRun:
    route = self.route(task)
    results: list[SpecialistResult] = []
    current_task = task
    task_budget = self.task_budget or RunBudget(
        max_steps=10**9,
        max_tool_calls=(self.profile.max_tool_calls if self.profile else 18),
        max_input_tokens=(self.profile.max_total_input_tokens if self.profile else self.config.max_total_input_tokens),
        max_output_tokens=(self.profile.max_total_output_tokens if self.profile else self.config.max_total_output_tokens),
        wall_clock_seconds=self.config.wall_clock_seconds,
    )

    for agent_name in route.specialists:
        _spec, agent_cls = _AGENTS[agent_name]
        agent = agent_cls(self._loop_for(agent_name, task_budget))
        results.append(await agent.run(current_task))
        current_task = self._task_with_handoff(task, results, remaining_tool_calls=self._remaining_calls(task_budget))
        if self.config.max_steps <= 0:
            break

    top = self._top_finding(results)
    ran = {r.agent for r in results}
    if self._needs_dns(top) and "dns_network" not in ran:
        ...
        results.append(await dns_agent.run(current_task))

    verdict = verify(results)
    report = build_report(task=task, results=results, verdict=verdict, provenance=provenance, supporting_kinds=self.extra_supporting_kinds)
    ...
```

#### 2.1 顺序执行，不是并行

`Coordinator.__init__` 有 `parallel: bool = False` 参数，但 `run()` 没有用它；所有 Specialist 都是 `await` 顺序执行。

为什么顺序？

- **共享预算**：如果并行，三个 Specialist 同时消耗 `RunBudget`，需要锁 / 原子计数；当前 `RunBudget` 不是并发安全的。
- **Handoff 依赖**：第二个 Specialist 的 task 需要第一个的 `SpecialistResult`；并行就没有“前一个的结论”。
- **可复现**：顺序执行的 trace 顺序固定，评测可比较。
- **API 限流**：并行会同时打 LLM provider，容易 429。

代价：延迟更高。Stage 1 的 Full Multi e2e 15.4s vs Enhanced Single 11.7s（+32%），部分来自 3 个 Specialist 的顺序 LLM 调用。

> 面试点：如果面试官问“为什么不用并行 fan-out”，回答“当前设计优先可复现和共享预算；并行是未来工作，需要预算原子化、handoff 合并策略、限流”。

#### 2.2 共享预算

Coordinator 创建 `task_budget`：

- `max_steps=10**9`：step 限制由每个 Specialist 自己的 `spec.max_steps` 管；
- `max_tool_calls=18`：task-wide 共享；
- `max_input_tokens=200_000` / `max_output_tokens=40_000`：task-wide；
- `wall_clock_seconds=180`（Stage 1）。

每个 `AgentLoop` 拿同一个 `task_budget` 作为 `shared_budget`；进入时 `start_usage`，结束时算 delta。这样：

- `SpecialistResult.budget_used` 是这个 Specialist 的增量；
- `CoordinatorRun.task_budget_used` 是全局快照；
- 如果第一个 Specialist 用光 18 次工具，第二个只能拿到 `BUDGET_EXHAUSTED`。

#### 2.3 `_task_with_handoff`

```python
handoff = HandoffBuilder.from_results(objective=base.symptom, results=results, target_port=base.target_port)
if remaining_tool_calls is not None:
    digest = f"{handoff.context_digest}\nremaining_tool_calls: {remaining_tool_calls} (one shared pool for all specialists)"
    handoff = handoff.model_copy(update={...})
self.session.append("handoff", "coordinator", {...}, evidence_ids=handoff.evidence_ids)
return base.model_copy(update={"handoff": handoff})
```

- 每次 Specialist 结束后，Coordinator 用**所有已有 results** 重建 Handoff；
- `remaining_tool_calls` 写进 digest，告诉下游还剩多少；
- 追加 `handoff` trace，包含 confirmed facts / open questions / contradictions / evidence ids / remaining calls；
- 下游 `SpecialistTask.handoff` 被替换成新 packet。

注意：`HandoffBuilder.from_results` 会把上游 `evidence_ids` 放进 packet，但下游的 EvidenceStore 解析不到；它只能读 digest 文本。这是模块 03 讲的结构性限制。

#### 2.4 条件追加 DNS

```python
top = self._top_finding(results)
ran = {r.agent for r in results}
if self._needs_dns(top) and "dns_network" not in ran:
    results.append(await dns_agent.run(current_task))
```

`_needs_dns`：

```python
if top is None: return True
if top.confidence < 0.8: return True
return top.hypothesis.value in {"ENDPOINTS_NOT_READY", "UNKNOWN"}
```

三种情况追加 DNS：

1. 没有任何 finding（top is None）；
2. top finding 置信度 < 0.8；
3. top finding 是 `ENDPOINTS_NOT_READY` 或 `UNKNOWN`。

为什么是这三种？因为 DNS 是“下游症状”的常见根因：

- `ENDPOINTS_NOT_READY` 可能是 DNS 失败导致 Pod 注册不上；
- `UNKNOWN` 表示没查清楚，DNS 值得再查；
- 低置信度表示证据不足，DNS 可能补上。

这是一个“规则式 escalation”，不是 LLM 决策。它有一个明显风险：如果 top 是 `SERVICE_SELECTOR_MISMATCH` 且 confidence 0.9，就不会追加 DNS；如果这个判断错了，DNS 根因会被漏掉。Stage 1 的 DNS 案例大多在 route 阶段就走 DNS 优先，所以这个分支不是主要路径。

#### 2.5 聚合

```python
verdict = verify(results)
report = build_report(...)
self.session.append("report", "coordinator", {...})
return CoordinatorRun(report=report, results=results, verdict=verdict, route=route, session=self.session, task_budget_used=task_budget.snapshot())
```

`CoordinatorRun` 把 report / results / verdict / route / session / budget 一起返回，给 runner / grader / viewer 用。

### 3. Verifier：确定性三态

#### 3.1 选 top finding

```python
findings = [f for r in results for f in r.findings]
has_conflict = any(e.contradicts for r in results for e in r.evidence)
if not findings:
    return Verdict(INSUFFICIENT_EVIDENCE, None, reasons=["no specialist produced a root-cause finding"], ...)

top = sorted(findings, key=rank_finding, reverse=True)[0]
```

`rank_finding`：

```python
def rank_finding(finding):
    return CAUSE_PRIORITY.get(finding.hypothesis, 0), finding.confidence
```

`CAUSE_PRIORITY`：

| 根因 | 优先级 |
|---|---:|
| selector / port / protocol / DNS / netpol | 6 |
| client address | 5 |
| endpoints not ready | 4 |
| unknown | 0 |

为什么 `ENDPOINTS_NOT_READY` 只有 4？因为它是**症状**，常常是配置错误的下游结果：selector 不匹配会导致 Endpoints 为空；port 不对会导致 Endpoints 不可用；DNS 失败会导致 Pod 注册不上。一个具体的配置根因应该压过泛泛的“endpoints not ready”。

这是一个领域知识编码：优先级不是“哪个更常见”，而是“哪个更接近根因”。

#### 3.2 owner / partial

```python
owner = next((r for r in results if any(f is top for f in r.findings)), None)
owner_partial = owner is not None and owner.status != AgentStatus.SUCCESS
other_partial = any(r.status != AgentStatus.SUCCESS for r in results if r is not owner)
```

- `owner`：产生 top finding 的 Specialist；
- `owner_partial`：owner 没干净完成（PARTIAL / FAILED）；
- `other_partial`：其他 Specialist 没干净完成。

区别很重要：

- `owner_partial` → 降级（top finding 的来源不可靠）；
- `other_partial` → 只记录 reason，不降级（required evidence 可能仍然完整）。

这是一个精细的“部分失败语义”：不是“任何一个 Agent 失败就降级”，而是“产生结论的 Agent 失败才降级”。

#### 3.3 required kinds

```python
cited = _available_kinds(results)
required = REQUIRED_EVIDENCE.get(top.hypothesis, frozenset())
missing = sorted(required - cited, key=lambda k: k.value)
```

`_available_kinds` 是**所有 results 的 evidence kind 并集**，不是 top finding 引用的 kind。这意味着：

- Verifier 检查的是“团队有没有收集到 required kind”，不是“top finding 有没有引用”；
- 只要某个 Agent 收集了 required kind，即使 top finding 没引用，也能 CONFIRMED；
- 报告 `supporting_evidence` 只引用 finding 的 evidence_ids，所以可能出现“Verifier 说证据够，但报告 supporting 里没有 required kind”的情况。

这是刻意设计还是缺陷？两者都有：

- **刻意**：Verifier 回答“结论是否被团队证据支持”，不是“报告引用是否完整”；引用质量由 Grader 的 `citation_coverage` 单独度量。
- **缺陷**：如果 top finding 没有引用关键证据，报告的读者看不到支撑链；`required_evidence_closure` 会低（Stage 1 0.125–0.417）。这说明“证据存在”和“报告引用”是两件事。

> 面试点：这是最容易被追问的设计。正确回答：“Verifier 用团队证据判结论强度，Grader 用报告引用判引用质量；我们刻意把两者分开，因为‘查到了’和‘写进报告’是不同问题。代价是 CONFIRMED 的报告可能引用不全；`required_evidence_closure` 就是量化这个缺口。”

#### 3.4 三态

```python
if not missing and not has_conflict and not owner_partial:
    status = CONFIRMED
elif cited:
    status = PROBABLE
else:
    status = INSUFFICIENT_EVIDENCE
if status == INSUFFICIENT_EVIDENCE:
    top = None
```

| 条件 | 状态 |
|---|---|
| required kinds 齐 + 无 evidence-level 冲突 + owner 干净 | CONFIRMED |
| 缺 kind / 有冲突 / owner partial，但有任何证据 | PROBABLE |
| 没有任何证据 | INSUFFICIENT_EVIDENCE |

注意：`cited` 是“有任何 evidence”，不是“有 required evidence”。所以只要团队收集了任意证据，缺 required kind 也会是 PROBABLE，而不是 INSUFFICIENT。这是合理的：有证据但不够，叫“可能”；完全没证据，叫“证据不足”。

`reasons` 会写：

- `missing required evidence kinds: ...`；
- `conflicting evidence present`；
- `the specialist that produced the top finding did not complete cleanly`；
- `another specialist did not complete cleanly; required evidence is unaffected`。

这些 reasons 进报告 `unresolved_questions`，让读者知道为什么降级。

#### 3.5 冲突语义

`has_conflict = any(e.contradicts for r in results for e in r.evidence)`。

只有 **Evidence.contradicts** 才算冲突。模型在最终 JSON 里写的 `contradictions` 会变成 `Contradiction` 对象，但 Verifier 不看它；Report 把它放进 `analyst_notes`。

为什么？

- 模型自述的“矛盾”可能只是它的猜测，不是证据；
- 如果模型说“我发现冲突”就降级，模型可以通过说“有冲突”来降低报告强度，逃避 CONFIRMED；
- 证据级 `contradicts` 是工具/后端显式标注的，可信度更高。

代价：如果两个 Specialist 的 finding 真的矛盾，但没有 evidence-level `contradicts`，Verifier 不会降级；它只会按 `CAUSE_PRIORITY + confidence` 选一个。这是一个已知缺口。

#### 3.6 示例

假设 Service Agent 说 `SERVICE_SELECTOR_MISMATCH`（confidence 0.9），收集了 service_config + endpoint_state；Backend Agent PARTIAL，没找到问题；DNS 没跑。

- top = selector（priority 6, confidence 0.9）；
- owner = service_config，status SUCCESS；
- cited kinds = {service_config, endpoint_state, pod_state?}；
- required = {service_config, endpoint_state}；
- missing = []；has_conflict=False；owner_partial=False；
- → CONFIRMED。

如果 Backend Agent 是 owner（比如它说 `ENDPOINTS_NOT_READY`），且 status PARTIAL：

- top = endpoints（priority 4）；
- owner_partial=True；
- → PROBABLE（即使 required kinds 齐）。

### 4. ReportBuilder：把 verdict 变成报告

#### 4.1 supporting vs available

```python
supporting = _cited_refs(results, evidence, top)
available = [_ref(ev) for ev in evidence.values()]
```

`_cited_refs`：

```python
findings = [top] if top is not None else []
findings += [f for result in results for f in result.findings if f is not top]
refs = []
seen = set()
for finding in findings:
    for evidence_id in finding.evidence_ids:
        ev = evidence.get(evidence_id)
        if ev is not None and evidence_id not in seen:
            seen.add(evidence_id)
            refs.append(_ref(ev))
return refs
```

- `supporting_evidence`：top finding 先，然后其他 findings；只放 finding 引用过的 evidence；去重；
- `available_evidence`：所有收集到的 evidence，仅审计，不参与评分；
- `citation_mode`：V2 是 `finding_cited`；`legacy_auto_cited` 只用于 v1.4 回放（`supporting_kinds` 参数）。

> 面试点：为什么要把 `available_evidence` 单独列？因为“收集到”不等于“用于诊断”。如果混在一起，读者会以为所有收集的证据都支持结论。分开之后，Grader 的 `citation_coverage` 只读 `supporting_evidence`，`team_evidence_coverage` 读所有 evidence。

#### 4.2 冲突与 analyst notes

```python
for result in results:
    for ev in result.evidence:
        if ev.contradicts:
            add_conflict(EvidenceRef(evidence_id=ev.id, summary=ev.summary))

for result in results:
    for contradiction in result.contradictions:
        if contradiction.summary not in analyst_notes:
            analyst_notes.append(contradiction.summary)
```

- `conflicting_evidence`：只放 `Evidence.contradicts`；
- `analyst_notes`：放模型自述的 contradictions。

#### 4.3 unresolved

```python
unresolved = [q for r in results for q in r.open_questions]
unresolved += [reason for reason in verdict.reasons if reason not in unresolved]
```

- 所有 Specialist 的 open questions；
- verdict 的 reasons（缺证据、冲突、partial）。

#### 4.4 root cause / confidence

```python
if top is not None and status in (CONFIRMED, PROBABLE):
    root_cause = RootCause(category=top.hypothesis, target=top.target or task.target, explanation=top.explanation)
    confidence = top.confidence
    if status == PROBABLE:
        confidence = min(confidence, 0.7)
        rationale = "supported by evidence but not fully confirmed: " + "; ".join(verdict.reasons or [...])
    else:
        rationale = "all required evidence kinds are present and no conflict remains"
else:
    confidence = 0.2
    rationale = "no root-cause claim is justified by the collected evidence"
```

- PROBABLE 的 confidence 上限 0.7；
- INSUFFICIENT 的 confidence 固定 0.2；
- CONFIRMED 的 confidence 是 top finding 的 confidence（模型自述，可能 0.95）。

这里有一个值得注意的点：CONFIRMED 的 confidence 不是 Verifier 算的，是模型自述的；Verifier 只保证“证据类型齐 + 无冲突 + owner 干净”。如果模型给 0.99，报告就是 0.99。所以“CONFIRMED 0.99”不等于“99% 概率正确”，它是“模型自述 + 结构校验通过”。

#### 4.5 一致性校验

`DiagnosisReport` 的 Pydantic validator：

```python
if status == CONFIRMED:
    if root_cause is None: raise
    if conflicting_evidence: raise
if status == PROBABLE:
    if root_cause is None: raise
    if not unresolved_questions and not conflicting_evidence: raise
if status == INSUFFICIENT_EVIDENCE and root_cause is not None:
    if root_cause.category != UNKNOWN: raise
```

这保证了：

- CONFIRMED 不能没有根因，不能带冲突证据；
- PROBABLE 不能没有根因，必须说明未决 / 冲突；
- INSUFFICIENT 不能断言已知根因（只能是 UNKNOWN 或 None）。

这是“报告自洽”的最后一道门。即使 Verifier 有 bug，schema 也会挡住一部分非法组合。

#### 4.6 recommended actions

`_ACTIONS` 按根因给只读建议：

```python
SERVICE_SELECTOR_MISMATCH: [
    ("Compare Service.spec.selector with the backend Pod labels", "labels must overlap exactly"),
    ("Fix the selector or the Pod template labels (manual change)", "only after confirming the intended labels"),
]
```

所有 action 都是 `ReadOnlyAction(read_only=True)`；没有自动修复。这是项目边界的一部分。

---

## 设计思想

### 1. 确定性编排优先于“智能编排”

Routing 是规则、Verifier 是规则、Report 是规则；只有 Specialist 内部用 LLM。这样：

- 路由可复现；
- 结论强度可审计；
- 评测可比较；
- 失败可定位。

代价：路由不智能，可能漏掉关键词之外的情况；Verifier 不能理解语义；Report 不能生成漂亮的自然语言总结。

### 2. 三态不是“置信度阈值”，是“证据状态”

CONFIRMED / PROBABLE / INSUFFICIENT 不是按 confidence 切的，而是按：

- required kinds 是否齐；
- 是否有 evidence-level 冲突；
- owner 是否 partial。

confidence 只是 top finding 的自述，PROBABLE 会被压到 0.7。这样“结论强度”反映证据，不是模型的心情。

### 3. 诊断与引用分离

Verifier 用团队证据判结论；Grader 用报告引用判引用质量。两者分开，避免“引用少 = 诊断错”的误判。

Stage 1 的数据正好说明这一点：

- Vanilla 根因 24/24 正确，但 `task_success` 只有 0.583，因为旧口径要求引用覆盖 >= 0.75；
- Grader 2.2 把诊断成功与证据覆盖分开后，Vanilla `diagnosis_success=1.000`，team coverage 0.882；
- 这个改动是“测量修正”，不是“系统改进”。

### 4. 部分失败的精细语义

- owner partial → 降级；
- other partial → 只记录，不降级。

这比“任何 Agent 失败都降级”更合理：如果 Service Agent 失败，但 DNS Agent 完整地证明了 DNS 根因，报告仍然可以 CONFIRMED；如果 DNS Agent 失败，但 Service Agent 完整地证明了 selector 根因，也可以 CONFIRMED。

### 5. 还有什么替代方案

| 方案 | 优点 | 缺点 | 适用 |
|---|---|---|---|
| 规则路由 + 顺序执行（本项目） | 可复现、便宜、可审计 | 不智能、延迟高 | 垂域、评测 |
| LLM planner / router | 灵活、能处理自然语言 | 不确定、贵、难评测 | 开放域 |
| LangGraph supervisor | 图编排、checkpoint、interrupt | 框架依赖 | 复杂流程 |
| CrewAI hierarchical | 角色化、任务分配 | 抽象高、难控工具级 | 快速原型 |
| OpenAI Agents SDK handoffs | 官方 handoff / guardrails | 生态耦合 | OpenAI 生态 |
| Blackboard / debate | 多 Agent 互相质疑 | 成本高、难收敛 | 研究 |
| 并行 fan-out | 延迟低 | 预算/限流/合并复杂 | 独立子任务 |

---

## 如果重构

### 1. LLM triage + 规则 fallback

把 `route()` 改成：

```python
plan = await llm.plan(task)  # schema-validated RouteDecision
if not valid or low confidence:
    plan = rule_based_route(task)
```

好处：能处理“服务间调用超时”“注册失败”这类没有 DNS 关键词但实际是 DNS 的问题。坏处：多一次 LLM 调用；路由不确定；评测要固定 prompt hash。可以用“规则优先 + LLM 只在规则不确定时兜底”的混合策略。

### 2. 并行 fan-out

三个 Specialist 并行：

```python
results = await asyncio.gather(*[agent.run(task) for agent in agents])
```

需要：

- 预算原子化（锁 / `asyncio.Lock`）；
- 每个 Specialist 独立的 task（不能依赖前一个 handoff）；
- 合并策略（按 CAUSE_PRIORITY + confidence，或让 Verifier 处理冲突）；
- 限流（provider RPM）。

好处：延迟从 15.4s 降到接近最慢的 Specialist。坏处：失去顺序 handoff；总 token 可能更高（三个都跑）。

### 3. 跨 Agent evidence 共享

把 `EvidenceStore` 提升到 Session 级，Handoff 携带 evidence snapshot；下游可以引用上游 id。这样：

- `handoff_relevance` 不再是 0；
- `citation_coverage` 可能提升；
- Verifier 可以用“top finding 引用的证据”而不是“团队收集的证据”。

代价：Evidence id 冲突、权限、生命周期、token 成本。

### 4. 跨 finding 冲突检测

当前只认 `Evidence.contradicts`。可以加：

```python
if two findings have different hypotheses for same target and both confidence > 0.7:
    conflict = True
```

或者用证据覆盖度判断：两个 finding 各自引用的证据是否有重叠。好处：能发现“Service 说 selector 错，DNS 说 DNS 错”的冲突；坏处：可能过度降级。

### 5. Verifier 反馈回路

当前 Verifier 只在最后判一次。可以在 Specialist 之间加反馈：

```python
if verdict.missing_kinds:
    coordinator.run_extra_checks(verdict.missing_kinds)
```

好处：缺证据时补查；坏处：可能无限循环，需要预算和终止条件。

### 6. Human-in-the-loop

在 `verify()` 之后、`build_report()` 之前加审批：

```python
if report.status == CONFIRMED and human_review_required:
    await approve(report)
```

好处：高风险结论人工确认；坏处：延迟、需要 UI / 状态机。当前 viewer 是只读查看 + 现场跑，没有审批流。

---

## 面试考点

### 基础

1. Coordinator 的路由规则是什么？为什么用关键词？
2. 三个 Specialist 是并行还是串行？为什么？
3. 共享预算怎么实现？steps 和 tool calls 的作用域分别是什么？
4. `_needs_dns` 的三个条件是什么？
5. Verifier 怎么选 top finding？`CAUSE_PRIORITY` 是什么？
6. CONFIRMED 的条件是什么？
7. PROBABLE 和 INSUFFICIENT 的区别？
8. `supporting_evidence` 和 `available_evidence` 的区别？

### 进阶

9. 为什么 `ENDPOINTS_NOT_READY` 的优先级比 selector / port 低？
10. owner partial 和 other partial 为什么要区别对待？
11. 模型自述的 contradiction 为什么不算冲突？
12. 两个 Specialist 结论冲突但没有 evidence-level contradicts，会怎样？
13. Verifier 用团队证据还是 top finding 的证据？这有什么后果？
14. CONFIRMED 的 confidence 是谁给的？它代表什么？
15. PROBABLE 的 confidence 为什么上限 0.7？
16. INSUFFICIENT 的 confidence 为什么固定 0.2？

### 架构

17. 如果要加 LLM planner，怎么保证可复现？
18. 如果要并行 Specialist，预算怎么改？
19. 如果要跨 Agent 证据共享，Verifier 怎么改？
20. 如果要加 human-in-the-loop，插在哪？
21. 如果 Coordinator 自己挂了，怎么办？
22. 如果 route 选错了 Specialist，系统怎么发现？

---

## 高频追问

### 追问 1：“你的 Coordinator 会 planning 吗？”

**回答**：不会。当前 Coordinator 只有 `route()`：按 symptom 关键词选 Specialist，`plan` 是静态说明文本，不是 LLM 生成的计划，也不是可执行的 PlanStep。`docs/RUNTIME_SLICES.md` 里的 `triage()` / `plan()` 是设计稿，没有落地。这是有意的：规则路由可复现、便宜、可审计；代价是它不理解“注册失败”“调用超时”这类没有 DNS 关键词但可能是 DNS 的症状。未来可以加 LLM triage + 规则 fallback，但要固定 prompt hash 和评测。

**再追问**：“那你的项目还能叫多 Agent 吗？”

**回答**：能。多 Agent 的核心是“多个有独立职责和工具权限的 Agent 协作”，不是“必须有 LLM planner”。这个项目的分工是硬编码的：Service 查配置、Backend 查 Pod、DNS 查解析/网络；每个 Agent 有自己的 allowlist 和 allowed_categories。Coordinator 负责顺序、预算、Handoff 和聚合。你可以说它是“规则编排的多 Agent”，不是“自主编排的多 Agent”。

### 追问 2：“为什么 `ENDPOINTS_NOT_READY` 优先级低？”

**回答**：因为它是症状，不是根因。selector 不匹配会导致 Endpoints 为空；targetPort 不对会导致 Endpoints 不可用；DNS 失败会导致 Pod 注册不上，Endpoints 不 ready。如果模型看到 Endpoints 不 ready 就报 `ENDPOINTS_NOT_READY`，它会停在症状层，漏掉真正的配置 / DNS 根因。所以 `CAUSE_PRIORITY` 把具体配置根因（selector / port / protocol / DNS / netpol）设为 6，`ENDPOINTS_NOT_READY` 设为 4。Stage 1 的 5 个 DNS 失败正是这个模式：模型报了 `ENDPOINTS_NOT_READY`，而 ground truth 是 DNS。

**再追问**：“那如果根因真的是 Pod 没 Ready 呢？”

**回答**：如果 Backend Agent 有 `pod_state` + `endpoint_state` 证据，且没有更高优先级的 finding，`ENDPOINTS_NOT_READY` 仍然可以成为 top；优先级只在多个 finding 竞争时起作用。它不是“永不采用”，是“让更接近根因的 finding 先被考虑”。

### 追问 3：“Verifier 用团队证据，还是 top finding 的证据？”

**回答**：用团队证据。`_available_kinds(results)` 是所有 Specialist 的 evidence kind 并集；required kinds 只要被任何 Agent 收集到，就不算 missing。这是“团队级验证”：结论可以由一个 Agent 提出，证据可以由另一个 Agent 提供。代价是报告 `supporting_evidence` 只引用 finding 的 evidence_ids，可能出现“Verifier 说证据够，但报告引用不全”。Grader 的 `required_evidence_closure` / `citation_coverage` 就是量化这个缺口。这个设计是刻意的：诊断成功与引用质量分开。

**再追问**：“那 CONFIRMED 的报告可能没有引用关键证据，这不算 bug 吗？”

**回答**：算一个“报告质量缺口”，不算“诊断错误”。如果要求 CONFIRMED 必须引用所有 required kind，就会把“引用纪律”变成“诊断正确性”的一部分；Stage 1 的 Vanilla 就是例子：根因 24/24 正确，但引用覆盖低，旧口径 `task_success` 只有 0.583。Grader 2.2 把两者分开，就是为了不把引用少误判成诊断错。更严格的做法是让 Verifier 检查 top finding 的引用覆盖；这是未来工作。

### 追问 4：“两个 Specialist 结论冲突怎么办？”

**回答**：分两种。Evidence-level 冲突：某个 Evidence 的 `contradicts` 非空，Verifier 设置 `has_conflict=True`，报告降级为 PROBABLE。模型自述的冲突：写进 `analyst_notes`，不降级。两个 finding 互相矛盾但没有 evidence-level contradicts：Verifier 按 `CAUSE_PRIORITY + confidence` 选 top，另一个 finding 仍在 results 里，但不会进 root cause。这是一个已知缺口；更合理的做法是加 cross-finding 冲突检测，或者让 Verifier 要求 top finding 的证据与其他 finding 不矛盾。

**再追问**：“为什么不把模型自述的冲突也降级？”

**回答**：因为模型可以通过说“有冲突”来逃避 CONFIRMED，或者把不存在的冲突写进报告。模型自述是自然语言，不可验证；Evidence.contradicts 是工具/后端显式标注的，可验证。我们选择只信后者。代价是可能漏掉真实冲突；所以报告把模型自述放在 `analyst_notes`，让人类读者看到。

### 追问 5：“CONFIRMED 的 confidence 0.95 代表什么？”

**回答**：它代表 top finding 的模型自述置信度，不是 Verifier 算的概率。Verifier 只保证“required kinds 齐、无 evidence-level 冲突、owner 干净”；它不校准 confidence。所以 0.95 不是“95% 概率正确”，而是“模型说它很确定，且结构校验通过”。PROBABLE 会被压到 0.7；INSUFFICIENT 固定 0.2。面试时不要说“CONFIRMED 95% 准确率”，那是过度解读。

**再追问**：“那 confidence 有什么用？”

**回答**：三个用途：一，Verifier 排序时作为 tie-breaker；二，Handoff 只把 >=0.7 的 finding 放进 confirmed facts；三，报告读者可以参考。它不是统计概率，是模型自述的排序信号。

### 追问 6：“如果 route 选错了 Specialist，系统怎么发现？”

**回答**：当前系统不能可靠发现。`_needs_dns` 是一个补救：如果 top finding 是 `ENDPOINTS_NOT_READY` / `UNKNOWN` / 低置信度，会追加 DNS。但如果 route 选了 service_config + backend_workload，top 是 selector 且 confidence 0.9，DNS 就不会跑；如果真实根因是 DNS，系统会漏。Stage 1 的 DNS 案例大多在 symptom 里有 DNS 关键词，所以 route 正确；但真实场景可能没有关键词。更稳健的做法是：不管 route，三个 Specialist 都跑（成本更高），或者用 LLM triage + 规则 fallback，或者用 Verifier 的 missing kinds 触发补查。当前没有做。

**再追问**：“那你怎么证明 route 不是瓶颈？”

**回答**：不能完全证明。Stage 1 的 8 个案例里，3 个 DNS 案例的 symptom 都包含 DNS 相关词，所以 route 走 DNS 优先；5 个非 DNS 案例走 service/backend。这个数据集没有覆盖“症状模糊、route 可能选错”的情况。这是评测的局限，我在 `RESULTS.md` 的局限里写了。

### 追问 7：“为什么 `supporting_evidence` 只放 finding 引用的证据？”

**回答**：因为报告要回答“这个结论基于什么”，不是“这次查了什么”。`available_evidence` 单独列所有收集到的证据，供审计；`supporting_evidence` 只放 finding 引用的，按 top finding 优先排序。这样 Grader 的 `citation_coverage` 能准确度量“报告引用质量”，不会被“收集了一堆但没引用”抬高。v1.4 的 `legacy_auto_cited` 模式会把 required kind 的收集证据自动加进 supporting，那是旧口径，已经废弃。

**再追问**：“那 `available_evidence` 会不会泄露答案？”

**回答**：不会，因为它是 run 期间收集的证据，不是 case manifest 的 ground truth。Agent 看不到 report；Grader 在 run 之后读。`available_evidence` 只是审计字段，不参与 Agent 决策。

---

## 标准回答（面试级，约 60 秒）

> 编排层分三块。Coordinator 用关键词规则路由：症状有 DNS / resolve / lookup 就先 DNS，否则先 Service 再 Backend；然后顺序执行 Specialist，共享一个 task 级预算（18 次工具调用、200k/40k token、180s），每次结束后用 HandoffBuilder 生成 HandoffPacket，并把 remaining_tool_calls 传给下游；如果 top finding 缺失、低置信度、或者是 ENDPOINTS_NOT_READY / UNKNOWN，会追加 DNS。
>
> Verifier 是确定性的：把所有 findings 按 CAUSE_PRIORITY + confidence 排序选 top；检查 top 根因的 required evidence kinds 是否被团队收集、是否有 Evidence.contradicts、owner Specialist 是否 partial；三者都过才 CONFIRMED，否则有证据就 PROBABLE，没证据就 INSUFFICIENT。它不看自然语言，也不看模型自述的 contradictions（那些进 analyst_notes）。
>
> ReportBuilder 把 verdict 投影成 DiagnosisReport：supporting_evidence 只放 finding 引用的证据，available_evidence 放所有收集的证据；PROBABLE 的 confidence 上限 0.7；schema validator 保证 CONFIRMED 不能带冲突、PROBABLE 必须说明未决、INSUFFICIENT 不能断言已知根因。这套设计的核心是“结论强度由证据状态决定，不由模型心情决定”。

---

## 代码地图

| 内容 | 位置 |
|---|---|
| `Coordinator.route` | `orchestrator/coordinator.py:79` |
| `Coordinator.run` | `orchestrator/coordinator.py:110` |
| `_needs_dns` | `orchestrator/coordinator.py:182` |
| `_task_with_handoff` | `orchestrator/coordinator.py:193` |
| `REQUIRED_EVIDENCE` | `orchestrator/verifier.py:20` |
| `CAUSE_PRIORITY` | `orchestrator/verifier.py:41` |
| `rank_finding` | `orchestrator/verifier.py:53` |
| `verify` | `orchestrator/verifier.py:71` |
| `build_report` | `orchestrator/report.py:85` |
| `_cited_refs` | `orchestrator/report.py:60` |
| `DiagnosisReport` validator | `runtime/schema.py:262` |

## 相关测试

| 测试 | 验证什么 |
|---|---|
| `tests/test_orchestrator.py` | netpol 确认 / 冲突降级 / 证据不足 |
| `tests/test_verifier.py` | required kinds / partial / conflict |
| `tests/test_report_citation.py` | supporting 只引用 finding |
| `tests/test_schema.py` | 三态 validator |
| `tests/test_category_ownership.py` | 类别归属 |
| `tests/test_report_language.py` | 中文报告 |

---

## 一句话记忆

**Coordinator 决定“查什么”，Verifier 决定“结论有多强”，Report 决定“哪些证据能写进结论”——三者都不让 LLM 自由发挥。**
