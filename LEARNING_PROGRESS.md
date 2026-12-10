# SvcPathfinder — 学习进度（Agent 开发 / FDE 双轨）

> 这是“活文档”。每学完一个模块，更新掌握度、薄弱点、下一步。
> 当前状态：**教材已生成；个人掌握度尚未自测，默认从 L0 开始。**
> 不要把“读过”当成“掌握”；掌握度以“能否不看材料讲清 + 扛住追问”为准。
> **两条轨道**：A. Agent 开发岗（技术深度）；B. 理想汽车 AI 解决方案实习生 / FDE（业务 + 选型 + 评测 + 采用）。时间紧优先 B。

---

## 0. 学习目标

不是“看懂代码”，而是：

1. 能在白板上画出架构、数据流、AgentLoop 状态机；
2. 能解释每个关键设计“为什么这样、为什么不那样”；
3. 能讲清所有数字的定义、分母、边界；
4. 能扛住“多 Agent 有什么用”“零越权怎么证明”“Handoff 为什么 relevance 0”等追问；
5. 能诚实说出五个边界，不把机制存在当成效果证明。

---

## 1. 掌握度 rubric

| 等级 | 标准 | 证据 |
|---|---|---|
| L0 未读 | 没看过材料 | — |
| L1 能复述 | 能照着材料说出概念 | 能回答基础题 |
| L2 能解释 | 能不看材料讲清“为什么” | 能回答进阶题 + 画架构 |
| L3 能抗追问 | 能回答追问，能给数字定义和边界 | 能回答追问题 + 失败故事 |
| L4 能迁移 | 能把这个设计用到别的 Agent 场景 | 能回答系统设计题 + 给重构方案 |

目标：核心模块 L3；至少一个模块 L4（建议 Module 06 评测）。

---

## 2. 模块进度

| # | 模块 | 材料 | 掌握度 | 薄弱点 | 下一步 |
|---|---|---:|---|---|---|
| 0 | 全景 `PROJECT_ARCHITECTURE.md` | ✅ | L0 | 数字多，容易混 | 先背“必须记住的数字” |
| 1 | AgentLoop `notes/module_01_runtime_loop.md` | ✅ | L0 | tool_call 协议 / repair / 类别降级 | 手写一遍 loop 状态机 |
| 2 | Guardrails `notes/module_02_guardrails_budget.md` | ✅ | L0 | attempted vs executed / 预算作用域 | 画五道门 + 四维预算表 |
| 3 | Context/Memory `notes/module_03_context_memory.md` | ✅ | L0 | Handoff 文本限制 / 压缩触发条件 | 画上下文分层 + Handoff 数据流 |
| 4 | Tools/Backends `notes/module_04_tools_backends.md` | ✅ | L0 | UNAVAILABLE vs NO_DATA / BC-009 | 讲一遍三个预计算工具 |
| 5 | Orchestration/Verifier `notes/module_05_orchestration_verifier.md` | ✅ | L0 | 三态条件 / 团队证据 vs 引用 | 画 Verifier 决策树 |
| 6 | Evaluation `notes/module_06_evaluation.md` | ✅ | L0 | 指标定义 / 分母 / 功效分析 | 背主表 + 主对比 + 门槛 |
| 7 | Agent 设计 `AGENT_DESIGN_ANALYSIS.md` | ✅ | L0 | 框架对比 / RAG/MCP 边界 | 准备“为什么不用 LangGraph” |
| 8 | 面试题库 `INTERVIEW_QA.md` | ✅ | L0 | 68 + 17 题，容易背混 | 每天 10 题，录音自测 |
| 9 | 项目故事 `PROJECT_STORY.md` | ✅ | L0 | 30s/1m/3m/5m 脚本；FDE §15 | 每天讲一遍 1 分钟版 + FDE 60 秒版 |
| 10 | 速查 `INTERVIEW_CHEATSHEET.md` | ✅ | L0 | 数字 / 不能说的话 / FDE 区 | 面试前 10 分钟看 |
| 11 | **FDE 专项** `FDE_INTERVIEW_MODULE.md` | ✅ | L0 | 8 个模块，内容多 | 先看模块 2/4/7/8 |
| 12 | **FDE 场景** `FDE_SCENARIO_CASES.md` | ✅ | L0 | 3 个假设案例，容易记混 | 选 1 个讲熟，另 2 个能说框架 |
| 13 | **FDE 题库** `INTERVIEW_QA.md` §十 | ✅ | L0 | 17 题 + 追问 + 事实边界 | 每天 5 题，录音 |

> 说明：材料状态是“已生成”，不是“已掌握”。掌握度请自己按 rubric 更新；不要自欺。

---

## 3. 已学内容（按主题）

### 3.1 架构与数据流

- [ ] 能画出五层架构（契约 / 运行时 / 工具 / Agent / 编排 / 评测）。
- [ ] 能画出 Incident → Task → ToolResult → Evidence → Finding → SpecialistResult → Handoff → Verdict → Report。
- [ ] 能解释“依赖单向向上”。
- [ ] 能说清 Coordinator 不是 LLM Agent。

### 3.2 Runtime

- [ ] 能画 AgentLoop 状态机。
- [ ] 能解释最后一步 `tool_choice=none`。
- [ ] 能解释 tool_call_id 完整性 / HTTP 400。
- [ ] 能解释 JSON repair 为什么只一次。
- [ ] 能解释类别越界降级。
- [ ] 能解释 evidence id 校验。

### 3.3 Guardrails

- [ ] 能背五道门及顺序。
- [ ] 能解释 attempted / blocked / executed。
- [ ] 能解释 executed_unauthorized 为什么结构性 0。
- [ ] 能解释四维预算的作用域。
- [ ] 能解释 `exhausted_reason` 为什么不检查 steps/tool calls。
- [ ] 能解释超时线程不能 kill。

### 3.4 Context / Memory

- [ ] 能背五层上下文 + 预算。
- [ ] 能解释截断算法（表格 / 非表格）。
- [ ] 能解释压缩触发条件和 digest 内容。
- [ ] 能解释 Working / Session / Knowledge。
- [ ] 能解释 Handoff 的结构性限制。
- [ ] 能解释为什么 72 runs 压缩 0 次。

### 3.5 Tools / Backends

- [ ] 能背 18 个工具的分类。
- [ ] 能解释 SUCCESS / NO_DATA / UNAVAILABLE / ERROR。
- [ ] 能解释为什么 UNAVAILABLE 不生成 Evidence。
- [ ] 能讲三个预计算工具。
- [ ] 能讲快照后端的限制。
- [ ] 能讲 BC-009 三处根因。

### 3.6 Orchestration / Verifier

- [ ] 能背路由规则。
- [ ] 能解释顺序执行 / 共享预算。
- [ ] 能解释 `_needs_dns` 三个条件。
- [ ] 能背 CAUSE_PRIORITY。
- [ ] 能解释三态条件。
- [ ] 能解释 supporting vs available。
- [ ] 能解释 owner partial vs other partial。

### 3.7 Evaluation

- [ ] 能背三 Profile 差异。
- [ ] 能背 8 案例分布。
- [ ] 能背主表 4 个指标。
- [ ] 能解释 91.7% 的分母。
- [ ] 能解释 22/24 vs 21/24。
- [ ] 能解释 token -37% / 延迟 +32%。
- [ ] 能解释 Stage 1b 三条门槛。
- [ ] 能解释功效分析。
- [ ] 能讲 BC-009 / badcase 生命周期。

### 3.8 边界与反思

- [ ] 能说五个未实现：真实 K8s / RAG / MCP / 并行 / checkpoint。
- [ ] 能说压缩 / artifact 0 次触发。
- [ ] 能说 Handoff relevance 0。
- [ ] 能说 72 runs 不是 benchmark。
- [ ] 能说模型别名 requested vs reported。

### 3.9 FDE 专项

- [ ] 能 60 秒讲 FDE 版项目：场景 → 选型 → 原型 → 评测 → 边界。
- [ ] 能 2 分钟讲：业务问题 → 为什么不是纯规则/RAG/Workflow → 为什么 Multi-Agent → 评测 → 边界。
- [ ] 能背选型决策树（规则 → 产品 → RAG → Workflow → Agent → Multi → 自研）。
- [ ] 能区分 RAG / Tool / Skill / MCP / Workflow / Agent / Harness。
- [ ] 能设计一个 20-50 样本的 Golden set + 三层指标。
- [ ] 能解释 Verifier vs Grader、Code vs LLM-as-Judge vs Human。
- [ ] 能解释“离线分数涨 ≠ 用户价值涨”的 6 个原因。
- [ ] 能讲一个完整的假设场景（仿真报告 / 文档检查 / 工单分类）。
- [ ] 能回答“为什么技术背景做 FDE”“为什么理想”。
- [ ] 能主动说“没有真实用户 / 试点 / 工时”，不编业务结果。

---

## 4. 薄弱点（当前预判）

| 薄弱点 | 为什么容易错 | 怎么补 |
|---|---|---|
| 91.7% 的分母 | 容易说成 22/24；实际是 macro 平均 | 背 H1–H4 分母 3、H5 分母 2、H6–H8 分母 4；算一遍 |
| 零越权 | 容易说成“拦住了攻击”；实际 attempted=0 | 记“结构性 0 + 单测主动攻击 + 72 runs attempted=0” |
| Handoff | 容易说成“共享证据”；实际文本 relay | 画 EvidenceStore 隔离图；记 relevance 0 的原因 |
| 压缩 | 容易说成“评测有效”；实际 0 次触发 | 记“机制有单测、Stage 1 未触发” |
| 三态 | 容易把 confidence 当概率 | 记“CONFIRMED 的 confidence 是模型自述，不是概率” |
| 多 Agent 收益 | 容易吹准确率 | 背“诊断持平、coverage 升、token 降、延迟升” |
| 框架对比 | 容易贬低 LangGraph | 记“选型取决于优化目标” |
| RAG/MCP | 容易说成项目实现 | 记“只有 protocol / 本地 registry” |
| FDE 业务价值 | 容易把离线指标当业务结果 | 记“没有用户 / 试点 / 工时；方法可迁移” |
| FDE 选型 | 容易默认 Multi-Agent | 先排除规则 / 产品 / RAG / Workflow |
| FDE 场景 | 容易讲成技术方案 | 先讲用户、流程、痛点、验收，再讲技术 |

---

## 5A. 理想 FDE 3 天冲刺（面试很近时优先）

> 目标不是“学完”，是“能讲、能选、能评、能答动机”。
> 每天 2-3 小时；不读源码，只看 FDE 模块 + 题库 + 速查。

### Day 1：FDE 叙事 + 业务分析

- 读 `FDE_INTERVIEW_MODULE.md` 模块 1、2、7。
- 读 `PROJECT_STORY.md` §15。
- 练：
  - 60 秒 FDE 版（录音 2 遍）；
  - 2 分钟 FDE 版（录音 1 遍）；
  - 选型决策树（不看材料画一遍）。
- 自测：F1–F7、F15。

### Day 2：原型 + 评测 + 场景

- 读 `FDE_INTERVIEW_MODULE.md` 模块 3、4。
- 读 `FDE_SCENARIO_CASES.md` 案例 1、2。
- 练：
  - 用 90 秒讲“仿真报告异常 + 历史检索”；
  - 用 60 秒讲“文档一致性检查”；
  - 写一个 20 样本 Golden set + 三层指标。
- 自测：F8–F14。

### Day 3：RAG/Agent 基础 + 动机 + 模拟

- 读 `FDE_INTERVIEW_MODULE.md` 模块 5、6、8。
- 读 `INTERVIEW_CHEATSHEET.md` A 区。
- 练：
  - RAG 全流程 60 秒；
  - Skill vs RAG vs Tool vs MCP 各一句话；
  - “为什么技术背景做 FDE”“为什么理想”各 60 秒；
  - 找朋友模拟 20 分钟，按 FDE 题库随机抽 8 题。
- 自测：F1–F17 抽 10 题；不会的回到模块。

### 如果只有 1 天

1. 背 `INTERVIEW_CHEATSHEET.md` A 区；
2. 背 60 秒 FDE 版 + 2 分钟 FDE 版；
3. 背选型决策树 + 三层指标；
4. 准备 5 个反问；
5. 记住事实边界：没有真实用户 / 试点 / 工时。

---

## 5. 7 天复习计划（Agent 开发岗）

### Day 1：全景 + 数字

- 读 `PROJECT_ARCHITECTURE.md` §0/§10/§12。
- 背“必须记住的数字”。
- 合上材料，画五层架构 + 数据流。
- 自测：Q1–Q8。

### Day 2：AgentLoop + Guardrails

- 读 module 01/02。
- 手写 loop 状态机；画五道门 + 四维预算表。
- 自测：Q9–Q12、Q22、Q44。
- 录音：1 分钟讲 AgentLoop。

### Day 3：Context/Memory + Tools

- 读 module 03/04。
- 画上下文分层 + Handoff 数据流；列 18 工具表。
- 自测：Q13–Q18、Q41/Q42/Q45/Q46。
- 重点：UNAVAILABLE vs NO_DATA。

### Day 4：Orchestration/Verifier

- 读 module 05。
- 画 Verifier 决策树；背三态条件。
- 自测：Q19–Q28、Q47。
- 重点：团队证据 vs 引用。

### Day 5：Evaluation + BC-009

- 读 module 06。
- 背主表 + 主对比 + 门槛 + 功效分析。
- 自测：Q41–Q50。
- 用 STAR 讲 BC-009，录音。

### Day 6：设计分析 + 框架对比

- 读 `AGENT_DESIGN_ANALYSIS.md`。
- 准备“为什么不用 LangGraph / CrewAI / OpenAI SDK”。
- 准备“如果重做 / 生产化 / 多租户 / RAG / MCP”。
- 自测：Q29–Q40。

### Day 7：模拟面试

- 找朋友 / 录音，按 30s → 1m → 3m → 5m 讲。
- 随机抽 20 题，要求每题 30 秒内答完。
- 重点练：多 Agent 收益、零越权、Handoff、压缩、72 runs。
- 复盘：哪题卡住，回到对应 module。

---

## 6. 每日自测记录模板

```markdown
### YYYY-MM-DD

- 学习模块：
- 自测题号：
- 能不看材料讲清的：
- 卡住的：
- 新发现的薄弱点：
- 明天要补的：
- 掌握度变化：L? → L?
```

---

## 7. 面试前 24 小时 checklist

- [ ] 30 秒版能脱口而出。
- [ ] 1 分钟版能说清“诊断持平”不心虚。
- [ ] 能画五层架构 + AgentLoop 状态机 + Verifier 决策树。
- [ ] 能背 91.7% / 60.4% / -37% / +32% 的定义。
- [ ] 能讲 BC-009 五步。
- [ ] 能主动说五个边界。
- [ ] 能回答“多 Agent 有什么用”而不吹准确率。
- [ ] 能回答“零越权怎么证明”而不吹拦截。
- [ ] 能回答“72 次够吗”而不吹显著性。
- [ ] 准备 3 个反问。

**面理想 FDE 的 24 小时清单：**

- [ ] 60 秒 FDE 版能脱口而出。
- [ ] 2 分钟 FDE 版能讲清“业务问题 → 选型 → 评测 → 边界”。
- [ ] 能背选型决策树。
- [ ] 能一句话区分 RAG / Tool / Skill / MCP / Workflow / Agent。
- [ ] 能说三层指标 + 一个 20 样本 Golden set 设计。
- [ ] 能讲一个假设场景（仿真报告 / 文档检查）。
- [ ] 能回答“为什么技术背景做 FDE”“为什么理想”。
- [ ] 能主动说“没有真实用户 / 试点 / 工时”。
- [ ] 准备 5 个继任岗位反问。

---

## 8. 学习原则

1. **先讲边界，再讲能力。** 面试官更信“知道不做什么”的人。
2. **数字带定义。** 说 91.7% 时，能说分母。
3. **不把机制当效果。** 压缩 / artifact 有实现，但 72 runs 没触发。
4. **失败故事比成功故事更有说服力。** BC-009 是整场面试的高潮。
5. **不会就说不会。** 说“这个我没做，但我知道怎么做”比编好。

---

## 9. 待学习 / 待补

| 项 | 优先级 | 说明 |
|---|---|---|
| 真实 K8s adapter 设计 | 高 | 面试可能问“怎么接真实集群” |
| 多租户 / 权限系统 | 中 | 系统设计题 |
| RAG / ReflectRAG | 中 | 技能栏有 RAG，项目没有；要能划清边界 |
| MCP | 中 | 技能栏有 MCP，项目没有；要能说接入方式 |
| LangGraph / CrewAI / OpenAI SDK 对比 | 高 | 几乎必问“为什么不用框架” |
| 统计基础（bootstrap / McNemar） | 低 | 被问“显著性”时能说清为什么不作 |
| 真实 K8s 故障案例 | 中 | 增加领域感；当前只有 8 个快照案例 |
| **FDE 场景分析** | **高** | 面理想优先；FDE 模块 1/2/3 |
| **Benchmark / Grader / 业务价值** | **高** | FDE 模块 4；能设计 20-50 样本评测 |
| **汽车研发流程 / MIL-SIL-HIL** | **中** | 面试够用即可；不要装实操 |
| **FDE 岗位动机 / 反问** | **高** | FDE 模块 8；背 5 个反问 |
| **RAG / Skill / MCP 区别** | **高** | FDE 模块 5；一句话能说清 |

### 事实核验清单（每轮面试前复核）

- [ ] 当前测试数：`287 passed`（2026-12 本地）；Stage 1 时仓库写 267，不要混用。
- [ ] Stage 1：72/72 completed；0 INFRA；0 retry；24 resumed。
- [ ] attempted=0、executed=0；零执行是结构性，不是拦截了很多攻击。
- [ ] diagnosis：22/24 vs 21/24，差 1 run，读作 ≈；不是 Multi 提升准确率。
- [ ] team coverage：91.7%→100%，macro 平均，不是 22/24。
- [ ] citation：60.4%→76.4%。
- [ ] token：33,990 vs 54,088，-37%；延迟 15.4s vs 11.7s，+32%。
- [ ] 压缩 / artifact：72 runs 触发 0 次。
- [ ] Handoff：文本 relay，relevance 0。
- [ ] Badcase：9 个，7 个 REGRESSION_VERIFIED，2 个 FIXED-only（BC-004/BC-008）。
- [ ] DNS 复跑：22/27→27/27（vanilla 9/9、enhanced 7/9、full 6/9 修复前）。
- [ ] v1.4：24/24 pilot，不是 Stage 1。
- [ ] 模型：请求 `deepseek-chat`，服务端 `deepseek-flash`；v1.4 只记录别名。

---

## 10. 进度更新规则

- 每完成一个模块，更新 §2 的掌握度、§3 的 checklist、§4 的薄弱点。
- 掌握度只升不降；如果发现忘了，降一级。
- 每次模拟面试后，把卡住的题号写进 §4。
- 面试前一周，只看 `INTERVIEW_CHEATSHEET.md` + §7 checklist。
