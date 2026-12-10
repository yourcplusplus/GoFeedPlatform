# SvcPathfinder — 面试前 10 分钟速查

## 一句话

**只读的 K8s Service 连通性诊断多 Agent Runtime：三个 Specialist 共用 AgentLoop，工具调用变成带 provenance 的 Evidence，确定性 Verifier 输出 CONFIRMED / PROBABLE / INSUFFICIENT_EVIDENCE。**

## 30 秒

> 我把“Pod A 访问不了 Service B”收窄成一个可证据闭合的故障域，用三个 Specialist 查 Service 配置、后端 Pod、DNS/网络，共用一个 AgentLoop。工具权限、预算、只读、namespace 在执行前强制；每次工具调用变成 Evidence；Verifier 按“根因→必需证据”判三态。72 次预注册运行的结果：团队证据覆盖率 91.7%→100%，引用覆盖率 60.4%→76.4%，诊断持平，token -37%，延迟 +32%。

## 必须记住的数字

| 数字 | 含义 |
|---|---|
| 8 × 3 × 3 = 72 | 8 案例、3 重复、3 Profile |
| 91.7% → 100% | team_evidence_coverage；per-case required kind，macro 平均 |
| 60.4% → 76.4% | citation_coverage |
| 22/24 vs 21/24 | diagnosis_success；差 1 run，读作 ≈ |
| 33,990 vs 54,088 | tokens/task；Full Multi 低 37% |
| 15.4s vs 11.7s | e2e latency；Full Multi 高 32% |
| 1.000 / 0.917 / 0.875 | vanilla / enhanced_single / full_multi diagnosis |
| 0.882 / 0.917 / 1.000 | team coverage |
| 267 | Stage 1 时测试数；当前 HEAD 287 |
| 9 / 7 | badcase 总数 / regression verified |
| 22/27 → 27/27 | BC-009 修复前后 DNS 复跑 |
| 0 / 0 | 72 runs 压缩触发 / artifact 触发 |

## 三 Profile

| Profile | 是什么 |
|---|---|
| vanilla | 单 Agent + raw 工具（15 个，无预计算）+ 无 Memory/Verifier |
| enhanced_single | 单 Agent + 专业工具 + Memory + Verifier |
| full_multi | Coordinator + 3 Specialist + Handoff + 全套 |

主对比：**enhanced_single vs full_multi**，只差是否分解。

## 五层架构

```text
契约层：schema / tool contracts
运行时层：AgentLoop / Guardrails / Context / Memory / Artifacts / Profiles
工具层：18 个只读工具 + Fixture / 快照后端
Agent 层：3 Specialist + 2 baseline
编排层：Coordinator / Verifier / Report
评测层：Runner / Stage1 / Grader V2 / Badcase / Manifest
```

## 五道门

```text
注册 → per-agent allowlist → read_only → namespace → Pydantic schema
```

拒绝也记录：`attempted_unauthorized` / `blocked_by_guardrail`；`executed=False`。

## 四维预算

| 维度 | 作用域 |
|---|---|
| steps | per-agent（8 / 16） |
| tool calls | task-wide（18） |
| tokens | task-wide（200k input / 40k output） |
| wall clock | task-wide（90s 默认 / 180s Stage 1） |

## 三态

| 状态 | 条件 |
|---|---|
| CONFIRMED | required kinds 齐 + 无 Evidence.contradicts + owner 不 PARTIAL |
| PROBABLE | 缺 kind / 冲突 / owner partial，但有任何证据 |
| INSUFFICIENT_EVIDENCE | 无 finding 或无证据 |

## 五条边界

1. 没有真实 K8s adapter（只有 fixture / 快照）。
2. 没有 RAG（只有 `KnowledgeMemory` protocol + `NullKnowledge`）。
3. 没有 MCP（本地工具 registry）。
4. 没有并行 / checkpoint / streaming / HITL。
5. 压缩 / artifact 在 72 runs 触发 0 次。

## 五个最容易被追问的点

| 追问 | 一句话回答 |
|---|---|
| 多 Agent 有什么用？ | 调查完整性 91.7%→100%，不是准确率；诊断持平。 |
| 91.7% 分母？ | 每个 case 去重后的 required kind，再对 8 个 case macro 平均。 |
| 零越权怎么证明？ | 执行前 allowlist 结构性保证；72 runs attempted=0；主动攻击在单测。 |
| Handoff 为什么 relevance 0？ | 文本 relay，下游解析不到上游 evidence id。 |
| 72 次够吗？ | pilot，不做显著性；功效分析说明样本量能测出什么。 |

## 不能说的话

- ❌ 多 Agent 提升准确率
- ❌ 实现了 RAG / MCP
- ❌ 生产级 K8s 诊断
- ❌ 并行 / fan-out
- ❌ 压缩 / 落盘在评测中生效
- ❌ 72 次有统计显著性
- ❌ 零越权是模型听话

## BC-009 五步

1. **现象**：5 个 DNS run 报 `ENDPOINTS_NOT_READY`（禁止结论）。
2. **奇怪**：Vanilla 同样 9 个 DNS run 9/9 对。
3. **定位**：`net_assess_dns` 判定顺序 + pod→workload + `Connection Succeeded` 解析。
4. **修复**：证据优先；无 TCP 观测 → UNAVAILABLE；`_workload_name`；connected 解析。
5. **验证**：22/27 → 27/27；18 次全部 `DNS_MISCONFIGURED`。

## 反问

- 你们更关注准确率还是可审计？
- 工具权限是 prompt 还是执行前强制？
- 多 Agent 是并行还是串行？handoff 是文本还是共享状态？
- 有没有 badcase 闭环？
- 真实 K8s 诊断最担心权限、数据量还是误报？

## 最后自检

- [ ] 能画五层架构。
- [ ] 能解释 91.7% / 60.4% / -37% / +32%。
- [ ] 能讲 BC-009。
- [ ] 能主动说五个边界。
- [ ] 不把“机制存在”说成“效果证明”。
