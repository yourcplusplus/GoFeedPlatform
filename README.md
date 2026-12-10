# SvcPathfinder 面试教学包（Agent 开发 / FDE 双轨）

> 目标：把 **SvcPathfinder（Kubernetes Service 连通性诊断多 Agent Runtime）** 吃透到能在 AI Agent 实习 / 校招面试中讲清楚、扛住追问；同时支持 **理想汽车 AI 解决方案实习生（FDE）** 的业务场景、选型、评测与价值面试。
>
> 本仓库只讲 **SvcPathfinder**，不混入 GoVideoFeed。源码在 `yourcplusplus/svc-pathfinder`，本仓库是配套的教学与面试材料。
> 名称提醒：你消息里也称这个项目为 **KubeSage**；简历与源码名是 **SvcPathfinder**。面试时统一用一个名字。

## 两条路线

| 路线 | 先看 | 目标 |
|---|---|---|
| **理想 FDE（优先）** | [`FDE_INTERVIEW_MODULE.md`](FDE_INTERVIEW_MODULE.md) → [`FDE_SCENARIO_CASES.md`](FDE_SCENARIO_CASES.md) → `PROJECT_STORY.md` §15 → `INTERVIEW_QA.md` §十 → `INTERVIEW_CHEATSHEET.md` A 区 | 业务分析、方案选型、原型、Benchmark/Grader、用户价值、岗位动机 |
| **Agent 开发** | [`PROJECT_ARCHITECTURE.md`](PROJECT_ARCHITECTURE.md) → `notes/module_01`～`06` → [`AGENT_DESIGN_ANALYSIS.md`](AGENT_DESIGN_ANALYSIS.md) → `INTERVIEW_QA.md` §一～九 | Runtime、Guardrails、Context/Memory、Verifier、72-run 评测 |

## 先看哪几份

| 顺序 | 文件 | 用途 |
|---:|---|---|
| 1 | [`PROJECT_ARCHITECTURE.md`](PROJECT_ARCHITECTURE.md) | 项目全景：架构、目录、模块、数据流、生命周期、技术栈、亮点 |
| 2 | [`notes/module_01_runtime_loop.md`](notes/module_01_runtime_loop.md) | AgentLoop：共享循环、预算、JSON 修复、tool_call 完整性 |
| 3 | [`notes/module_02_guardrails_budget.md`](notes/module_02_guardrails_budget.md) | Guardrails：allowlist、namespace、只读、超时、重试、审计计数 |
| 4 | [`notes/module_03_context_memory.md`](notes/module_03_context_memory.md) | Context/Memory：分层组装、压缩、Working/Session/Knowledge、Handoff |
| 5 | [`notes/module_04_tools_backends.md`](notes/module_04_tools_backends.md) | 工具与后端：18 个只读工具、Evidence、Fixture / 快照适配器 |
| 6 | [`notes/module_05_orchestration_verifier.md`](notes/module_05_orchestration_verifier.md) | Coordinator、Verifier、Report：三态结论怎么来的 |
| 7 | [`notes/module_06_evaluation.md`](notes/module_06_evaluation.md) | 评测：三 Profile、Grader 2.2、72 runs、BC-009、Badcase 闭环 |
| 8 | [`AGENT_DESIGN_ANALYSIS.md`](AGENT_DESIGN_ANALYSIS.md) | 按 Tool / Memory / Planning / Reasoning / Prompt / Workflow / State / Context / RAG / MCP / Multi-Agent 拆解 |
| 9 | [`INTERVIEW_QA.md`](INTERVIEW_QA.md) | 68 道 Agent 题 + 17 道 FDE 专项：回答 + 追问 + 事实边界 |
| 10 | [`PROJECT_STORY.md`](PROJECT_STORY.md) | 普通讲法 vs 高级讲法、风险说法、30s/1m/3m/5m；§15 是 FDE 60s/2min 版 |
| 11 | [`INTERVIEW_CHEATSHEET.md`](INTERVIEW_CHEATSHEET.md) | 面试前 10 分钟速查；A 区是理想 FDE，B 区是技术 |
| 12 | [`LEARNING_PROGRESS.md`](LEARNING_PROGRESS.md) | 双轨掌握度、FDE 3 天冲刺、事实核验清单 |
| 13 | [`FDE_INTERVIEW_MODULE.md`](FDE_INTERVIEW_MODULE.md) | **FDE 专项 8 模块**：工作模式、选型、原型落地、Benchmark/Grader、RAG/Skill/MCP、汽车研发基础、项目叙事、动机 |
| 14 | [`FDE_SCENARIO_CASES.md`](FDE_SCENARIO_CASES.md) | 3 个研发提效假设案例：仿真报告、文档检查、工单分类 |

## 事实基线

| 项 | 值 |
|---|---|
| 源码快照 | `yourcplusplus/svc-pathfinder`，本材料编写时 HEAD `30e005d` |
| 测试 | 本地 `287 passed`（Stage 1 时仓库 README 写的是 267，后续新增 viewer 等测试） |
| 主评测 | Stage 1：8 案例 × 3 次重复 × 3 Profile = 72 次真实模型运行（commit `07864ec`） |
| 模型 | 请求别名 `deepseek-chat`，服务端报告 `deepseek-flash`，temperature 0.2 |
| 早期 pilot | `pilot-v1.4`：6 案例、24 次运行、24/24 |
| 修复复跑 | BC-009 修复后 27 个 DNS run：22/27 → 27/27 |
| 许可 | MIT；KubeIntellect v2 版权保留；Cloud-OpsBench 数据仅本地 |

## FDE 材料的事实边界

- 汽车研发场景（仿真报告、文档检查、工单分类）都是**练习假设**，不是你访谈过理想汽车工程师，也不是理想实际业务。
- SvcPathfinder 是个人项目，只有 Cloud-OpsBench 快照 / fixture 离线评测；**没有真实用户、试点、采用率、节省工时**。
- 不要把“离线指标提升”说成“业务价值提升”；不要把“设计中 / 单测验证”说成“生产实测”。
- 9 个 badcase 中 7 个 REGRESSION_VERIFIED，2 个 FIXED-only（BC-004 / BC-008）；不要说“9 个都回归验证”。
- 当前测试 287 passed；Stage 1 时是 267；24/24 是 v1.4 pilot，不是 Stage 1。

## 三条使用原则

1. **先讲边界，再讲能力。** 这个项目的可信度来自“只做 Service 连通性、只读、可验证”，不是“全能 K8s AIOps”。
2. **所有数字都带定义。** 说 91.7% 时，要能说清分母是每个 case 去重后的 required kind 数、再对 8 个 case 取 macro 平均。
3. **不把机制存在当成效果证明。** 压缩、artifact 落盘、Handoff 证据共享都有实现或设计，但 72 次运行里压缩和落盘触发 0 次；要如实说。

## 材料来源

- 源码：`src/svc_pathfinder/`、`tests/`、`apps/viewer/`
- 评测：`eval/replay/stage1-v2.2/`、`eval/replay/dns27-v2.2-fix/`、`docs/RESULTS.md`
- 设计：`docs/ARCHITECTURE.md`、`docs/EVALUATION_V2_DESIGN.md`、`docs/GRADER_V2_DESIGN.md`
- 失败记录：`docs/PROGRESS.md`、`docs/BADCASE_REPORT.md`、`eval/badcases/curated/BC-009/`
- FDE 部分：依据理想汽车 AI 解决方案实习生岗位 JD、招聘评论和面经整理；汽车研发场景为练习假设，不代表理想汽车实际业务。

> 本仓库中的代码路径都指 SvcPathfinder 源码仓库，不是本教学仓库。行号基于 HEAD `30e005d`，后续改动可能漂移；面试前用 `grep -n` 复核一次。
