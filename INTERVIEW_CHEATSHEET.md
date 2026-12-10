# SvcPathfinder — 面试前 10 分钟速查

> 面理想汽车 FDE：先看 **A 区**（5 分钟），再看 B 区技术数字（3 分钟）。
> 面 Agent 开发岗：直接看 **B 区**。

---

# A. 理想汽车 AI 解决方案实习生（FDE）速查

## A1. 60 秒项目版

> 我做了一个 K8s Service 连通性诊断的多 Agent 原型，更像一次 FDE 小闭环：先收窄场景，把“Pod 访问不了 Service”拆成 Service 配置、后端 Pod、DNS/网络三个可验证子问题；再用三个 Specialist + 共享 Runtime 做原型；工具只读、权限执行前强制、每次调用留证据；最后用三态报告和 72 次离线评测验证。结果不是“多 Agent 更准”：诊断持平，团队证据覆盖率 91.7%→100%，引用 60.4%→76.4%，token -37%，延迟 +32%。它没有真实用户和生产落地，我不会说成企业成果。

## A2. FDE 业务闭环

```text
场景调研 → 需求整理 → 方案设计 → 原型验证 → 试点支持 → 用户采用 → 效果复盘
```

## A3. 选型决策树（背这一行）

```text
规则能解决 → 规则/脚本
有成熟产品 → 采购/复用
主要缺知识 → RAG
步骤固定 → Workflow
需要动态选工具 → 单 Agent
多领域 / 权限隔离 → Multi-Agent
强证据 / 权限 / 评测 → 自研部分 Runtime
```

**一句话**：复杂方案不是更高级；能不用 Agent 就不用，能用 Harness 就不自研 Loop。

## A4. RAG / Agent / Skill / MCP

| 概念 | 一句话 |
|---|---|
| RAG | 解决“我知道什么”：检索 + 生成 + 引用 |
| Tool | 解决“我能做什么动作”：函数 / API + schema |
| Skill | 解决“我按什么步骤做”：任务说明 + 工具 / 脚本 / 模板 |
| MCP | 工具接入的标准协议；工具最终仍通过 tool calling 被选 |
| Workflow | 步骤固定、可控可审计 |
| Agent | 下一步取决于上一步，动态选工具 |
| Harness | 跑 Agent 的壳：Loop / 工具 / 上下文 / 权限 |

**Skill vs RAG**：RAG 是知识，Skill 是做法；Skill 可以包含 RAG。
**Skill vs Tool**：Tool 是动作，Skill 是流程 / 方法。
**MCP vs Tool Calling**：MCP 是传输 / 接入协议，Tool Calling 是模型选择工具的能力。

## A5. Benchmark / Grader

| 概念 | 一句话 |
|---|---|
| Benchmark | 固定任务 + 评分规则，用来比较方案 |
| Golden Dataset | 人工标注的标准评测集 |
| Ground Truth | 单个样本的标准答案 |
| Grader | 给输出打分：Code / LLM-as-Judge / Human |
| Verifier | 运行时门禁，决定结论能不能发；不看答案 |
| 离线评测 | 固定数据集跑；可复现 |
| 在线评估 | 真实用户 / 流量；看采用、耗时、留存 |

**三层指标**：

1. 功能：任务完成、工具正确、安全约束；
2. 质量：准确率、Recall、引用、证据覆盖、Unsupported Claim；
3. 业务：耗时、修改率、采纳率、周活、留存、节省工时、成本、延迟。

**一句话**：离线分数涨 ≠ 用户价值涨；还要看修改率、信任、延迟、集成、采用。

## A6. 业务价值指标

| 层 | 指标 | 数据来源 |
|---|---|---|
| 效率 | 单任务耗时、节省工时 | 埋点 / 计时 |
| 质量 | 修改率、返工率、漏检率 | 反馈 / 抽检 |
| 采用 | 周活跃、使用次数、留存 | 日志 |
| 成本 | token / API、延迟 P95 | 调用日志 |
| 信任 | 采纳率、人工复核率 | 反馈按钮 |

## A7. 岗位动机（三句话）

1. **为什么理想**：研发复杂度高，内部提效有真实场景；这个岗位是技术 + 业务 + 落地，不是纯写代码或纯产品。
2. **为什么 FDE**：想把技术变成别人愿意用的东西；能访谈、能原型、能评测、能推动采用。
3. **为什么技术背景做职能**：不是放弃技术，是想更靠近价值；技术让我能判断方案、快速验证，不会只做 PPT。

## A8. 反问（继任岗位）

1. 这次主要接手原实习生项目，还是按新人背景分配？
2. 团队更重视原型开发，还是需求调研和效果评估？
3. 实习生能否实际负责 Agent / Tool / MCP / Workflow / 评测？
4. 代码交付和用户试点各占多少？
5. 团队现在最痛的研发提效场景是什么？缺方案还是缺采用？

## A9. FDE 事实边界

- 汽车研发场景是**练习假设**，不是我访谈过理想工程师；
- SvcPathfinder 是个人项目，只有离线快照，没有真实用户 / 试点 / 工时；
- 不会说“多 Agent 提升准确率”；
- 不会说“实现了 RAG / MCP / 生产平台”；
- 不会说“72 次有统计显著性”；
- 不会说“零越权是模型听话”。

---

# B. SvcPathfinder 技术速查（Agent 开发岗 / 技术追问）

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

**FDE 区：**

- [ ] 能 60 秒讲“场景 → 选型 → 原型 → 评测 → 边界”。
- [ ] 能背选型决策树。
- [ ] 能区分 RAG / Tool / Skill / MCP / Workflow / Agent。
- [ ] 能说清三层指标和“离线涨 ≠ 业务价值涨”。
- [ ] 能主动说“没有真实用户 / 试点 / 工时”。
- [ ] 能回答“为什么技术背景做 FDE”。

**技术区：**

- [ ] 能画五层架构。
- [ ] 能解释 91.7% / 60.4% / -37% / +32%。
- [ ] 能讲 BC-009。
- [ ] 能主动说五个边界。
- [ ] 不把“机制存在”说成“效果证明”。
