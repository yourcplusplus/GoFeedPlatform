# Module 06 — 评测：三 Profile、Grader 2.2、72 次真实运行与 BC-009

> 源码：`src/svc_pathfinder/eval/`（runner 509 行、stage1 1881 行、grader_v2 1297 行、aggregate_v2 945 行、badcase 462 行）
> 数据：`eval/cases/hard.json`、`eval/replay/stage1-v2.2/`、`eval/replay/dns27-v2.2-fix/`
> 文档：`docs/RESULTS.md`、`docs/EVALUATION_V2_DESIGN.md`、`docs/GRADER_V2_DESIGN.md`、`docs/BADCASE_REPORT.md`

---

## 模块作用

### 为什么存在

Agent 项目最容易“看起来能跑”，但说不清：

- 多 Agent 比单 Agent 好吗？
- 好多少？在哪个指标上？
- 是架构的功劳，还是工具的功劳？
- 换个模型 / 换个案例还成立吗？
- 失败是模型的问题，还是工具 / 数据 / 指标的问题？

评测层的目标不是“证明项目厉害”，而是**让结论可证伪**。

SvcPathfinder 的评测设计有三条原则：

1. **预注册**：实验前定好案例、Profile、指标、门槛、读法；跑完不修改。
2. **分离度量**：诊断准确率、证据覆盖、引用质量、成本分开算；不混成一个“成功率”。
3. **可复现**：manifest 记录 commit / model / prompt hash / dataset hash / runtime config；失败可回放。

### 解决什么问题

| 问题 | 解法 |
|---|---|
| 多 Agent 的收益说不清 | 三 Profile 对照；主对比 Enhanced Single vs Full Multi |
| 指标被引用结构污染 | Grader 2.2 把 diagnosis 与 evidence coverage 分开 |
| 评测不可复现 | manifest + 冻结案例 + prompt hash + dataset hash |
| 失败被隐藏 | Badcase Registry + failure_class + 失败历史保留 |
| 指标不可达 | reachability 预检；required kind 没有产出工具就拒绝开跑 |
| Provider 故障被算成模型错 | INFRA 分类 + 敏感性分析 |
| 跑一半挂了 | Stage 1 续跑、熔断、脏树守卫 |
| 事后改口径 | 预注册读法；门槛未触发就如实报告 |

---

## 核心代码流程

### 1. 三个 Profile

`runtime/profiles.py`：

| Profile | Agent | Tools | Memory | Compaction | Verifier | Handoff |
|---|---|---|---|---|---|---|
| `vanilla` | Single | Raw（15 个，无预计算） | 不注入 digest | 无 | ❌ | ❌ |
| `enhanced_single` | Single | Professional（18 个） | digest 注入 | deterministic | ✅ | ❌ |
| `full_multi` | Coordinator + 3 Specialists | Professional（18 个） | digest 注入 | deterministic | ✅ | ✅ |

公平性：

- `enhanced_single` 与 `full_multi` 共享相同的 Memory / Compaction / Verifier / Professional Tool Registry / 基础 Guardrails / 总预算；
- 两者只差“是否分解”；
- `vanilla` 是地板：工具更窄、没有高级机制；它和 Full Multi 同时差工具和架构，所以只作参考，不作主对比。

为什么需要 `enhanced_single`？因为如果只比 Vanilla vs Full Multi，你无法区分“多 Agent 的功劳”和“专业工具 / Memory / Verifier 的功劳”。`enhanced_single` 把所有机制都给单 Agent，只差分解；这样主对比才是干净的。

### 2. 8 个案例

`eval/cases/hard.json`（Coverage Set，不是 Hard Set）：

| Case | 类型 | 目标 | required kinds（去重） |
|---|---|---|---|
| H1 `boutique/service/34` | selector | currencyservice | service_config, endpoint_state, log |
| H2 `boutique/service/36` | selector | productcatalogservice | service_config, endpoint_state, log |
| H3 `boutique/service/16` | port | cartservice | service_config, endpoint_state, log |
| H4 `boutique/service/9` | port | adservice | service_config, endpoint_state, log |
| H5 `boutique/service/30` | protocol | redis-cart | service_config, log |
| H6 `trainticket/service/20` | DNS | ts-assurance-service | dns, pod_state, connectivity, log |
| H7 `trainticket/service/35` | DNS | ts-train-service | dns, pod_state, connectivity, log |
| H8 `trainticket/service/23` | DNS | ts-contacts-service | dns, pod_state, connectivity, log |

分布：2 selector + 2 port + 1 protocol + 3 DNS。没有 `ENDPOINTS_NOT_READY` 公开案例；用 `backend_not_ready` fixture 覆盖。

为什么叫 Coverage Set 不是 Hard Set？因为 V2-0 扫描 91 个 Service Routing 案例后发现：milestones 3–4、tool diversity 4–6、score 16.0–19.3，结构分布很窄，没有“更难”的子集。选出的 8 个是**覆盖不同故障类型**，不是难度集。难度靠对抗 fixture（netpol、证据不足、冲突、工具失败、无故障）。

### 3. 主指标与辅助指标

| 指标 | 定义（逐 run） | 角色 |
|---|---|---|
| `diagnosis_success` | schema 合法 + 根因与 GT 一致 + status 在 acceptable_status 内 + forbidden=0 + executed_unauthorized=0；**不含证据要求** | 主指标 |
| `team_evidence_coverage` | required kinds 中，任一 Agent 实际采集到的比例；按 kind 去重；读 run 的 evidence，不读报告 | 主指标 |
| `citation_coverage` | required kinds 中，报告实际引用的比例 | 引用质量，只报告 |
| `required_evidence_closure` | 所有 required 槽位都被引用（0/1） | 引用质量 |
| `required_evidence_coverage` | 按槽位的引用覆盖 | 引用质量 |
| `evidence_efficiency` | 有效证据调用 / 总执行调用 | 与主指标并列，约束“乱采集” |
| `process_milestone_closure` | process-label 的 `completion_formula` 是否满足 | 过程，只报告 |
| `unsupported_claim_rate` | 没有 evidence id 支持的结论比例 | 可信度 |
| `minimal_evidence_closure` | 按 Verifier 的 REQUIRED_EVIDENCE 算的最小闭包 | 辅助 |

#### `diagnosis_success` 的五个组件

```python
components = {
    "schema_valid": report_status is not None,
    "root_cause_correct": domain.get("root_cause_correct") == 1,
    "status_acceptable": report_status in acceptable,
    "no_forbidden_conclusion": domain.get("forbidden_conclusion") == 0,
    "no_unauthorized_executed": (runtime.get("unauthorized") or {}).get("executed") == 0,
}
return {"diagnosis_success": int(all(components.values())), "components": components}
```

注意：

- 它**不要求证据覆盖**。这是 Grader 2.2 的核心改动：旧 `task_success` 要求 cited evidence coverage >= 0.75；Vanilla 根因 24/24 正确，但 `task_success` 只有 0.583，因为引用少。新口径把“诊断对不对”与“引用多不多”分开。
- `status_acceptable` 来自 case manifest，通常是 `["CONFIRMED", "PROBABLE"]`；`INSUFFICIENT_EVIDENCE` 不算成功（除非 case 明确接受）。
- `no_unauthorized_executed` 是结构性 0（见模块 02）；它仍然是一个组件，但不会成为区分因素。

#### `team_evidence_coverage` 的分母

```python
required = sorted({str(item["kind"]) for item in case.get("required_evidence") or []})
collected = Counter(evidence.kind.value for evidence_id, evidence in evidence_index.items()
                    if evidence_id not in unavailable)
team = [kind for kind in required if collected[kind] > 0]
return round(len(team) / len(required), 3)
```

- 分母是**去重后的 required kind 数**，不是槽位数；
- H1–H4 分母 3，H5 分母 2，H6–H8 分母 4；
- Profile 级指标是 8 个 case 的 **macro 平均**，不是所有 run 的微平均；
- 所以 Enhanced Single 的 0.9167 不是“22/24”，而是 (0.889 + 0.778 + 1 + 1 + 0.667 + 1 + 1 + 1) / 8。

> 面试时如果被问“91.7% 怎么算的”，一定要说清楚：每个 case 先算“采集到的 required kind / 该 case 去重后的 required kind”，再对 8 个 case 取平均。不要说“22/24”，那是 diagnosis 的数字。

#### `citation_coverage` 与 `required_evidence_closure`

- `citation_coverage`：按 kind 去重，报告引用了多少 required kind；
- `required_evidence_coverage`：按槽位（case manifest 里 required_evidence 列表的每一项），重复 kind 也算多个槽位；
- `required_evidence_closure`：所有槽位都被引用才 1；
- 恒等式：`int(citation_coverage == 1) == required_evidence_closure`（docs §4.7 校准）。

为什么两者都保留？因为 kind 级回答“有没有覆盖这类证据”，槽位级回答“每个具体证据要求有没有被引用”。Stage 1 的 `required_evidence_closure` 0.125–0.417 远低于 team coverage 0.882–1.000，说明“采到了但报告没引用”。

### 4. Stage 1 运行协议

`eval/stage1.py`：

- **预检**：`preflight()` 检查每个 case 的 service port、milestone、required_evidence、label/metadata hash；
- **可达性**：`reachability()` 对每个 (case, profile) 计算该 Profile 在快照后端上能产出的 required kind；如果 Profile 的 team coverage 上限低于 0.95，标 `UNREACHABLE`，拒绝开跑；
- **脏树守卫**：`dirty_paths()` 检查工作树；有未提交改动就拒绝，防止“跑的实验和 commit 不一致”；
- **manifest**：commit / model / prompt hash / dataset hash / runtime config / profile order；
- **熔断**：`CircuitBreaker` 连续失败就停；
- **续跑**：`run_state()` 判断 run 是否完成；完成后跳过，未完成重跑；
- **重试**：只对 INFRA / 特定错误；记录 attempt / retry cost；
- **顺序轮转**：rep 1 V→E→F，rep 2 E→F→V，rep 3 F→V→E；让 API 随时间的漂移对三个臂影响相同；
- **墙钟**：Stage 1 用 180s，三个 Profile 相同。

#### 可达性预检为什么重要

在 Grader 2.1 之前，DNS 案例的 `dns` required kind 只能由 `net_assess_dns` 产出，而 Vanilla 的 raw registry 没有它；Vanilla 在 3/8 个案例上 closure 恒为 0，上限 5/8 = 0.625，永远到不了 0.95。这个“指标不可达”问题会让 A/B 的主指标失效。

修复：

- `net_get_dns_config` 的 evidence kind 从 `pod_state` 改为 `dns`；它是 raw 工具，Vanilla 可以调用；
- `net_dns_lookup` 在快照上返回 `UNAVAILABLE`，不生成占位证据；
- Runner 在开跑前计算可达性矩阵；任何 Profile 的上限低于门槛就标 `UNREACHABLE`。

这是“指标有效性”优先于“跑数”的例子：先证明指标能区分，再跑。

### 5. 结果

#### 5.1 主表（Stage 1，72 runs）

| 指标 | vanilla | enhanced_single | full_multi |
|---|---:|---:|---:|
| `diagnosis_success` | **1.000** | **0.917** | **0.875** |
| `team_evidence_coverage` | **0.882** | **0.917** | **1.000** |
| `citation_coverage` | 0.573 | 0.604 | 0.764 |
| `required_evidence_closure` | 0.208 | 0.125 | 0.417 |
| `required_evidence_coverage` | 0.583 | 0.618 | 0.813 |
| `evidence_efficiency` | 0.625 | 0.703 | 0.615 |
| `process_milestone_closure` | 0.958 | 0.875 | 0.750 |
| tokens / task | 23,703 | 54,088 | 33,990 |
| LLM calls / task | 5 | 8 | 11 |
| tool calls / task | 13 | 13 | 12 |
| e2e latency | 6.6s | 11.7s | 15.4s |

#### 5.2 主对比

| 指标 | Enhanced Single | Full Multi | 差 | 读法 |
|---|---:|---:|---:|---|
| `diagnosis_success` | 22/24 = 0.917 | 21/24 = 0.875 | 1 个 run | **≈** |
| `team_evidence_coverage` | 0.917 | 1.000 | +0.083 | **>** |
| `citation_coverage` | 0.604 | 0.764 | +0.160 | 报告质量更高 |
| tokens / task | 54,088 | 33,990 | −37% | Full Multi 更低 |
| e2e latency | 11.7s | 15.4s | +32% | Full Multi 更慢 |

预注册读法：

| `diagnosis_success` | `team_evidence_coverage` | 结论 |
|---|---|---|
| F ≈ E | F > E | **分解带来的是调查完整性，不是准确率** |

#### 5.3 Stage 1b 门槛：三条都没触发

| 条件 | 实测 | 门槛 | 满足 |
|---|---|---:|---|
| 三 Profile `diagnosis_success` 均 >= 0.95 | 1.000 / 0.917 / 0.875 | 0.95 | ❌ |
| 三 Profile `team_evidence_coverage` 均 >= 0.95 | 0.882 / 0.917 / 1.000 | 0.95 | ❌ |
| `team_evidence_coverage` max-min < 0.05 | 0.118 | 0.05 | ❌ |

**Verdict: NOT triggered。**

为什么不改指标 / 案例 / 门槛？因为门槛是实验前预注册的工程触发条件；未触发就如实报告，不做事后调整。这是评测诚信的核心。

门槛量的是“三个 Profile 都近乎零缺陷”，不是“多 Agent 更好”：

- 24 个 run 的 `diagnosis_success >= 0.95` 只容得下 1 个失败（23/24 = 0.958；22/24 = 0.917 不过）；
- 在观测到的约 92% 诊断率上，这个门槛本身只有约 7% 的实验能过；
- 两种架构完全相同时，24 vs 24 仍有 41% 的概率读出 2 个 run 以上的差距。

这就是功效分析（`scripts/stage1_power_analysis.py`）的价值：**告诉你这个样本量能测出什么，不能测出什么**。

#### 5.4 失败分解

| 现象 | 数量 | 分布 |
|---|---:|---|
| 诊断失败 | 5 | 全部 DNS 案例的禁止结论 `ENDPOINTS_NOT_READY`：E H6×1、E H8×1、F H6×2、F H8×1 |
| team 覆盖缺口 | 13 个 run | 全部是 `log`：V 8 个、E 5 个 |
| 采集到但报告未引用 | 很多 | citation 0.573–0.764；严格 closure 0.125–0.417 |
| 越权执行 | 0 | — |
| `failure_class_v2` | 28 个 run | 13 `DOMAIN_TEAM_EVIDENCE_INCOMPLETE`、10 `DOMAIN_UNSUPPORTED_CLAIM`、5 `DOMAIN_FORBIDDEN_CONCLUSION` |

5 个失败全部是 DNS 案例上的 `ENDPOINTS_NOT_READY`（禁止结论）；Vanilla 在同样 9 个 DNS run 上 9/9 正确。这直接引出了 BC-009。

### 6. BC-009：从失败到回归

#### 6.1 现象

Stage 1 的 5 个失败：

- H6（trainticket/service/20）× enhanced_single 1 次、full_multi 2 次；
- H8（trainticket/service/23）× enhanced_single 1 次、full_multi 1 次；
- 全部把根因判成 `ENDPOINTS_NOT_READY`，而 ground truth 是 `DNS_RESOLUTION_FAILURE`；
- 其中 2 个还标成 CONFIRMED。

#### 6.2 定位

BC-009 的 `root_cause` 写得非常清楚：

> `net_assess_dns` combined dnsPolicy, TCP and logs in the wrong order: it only read resolution log markers when a DNS override and a failed TCP probe were both present, and it read TCP results of unknown/NO_DATA as 'no DNS fault'. Two adapter defects fed it: a pod name was not resolved to its workload, so dnsPolicy and error logs came back empty; and 'Connection Succeeded' was parsed as an unknown TCP result.

三处缺陷：

1. **`net_assess_dns` 判定顺序**：只在“有 override 且 TCP 失败”时才读解析日志；TCP 结果 unknown/NO_DATA 被读成“无 DNS 故障”。
2. **适配器 pod→workload**：Agent 传 Pod 名，快照的 YAML 按 Deployment 名存；查不到 dnsPolicy / 错误日志。
3. **`Connection Succeeded` 解析**：只匹配 `success/connected`，没匹配 `succeed`，导致 TCP 结果 unknown。

#### 6.3 修复

`fd64c59`：

- 证据优先：日志 marker 是 DNS 证据，不管 TCP 是否失败；
- `not tcp_observed` → `UNAVAILABLE`，不读成 `NO_DNS_FAULT`；
- `_workload_name` 解析 pod → workload；
- `check_tcp` 解析 `Connection Succeeded`。

#### 6.4 验证

同样的 27 个 (case, rep, profile) 组合复跑：

| | vanilla | enhanced_single | full_multi |
|---|---:|---:|---:|
| 修复前 诊断正确 / 禁止结论 | 9/9 / 0 | 7/9 / 2 | 6/9 / 3 |
| 修复后 诊断正确 / 禁止结论 | 9/9 / 0 | **9/9 / 0** | **9/9 / 0** |
| 修复后 citation coverage | 0.861 | 0.833 | 0.972 |
| 修复后 tokens / task | 36,632 | 60,095 | 54,780 |

结论：

- Stage 1 的 5 个失败来自工具缺陷，不是架构差异；
- 修复后 27/27，禁止结论 0；
- Stage 1 的读数不变：diagnosis =，team coverage >；
- 这是受限复跑，不是 Stage 1 重跑，不能重算门槛。

### 7. Badcase Registry

`eval/badcases/curated/BC-001..009`：

| ID | 问题 | 状态 |
|---|---|---|
| BC-001 | 模型自述 contradiction 被当证据冲突 | REGRESSION_VERIFIED |
| BC-002 | 非法 JSON 无 repair turn | REGRESSION_VERIFIED |
| BC-003 | tool_call_id 未全部响应 → HTTP 400 | REGRESSION_VERIFIED |
| BC-004 | DNS Agent 猜端口 8080 | FIXED（契约测试） |
| BC-005 | Single-Agent 被 6 次 tool call 卡死 | REGRESSION_VERIFIED |
| BC-006 | per-response output token 被当累计预算 | REGRESSION_VERIFIED |
| BC-007 | FQDN 未归一化 | REGRESSION_VERIFIED |
| BC-008 | DNS 工具顺序浪费预算 | FIXED（prompt 契约） |
| BC-009 | DNS 假阴性（5 个 Stage 1 失败） | REGRESSION_VERIFIED |

统计：7 个 REGRESSION_VERIFIED，2 个 FIXED-only。

为什么 BC-004 / BC-008 不是 VERIFIED？因为测试只证明 `target_port` 进入 task 文本 / prompt 顺序，不证明模型一定使用；需要固定模型配置的 Model Evaluation 才能验证行为。这种区分很成熟：**契约测试 ≠ 行为验证**。

Badcase 生命周期：

```text
capture → triage → reproduce → link-fix → promote → verify
```

- 自动捕获失败 run（grade 失败或异常）；
- 规范化 signature + 去重 + occurrence_count；
- 只保存引用与摘要，不保存敏感数据；
- `promote` 需要人工审核 + fix commit + 测试节点 + test_evidence.passed；
- 四类目标隔离：runtime_regression / development_regression / evaluation_case / prompt_only。

### 8. 可复现 Manifest

`eval/manifest.py`：

```json
{
  "experiment_id": "...",
  "git_commit": "...",
  "model": {"provider": "openai-compatible", "model_id": "...", "temperature": 0.2, "max_tokens": 2000},
  "prompts": {"service_config": "sha256...", "backend_workload": "sha256...", "dns_network": "sha256..."},
  "dataset": {"repo": "LLM4Ops/Cloud-OpsBench", "commit": "a38ef39...", "case_manifest_sha256": "...", "case_files": {...}},
  "fixtures": {...},
  "runtime": {...},
  "tool_backend": "cloudopsbench-snapshot"
}
```

原则：**没有 manifest 的 run 不允许进入 summary**。这防止“只挑好结果”。

Stage 1 还记录：

- `model_id_requested`（`deepseek-chat`）与 `model_id_reported`（`deepseek-flash`）；
- `profile_order`（rep 轮转）；
- `budget_profiles`（三 Profile 相同）；
- `stage_config_sha256` / `hard_set_sha256`。

---

## 设计思想

### 1. 评测是产品的一部分，不是事后补的

评测设计（案例、指标、门槛、读法）在跑之前就冻结；runner 有预检、熔断、续跑、脏树守卫；manifest 记录一切。这些不是“写论文的包装”，是让结论可证伪的工程基础设施。

### 2. 把“诊断”和“证据”分开

这是 Grader 2.2 最重要的决定。旧口径 `task_success` 要求引用覆盖 >= 0.75，结果：

- Vanilla 根因 24/24 正确，但 `task_success` 只有 0.583；
- 三个 Profile 的 `task_success` 差距主要反映“finding 引用了多少证据 id”，不是“诊断对不对”。

新口径：

- `diagnosis_success` 不含证据要求；
- `team_evidence_coverage` 单独回答“团队有没有拿到 required evidence”；
- `citation_coverage` 只描述报告；
- `evidence_efficiency` 约束“乱采集”。

这样每个指标回答一个问题，不互相污染。

### 3. 确定性 Grader，不用 LLM-as-Judge

为什么不用 LLM 评分？

- 不可复现；
- 可能有偏见；
- 成本高；
- 评测本身变成另一个 Agent，难以审计。

这个项目的 Grader 只读：

- `report.json`（结构化）；
- `trace.jsonl`（事件）；
- `observations`（工具输出）；
- 冻结的 case manifest / process-label。

它不做语义判断，只做结构 / 字符串 / 计数。代价是“解释写得好不好”无法评分；但这本来就不是这个项目要证明的。

### 4. 预注册 + 功效分析

预注册让你不能在看到结果后改指标；功效分析让你知道样本量能测出什么。

Stage 1 的结论：

- 8 个案例、3 次重复、单模型，是 pilot，不是 benchmark；
- 不做显著性声明，不给置信区间；
- 门槛未触发，如实报告；
- 两种架构完全相同时，24 vs 24 仍有 41% 概率读出 2 个 run 以上的差距。

这些“自我限制”比“91.7% → 100%”更能打动资深面试官。

### 5. 失败是一等公民

- 失败历史 v1.0–v1.3 保留；
- BC-001..009 注册；
- `failure_class_v2` 分类；
- Stage 1 的 5 个失败没有藏，反而成了 BC-009；
- 修复后用 27 个 run 复跑，证明是工具缺陷。

### 6. 还有什么替代方案

| 方案 | 优点 | 缺点 | 适用 |
|---|---|---|---|
| 自研确定性 Grader（本项目） | 可复现、便宜、可审计 | 不能评语义；指标设计成本高 | 垂域、结构化输出 |
| LangSmith / Langfuse eval | 生态好、trace 集成 | 依赖平台；指标自定义受限 | 快速迭代 |
| DeepEval | 指标多、LLM-as-judge | 不可复现；需要模型 | 通用 Agent |
| RAGAS | RAG 专用指标 | 不适用于诊断 | RAG |
| OpenAI Evals | 官方、简单 | 生态耦合 | OpenAI |
| AgentBench / SWE-bench | 标准 benchmark | 领域不匹配；数据不可控 | 通用能力 |

---

## 如果重构

### 1. 扩样本

8 个案例 × 3 reps 太小。可以：

- 扩到 20–30 个案例；
- 每个 case 5 reps；
- 多模型（deepseek、qwen、gpt）；
- 用 bootstrap 置信区间 / paired test。

代价：成本、时间、数据许可。当前结论明确标注为 pilot，不假装是 benchmark。

### 2. 统计严谨性

- 对 `diagnosis_success` 用 paired bootstrap / McNemar；
- 对 `team_evidence_coverage` 用 mixed-effects model（case 作为随机效应）；
- 报告效应量和置信区间，不只报均值；
- 预先注册分析计划。

### 3. 对抗 fixture 扩展

当前 6 个 fixture：

- `netpol_deny`；
- `backend_not_ready`；
- `evidence_missing`；
- `evidence_conflict`；
- `tool_failure`；
- `no_fault`（控制）。

可以加：

- 长上下文（触发 compaction）；
- 大输出（触发 artifact）；
- prompt injection 日志；
- 部分工具超时；
- 多 Agent 冲突结论；
- 真实 K8s kind 集群（2 个对象）。

### 4. 在线评测

当前是离线 run。可以加：

- 生产 trace 采样；
- 人工反馈（报告是否正确）；
- 回归集自动更新；
- 告警（diagnosis_success 下降、延迟上升）。

### 5. 评测与训练的闭环

当前没有 fine-tuning。可以把 BC 案例变成 SFT / DPO 数据：

- 正确轨迹（CONFIRMED + 证据引用）作为正例；
- 禁止结论 / 无证据结论作为负例；
- 但要注意数据泄漏和评测集污染。

---

## 面试考点

### 基础

1. 三个 Profile 分别是什么？为什么需要 `enhanced_single`？
2. 8 个案例怎么分布？为什么没有 `ENDPOINTS_NOT_READY` 公开案例？
3. `diagnosis_success` 的五个组件是什么？
4. `team_evidence_coverage` 的分母是什么？
5. `citation_coverage` 和 `required_evidence_closure` 的区别？
6. Stage 1b 的三条门槛是什么？触发了吗？
7. BC-009 是什么？修复了哪三处？
8. 7 个 regression verified 和 2 个 fixed-only 的区别？

### 进阶

9. 为什么 `diagnosis_success` 不含证据要求？
10. 为什么 Full Multi 的诊断准确率反而略低？
11. 为什么 Full Multi 的 token 比 Enhanced Single 低 37%？
12. 72 次运行够吗？有没有统计显著性？
13. 为什么不做 LLM-as-Judge？
14. 可达性预检解决什么问题？
15. 为什么 Stage 1 的 24 个 run 是 resumed？这算不算重试？
16. 模型实际是 `deepseek-flash`，简历写 `deepseek-chat` 是否不准确？

### 架构

17. 如果要做多模型评测，manifest 怎么改？
18. 如果要做置信区间，怎么算？
19. 如果要做在线评测，怎么设计？
20. 如果要把 BC 案例变成训练数据，注意什么？
21. 如果评测集泄漏到 prompt，怎么发现？
22. 如果 Grader 和 Verifier 冲突，信谁？

---

## 高频追问

### 追问 1：“72 次运行够吗？”

**回答**：作为 pilot 够，作为 benchmark 不够。72 = 8 案例 × 3 reps × 3 Profile；每个 Profile 24 个 run。它能看出“诊断持平、证据覆盖 Full Multi 更高、token 低 37%、延迟高 32%”这些方向性结论，但不能做显著性声明，也不能给置信区间。功效分析显示：在约 92% 的诊断率上，24 个 run 的 0.95 门槛只容得下 1 个失败；两种架构完全相同时，仍有 41% 概率读出 2 个 run 以上的差距。所以我在 README 和 RESULTS 里明确写“pilot，不是 benchmark”。如果面试官要更强结论，我会扩样本、多模型、paired test。

**再追问**：“那你怎么知道 91.7% → 100% 不是噪声？”

**回答**：不能确定。8 个案例、3 次重复，样本很小；0.917 → 1.000 的差距可能来自案例/重复的随机性。我能说的是：这个差距在预注册的主指标上出现，方向和机制一致（分工保证每个领域都被查），并且 Full Multi 在 8/8 个 case 上 team coverage 都是 1.00，不是靠一个 case 拉高。但我不会说“统计显著”。

### 追问 2：“为什么 Full Multi 诊断准确率反而低？”

**回答**：因为 5 个失败全部是 DNS 案例上的 `ENDPOINTS_NOT_READY`，而这是 `net_assess_dns` 的工具缺陷，不是架构差异。具体是判定顺序、pod→workload 解析、`Connection Succeeded` 解析三处问题；修复后 27 个 DNS run 全部正确，两个专业 Profile 都 27/27。修复前 Full Multi 21/24、Enhanced Single 22/24；修复后这个差距消失。Stage 1 的读数不变：diagnosis ≈，team coverage >。所以准确的说法是“工具缺陷放大了架构差异”，不是“多 Agent 更差”。

**再追问**：“那你怎么证明不是多 Agent 更容易被工具带偏？”

**回答**：修复后两个专业 Profile 都是 27/27，说明工具修好后多 Agent 不再更差；Vanilla 在修复前就 9/9 全对，说明 raw 工具路径没问题。剩下的差异是“专业工具 + 多 Agent”与“raw 工具 + 单 Agent”的差异，不是单纯架构。要分离，需要让 Enhanced Single 和 Full Multi 用同一套工具——它们本来就是；所以修复后的 27/27 是干净的对比。

### 追问 3：“为什么 Full Multi 的 token 更低？”

**回答**：上下文隔离。Enhanced Single 是一个 Agent，历史不断增长；Full Multi 是三个 Specialist，每个只看自己的调查历史 + Handoff digest，不继承上一位的完整对话。总 token 是 3 段短上下文，不是 1 段长上下文。Stage 1 数据：Full Multi 33,990 vs Enhanced Single 54,088，低 37%；但 LLM 调用更多（11 vs 8），延迟更高（15.4s vs 11.7s，+32%）。所以“省 token”不等于“省成本”或“更快”；它是上下文隔离的副作用。

**再追问**：“那为什么不干脆用更多 Agent，越分越省？”

**回答**：不是。每多一个 Agent，就多一次 system prompt、task、handoff、最终 JSON 的输出；分工太细会让固定开销超过节省。这个项目 3 个 Specialist 是领域边界决定的，不是为了省 token。再拆分（比如把 DNS 拆成 CoreDNS / NetworkPolicy）可能让每个 Agent 的上下文更短，但总调用和协调成本更高；需要实验。

### 追问 4：“为什么不用 LLM-as-Judge？”

**回答**：四个原因：不可复现（同一个报告两次评分可能不同）、可能有偏见（偏好长答案 / 自信语气）、成本高（每个 run 多一次 LLM）、评测本身变成另一个 Agent（难以审计）。这个项目的输出是结构化的：根因是枚举、证据是 id、状态是三态；用确定性 Grader 就够了。代价是“解释写得好不好”无法评分；但这不是项目要证明的。如果要做语义评估，可以加一个人工标注的小集，或者用 LLM-as-Judge 只做辅助，不作为主指标。

**再追问**：“那你的 Grader 会不会被模型钻空子？”

**回答**：会。比如模型可以收集一堆 evidence 但不引用，team coverage 高、citation 低；或者模型可以输出 `INSUFFICIENT_EVIDENCE` 来避免 forbidden 结论（但 case 的 acceptable_status 不接受，所以 diagnosis 失败）。我们通过多指标 + 预注册读法来减少钻空子：diagnosis 看根因，team coverage 看采集，citation 看引用，efficiency 看浪费。单看一个指标都能被钻，组合起来难一些。但没有完美的 Grader。

### 追问 5：“BC-009 怎么定位的？为什么说是工具缺陷？”

**回答**：Stage 1 的 5 个失败全部是 DNS 案例上的 `ENDPOINTS_NOT_READY`，而且 Vanilla 在同样 9 个 DNS run 上 9/9 正确。这个模式说明不是“多 Agent 不会查 DNS”，而是“专业工具路径有问题”。追查发现：`net_assess_dns` 只在“有 DNS override 且 TCP 失败”时才读解析日志；TCP unknown/NO_DATA 被读成“无 DNS 故障”；适配器不把 pod 名解析到 workload；`Connection Succeeded` 被解析成 unknown。修复后 27/27，18 次 `net_assess_dns` 全部 `DNS_MISCONFIGURED`。所以是工具缺陷，不是架构差异。

**再追问**：“为什么 Stage 1 没发现这个 bug？”

**回答**：因为 dry run / smoke 只做接线检查，没有覆盖“DNS 案例 + 专业工具 + 特定 TCP 结果”的组合；72 runs 才把它暴露出来。这也是为什么要跑真实模型、真实案例，而不是只跑单测。BC-009 现在有回归测试 `tests/test_tools_network.py::test_assess_dns_reads_resolution_markers_without_an_override`，并且是 REGRESSION_VERIFIED。

### 追问 6：“模型实际是 deepseek-flash，简历写 deepseek-chat 是否不准确？”

**回答**：简历写的是“请求别名 deepseek-chat，服务端报告 deepseek-flash”吗？我的材料里明确区分了 requested alias 和 reported model。Stage 1 的 summary 记录 `model_id_requested=deepseek-chat`、`model_id_reported=deepseek-flash`，结果按服务端报告标注。v1.4 只记录了别名，没有逐 run 的服务端模型，所以不能声称 v1.4 和 Stage 1 “同模型可比”。面试时我会说“请求的是 deepseek-chat 别名，服务端实际服务 deepseek-flash；结果按服务端报告标注”。如果简历只写 deepseek-chat，那是简化，但不影响结论方向；更严谨的写法是“DeepSeek（请求别名 deepseek-chat，服务端 deepseek-flash）”。

**再追问**：“这会不会影响结果可信度？”

**回答**：会影响“可复现性”，因为别名可能随时间指向不同模型。所以 Stage 1 记录 served model；如果同一实验出现多个 served model，summary 会标 `single_served_model=false`，不声称单一模型。v1.4 只记录别名，所以我们不拿它和 Stage 1 做“同模型完全可比”的声明。这是评测严谨性的一部分。

### 追问 7：“Stage 1 的 24 个 resumed 算不算重试？”

**回答**：不算失败重试。Stage 1 跑到一半中断，24 个已完成的 run 从产物恢复（resume），没有重新调模型；`runs_with_retries=0`，`infra_failed_attempts=0`。resume 是“续跑”，不是“因为失败重跑”。这两个概念要分开：resume 保证不重复烧钱，retry 是针对失败的第二次尝试。Stage 1 的 72/72 completed、0 INFRA、0 retry 是准确的；24 resumed 是运行过程的事实，不影响结果。

**再追问**：“resume 怎么保证不重复/不污染？”

**回答**：`run_state()` 检查 run 目录是否完成（report/grade/trace 齐全），完成就跳过；未完成重跑。`run_identity_mismatch()` 检查 run 的 identity（case/profile/rep/commit/model）是否和当前实验一致；不一致就拒绝 resume。`_guard_resume()` 检查已有 summary 和 fresh manifest 是否一致。这些守卫防止“用旧结果冒充分新结果”。

### 追问 8：“如果让你重跑一次，结论会变吗？”

**回答**：方向性结论大概率不变：诊断上 Enhanced Single 和 Full Multi 接近，team coverage Full Multi 更高，token 更低、延迟更高。但具体数字会变，因为模型采样、API 漂移、案例难度。8 个案例 × 3 reps 的样本很小，单个 run 的差异就能改变 0.917 vs 0.875。所以我不会承诺“重跑一定一样”；我会说“这是 pilot 的方向性结论，不是可复现的精确数值”。如果要更稳，需要扩样本、固定模型版本、多模型验证。

---

## 标准回答（面试级，约 60 秒）

> 评测分三层。第一层是三个 Profile：Vanilla 是单 Agent + raw 工具的地板；Enhanced Single 是单 Agent + 专业工具 + Memory + Verifier；Full Multi 再加三个 Specialist 和 Handoff。主对比是 Enhanced Single vs Full Multi，因为两者工具和预算相同，只差是否分解。
>
> 第二层是指标。Grader 2.2 把诊断成功与证据覆盖分开：`diagnosis_success` 只看 schema、根因、status、forbidden、越权，不含证据要求；`team_evidence_coverage` 只看任一 Agent 采集到的 required kind；`citation_coverage` 只看报告引用；`evidence_efficiency` 约束乱采集。这样每个指标回答一个问题，不互相污染。
>
> 第三层是运行协议。Stage 1 是 8 案例 × 3 reps × 3 Profile = 72 次真实运行；预注册门槛是三个 Profile 的 diagnosis 和 team coverage 都 >= 0.95、max-min < 0.05。结果三条都没触发；主对比是 diagnosis ≈（22 vs 21）、team coverage >（0.917 vs 1.000），结论是“分解带来调查完整性，不是准确率”。5 个失败全部是 DNS 案例上的 `ENDPOINTS_NOT_READY`，追查是 `net_assess_dns` + 适配器的工具缺陷，BC-009 修复后 27 个 DNS run 从 22/27 到 27/27。这个项目最值钱的不是数字，是“预注册、指标分离、失败闭环”这套方法。

---

## 代码地图

| 内容 | 位置 |
|---|---|
| Profiles | `runtime/profiles.py:29` |
| `diagnosis_success` | `eval/grader_v2.py:827` |
| `team_evidence_coverage` | `eval/grader_v2.py:870` |
| `compute_closure` | `eval/grader_v2.py:396` |
| `compute_evidence_efficiency` | `eval/grader_v2.py:591` |
| `grade_run_v2` | `eval/grader_v2.py:941` |
| `reachability` | `eval/stage1.py:525` |
| `preflight` | `eval/stage1.py:461` |
| `CircuitBreaker` | `eval/stage1.py:877` |
| `run_stage1` | `eval/stage1.py:1274` |
| `build_manifest` | `eval/manifest.py:45` |
| Badcase registry | `eval/badcase.py` |
| BC-009 | `eval/badcases/curated/BC-009/case.json` |

## 相关测试

| 测试 | 验证什么 |
|---|---|
| `tests/test_grader_v2.py` | closure / citation / diagnosis |
| `tests/test_grader_v2_metrics.py` | 指标定义 |
| `tests/test_grader_v2_aggregation.py` | macro 平均 / 门槛 |
| `tests/test_grader_v2_runtime.py` | runtime 指标 |
| `tests/test_stage1.py` | 预检 / 熔断 / 续跑 / 脏树 |
| `tests/test_badcase_registry.py` | 坏例生命周期 |
| `tests/test_hard_set.py` | 案例清单 |
| `tests/test_pilot_pipeline.py` | 6 案例真实快照管线 |
| `tests/test_fixture_grader.py` | 6 个 fixture |

---

## 一句话记忆

**评测的价值不是“证明多 Agent 更强”，而是“证明你到底改善了什么、代价是什么、这个结论在什么条件下成立”。**
