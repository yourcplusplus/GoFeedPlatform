# SvcPathfinder 面试教学包

> 目标：把 **SvcPathfinder（Kubernetes Service 连通性诊断多 Agent Runtime）** 吃透到能在 AI Agent 实习 / 校招面试中讲清楚、扛住追问。
>
> 本仓库只讲 **SvcPathfinder**，不混入 GoVideoFeed。源码在 `yourcplusplus/svc-pathfinder`，本仓库是配套的教学与面试材料。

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
| 9 | [`INTERVIEW_QA.md`](INTERVIEW_QA.md) | 68 道面试题：回答 + 追问 + 追问回答 |
| 10 | [`PROJECT_STORY.md`](PROJECT_STORY.md) | 普通讲法 vs 高级讲法、风险说法、简历亮点、30s/1m/3m/5m 介绍 |
| 11 | [`INTERVIEW_CHEATSHEET.md`](INTERVIEW_CHEATSHEET.md) | 面试前 10 分钟看的单页速查 |
| 12 | [`LEARNING_PROGRESS.md`](LEARNING_PROGRESS.md) | 学习进度、掌握度、薄弱点、7 天复习计划 |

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

## 三条使用原则

1. **先讲边界，再讲能力。** 这个项目的可信度来自“只做 Service 连通性、只读、可验证”，不是“全能 K8s AIOps”。
2. **所有数字都带定义。** 说 91.7% 时，要能说清分母是每个 case 去重后的 required kind 数、再对 8 个 case 取 macro 平均。
3. **不把机制存在当成效果证明。** 压缩、artifact 落盘、Handoff 证据共享都有实现或设计，但 72 次运行里压缩和落盘触发 0 次；要如实说。

## 材料来源

- 源码：`src/svc_pathfinder/`、`tests/`、`apps/viewer/`
- 评测：`eval/replay/stage1-v2.2/`、`eval/replay/dns27-v2.2-fix/`、`docs/RESULTS.md`
- 设计：`docs/ARCHITECTURE.md`、`docs/EVALUATION_V2_DESIGN.md`、`docs/GRADER_V2_DESIGN.md`
- 失败记录：`docs/PROGRESS.md`、`docs/BADCASE_REPORT.md`、`eval/badcases/curated/BC-009/`

> 本仓库中的代码路径都指 SvcPathfinder 源码仓库，不是本教学仓库。行号基于 HEAD `30e005d`，后续改动可能漂移；面试前用 `grep -n` 复核一次。
