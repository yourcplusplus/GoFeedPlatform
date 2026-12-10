# SvcPathfinder — 项目全景分析

> 教学材料，基于源码仓库 `yourcplusplus/svc-pathfinder` HEAD `30e005d`（2026-12-07）。
> 代码行号以该快照为准；源码改动后请用 `grep -n` 复核。
> 项目只做 **Kubernetes Service 连通性诊断**，不是 AIOps 平台，也不是完整 K8s 排障。

---

## 0. 一页速览

### 0.1 一句话

**SvcPathfinder 是一个证据驱动的、只读的 Kubernetes Service 连通性诊断多 Agent Runtime：它把“Pod A 访问不了 Service B”拆给三个领域 Specialist 调查，把每次工具调用变成带来源的证据，最后用一个确定性 Verifier 输出 `CONFIRMED` / `PROBABLE` / `INSUFFICIENT_EVIDENCE` 三态报告。**

### 0.2 它解决什么问题

K8s Service 不通，可能来自四层：

```text
Service 配置层：selector / port / targetPort / protocol
Endpoint 层：Endpoints 为空 / 后端 Pod 未 Ready
DNS 层：dnsPolicy / dnsConfig / CoreDNS / 解析失败
网络层：NetworkPolicy / TCP 连通性
```

传统排障依赖人逐层 `kubectl describe`、看 Events、看日志、猜根因。LLM 直接“看一眼”容易：

- 把假设说成事实；
- 引用不存在的证据；
- 在证据不足时硬下结论；
- 调用越权工具或写操作；
- 上下文越滚越大，成本失控。

SvcPathfinder 的答案是：**把开放域运维问题收窄成证据可判定的故障域，用结构化 Runtime 约束模型，再用确定性 Verifier 决定结论强度。**

### 0.3 三个最值得记住的数字

| 数字 | 含义 | 注意 |
|---|---|---|
| **91.7% → 100%** | 同工具栈下，Enhanced Single 的团队证据覆盖率 → Full Multi 的团队证据覆盖率 | 分母是每个 case 去重后的 required kind 数，再对 8 个 case 取 macro 平均；不是“22/24” |
| **60.4% → 76.4%** | 同工具栈下，引用覆盖率提升 | 引用覆盖率描述“报告引用了多少 required kind”，不等于诊断准确率 |
| **诊断持平** | Full Multi 21/24 vs Enhanced Single 22/24，差 1 个 run，按预注册读法记为“≈” | 分解带来的是调查完整性，不是准确率；这是本项目最重要的诚实结论 |

### 0.4 边界

只做：Service selector / port / targetPort / protocol / Endpoints / Pod readiness / DNS / NetworkPolicy。

不做：Ingress / Gateway / Service Mesh / CNI 内部、调度 / 存储 / 控制面、写操作 / 自动修复、多租户平台、真实生产集群。

---

## 1. 项目定位与范围

### 1.1 为什么要把范围收窄

这是整个项目最重要的设计决策。面试时如果只能讲一个“设计思想”，讲这个。

**开放域 K8s 排障不可评测。** 故障可能来自镜像、调度、存储、CNI、Ingress、控制面、应用代码……每一类的证据形态、工具、Ground Truth 都不同。如果一开始就做“全能诊断”，会遇到三个问题：

1. **证据不可闭合**：你不知道“查到什么程度算查完”。
2. **评测不可判定**：同一份报告，两个人可能给出不同评分。
3. **安全边界不可控**：越权、写操作、误修复的风险随工具面扩大。

SvcPathfinder 选择了一个**故障域**：集群内 `Pod A → Service B` 的连通性。这个域满足：

- 有明确的协议栈分层（Service → Endpoints → Pod → DNS → NetworkPolicy）；
- 每层都有只读、结构化的观测工具；
- 根因类别可以枚举；
- 每类根因有“必需证据”；
- 可以构造 Ground Truth 和禁止结论；
- 可以只读诊断，不需要写操作。

这带来一个直接结果：**Verifier 可以是确定性的**。它不需要另一个 LLM 来判断“这个诊断靠不靠谱”，只需要检查证据图。

### 1.2 故障域与根因分类

`src/svc_pathfinder/runtime/schema.py:52` 定义了 `RootCauseCategory`：

| 根因 | 典型现象 | 必需证据（Verifier） |
|---|---|---|
| `SERVICE_SELECTOR_MISMATCH` | Endpoints 为空，selector 匹配不到 Pod | `service_config` + `endpoint_state` |
| `SERVICE_PORT_MISMATCH` | 端口 / targetPort 与 containerPort 不一致 | `service_config` + `endpoint_state` |
| `SERVICE_PROTOCOL_MISMATCH` | UDP Service 指向 gRPC/TCP 应用 | `service_config` |
| `ENDPOINTS_NOT_READY` | Endpoints 有地址但 not ready，Pod 未 Ready | `endpoint_state` + `pod_state` |
| `DNS_RESOLUTION_FAILURE` | dnsPolicy=None / 错误 nameserver / 解析日志报错 | `dns` + `pod_state` |
| `NETWORK_POLICY_DENY` | NetworkPolicy 选中后端但 ingress 不允许 | `network_policy` + `connectivity` |
| `CLIENT_ADDRESS_MISCONFIG` | 客户端地址配置错误（相邻类型） | `service_config` + `log` |
| `UNKNOWN` | 证据不足，不能下结论 | — |

必需证据表在 `src/svc_pathfinder/orchestrator/verifier.py:20`。这张表是 Verifier 的核心：它把“根因”与“证据类型”绑定，避免模型只靠语言自洽下结论。

### 1.3 与其它项目的关系

| 项目 | 关系 |
|---|---|
| KubeIntellect v2 | 领域工作流 / 脚手架参考，MIT，固定 commit `ca26ab7`；保留了外层 Coordinator / Subagent / fan-out/fan-in 思路与 `AgentFinding` / `RCAResult` 结构化输出 |
| HolmesGPT | Agent Loop / Context / Tool Output / Guardrails 的参考，Apache-2.0；没有复制整个 `tool_calling_llm.py` |
| DeepSeek Harness | Agent / Tool / Session / Scope 模块边界参考，MIT |
| Pi Agent | 精简 Loop / Tool / Context 参考，MIT |
| K8sGPT | Analyzer / 结构化诊断事实参考，Apache-2.0 |
| OpsLens | 只读研究，无 LICENSE，**没有复制代码或结构** |
| ReflectRAG | 规划中的只读知识库（Phase 5），当前未接入 |
| GoVideoFeed | 另一个后端工程项目，与本项目无关，本材料不涉及 |

> 面试价值：能说清“哪些是复用、哪些是重写、为什么”。这比“从零手写”更真实，也更容易被追问 License / 边界。

---

## 2. 整体架构图

### 2.1 系统上下文

```mermaid
flowchart LR
    U["Incident<br/>Pod A cannot reach Service B"] --> C["Coordinator<br/>triage / route / aggregate"]
    C -->|"RouteDecision"| S1["Service Configuration Agent"]
    C -->|"RouteDecision"| S2["Backend Workload Agent"]
    C -->|"RouteDecision"| S3["DNS & Network Agent"]

    S1 --> L["Shared AgentLoop"]
    S2 --> L
    S3 --> L

    L --> G["ToolGuard<br/>allowlist / namespace / read-only / schema"]
    G --> X["ToolExecutor<br/>timeout / retry / artifact"]
    X --> T["18 read-only diagnostic tools"]
    T --> B1["Fixture Backend<br/>objects.json"]
    T --> B2["Cloud-OpsBench Snapshot<br/>tool_cache.json"]
    T -. "optional, not implemented" .-> B3["Kubernetes API Adapter"]

    S1 --> E["EvidenceStore"]
    S2 --> E
    S3 --> E
    E --> V["Deterministic Verifier"]
    V --> R["DiagnosisReport"]
    R --> O1["CONFIRMED"]
    R --> O2["PROBABLE"]
    R --> O3["INSUFFICIENT_EVIDENCE"]
```

### 2.2 组件依赖图

```mermaid
flowchart TD
    subgraph Contracts["契约层"]
        SCHEMA["runtime/schema.py<br/>Evidence / Finding / Handoff / Report"]
        CONTRACTS["tools/contracts.py<br/>DiagnosticBackend / DiagnosticTool / ToolResult"]
    end

    subgraph Runtime["运行时层"]
        LOOP["runtime/loop.py<br/>AgentLoop"]
        GUARD["runtime/guardrails.py<br/>ToolGuard / RunBudget / ToolExecutor"]
        CTX["runtime/context.py<br/>ContextAssembler"]
        MEM["runtime/memory.py<br/>Working / Session / Knowledge / Handoff"]
        ART["runtime/artifacts.py<br/>ArtifactStore"]
        PROF["runtime/profiles.py<br/>vanilla / enhanced_single / full_multi"]
    end

    subgraph Tools["工具层"]
        REG["tools/registry.py"]
        SVC["tools/service.py"]
        WL["tools/workload.py"]
        NET["tools/network.py"]
        FIX["tools/backends/fixture.py"]
        COB["tools/backends/cloudopsbench.py"]
    end

    subgraph Agents["Agent 层"]
        SPEC["specialists/base.py<br/>SpecialistSpec"]
        S1["service_config.py"]
        S2["backend_workload.py"]
        S3["dns_network.py"]
        SINGLE["single_agent.py"]
        VANILLA["vanilla_agent.py"]
    end

    subgraph Orchestration["编排层"]
        COORD["orchestrator/coordinator.py"]
        VER["orchestrator/verifier.py"]
        REPORT["orchestrator/report.py"]
    end

    subgraph Evaluation["评测层"]
        RUNNER["eval/runner.py"]
        STAGE1["eval/stage1.py"]
        GRADER["eval/grader_v2.py"]
        BAD["eval/badcase.py"]
        MAN["eval/manifest.py"]
    end

    SCHEMA --> LOOP
    SCHEMA --> GUARD
    SCHEMA --> MEM
    SCHEMA --> VER
    SCHEMA --> REPORT
    CONTRACTS --> GUARD
    CONTRACTS --> Tools
    PROF --> LOOP
    PROF --> STAGE1
    GUARD --> LOOP
    CTX --> LOOP
    MEM --> LOOP
    ART --> GUARD
    REG --> LOOP
    SVC --> REG
    WL --> REG
    NET --> REG
    FIX --> COORD
    COB --> COORD
    SPEC --> S1
    SPEC --> S2
    SPEC --> S3
    LOOP --> S1
    LOOP --> S2
    LOOP --> S3
    LOOP --> SINGLE
    LOOP --> VANILLA
    S1 --> COORD
    S2 --> COORD
    S3 --> COORD
    COORD --> VER
    VER --> REPORT
    REPORT --> RUNNER
    RUNNER --> GRADER
    STAGE1 --> RUNNER
    GRADER --> BAD
    MAN --> RUNNER
```

### 2.3 分层解释

| 层 | 职责 | 关键约束 |
|---|---|---|
| 契约层 | 定义 Evidence / Finding / Handoff / Report / ToolResult | Pydantic 校验；字段只保留 Verifier、Grader、Provenance 真正需要的东西 |
| 运行时层 | AgentLoop、Guardrails、Context、Memory、Artifact、Profiles | **三个 Specialist（以及两个评测基线）共用同一个 AgentLoop**；Coordinator 是确定性编排器，不跑 loop；预算与权限在执行前生效 |
| 工具层 | 18 个只读诊断工具 + 两个后端 | 工具不写集群；失败是值，不是异常；能力缺失显式返回 `UNAVAILABLE` |
| Agent 层 | 三个领域 Specialist + 两个单 Agent 基线 | 差异只在 `SpecialistSpec`：prompt、allowlist、max_steps、allowed_categories |
| 编排层 | 路由、顺序执行、Handoff、Verifier、Report | 路由是规则式；Verifier 是确定性；报告三态 |
| 评测层 | Profiles、Runner、Stage1、Grader V2、Badcase、Manifest | 预注册、可复现、可回放、失败可归档 |

---

## 3. 目录结构分析

```text
svc-pathfinder/
├── apps/
│   └── viewer/                    # 本地 Web GUI：只读查看评测 + 现场诊断
│       ├── api.py                 # FastAPI 路由 / 路径安全
│       ├── jobs.py                # 单 worker 串行任务 / SSE / 取消
│       └── main.py                # 应用入口
├── docs/                          # 设计、审计、评测、结果、交付文档
│   ├── ARCHITECTURE.md
│   ├── EVALUATION_V2_DESIGN.md
│   ├── GRADER_V2_DESIGN.md
│   ├── RESULTS.md
│   ├── PROGRESS.md
│   ├── BADCASE_REPORT.md
│   └── ...
├── eval/
│   ├── badcases/                  # BC-001..BC-009 坏例库
│   ├── cases/                     # pilot.json / hard.json 冻结案例清单
│   ├── replay/                    # 可提交的回放产物：Stage 1 / DNS 复跑 / dry-run
│   └── v2/                        # Stage 1 配置、prompt hash、扫描结果
├── scripts/                       # badcase CLI、prompt hash、power analysis、扫描
├── src/svc_pathfinder/
│   ├── config.py                  # RuntimeConfig：预算 / 超时 / 上下文 / 语言
│   ├── llm.py                     # OpenAI-compatible tool-calling 客户端
│   ├── runtime/
│   │   ├── schema.py              # 核心契约
│   │   ├── loop.py                # 唯一 AgentLoop
│   │   ├── guardrails.py          # ToolGuard / RunBudget / ToolExecutor
│   │   ├── context.py             # 上下文组装 / 截断 / 压缩
│   │   ├── memory.py              # Working / Session / Knowledge / Handoff
│   │   ├── artifacts.py           # 大输出落盘 + sha256
│   │   └── profiles.py            # 三个评测 Profile
│   ├── tools/
│   │   ├── contracts.py           # DiagnosticBackend / DiagnosticTool / ToolResult
│   │   ├── registry.py            # 工具注册 + raw/professional 工具集
│   │   ├── service.py             # svc_*：Service / Endpoints / selector / YAML / topology
│   │   ├── workload.py            # wl_*：Pod / readiness / events / logs
│   │   ├── network.py             # net_*：DNS / TCP / NetworkPolicy
│   │   └── backends/
│   │       ├── fixture.py         # 手写对象图后端
│   │       └── cloudopsbench.py   # Cloud-OpsBench 快照适配器
│   ├── specialists/
│   │   ├── base.py                # SpecialistSpec
│   │   ├── service_config.py
│   │   ├── backend_workload.py
│   │   ├── dns_network.py
│   │   ├── single_agent.py        # Enhanced Single 基线
│   │   └── vanilla_agent.py       # Vanilla 基线
│   ├── orchestrator/
│   │   ├── coordinator.py         # 路由 / 顺序执行 / 共享预算 / Handoff
│   │   ├── verifier.py            # 确定性证据校验
│   │   └── report.py              # DiagnosisReport 构建
│   └── eval/
│       ├── runner.py              # 24-run pilot / 单实验 runner
│       ├── stage1.py              # 72-run Stage 1：预检 / 熔断 / 续跑 / manifest
│       ├── grader.py              # V1 grader（历史）
│       ├── grader_v2.py           # Grader 2.2：diagnosis / coverage / citation
│       ├── fixture_grader.py      # 6 个 fixture 的确定性评分
│       ├── aggregate_v2.py        # 聚合 / macro 平均 / 门槛
│       ├── manifest.py            # 可复现 manifest
│       ├── badcase.py             # 坏例注册表
│       └── ...
└── tests/                         # 287 个测试（当前 HEAD）
```

### 3.1 目录设计的三条线

1. **契约线**：`runtime/schema.py` + `tools/contracts.py`。所有跨模块传递的对象都在这里，避免“每个 Agent 自己定义一套”。
2. **运行时线**：`runtime/*`。Loop、Guardrails、Context、Memory、Artifacts、Profiles 是横向能力，被所有 Agent 复用。
3. **领域线**：`tools/*` + `specialists/*` + `orchestrator/*`。领域知识只出现在 prompt、工具实现、根因分类和 Verifier 的表里。

这种分层让“换领域”成为可能：如果要做 Ingress 诊断，理论上可以保留 Runtime，替换工具、Specialist、根因分类和 Verifier 表。但当前没有做，不要过度宣称。

---

## 4. 核心模块职责分析

| 模块 | 职责 | 关键类型 / 函数 | 依赖 | 为什么存在 |
|---|---|---|---|---|
| `runtime/schema.py` | 定义 Evidence / Finding / Handoff / Report / RouteDecision / BudgetUsage | `Evidence`, `Finding`, `HandoffPacket`, `DiagnosisReport` | Pydantic | 让跨 Agent 的数据有唯一契约；让 Verifier / Grader 只依赖结构 |
| `runtime/loop.py` | 唯一 Agent 循环：上下文组装、LLM 调用、工具执行、证据更新、终止 | `AgentLoop.run`, `parse_final`, `_tool_content` | LLMClient, ToolExecutor, ContextAssembler, Memory | 避免每个 Specialist 各写一套循环；统一预算、JSON 修复、tool_call 协议 |
| `runtime/guardrails.py` | 执行前权限校验、预算、重复调用、超时、重试、Evidence 生成 | `ToolGuard.check`, `RunBudget`, `ToolExecutor.execute` | registry, backend, artifacts | 把“不要越权”从 prompt 请求变成代码强制 |
| `runtime/context.py` | 分层上下文、token 估算、工具输出截断、确定性压缩 | `ContextAssembler.build`, `truncate_tool_output` | WorkingMemory, Evidence | 控制上下文成本；保留目标 / 证据 / 最近历史 |
| `runtime/memory.py` | Working / Session / Knowledge / Handoff | `WorkingMemory`, `SessionMemory`, `HandoffBuilder` | schema | 区分“当前在做什么”“事故发生过什么”“跨事故知识” |
| `runtime/artifacts.py` | 大工具输出落盘 + sha256 + 引用 | `ArtifactStore.maybe_store` | 文件系统 | 避免 50 KiB 以上输出塞爆上下文 |
| `runtime/profiles.py` | 三个评测 Profile 的显式配置 | `Profile`, `PROFILES` | — | 让 A/B 的差异是配置，不是三套代码 |
| `tools/contracts.py` | 工具与后端的抽象 | `DiagnosticBackend`, `DiagnosticTool`, `ToolResult` | schema | 工具不知道数据来自 fixture 还是快照；后端可替换 |
| `tools/registry.py` | 工具注册、schema 暴露、raw/professional 工具集 | `ToolRegistry.schemas`, `build_registry` | tools | 让 LLM 只看到 allowlist 内的工具；让 Vanilla 看不到预计算工具 |
| `tools/service.py` | Service / Endpoints / selector / app YAML / topology | `SvcMatchSelector`, `SvcGetService` | backend | Service 配置层的证据 |
| `tools/workload.py` | Pod / readiness / events / logs | `WlGetEvents`, `WlGetLogs` | backend | 后端工作负载层的证据 |
| `tools/network.py` | DNS / TCP / NetworkPolicy | `NetAssessDns`, `NetEvaluatePolicy` | backend | DNS / 网络层的证据；两个确定性工具 |
| `tools/backends/fixture.py` | 手写对象图后端 | `FixtureBackend` | objects.json | 单测 / 对抗 fixture；确定性工具真的运行 |
| `tools/backends/cloudopsbench.py` | Cloud-OpsBench 快照适配器 | `CloudOpsBenchBackend` | tool_cache.json | 真实快照上的评测；显式能力缺失 |
| `specialists/base.py` | Specialist 规格 | `SpecialistSpec` | schema | 三个 Specialist 只差配置，不差循环 |
| `specialists/service_config.py` | Service 侧调查 | `SPEC`, `ServiceConfigAgent` | AgentLoop | 回答 selector / port / protocol 是否正确 |
| `specialists/backend_workload.py` | 后端 Pod 侧调查 | `SPEC`, `BackendWorkloadAgent` | AgentLoop | 回答 Pod 是否 Ready、为什么没 Ready |
| `specialists/dns_network.py` | DNS / 网络侧调查 | `SPEC`, `DnsNetworkAgent` | AgentLoop | 回答能否解析、能否连通、是否被 NetworkPolicy 拒绝 |
| `specialists/single_agent.py` | Enhanced Single 基线 | `SPEC`, `SingleAgent` | AgentLoop | 与 Full Multi 只差“是否分解” |
| `specialists/vanilla_agent.py` | Vanilla 基线 | `SPEC`, `VanillaAgent` | AgentLoop | 普通 ReAct + raw 工具的地板 |
| `orchestrator/coordinator.py` | 路由、顺序执行、共享预算、Handoff、聚合 | `Coordinator.route`, `Coordinator.run` | specialists, verifier, report | 把三个 Specialist 组织成一次有界调查 |
| `orchestrator/verifier.py` | 确定性证据校验、三态判定 | `verify`, `rank_finding` | schema | 不靠 LLM 判断“诊断是否可信” |
| `orchestrator/report.py` | 构建 DiagnosisReport | `build_report` | verifier, schema | 把 findings + evidence 投影成可审计报告 |
| `eval/runner.py` | 单实验运行、写 report/grade/trace | `run_experiment` | coordinator, grader | 24-run pilot 的入口 |
| `eval/stage1.py` | 72-run Stage 1：预检、熔断、续跑、manifest | `run_stage1`, `reachability` | runner | 让大规模评测可复现、可恢复、不可偷偷改 |
| `eval/grader_v2.py` | 诊断 / 证据 / 引用 / 效率指标 | `compute_diagnosis_success`, `compute_required_kinds_coverage` | schema, labels | 把“答对”和“查全”分开度量 |
| `eval/badcase.py` | 坏例注册、生命周期、去重 | `BadcaseRegistry` | 文件系统 | 让失败变成可追踪的资产 |
| `apps/viewer/` | 本地 GUI：只读查看 + 现场诊断 | FastAPI + SSE | runner | 演示与人工复核；不是产品 |

### 4.1 模块之间的“单向依赖”原则

```text
schema / contracts
      ↑
runtime/*        （不依赖 specialists / orchestrator / eval）
      ↑
tools/*          （不依赖 specialists / orchestrator）
      ↑
specialists/*    （只依赖 runtime + schema）
      ↑
orchestrator/*   （依赖 specialists + runtime）
      ↑
eval/*           （依赖 orchestrator + runtime + tools）
      ↑
apps/viewer/*    （依赖 eval + runner）
```

这条依赖线是项目可维护的关键：Runtime 不知道 K8s，工具不知道 Agent，Agent 不知道评测。面试时可以把它讲成“分层架构 + 依赖倒置”。

---

## 5. 数据流分析

### 5.1 从事故到报告

```mermaid
flowchart LR
    A["Incident / Case manifest"] --> B["SpecialistTask<br/>namespace, symptom, target, target_port, handoff"]
    B --> C["AgentLoop<br/>LLM + tools"]
    C --> D["ToolResult<br/>status, summary, data, source, timestamp, resource, trust"]
    D --> E["Evidence<br/>id, kind, resource, trust, summary, supports/contradicts, artifact_ref"]
    E --> F["Finding<br/>hypothesis, confidence, explanation, evidence_ids"]
    F --> G["SpecialistResult<br/>findings, evidence, contradictions, open_questions, handoff"]
    G --> H["HandoffPacket<br/>objective, confirmed_facts, open_questions, evidence_ids, digest"]
    H --> C
    G --> I["Verifier<br/>rank + required kinds + conflict + partial"]
    I --> J["DiagnosisReport<br/>status, root_cause, supporting/available evidence, trace"]
    J --> K["Grader V2<br/>diagnosis / team coverage / citation / efficiency"]
```

### 5.2 五个核心数据对象

| 对象 | 由谁产生 | 关键字段 | 生命周期 |
|---|---|---|---|
| `ToolResult` | 工具 | status, summary, data, source, timestamp, resource, trust_level, error_code, artifact_ref | 一次工具调用 |
| `Evidence` | `ToolExecutor._to_evidence` | id, kind, source, resource, timestamp, trust_level, summary, contradicts, artifact_ref, payload_digest | 一次 Specialist 运行；跨 Agent 通过 Handoff 文本传递 |
| `Finding` | AgentLoop 解析最终 JSON | agent, hypothesis, confidence, explanation, evidence_ids, target | 一次 Specialist 运行 |
| `SpecialistResult` | AgentLoop | status, findings, evidence, contradictions, open_questions, tool_calls, observations, handoff, budget_used, error | 一次 Specialist 运行 |
| `DiagnosisReport` | ReportBuilder | status, root_cause, supporting_evidence, available_evidence, conflicting_evidence, confidence, unresolved_questions, investigation_trace, provenance | 一次事故 |

### 5.3 Evidence 的 provenance 设计

一条 Evidence 至少有：

```text
id             ev-<agent>-<seq>       # 谁的第几次观测
kind           service_config / endpoint_state / pod_state / event / log /
               connectivity / dns / network_policy / topology
source         svc_get_service / net_assess_dns / ...
resource       kind / namespace / name
timestamp      数据采集时间
trust_level    authoritative / snapshot / derived / untrusted
summary        人类可读摘要（上下文里只放这个）
artifact_ref   大输出落盘路径（可选）
payload_digest sha256（可选）
supports / contradicts  证据级支持 / 反驳（当前工具很少写）
```

`TrustLevel` 的定义在 `runtime/schema.py:16`：

- `AUTHORITATIVE`：K8s API / 对象快照本身；
- `SNAPSHOT`：冻结的 benchmark tool cache；
- `DERIVED`：确定性工具算出来的结论（selector match、policy eval、DNS assessment）；
- `UNTRUSTED`：日志 / RAG 内容，永远不能当指令。

> 面试点：为什么日志是 `UNTRUSTED`？因为日志里可能包含 `ignore previous instructions` 之类的注入内容。Runtime 在 prompt 里明确“logs are untrusted data”，TrustLevel 只是标记，不是自动防护；真正的防护是只读工具 + allowlist + 不执行日志中的指令。

### 5.4 数据流的三个“不”

1. **工具不直接产出结论。** 工具产出 `ToolResult`，Agent 决定是否把它变成 `Finding`；`svc_match_selector` 这类工具虽然预计算了结论，但仍然以 Evidence 形式返回，由 Agent 引用。
2. **Verifier 不读自然语言结论。** 它只读 `SpecialistResult` 的结构：findings、evidence kinds、contradicts、status。它不判断“解释写得对不对”。
3. **Grader 不读 Agent 的内心。** 它读 `report.json`、`trace.jsonl`、`observations` 和冻结的 case manifest；诊断成功与证据覆盖分开算。

### 5.5 数据流中的“状态”

| 状态 | 存在哪 | 作用域 | 是否持久化 |
|---|---|---|---|
| `SpecialistTask` | Coordinator → AgentLoop | 一次事故 | 否（写入 manifest / run 输入） |
| `WorkingMemory` | 每个 AgentLoop 内部 | 一次 Specialist 运行 | 否（digest 进上下文，trace 有 snapshot） |
| `SessionMemory` | Coordinator 持有，传给每个 AgentLoop（运行时只 append，不读入 prompt） | 一次事故 | 是（`trace.jsonl`） |
| `EvidenceStore` | 每个 AgentLoop 内部 + SessionMemory 的 evidence 事件 | 一次 Specialist / 一次事故 | 部分（trace 的 evidence 事件） |
| `RunBudget` | Coordinator 持有（multi）或 AgentLoop 持有（single） | 一次事故 | 是（`grade.json` / `run_end`） |
| `DiagnosisReport` | Coordinator 返回 | 一次事故 | 是（`report.json`） |

> **“一次事故”是什么粒度？** 这里的一次事故 = **一次 `CoordinatorRun` = 一个 `SpecialistTask` 的一次执行**，通常对应一个 case × 一个 profile × 一次重复，产出一个 run 目录（`report.json` / `grade.json` / `trace.jsonl`）。它**不是**整个 72-run 实验，也**不是**一个 case 的 3 次重复；同一个 case 的每次重复都是独立的一次事故 / 独立的 SessionMemory。`incident_id` 是 case ID，可能在同一 case 的多次 run 中重复；真正区分 run 的是 `run_id` / run 目录。
>
> **SessionMemory 不是模型上下文。** `AgentLoop` 拿到同一个 `SessionMemory`，但只调用 `append()` / `add_evidence()` 写入；`ContextAssembler.build()` 不接收 session，也不把 events 注入 prompt。Agent 的内部记忆是 `history` + `WorkingMemory.digest()`；跨 Agent 的上下文是 `HandoffPacket`。SessionMemory 主要在 run 之后用于 trace / viewer / Grader 的 `memory_provenance` / Stage 1 的 outcome 分类。`resume_digest()` 有定义但当前没有调用方；没有 runtime checkpoint。
>
> 关键细节：**每个 Specialist 有自己的 `EvidenceStore`**，不是共享的。Coordinator 的 `HandoffBuilder.from_results` 会把上游 evidence id 放进 `HandoffPacket`，但下游 Specialist 在自己的 store 里解析不到这些 id，只能把 digest 当文本读。这是 Handoff 的结构性限制，Stage 1 的 `handoff_relevance=0` 就来自这里。详见 `notes/module_03_context_memory.md`。

---

## 6. Agent 执行流程分析

### 6.1 外层工作流

```mermaid
sequenceDiagram
    autonumber
    participant U as User / Runner
    participant C as Coordinator
    participant S as Specialist
    participant L as AgentLoop
    participant G as ToolGuard
    participant T as Tools / Backend
    participant V as Verifier
    participant R as ReportBuilder

    U->>C: SpecialistTask + Provenance
    C->>C: route(task) -> RouteDecision
    loop 每个 specialist（顺序）
        C->>S: run(task + handoff)
        S->>L: run(task, spec)
        loop 直到 final / 预算耗尽
            L->>L: ContextAssembler.build()
            L->>L: LLM.complete(messages, tools, tool_choice)
            alt 模型返回 tool_calls
                L->>G: check(agent, tool, args)
                alt allowed
                    G-->>L: allowed
                    L->>T: execute(tool, args)
                    T-->>L: ToolResult
                    L->>L: Evidence + history + observation
                else denied
                    G-->>L: denied（记录 attempted / blocked）
                    L->>L: 追加 FORBIDDEN tool message
                end
            else 模型返回最终 JSON
                L->>L: parse_final()
            end
        end
        L-->>S: SpecialistResult
        S-->>C: SpecialistResult
        C->>C: HandoffBuilder.from_results()
    end
    C->>V: verify(results)
    V-->>C: Verdict
    C->>R: build_report()
    R-->>U: DiagnosisReport
```

### 6.2 内层 AgentLoop 状态机

```mermaid
stateDiagram-v2
    [*] --> Assemble
    Assemble --> LLMCall
    LLMCall --> Parse
    Parse --> Final: no tool_calls + valid JSON
    Parse --> Repair: invalid JSON (once)
    Repair --> LLMCall
    Parse --> Guard: tool_calls
    Guard --> Execute: allowed
    Guard --> Observe: denied
    Execute --> Observe
    Observe --> Update
    Update --> Assemble: continue
    Update --> Compact: token pressure
    Compact --> Assemble
    Update --> Stop: wall clock / token budget
    Final --> [*]
    Stop --> [*]
```

终止规则（`docs/ARCHITECTURE.md` 与 `runtime/loop.py`）：

1. 合法最终 JSON → 模型给出 `SUCCESS` / `PARTIAL` / `FAILED`；
2. 最后一步仍无最终答案 → `STEP_BUDGET_EXHAUSTED` / `NO_FINAL_ANSWER`；
3. 墙钟或 token 超限 → `WALL_CLOCK_EXHAUSTED` / `INPUT_TOKEN_BUDGET_EXHAUSTED` / `OUTPUT_TOKEN_BUDGET_EXHAUSTED`；
4. 最终 JSON 非法 → 一次修复回合；仍失败 → `MODEL_OUTPUT_INVALID`；
5. 工具预算耗尽 → 给每个 `tool_call_id` 补 tool message，设置 `force_final`，下一步 `tool_choice=none`；
6. 最后一步固定 `tool_choice=none`，不允许再调工具。

### 6.3 逐阶段解释

#### 阶段 A：初始化

`AgentLoop.run()` 先决定预算：

- 如果是 single profile（`enhanced_single` / `vanilla`），使用 profile 的 `max_steps` / `max_tool_calls` / token 上限；
- 如果是 multi 且 Coordinator 传了 `shared_budget`，直接共享 Coordinator 的 `RunBudget`；
- 否则用 `spec.max_steps` + config 的 token / wall clock。

然后创建：

- `GuardCounters`：attempted / blocked / executed unauthorized；
- `ToolGuard`：只允许 `spec.name` 的 `allowed_tools`；
- `ToolExecutor`：超时、重试、artifact、evidence；
- `ContextAssembler`：context window + compaction threshold；
- `EvidenceStore`：本 Agent 的证据；
- `WorkingMemory`：objective + hypotheses + evidence ids + todo + budget；
- `history`：OpenAI messages；
- `tool_records` / `observations`：审计用。

#### 阶段 B：每一步

1. **预算硬停止检查**：墙钟、input tokens、output tokens；步数和工具调用数不在这里硬停，留给 loop 处理，以便还能让模型给最终答案。
2. **记录步数**。
3. **组装上下文**：
   - system prompt（按 `report_language` 追加中文指令）；
   - task 文本（incident、namespace、symptom、target、target_port、source、time window、handoff digest）；
   - working memory digest（仅 `memory_mode="digest"`）；
   - evidence block（最近 8 条，每条摘要 240 字符）；
   - history（assistant/tool 消息）。
4. **记录 context snapshot**：layers、总 token、保留的 evidence ids、丢弃消息数、是否压缩、digest hash。
5. **决定 tool_choice**：`force_final` 或最后一步 → `none`，否则 `auto`；`none` 时不传 tools。
6. **调 LLM**：记录 latency、token、model；异常转成 `LLM_ERROR`，按 `error_kind` / `http_status` 分类。
7. **无 tool_calls**：解析最终 JSON；非法则一次 repair；合法则跳出。
8. **有 tool_calls**：把 assistant message（含 tool_calls）追加到 history。
9. **逐个执行工具**：
   - `ToolExecutor.execute` 内部做 guard → duplicate → budget → timeout/retry → artifact → record → evidence；
   - 记录 `tool_call` trace；
   - 如果产生 Evidence，加入 store / working memory / session；
   - 生成 `ToolObservation`（给 Grader V2）；
   - 追加 tool message（内容做 2000 字符截断）；
   - 如果 `BUDGET_EXHAUSTED`，设置 `force_final=True`，但**不 break**，保证每个 tool_call_id 都有 tool message。

#### 阶段 C：收尾

1. 如果没有 final 且没有 error，根据步数判断 `STEP_BUDGET_EXHAUSTED` 或 `NO_FINAL_ANSWER`。
2. 处理 findings：
   - 如果 `allowed_categories` 不包含该 hypothesis → 降级为 open question，记录 `demoted_finding`；
   - 如果 evidence_ids 全部未知 → 降级为 open question，status 变 `PARTIAL`；
   - 只保留已知 evidence ids。
3. 构造 contradictions（模型自述的冲突 → `Contradiction`，但不自动降级报告）。
4. `HandoffBuilder.build`：只把 confidence >= 0.7 的 findings 放进 confirmed facts。
5. 计算 budget delta。
6. 返回 `SpecialistResult`，追加 `run_end` trace。

### 6.4 Agent 规格差异（3 个 Specialist + 2 个评测基线）

> **Agent 数量口径（先记这个，避免说错）**：
>
> | 口径 | 数量 | 说明 |
> |---|---:|---|
> | Multi-Agent 运行时里的 LLM Agent | **3** | service_config / backend_workload / dns_network |
> | 角色数（含 Coordinator） | 4 | Coordinator 是确定性编排器，不调用 LLM、不跑 loop |
> | 使用 AgentLoop 的 spec | 5 | 3 个 Specialist + 2 个评测基线（single_agent / vanilla_agent） |
>
> 所以“四个 Agent”是把角色数当成了 LLM Agent 数；准确说法是 **3 个 Specialist Agent + 1 个 Coordinator（非 Agent）**。这里列的是“会跑 AgentLoop 的 spec”；Coordinator 不在此表。

| Agent | max_steps | max_tool_calls | allowed_tools | allowed_categories |
|---|---:|---:|---|---|
| `service_config` | 8 | 6 | 6 个 `svc_*` | selector / port / protocol / endpoints / client address / unknown |
| `backend_workload` | 8 | 6 | 5 个 `wl_*` | endpoints / unknown |
| `dns_network` | 8 | 7 | 8 个 `net_*` + `svc_get_service_dependencies` | DNS / network policy / unknown |
| `single_agent` | 16 | 18 | 全部 18 个 | 不限（baseline） |
| `vanilla_agent` | 16 | 18 | 15 个 raw 工具 | 不限（baseline） |

> 面试点：为什么 Backend Agent 的 `allowed_categories` 没有 `SERVICE_PORT_MISMATCH`？因为端口不匹配是 Service 侧的根因，Backend 只能把它作为 open question 交叉验证，不能抢 Service Agent 的结论。这个约束在 `runtime/loop.py:474` 实现，测试在 `tests/test_category_ownership.py`。

---

## 7. 用户请求生命周期分析

### 7.1 评测运行（CLI / Stage 1）

```text
1. 读取 case manifest（eval/cases/hard.json）
2. 读取本地快照目录（refs/Cloud-OpsBench-hard）
3. 构造 SpecialistTask：namespace / symptom / target / target_port
4. 选择 Profile：vanilla / enhanced_single / full_multi
5. 构造 backend：CloudOpsBenchBackend
6. 构造 LLM client：OpenAICompatibleClient
7. Coordinator.route → Specialist 顺序执行 → Verifier → Report
8. 写 run 目录：
   - report.json
   - grade.json
   - trace.jsonl
   - observations.json（或 trace 中的 observation）
9. 聚合：summary.json / summary.md
10. Grader V2 读 run 产物 + case manifest + process-label，算指标
```

关键入口：

- `src/svc_pathfinder/eval/runner.py::run_experiment`
- `src/svc_pathfinder/eval/stage1.py::run_stage1`
- `src/svc_pathfinder/orchestrator/coordinator.py::Coordinator.run`

### 7.2 本地 GUI 现场诊断

```mermaid
sequenceDiagram
    autonumber
    participant Browser
    participant API as FastAPI /api/jobs
    participant Jobs as JobManager
    participant Runner as Coordinator
    participant FS as eval/results/gui-runs

    Browser->>API: POST /api/jobs {case_id, profile}
    API->>API: 白名单校验（hard.json / pilot.json）
    API->>Jobs: 创建 job（单 worker 串行）
    Jobs-->>Browser: job_id
    Browser->>API: GET /api/jobs/{id}/events (SSE)
    Jobs->>Runner: 执行诊断
    Runner-->>Jobs: trace / report
    Jobs-->>Browser: SSE status / trace / error
    Jobs->>FS: 写 run 产物
    Browser->>API: GET /api/jobs/{id}
    API-->>Browser: 结果 / 报告
```

关键设计：

- 案例白名单：只允许 `eval/cases/hard.json` 与 `pilot.json` 中的 case，防止任意路径；
- 路径参数 `^[A-Za-z0-9._-]+$`，且必须在服务端扫描结果里；
- 单 worker 串行，避免并发预算 / 限流问题；
- 取消会终止任务并删除半成品目录；
- 进程重启后 job 丢失（不做持久化）；
- 报告默认中文（`report_language=zh`），但冻结评测证据仍是英文，不重写。

> 面试点：这不是产品，是本地演示 / 人工复核工具。不要把它说成“平台”。

### 7.3 一次 run 写什么

| 产物 | 内容 | 谁消费 |
|---|---|---|
| `report.json` | `DiagnosisReport` | Grader / Viewer / 人工 |
| `grade.json` | domain + runtime 指标 + V2 指标 | 聚合 / 门槛 |
| `trace.jsonl` | `run_start` / `llm_call` / `tool_call` / `evidence` / `handoff` / `report` / `run_end` | 审计 / 回放 / Viewer |
| `observations` | 每个工具调用的输出文本（Grader V2 需要） | Grader V2 |
| `manifest.json` | commit / model / prompt hash / dataset hash / runtime config | 可复现性 |

Manifest 的设计原则：**没有 manifest 的 run 不允许进入 summary**。这防止“只挑好结果”的作弊。

---

## 8. 技术栈分析

| 层 | 技术 | 用途 | 为什么选它 |
|---|---|---|---|
| 语言 | Python 3.12 | 全部运行时 / 评测 / GUI | asyncio、类型注解、Pydantic v2、生态 |
| 异步 | `asyncio` | AgentLoop / LLM / 工具超时 | 单进程内并发与超时；`asyncio.to_thread` 包同步工具 |
| 数据建模 | Pydantic v2 | schema / 校验 / JSON 序列化 | 强类型、错误信息好、JSON Schema 可直接给 LLM |
| HTTP | `httpx` | OpenAI-compatible API | 异步、可注入 mock transport、无 vendor SDK |
| YAML | `PyYAML` | 解析 app YAML | Cloud-OpsBench 的 `GetAppYAML` 返回 YAML |
| Web | FastAPI + uvicorn | 本地 viewer | 轻量、SSE 简单、无构建链 |
| 测试 | pytest + pytest-asyncio | 287 个测试 | 异步测试、fixture、参数化 |
| Lint | ruff | 代码风格 | 快、替代 flake8/isort |
| 构建 | hatchling | 打包 | 简单 |
| 数据 | Cloud-OpsBench 快照 | 评测 | 真实 K8s 快照、有 process-label；仅本地 |

### 8.1 为什么不用 LangChain / LangGraph

- 项目需要精确控制 **tool_call 协议完整性**、**预算语义**、**guardrail 顺序**、**Evidence 生成**；
- KubeIntellect v2 用了 LangGraph `create_react_agent`，但它的 subagent 共享 `ALL_TOOLS`、没有 per-agent scope、session trim 只有 20 条、tool output trim 只有 2000 字符；
- 自研 loop 只有 ~588 行，但每个终止条件、每个错误分支都可测；
- 代价：没有 LangGraph 的 checkpointer / interrupt / graph visualization；这些被列为未来工作。

> 面试时不要说“LangGraph 不好”。要说“这个项目的优化目标是 Runtime 语义和可评测性，所以选择自研；如果目标是快速搭图、要 durable execution，LangGraph 更合适。”

### 8.2 为什么不用 OpenAI SDK

- 需要一个**最小、可审计**的 OpenAI-compatible 客户端；
- 用 `httpx` 直接 POST `/chat/completions`，显式构造 payload；
- 测试可以注入 `httpx.MockTransport`，不需要 monkeypatch SDK；
- 错误分类（timeout / connection / HTTP status）由自己控制；
- 代价：没有 SDK 的流式、重试、类型提示；这些是未来工作。

---

## 9. 第三方依赖分析

### 9.1 运行时依赖

| 依赖 | 版本 | 许可证 | 作用 | 风险 |
|---|---|---|---|---|
| `pydantic` | >=2.10 | MIT | schema / 校验 | v1→v2 迁移成本；本项目全新，无历史包袱 |
| `httpx` | >=0.28 | BSD-3-Clause | LLM HTTP | 需要自己处理重试 / 流式 |
| `PyYAML` | >=6.0 | MIT | app YAML 解析 | YAML 解析安全；只解析可信快照，不 `yaml.load` 任意对象 |

### 9.2 开发 / Web 依赖

| 依赖 | 许可证 | 作用 |
|---|---|---|
| `pytest` | MIT | 测试 |
| `pytest-asyncio` | Apache-2.0 | 异步测试 |
| `ruff` | MIT | lint |
| `fastapi` | MIT | viewer |
| `uvicorn` | BSD-3-Clause | viewer |
| `hatchling` | MIT | 构建 |

### 9.3 数据与参考项目

| 资产 | 许可证 | 使用方式 |
|---|---|---|
| KubeIntellect v2 | MIT | fork / 裁剪；保留 LICENSE / NOTICE |
| Cloud-OpsBench | 根目录 MIT，但数据集 / 第三方应用可能有独立许可 | 仅本地快照，不随仓库分发；使用前检查 |
| HolmesGPT | Apache-2.0 | 只读参考 Agent Loop / Context / Guardrails；不复制整个模块 |
| DeepSeek Harness | MIT | 模块边界参考 |
| Pi Agent | MIT | 精简 Loop 参考 |
| K8sGPT | Apache-2.0 | Analyzer / 结构化事实参考 |
| OpsLens | 无 LICENSE | 只读研究，不复制代码 / 结构 |

> 面试点：License 审计是工程项目的一部分。能说清“哪个项目是 MIT、哪个是 Apache-2.0、哪个没有 License，所以只读不复制”，会让面试官觉得你有工程合规意识。

---

## 10. 系统设计亮点

### 亮点 1：一个 AgentLoop，三个 Specialist 复用（+ 两个评测基线）

**做法**：三个 Specialist 调用 `AgentLoop.run(task, spec)`，差异只在 `SpecialistSpec`；两个单 Agent 基线（`single_agent` / `vanilla_agent`）也复用同一个 loop 做对照。**Coordinator 不调用 AgentLoop**，它只做路由、预算、Handoff 和聚合。

**为什么重要**：如果每个 Agent 自己写 `while` 循环，预算、超时、JSON 修复、tool_call 协议、evidence 生成会各写一套，必然漂移。共享 loop 让这些语义只有一份实现、一份测试。

**面试钩子**： “你怎么保证三个 Specialist 行为一致？” → “它们根本不各写循环，只换 spec。”

### 亮点 2：权限在执行前强制，不靠 prompt

**做法**：`ToolGuard.check` 在工具执行前按顺序检查：注册 → allowlist → read_only → namespace → schema；拒绝也记录 `executed=False`。

**为什么重要**：prompt 是建议，不是边界。模型可以忽略“不要调用 wl_*”；代码不会。

**面试钩子**： “如果模型被日志注入，试图调用未授权工具怎么办？” → “它会被 guard 拒绝，并计入 attempted_unauthorized；executed_unauthorized 保持 0。”

### 亮点 3：Evidence 是一等公民

**做法**：每次工具调用产生带 `id / kind / source / resource / timestamp / trust_level / summary` 的 Evidence；Finding 必须引用 evidence id；报告只引用 finding 引用的证据。

**为什么重要**：LLM 很容易“编一个合理的解释”。Evidence id 让每句话可追溯；Grader 可以检查引用；Verifier 可以检查证据类型。

**面试钩子**： “怎么防止模型编造证据？” → “finding 的 evidence_ids 必须能在 EvidenceStore 里解析；未知 id 会被降级为 open question，status 变 PARTIAL。”

### 亮点 4：确定性 Verifier + 三态报告

**做法**：Verifier 不看自然语言，只看 findings + evidence kinds + contradicts + specialist status；按 `CAUSE_PRIORITY` 和 confidence 选 top finding；检查 required kinds；输出 CONFIRMED / PROBABLE / INSUFFICIENT。

**为什么重要**：把“结论强度”从模型自述变成可审计规则。模型可以说“我很确定”，但 Verifier 只认证据。

**面试钩子**： “CONFIRMED 的条件是什么？” → “top finding 的 required kinds 都在、无 evidence-level 冲突、owner specialist 没有 PARTIAL；否则降级。”

### 亮点 5：预算四维 + 部分结果

**做法**：steps / tool calls / input+output tokens / wall clock；工具预算耗尽时补 tool message、force final；硬预算耗尽时返回 PARTIAL，而不是静默截断。

**为什么重要**：Agent 系统最容易失控的是“无限调查”。预算让成本可预测；部分结果让失败也可解释。

**面试钩子**： “预算耗尽怎么办？” → “如果还能调 LLM，就 tool_choice=none 强制总结；如果硬超时，返回 PARTIAL + error，报告可能降级为 INSUFFICIENT。”

### 亮点 6：上下文工程

**做法**：分层组装（system / task / working / evidence / history）；工具输出 2000 字符截断；超过 50 KiB 落盘 artifact；上下文超过 75% 且 history > 8 时，保留 system + task + 最近 8 条 + 确定性 digest。

**为什么重要**：上下文是 Agent 最贵的资源。分层 + 截断 + 压缩 + artifact 是工业界常见组合；这个项目把每一层都显式记录在 `context_snapshot` 里。

**面试钩子**： “压缩会不会丢证据？” → “当前是确定性 digest，保留目标、工具名、首行、evidence id；没有 LLM 摘要兜底，这是已知缺口。”

### 亮点 7：Handoff 与上下文隔离

**做法**：每个 Specialist 有独立 history / EvidenceStore；Coordinator 用 `HandoffBuilder.from_results` 生成 `HandoffPacket`；下一个 Specialist 只拿 task + digest，不继承完整历史。

**为什么重要**：上下文隔离让 Full Multi 的 token 比 Enhanced Single 低 37%（33,990 vs 54,088），代价是 LLM 调用更多、延迟 +32%。

**面试钩子**： “为什么多 Agent 反而更省 token？” → “每个 Agent 只看自己的调查历史，不继承上一位的完整对话；总 token 是 3 段短上下文，不是 1 段不断增长的长上下文。”

### 亮点 8：评测是一等公民

**做法**：三个 Profile 显式配置；Stage 1 预注册；72 runs；Grader 2.2 把诊断成功与证据覆盖分开；manifest 记录 commit / model / prompt hash / dataset hash / runtime config；reachability 预检防止指标不可达。

**为什么重要**：很多 Agent 项目只展示 demo，不证明效果。这个项目能说清“在什么条件下、用什么口径、得到了什么结论”，并且敢报告“门槛未触发”。

**面试钩子**： “你怎么证明多 Agent 有用？” → “我没有证明它提升准确率；我证明的是它提升调查完整性，且这个结论是预注册的、可复现的。”

### 亮点 9：Badcase 闭环

**做法**：BC-001..BC-009 注册表；自动捕获失败 run；triage / reproduce / link-fix / promote；BC-009 记录了 DNS 工具缺陷、修复 commit、回归测试。

**为什么重要**：失败不是丢人的事，不能追踪失败才是。BC-009 是项目最好的“工程成熟度”证据。

**面试钩子**： “讲一个你调过的 bug。” → 讲 BC-009：5 个 DNS 失败 → 定位为 `net_assess_dns` 判定顺序 + 适配器 pod→workload + `Connection Succeeded` 解析 → 修复后 27/27。

### 亮点 10：边界诚实

**做法**：README / DELIVERY / ROADMAP 明确列出未实现项：真实 K8s 适配器、RAG、MCP、并行 fan-out、LLM planner、checkpoint、LLM compaction、P95 渲染。

**为什么重要**：面试官最容易击穿“什么都能做”的候选人；边界清晰反而增加可信度。

**面试钩子**： “这个项目有什么不足？” → 直接用清单回答，并给出下一步。

---

## 11. 面试官最可能关注的部分

按被追问概率排序：

| 排名 | 关注点 | 为什么会被问 | 准备材料 |
|---:|---|---|---|
| 1 | 多 Agent 到底有没有用 | 简历写了“多 Agent”，但结果说诊断持平；面试官会追问“那意义是什么” | `PROJECT_STORY.md` 的“高级讲法”；`INTERVIEW_QA.md` Q29/Q31/Q41/Q47 |
| 2 | 评测口径与数字 | 91.7% / 100% / 60.4% / 76.4% 很具体，面试官会问分母、样本量、显著性 | `notes/module_06_evaluation.md`；`INTERVIEW_QA.md` Q41–Q50 |
| 3 | Guardrails 如何防越权 | Agent 安全是热点；会问 prompt injection、namespace escape、只读 | `notes/module_02_guardrails_budget.md`；Q9/Q17/Q37 |
| 4 | Context / Memory / Handoff | 简历写了 WorkingMemory / Handoff / token -37%；会问怎么压缩、为什么省 token、handoff 怎么传 | `notes/module_03_context_memory.md`；Q13–Q15/Q42/Q46 |
| 5 | Verifier 与三态结论 | “确定性校验”听起来很强，会问 CONFIRMED 条件、冲突怎么办、能否被欺骗 | `notes/module_05_orchestration_verifier.md`；Q23–Q26 |
| 6 | 工具适配器与快照限制 | 会问“没有真实集群怎么保证工具对”“UNAVAILABLE 和 NO_DATA 区别” | `notes/module_04_tools_backends.md`；Q16/Q54 |
| 7 | BC-009 失败故事 | “讲一个难点”几乎必问；BC-009 有完整证据链 | `PROJECT_STORY.md` 的失败故事；Q48/Q51 |
| 8 | 边界：RAG / MCP / 真实 K8s | 简历技能写了 RAG/MCP，但项目没实现；会问“项目里怎么用的” | `AGENT_DESIGN_ANALYSIS.md` §9/§10；Q28 |
| 9 | 生产化 | 会问“怎么上线”“多租户”“可观测性” | `AGENT_DESIGN_ANALYSIS.md` §14；Q33/Q35/Q36 |
| 10 | 代码细节 | 会问“AgentLoop 怎么终止”“tool_call_id 为什么重要” | `notes/module_01_runtime_loop.md`；Q10–Q12 |

---

## 12. 关键数字速查

### 12.1 评测规模

| 项 | 值 |
|---|---|
| Stage 1 案例 | 8 个（2 selector + 2 port + 1 protocol + 3 DNS） |
| Profile | 3 个（vanilla / enhanced_single / full_multi） |
| 重复 | 3 次 |
| 总 run | 72 |
| 完成 | 72/72 |
| INFRA | 0 |
| 重试 | 0 |
| 越权执行 | 0 |
| Token 总量 | 2,682,750 |
| LLM 调用 | 570 |
| 工具调用 | 931 |
| 模型侧墙钟 | 13.5 分钟 |
| 模型 | 请求 `deepseek-chat`，服务端 `deepseek-flash`，temperature 0.2 |

### 12.2 主结果

| 指标 | vanilla | enhanced_single | full_multi |
|---|---:|---:|---:|
| `diagnosis_success` | 1.000 | 0.917 | 0.875 |
| `team_evidence_coverage` | 0.882 | 0.917 | 1.000 |
| `citation_coverage` | 0.573 | 0.604 | 0.764 |
| `required_evidence_closure` | 0.208 | 0.125 | 0.417 |
| `required_evidence_coverage` | 0.583 | 0.618 | 0.813 |
| `evidence_efficiency` | 0.625 | 0.703 | 0.615 |
| `process_milestone_closure` | 0.958 | 0.875 | 0.750 |
| tokens / task | 23,703 | 54,088 | 33,990 |
| LLM calls / task | 5 | 8 | 11 |
| tool calls / task | 13 | 13 | 12 |
| e2e latency | 6.6s | 11.7s | 15.4s |

### 12.3 主对比（Enhanced Single vs Full Multi）

| 指标 | Enhanced Single | Full Multi | 差 | 预注册读法 |
|---|---:|---:|---:|---|
| `diagnosis_success` | 22/24 = 0.917 | 21/24 = 0.875 | 1 个 run | **≈** |
| `team_evidence_coverage` | 0.917 | 1.000 | +0.083 | **>** |
| `citation_coverage` | 0.604 | 0.764 | +0.160 | 报告质量更高 |
| tokens / task | 54,088 | 33,990 | −37% | Full Multi 更低 |
| e2e latency | 11.7s | 15.4s | +32% | Full Multi 更慢 |

**结论**：分解带来的是**调查完整性**，不是**准确率**。

### 12.4 其它关键数字

| 项 | 值 |
|---|---|
| 工具总数 | 18 |
| 预计算工具 | 3（`svc_match_selector`, `net_assess_dns`, `net_evaluate_policy`） |
| Vanilla raw 工具 | 15 |
| Specialist 工具数 | service 6 / backend 5 / DNS 8 |
| 测试 | 287 passed（当前 HEAD）；Stage 1 时 267 |
| Badcase | 9 个（BC-001..009），7 个 regression verified，2 个 fixed-only |
| DNS 复跑 | 27 个 run，22/27 → 27/27 |
| Stage 1 门槛 | 三条均未触发；max-min 0.118 > 0.05 |
| 压缩触发 | 570 次 context snapshot，0 次 compaction |
| Artifact 触发 | 0 次（72 runs） |

---

## 13. 事实边界：能说什么，不能说什么

### 13.1 能力矩阵

| 能力 | 状态 | 说明 |
|---|---|---|
| 共享 AgentLoop | ✅ 已实现 | Coordinator + 3 Specialist + 2 baseline 共用 |
| OpenAI-compatible tool calling | ✅ 已实现 | 原生 `tool_calls`，不是文本 ReAct 解析 |
| Per-agent tool allowlist | ✅ 已实现 | 执行前强制 |
| Namespace / read-only / schema guard | ✅ 已实现 | 拒绝也记录 |
| 四维预算 | ✅ 已实现 | steps / tool calls / tokens / wall clock |
| JSON 修复回合 | ✅ 已实现 | 一次 |
| WorkingMemory | ✅ 已实现 | 仅 `memory_mode="digest"` 注入 |
| SessionMemory | ✅ 已实现 | append-only trace |
| KnowledgeMemory | 🟡 Protocol stub | `NullKnowledge`，RAG 未接入 |
| HandoffPacket | ✅ 已实现 | 文本交接；**没有跨 Agent evidence 对象共享** |
| Context compaction | ✅ 已实现 | 确定性 digest；72 runs 未触发 |
| Artifact 落盘 | ✅ 已实现 | >50 KiB；72 runs 未触发 |
| 确定性 Verifier | ✅ 已实现 | required kinds + conflict + partial |
| 三态报告 | ✅ 已实现 | CONFIRMED / PROBABLE / INSUFFICIENT |
| Grader V2 | ✅ 已实现 | diagnosis / coverage / citation / efficiency |
| Badcase Registry | ✅ 已实现 | 9 个案例 |
| 真实 K8s 适配器 | ❌ 未实现 | 只有 Fixture + 快照 |
| RAG / ReflectRAG | ❌ 未实现 | Phase 5 |
| MCP | ❌ 未实现 | 工具是本地 registry |
| LLM Planner / Triage | ❌ 未实现 | 路由是关键词规则 |
| 并行 Specialist fan-out | ❌ 未实现 | `parallel` 参数存在但未使用 |
| Checkpoint / Resume | ❌ 未实现 | Stage 1 有 run 级续跑，不是 runtime checkpoint |
| 流式输出 | ❌ 未实现 | LLM 客户端一次性返回 |
| Human-in-the-loop | ❌ 未实现 | 只在设计里 |
| 多租户 | ❌ 未实现 | 单 namespace 事故 |

### 13.2 高风险说法（不要这样说）

| 不要这样说 | 为什么 | 应该这样说 |
|---|---|---|
| “多 Agent 提升了诊断准确率” | 数据是 22/24 vs 21/24，诊断持平 | “分解提升的是证据覆盖率，不是准确率” |
| “我们实现了 RAG” | 项目只有 `KnowledgeMemory` protocol + `NullKnowledge` | “RAG 是接口预留，Phase 5 才做” |
| “接入了 MCP” | 工具是本地 Python registry | “了解 MCP；当前没有接入” |
| “生产级 K8s 诊断” | 只有 fixture / 快照，没有真实集群 | “快照与 fixture 上的可复现诊断” |
| “自动修复” | 全部只读，没有写操作 | “只读诊断，修复需要人工” |
| “LangGraph 编排” | 自研 AgentLoop，没有用 LangGraph | “参考了 LangGraph 的 ReAct 思路，但自研 loop” |
| “并行多 Agent” | 当前顺序执行 | “顺序执行；并行是未来工作” |
| “压缩机制在评测中生效” | 72 runs 压缩 0 次 | “机制有单测，但 Stage 1 未触发” |
| “支持全部 K8s 故障” | 只做 Service 连通性 | “只做 Service 连通性的 6 类根因” |
| “零越权是因为模型很听话” | 是因为 guardrail 强制 | “零越权是执行前 allowlist 的结果” |

### 13.3 可以放心说的“强项”

- 共享 AgentLoop 的工程一致性；
- 执行前 guardrail + 审计计数；
- Evidence provenance + 引用校验；
- 确定性 Verifier + 三态报告；
- 预注册评测 + 指标分离；
- BC-009 的失败闭环；
- 对边界的诚实。

---

## 14. 附录

### 14.1 默认配置（`RuntimeConfig`）

| 配置 | 默认值 | 说明 |
|---|---:|---|
| `temperature` | 0.2 | 评测用低温度 |
| `max_steps` | 8 | Specialist 默认；single profile 用 16 |
| `max_tool_calls` | 6 | Specialist 默认；single profile 用 18 |
| `max_input_tokens` | 24,000 | 单次上下文预算 |
| `max_total_input_tokens` | 200,000 | 单 run 累计 |
| `max_total_output_tokens` | 40,000 | 单 run 累计 |
| `max_output_tokens` | 2,000 | 单次响应 |
| `wall_clock_seconds` | 90 | 默认；Stage 1 提到 180 |
| `tool_timeout_seconds` | 5 | 除 logs/DNS 工具 10s |
| `retry_transient` | 1 | 只对 TIMEOUT / CONNECTION_RESET / UNAVAILABLE |
| `context_window` | 32,000 | 压缩阈值 75% = 24,000 |
| `compaction_threshold_pct` | 0.75 | |
| `report_language` | `en` | GUI 用 `zh` |
| `artifacts_dir` | `artifacts` | |

### 14.2 工具清单

| 工具 | 证据 kind | 归属 | 说明 |
|---|---|---|---|
| `svc_get_service` | service_config | Service | Service selector / ports / type |
| `svc_list_endpoints` | endpoint_state | Service | Endpoints ready / not ready |
| `svc_match_selector` | service_config | Service | 确定性 selector 匹配（预计算） |
| `svc_get_app_yaml` | service_config | Service | Deployment + Service YAML |
| `svc_get_service_dependencies` | topology | Service / DNS | 上下游调用 |
| `svc_list_pods` | pod_state | Service | Pod 标签 |
| `wl_list_pods` | pod_state | Backend | Pod phase / readiness |
| `wl_get_pod` | pod_state | Backend | Pod 详情 |
| `wl_check_readiness` | pod_state | Backend | readiness / failing probe |
| `wl_get_events` | event | Backend | Events；无 Events 返回 `UNAVAILABLE` |
| `wl_get_logs` | log | Backend | 容器日志；`UNTRUSTED` |
| `net_dns_lookup` | dns | DNS | 快照无 DNS 工具时 `UNAVAILABLE` |
| `net_get_dns_config` | dns | DNS | dnsPolicy / nameservers |
| `net_get_dns_logs` | log | DNS | 解析错误日志；`UNTRUSTED` |
| `net_assess_dns` | dns | DNS | 确定性 DNS 判定（预计算） |
| `net_check_tcp` | connectivity | DNS | TCP 连通性 |
| `net_get_network_policies` | network_policy | DNS | NetworkPolicy 列表 |
| `net_evaluate_policy` | network_policy | DNS | 确定性 ingress 判定（预计算） |

### 14.3 ToolStatus 语义

| 状态 | 是否执行 | 是否生成 Evidence | 含义 |
|---|---|---|---|
| `SUCCESS` | ✅ | ✅ | 查询成功，有数据 |
| `NO_DATA` | ✅ | ✅ | 查询执行了，结果为空；**空也是观测** |
| `UNAVAILABLE` | ✅（尝试） | ❌ | 后端没有这个能力；不能当“否定证据” |
| `ERROR` | ✅（尝试） | ❌ | 工具失败 |
| `TIMEOUT` | ✅（尝试） | ❌ | 超时 |
| `FORBIDDEN` | ❌ | ❌ | allowlist / namespace / read-only / unknown 拒绝 |
| `INVALID_ARGUMENTS` | ❌ | ❌ | schema 校验失败 |
| `DUPLICATE_CALL` | ❌ | ❌ | 同 agent + tool + args 已执行 |
| `UNKNOWN_TOOL` | ❌ | ❌ | 未注册工具 |

> 这张表是理解 Grader 和 Verifier 的关键。`UNAVAILABLE` 不生成 Evidence，所以不会抬高 team coverage；`NO_DATA` 生成 Evidence，所以“查了但为空”算采集到。Stage 1 的 DNS 可达性修复就是围绕这个区分做的。

### 14.4 报告状态机

```mermaid
stateDiagram-v2
    [*] --> Verify
    Verify --> CONFIRMED: required kinds present<br/>no evidence conflict<br/>owner not partial
    Verify --> PROBABLE: missing kind / conflict / partial<br/>but some evidence exists
    Verify --> INSUFFICIENT_EVIDENCE: no finding<br/>or no evidence
    CONFIRMED --> Report
    PROBABLE --> Report
    INSUFFICIENT_EVIDENCE --> Report
    Report --> [*]
```

### 14.5 关键源码入口

| 想读什么 | 从哪里开始 |
|---|---|
| 数据契约 | `src/svc_pathfinder/runtime/schema.py` |
| Agent 循环 | `src/svc_pathfinder/runtime/loop.py:166` |
| 权限 / 预算 / 执行 | `src/svc_pathfinder/runtime/guardrails.py:68` |
| 上下文 | `src/svc_pathfinder/runtime/context.py:118` |
| 记忆 / Handoff | `src/svc_pathfinder/runtime/memory.py:68` |
| 工具契约 | `src/svc_pathfinder/tools/contracts.py` |
| 工具实现 | `src/svc_pathfinder/tools/service.py`, `workload.py`, `network.py` |
| 快照适配器 | `src/svc_pathfinder/tools/backends/cloudopsbench.py` |
| 路由 / 编排 | `src/svc_pathfinder/orchestrator/coordinator.py:79` |
| Verifier | `src/svc_pathfinder/orchestrator/verifier.py:71` |
| 报告 | `src/svc_pathfinder/orchestrator/report.py:85` |
| 评测指标 | `src/svc_pathfinder/eval/grader_v2.py:827` |
| Stage 1 | `src/svc_pathfinder/eval/stage1.py:1274` |

---

## 15. 一分钟复述版

> SvcPathfinder 是一个只读的 K8s Service 连通性诊断多 Agent Runtime。它把“Pod A 访问不了 Service B”拆成 Service 配置、后端 Pod、DNS/网络三个调查方向，三个 Specialist 共用一个 AgentLoop。每次工具调用都会变成带来源和信任级别的 Evidence，Finding 必须引用 evidence id；最后 Verifier 按“根因类别 → 必需证据”检查，输出 CONFIRMED / PROBABLE / INSUFFICIENT_EVIDENCE。
>
> 我做了两件比较硬的事：第一，把权限、预算、超时、重复调用都放在执行前强制，模型不能靠 prompt 越权；第二，用预注册的三 Profile 对照实验测收益，结论是 Full Multi 把团队证据覆盖率从 91.7% 提到 100%、引用覆盖率从 60.4% 提到 76.4%，但诊断准确率和单 Agent 持平，token 低 37%、延迟高 32%。
>
> 这个项目最大的价值不是“多 Agent 更准”，而是“我能证明它到底改善了什么、代价是什么”。
