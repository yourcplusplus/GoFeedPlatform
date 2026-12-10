# SvcPathfinder — 项目亮点包装与讲述脚本（Agent 开发 / FDE 双版本）

> 目标：同一套事实，按面试场景组织成 30 秒 / 1 分钟 / 3 分钟 / 5 分钟；知道什么能说、什么不能说、什么一说就会被追问。
> 参考：AgentGuide 的项目讲述方法——STAR + Tech、六个关键词、六步项目闭环。
> **版本说明**：§1–§14 是 Agent 开发岗版本，保留不动；§15 是理想汽车 AI 解决方案实习生（FDE）版本。两版共用同一套事实，只是叙事重心不同。

> 名称提醒：你消息里也称这个项目为 KubeSage；简历与源码仓库名是 **SvcPathfinder**。面试时统一用一个名字，避免面试官以为你讲了两个项目。

---

## 1. 面试官怎么听项目

面试官通常在三层里切换：

| 层次 | 他在判断什么 | 你要给什么 |
|---|---|---|
| 第一层：是什么 | 这个项目解决什么问题？边界在哪？ | 一句话 + 故障域 + 不做什么 |
| 第二层：怎么做 | 架构能不能画？关键决策有没有取舍？ | 五层架构 + 三个关键设计 |
| 第三层：怎么证明 | 数字可不可信？失败怎么处理？ | 预注册评测 + 指标定义 + BC-009 |

多数候选人只准备第一层，所以一追问就散。你的材料要能随时下沉到第二、三层。

### 六个关键词（AgentGuide）

| 关键词 | 你的对应内容 |
|---|---|
| 场景清楚 | Pod A 访问不了 Service B；只读诊断；Service 连通性 |
| 目标明确 | 三态报告 + 证据可追溯 + 72-run 可复现评测 |
| 架构可画 | 五层架构 + AgentLoop 状态机 + 数据流 |
| 难点具体 | BC-009：DNS 工具假阴性；指标分离；Handoff 文本限制 |
| 指标可信 | diagnosis / team coverage / citation / efficiency 分开；预注册 |
| 复盘真实 | 诊断持平、延迟 +32%、压缩 0 次触发、RAG/MCP 未实现 |

### 六步项目闭环（AgentGuide）

1. **为什么做**：K8s Service 不通，人工逐层排障；LLM 直接诊断会编证据、越权、上下文失控。
2. **不做会怎样**：继续靠人 `kubectl describe` + 猜；或者用 LLM 生成“看起来合理”的报告，不可审计。
3. **为什么这个方法**：收窄故障域 → 证据可枚举 → Verifier 可确定性 → 评测可闭合。
4. **为什么不选替代**：LangGraph 更快搭图，但预算/权限/证据语义要额外节点；RAG 会引入新数据/评测问题；多 Agent 不是目的。
5. **怎么验证**：三 Profile × 8 案例 × 3 reps = 72 runs；预注册门槛；BC-009 复跑。
6. **价值怎么落地**：可复用的 Runtime 模式（共享 loop / guard / evidence / verifier）+ 可复用的评测方法（预注册 / 指标分离 / badcase）。

---

## 2. 30 秒电梯版

> 我做一个 Kubernetes Service 连通性诊断的多 Agent Runtime。它把“Pod A 访问不了 Service B”拆给三个 Specialist，共用一个 AgentLoop；每次工具调用都变成带来源的证据，最后用确定性 Verifier 输出 CONFIRMED、PROBABLE 或 INSUFFICIENT_EVIDENCE。我们用 72 次预注册运行证明：多 Agent 提升的是调查完整性，证据覆盖率 91.7% 到 100%，诊断准确率和单 Agent 持平，token 低 37%、延迟高 32%。

** delivery notes**：

- 不要一上来讲“三个 Agent 分别是什么”；先讲“问题 + 结果”。
- “证据覆盖率 91.7% 到 100%”要重读，让面试官记住这个数字。
- 结尾停在“诊断持平”，这是钩子；面试官会问“那多 Agent 有什么用”。

---

## 3. 1 分钟标准版

> SvcPathfinder 是一个只读的 K8s Service 连通性诊断 Agent。场景是：集群里 Pod A 访问不了 Service B，可能的原因有 selector 不匹配、port/targetPort 错、Pod 没 Ready、DNS 解析失败、NetworkPolicy 拒绝。传统排障靠人逐层 describe、看 events、看日志；LLM 直接诊断容易编证据、越权、上下文失控。
>
> 我的做法是把故障域收窄，做成一个证据驱动的 Runtime。三个 Specialist 分别查 Service 配置、后端 Pod、DNS/网络，共用一个 AgentLoop；工具权限、预算、只读、namespace、schema 都在执行前强制；每次工具调用生成带 provenance 的 Evidence，Finding 必须引用 evidence id；最后 Verifier 按“根因类别 → 必需证据”检查，输出三态报告。
>
> 评测上我做了三 Profile 对照：Vanilla 单 Agent + raw 工具、Enhanced Single 单 Agent + 专业工具 + Memory + Verifier、Full Multi 再加三个 Specialist。主对比是后两者，只差是否分解。72 次运行的结果是：诊断准确率持平（22/24 vs 21/24），团队证据覆盖率 91.7% 到 100%，引用覆盖率 60.4% 到 76.4%，token 低 37%，延迟高 32%。结论是：分解带来的是调查完整性，不是准确率。

**delivery notes**：

- 1 分钟只讲“问题 → 方案 → 结果 → 结论”，不讲 BC-009。
- “22/24 vs 21/24”要补一句“差 1 个 run，按预注册读法是 ≈”，否则会被认为在遮掩。
- 如果面试官看简历，他会在“91.7% → 100%”处打断；准备好 Q41 的分母解释。

---

## 4. 3 分钟深度版

> 我用三个问题组织：为什么做、怎么做、怎么证明。

### 4.1 为什么做（30 秒）

> K8s Service 不通是高频故障，但它的根因横跨四层：Service 配置、Endpoints/Readiness、DNS、NetworkPolicy。人工排障慢且依赖经验；LLM 直接诊断有三个问题：把假设说成事实、引用不存在的证据、在证据不足时硬下结论。所以我想做一个“证据驱动”的诊断 Agent，而不是“让模型看一眼”。

### 4.2 怎么做（90 秒）

> 第一，收窄故障域。只做 Service 连通性，根因枚举成 7 类，每类绑定必需证据。这样 Verifier 可以是确定性的，不需要另一个 LLM 判断“诊断靠不靠谱”。
>
> 第二，统一 Runtime。三个 Specialist 共用一个 AgentLoop；Coordinator 是确定性编排器，不跑 loop；差异只在 SpecialistSpec：prompt、工具 allowlist、最大步数、可声称的根因类别。工具执行前过五道门：注册、per-agent allowlist、read_only、namespace、Pydantic schema；拒绝也记录 attempted / blocked。预算是四维：steps per-agent，tool calls / tokens / wall clock task-wide。JSON 非法只 repair 一次；tool_call 预算耗尽也要给每个 tool_call_id 补 tool message，否则下一次请求 HTTP 400。
>
> 第三，证据与结论。每次工具调用生成 Evidence，带 id、kind、source、resource、timestamp、trust_level；Finding 必须引用 evidence id；Verifier 按 CAUSE_PRIORITY + confidence 选 top，检查 required kinds、Evidence.contradicts、owner 是否 PARTIAL，输出 CONFIRMED / PROBABLE / INSUFFICIENT。报告只把 finding 引用的证据放进 supporting_evidence，收集但没引用的放 available_evidence。

### 4.3 怎么证明（60 秒）

> 三 Profile 对照：Vanilla、Enhanced Single、Full Multi。前两个是单 Agent，第三个是多 Agent；Enhanced Single 和 Full Multi 工具、预算、Memory、Verifier 都一样，只差是否分解。
>
> 72 次运行，8 个案例 × 3 次重复 × 3 Profile。主指标是 diagnosis_success 和 team_evidence_coverage，引用质量单独报告。结果是诊断持平、team coverage 91.7% 到 100%、citation 60.4% 到 76.4%、token 低 37%、延迟高 32%。Stage 1b 的三条门槛都没触发，我如实报告，没有事后改指标。
>
> 中间还抓到一个工具缺陷 BC-009：5 个 DNS run 给出禁止结论 ENDPOINTS_NOT_READY；追查是 net_assess_dns 判定顺序、pod→workload 解析、Connection Succeeded 解析三处问题；修复后 27 个 DNS run 从 22/27 到 27/27。

**delivery notes**：

- 3 分钟最容易犯的错是“讲太多功能”。只讲三个设计：收窄域、统一 Runtime、证据/Verifier；每个设计配一个“为什么”。
- 如果面试官对某个点感兴趣，他会打断；让他打断，不要按稿念完。

---

## 5. 5 分钟完整版（含失败故事）

> 我按“背景 → 目标 → 架构 → 三个关键决策 → 评测 → 失败 → 反思”讲。

### 5.1 背景（40 秒）

> K8s Service 不通，可能来自 Service 配置、Endpoints/Readiness、DNS、NetworkPolicy。人工排障要逐层 describe、看 events、看日志；LLM 直接诊断容易编证据、越权、上下文失控。我想做的不是“全能 K8s AIOps”，而是一个边界明确、证据可闭合、可评测的诊断 Agent。

### 5.2 目标（30 秒）

> 目标三句话：第一，只读诊断，不写集群；第二，每个结论都能追溯到证据；第三，结论强度分三态：CONFIRMED、PROBABLE、INSUFFICIENT_EVIDENCE。证据不足时正确拒绝下结论，也算成功。

### 5.3 架构（60 秒）

> 五层：契约层（schema / tool contracts）、运行时层（AgentLoop / guardrails / context / memory / artifacts / profiles）、工具层（18 个只读工具 + fixture / 快照后端）、Agent 层（3 Specialist + 2 baseline）、编排层（Coordinator / Verifier / Report）。数据流是 Incident → SpecialistTask → ToolResult → Evidence → Finding → SpecialistResult → Handoff → Verdict → DiagnosisReport。
>
> 三个 Specialist 共用 AgentLoop，差异只在 spec。Service 查 selector/port/protocol/endpoints；Backend 查 Pod readiness/events/logs；DNS 查 dnsPolicy/DNS 日志/TCP/NetworkPolicy。每个 Agent 有独立 history 和 EvidenceStore，Handoff 只传 digest。

### 5.4 三个关键决策（90 秒）

> **决策一：权限在执行前，不在 prompt 里。** 五道门：注册、allowlist、read_only、namespace、schema。模型可以忽略 prompt，但不能绕过代码。72 runs 的 attempted=0、executed=0；零执行是结构性保证，不是“模型听话”。
>
> **决策二：Evidence 是一等公民。** 工具返回 ToolResult，Runtime 生成 Evidence；Finding 必须引用 evidence id；未知 id 降级为 open question；报告只引用 finding 的证据。这样“查到了”和“用来支持结论”分开。
>
> **决策三：Verifier 确定性，三态报告。** 按 CAUSE_PRIORITY + confidence 选 top；检查 required kinds、Evidence.contradicts、owner partial；三者都过才 CONFIRMED。模型自述的 contradictions 只进 analyst_notes，不降级，因为模型可以说“有冲突”来逃避 CONFIRMED。

### 5.5 评测（60 秒）

> 三 Profile：Vanilla 是地板；Enhanced Single 是单 Agent + 专业工具 + Memory + Verifier；Full Multi 再加 Specialist + Handoff。主对比是后两者，只差分解。
>
> 72 次运行，8 个案例 × 3 reps × 3 Profile。主指标 diagnosis_success 和 team_evidence_coverage；citation 单独报告。结果：诊断 1.000 / 0.917 / 0.875；team coverage 0.882 / 0.917 / 1.000；citation 0.573 / 0.604 / 0.764；token 23,703 / 54,088 / 33,990；延迟 6.6 / 11.7 / 15.4 秒。
>
> 主对比：诊断 22/24 vs 21/24，差 1 个 run，按预注册读法是 ≈；team coverage 0.917 vs 1.000，是 >；token -37%，延迟 +32%。结论：分解带来调查完整性，不是准确率。Stage 1b 三条门槛都没触发，我如实报告，没有改指标。

### 5.6 失败故事 BC-009（60 秒）

> Stage 1 有 5 个诊断失败，全部是 DNS 案例上把根因判成 ENDPOINTS_NOT_READY，而这是禁止结论。奇怪的是 Vanilla 在同样 9 个 DNS run 上 9/9 全对。这说明不是“多 Agent 不会查 DNS”，而是“专业工具路径有问题”。
>
> 追查发现三处：第一，net_assess_dns 只在“有 DNS override 且 TCP 失败”时才读解析失败日志，TCP unknown/NO_DATA 被读成“无 DNS 故障”；第二，适配器不把 Pod 名解析到 Deployment，查不到 dnsPolicy 和错误日志；第三，`Connection Succeeded` 被解析成 unknown，因为只匹配 success/connected，没匹配 succeed。
>
> 修复后用同样 27 个 (case, rep, profile) 复跑：22/27 到 27/27，18 次 net_assess_dns 全部 DNS_MISCONFIGURED。BC-009 现在是 REGRESSION_VERIFIED，有回归测试。这个 bug 教会我：Agent 的错误结论不一定是模型的问题，可能是工具给了它错误的证据。

### 5.7 反思（30 秒）

> 如果重做，我会先做三件事：把 EvidenceStore 提升到 Session 级，让 Handoff 能共享证据对象；加 LLM triage + 规则 fallback，处理没有关键词的症状；加并行 fan-out，但预算原子化、合并策略、限流要先设计。RAG / MCP / 真实 K8s 是后面的事，不是当前最缺的。

**delivery notes**：

- 5 分钟不要背；记住七个段落的关键句，其他自由组织。
- 失败故事是整场面试的高潮；讲的时候要有“现象 → 奇怪 → 定位 → 修复 → 验证”的节奏。
- 反思要具体，不要“我会更努力”。

---

## 6. 普通讲法 vs 高级讲法

| 主题 | 普通讲法（容易平庸） | 高级讲法（体现判断） |
|---|---|---|
| 项目定位 | “我做了一个 K8s 多 Agent 排障系统。” | “我把开放域 K8s 排障收窄成 Service 连通性这个可证据闭合的故障域，用确定性 Verifier 替代 LLM 裁判。” |
| 多 Agent | “三个 Agent 分别查 Service、Pod、DNS。” | “三个 Specialist 共用一套 AgentLoop，差异只在 spec；分工的目的是工具权限隔离和上下文隔离，不是‘更像人’。” |
| 安全 | “我在 prompt 里让模型不要越权。” | “权限在执行前强制：注册、allowlist、read_only、namespace、schema；模型可以忽略 prompt，但不能绕过代码。” |
| 证据 | “我让模型引用证据。” | “工具输出变成带 provenance 的 Evidence；Finding 必须引用 evidence id；Verifier 按根因→必需证据检查；报告分开 supporting 和 available。” |
| 评测 | “我跑了 72 次，效果不错。” | “三 Profile 对照，主对比只差是否分解；主指标诊断与证据分离；预注册门槛；门槛未触发如实报告。” |
| 多 Agent 收益 | “多 Agent 比单 Agent 准。” | “诊断持平，证据覆盖率 91.7% 到 100%，token 低 37%，延迟高 32%；分解改善的是调查完整性。” |
| 失败 | “遇到过一些 bug，都修了。” | “BC-009：5 个 DNS 假阴性，定位到工具判定顺序 + 适配器解析；修复后 27/27；这是工具缺陷，不是架构差异。” |
| 边界 | “以后可以做 RAG、MCP、真实集群。” | “当前没有真实 K8s adapter、RAG、MCP、并行、checkpoint；这些是生产化缺口，不是已实现能力。” |

---

## 7. 高风险说法：不要这样说

| 不要这样说 | 为什么危险 | 应该这样说 |
|---|---|---|
| “多 Agent 提升了诊断准确率” | 数据是 22/24 vs 21/24，诊断持平；面试官一查就穿 | “分解提升的是调查完整性，不是准确率” |
| “我们实现了 RAG” | 只有 `KnowledgeMemory` protocol + `NullKnowledge` | “RAG 是接口预留，Phase 5 才做” |
| “接入了 MCP” | 工具是本地 registry | “了解 MCP；当前没有接入” |
| “生产级 K8s 诊断” | 只有 fixture / 快照 | “快照与 fixture 上的可复现诊断” |
| “自动修复” | 全部只读 | “只读诊断，修复需要人工” |
| “LangGraph 编排” | 自研 AgentLoop | “参考了 ReAct 思路，自研 loop” |
| “并行多 Agent” | 顺序执行 | “顺序执行；并行是未来工作” |
| “压缩在评测中生效” | 72 runs 压缩 0 次 | “机制有单测，Stage 1 未触发” |
| “支持全部 K8s 故障” | 只做 Service 连通性 | “只做 Service 连通性的 6 类根因” |
| “零越权是因为模型很听话” | 是 guard 结构性保证；attempted=0 | “零执行是执行前 allowlist 的结果；主动攻击在单测里” |
| “72 次有统计显著性” | 没有；是 pilot | “方向性结论，不做显著性声明” |
| “91.7% 是 22/24” | 分母错了；team coverage 是 macro 平均 | “每个 case 的 required kind 比例，再对 8 个 case 平均” |

---

## 8. 哪些说法最容易让面试官继续追问

| 说法 | 面试官会问 | 你要准备 |
|---|---|---|
| “证据覆盖率 91.7% → 100%” | 分母是什么？怎么算的？ | Q41：per-case required kind，macro 平均；H1–H4 分母 3，H5 分母 2，H6–H8 分母 4 |
| “Token 低 37%” | 和谁比？为什么多 Agent 反而省？ | Q42：vs Enhanced Single；上下文隔离；LLM 调用更多、延迟更高 |
| “零越权” | attempted 是多少？怎么测的？ | Q44：72 runs attempted=0；零执行结构性；主动攻击在单测 |
| “72 次运行” | 够吗？有显著性吗？ | Q43：pilot；功效分析；不声称显著 |
| “确定性 Verifier” | 怎么防止被钻空子？ | Q23：只检查证据类型；citation 单独算；不是语义裁判 |
| “统一 AgentLoop” | 三个 Agent 怎么共享？状态怎么隔离？ | Q4/Q14：spec 差异；独立 history/EvidenceStore；共享 Session/Budget |
| “Handoff” | 传了什么？为什么 relevance 0？ | Q15/Q46：digest 文本；下游解析不到 evidence id；结构性 0 |
| “BC-009” | 怎么定位？怎么证明是工具不是架构？ | Q48：Vanilla 9/9 对；修复后 27/27；三处根因 |
| “模型 deepseek-chat” | 实际服务的是 deepseek-flash？ | Q49：requested vs reported；结果按服务端标注；v1.4 只记录别名 |

---

## 9. 最适合写进简历的亮点排序

| 排名 | 亮点 | 为什么适合简历 | 证据 |
|---:|---|---|---|
| 1 | 预注册三 Profile 评测 + 指标分离 | 体现实验设计 / 可证伪，不是“demo 好看” | 72 runs；Grader 2.2；RESULTS |
| 2 | 执行前 guardrails + 审计 | Agent 安全是热点；有代码有测试 | 五道门；attempted/blocked；test_guardrails |
| 3 | Evidence + 确定性 Verifier + 三态 | 体现“可信 Agent”而不是“聊天机器人” | schema / verifier / report |
| 4 | 统一 AgentLoop + 四维预算 | 体现 Runtime 工程能力 | loop / guardrails / tests |
| 5 | BC-009 失败闭环 | 体现定位 / 修复 / 回归能力 | badcase / dns27 |
| 6 | 上下文隔离 + token -37% | 有反直觉数字，容易被记住 | Stage 1 |
| 7 | 287 个测试 + Stage 1 runner | 工程化 / 可复现 | pytest / stage1 |

**不建议写进简历**：

- “多 Agent 提升准确率”（不成立）；
- “生产级”（不成立）；
- “RAG / MCP 落地”（没有）；
- “并行 / fan-out”（没有）；
- “自动修复”（没有）。

---

## 10. 简历 bullet 逐条拆解

> 下面按你简历里的四条 bullet 拆：它声称什么、证据在哪、面试官会问什么。

### Bullet 1：多 Agent 编排与确定性校验

> 设计“分诊路由 → 3 领域 Specialist → 确定性 Verifier 三态定级”只读架构；相对同工具栈强单 Agent，团队证据覆盖率 91.7% → 100%、引用覆盖率 60.4% → 76.4%（诊断持平）。

**声称**：

- 规则路由 + 3 Specialist + 确定性 Verifier；
- 同工具栈对照；
- team coverage / citation 提升；
- 诊断持平。

**证据**：

- `coordinator.py` / `verifier.py` / `report.py`；
- Stage 1 主对比（Enhanced Single vs Full Multi）；
- 72 runs；RESULTS.md。

**面试官会问**：

- 91.7% 的分母？
- 为什么诊断持平？多 Agent 有什么用？
- 路由是 LLM 还是规则？
- Verifier 怎么判三态？

**你要避免**：

- 说“多 Agent 更准”；
- 说“LLM 分诊”；
- 说“Verifier 是 LLM 裁判”。

### Bullet 2：统一运行时与代码层护栏

> 共享 AgentLoop 封装四维预算、JSON 修复与 tool_call 协议补齐；执行前做白名单/命名空间/只读/Schema 校验与超时重试，72 次运行零越权、零基础设施失败。

**声称**：

- 共享 AgentLoop；
- 四维预算；
- JSON repair；
- tool_call 协议补齐；
- 五道门；
- 72 runs 零越权 / 零 INFRA。

**证据**：

- `loop.py` / `guardrails.py`；
- BC-002 / BC-003 / BC-005 / BC-006；
- Stage 1 run_counts。

**面试官会问**：

- tool_call_id 为什么会 400？
- 预算耗尽怎么还能出报告？
- 零越权怎么证明？attempted 多少？
- 四维预算分别是什么作用域？

**你要避免**：

- 说“拦住了很多攻击”（attempted=0）；
- 说“零越权是模型听话”；
- 说“预算是四个独立配额”（steps per-agent，其余 task-wide）。

### Bullet 3：记忆与上下文工程

> WorkingMemory 摘要、SessionMemory 证据轨迹与 HandoffPacket 跨 Specialist 交接；子 Agent 隔离历史使 Token 降至同工具栈强单 Agent 的 63%（-37%，延迟 +32%）；另以 75% 压缩与 50 KiB 落盘兜底。

**声称**：

- Working / Session / Handoff；
- 子 Agent 隔离；
- token 63%；
- 压缩 / 落盘。

> **口径修正**：SessionMemory 是事故级 append-only trace + evidence store，运行时**只写不读**，不进入模型上下文；它是审计 / 回放 / Grader provenance 的基础设施，不是“Agent 的记忆”。跨 Agent 交接靠 HandoffPacket。

**证据**：

- `memory.py` / `context.py` / `handoffs`；
- Stage 1 token / latency；
- tests。

**面试官会问**：

- Handoff 传了什么？为什么 relevance 0？
- token 为什么反而低？
- 压缩触发了吗？
- 50 KiB 落盘触发了吗？

**你要避免**：

- 说“压缩在评测中生效”（0 次）；
- 说“Handoff 共享证据”（文本 relay）；
- 说“Memory 有长期知识”（NullKnowledge）；
- 说“SessionMemory 帮助 Agent 推理 / 跨 Agent 记忆”（运行时只写不读）。

### Bullet 4：对照评测与 Badcase 闭环

> 搭建 8 场景（4 类故障）× 3 配置 × 3 次重复的 72-run 评测；9 个缺陷入坏例库（7 个回归验证），修复 HTTP 400 与 DNS 假阴性后 27 次复跑 22/27 → 27/27；267 个测试通过。

**声称**：

- 72-run；
- 9 badcases / 7 verified；
- DNS 22/27 → 27/27；
- 267 tests。

**证据**：

- `stage1.py` / `grader_v2.py` / `badcase.py`；
- `dns27-v2.2-fix`；
- pytest。

**面试官会问**：

- 8 个案例够吗？
- 7 个 verified 和 2 个 fixed-only 的区别？
- 22/27 → 27/27 怎么证明不是偶然？
- 267 还是 287？

**你要避免**：

- 说“72 次有统计显著性”；
- 说“9 个都回归验证了”（7 个）；
- 说“267 是当前测试数”（当前 HEAD 287；267 是 Stage 1 时）。

---

## 11. 失败故事模板（BC-009）

> 面试官问“讲一个你调过的 bug”时，用这个结构。

### 11.1 现象

> Stage 1 有 5 个诊断失败，全部是 DNS 案例：模型把根因判成 `ENDPOINTS_NOT_READY`，而 ground truth 是 `DNS_RESOLUTION_FAILURE`。`ENDPOINTS_NOT_READY` 是这些案例的禁止结论，其中 2 个还标成 CONFIRMED。

### 11.2 奇怪之处

> Vanilla 在同样 9 个 DNS run 上 9/9 全对；两个专业工具 Profile 反而错了 5 次。这说明不是“多 Agent 不会查 DNS”，而是“专业工具路径有问题”。

### 11.3 定位

> 追查发现三处：
> 1. `net_assess_dns` 只在“有 DNS override 且 TCP 失败”时才读解析失败日志；TCP 结果 unknown/NO_DATA 被读成“无 DNS 故障”。
> 2. 适配器不把 Pod 名解析到 Deployment，导致 `dnsPolicy` 和错误日志查不到。
> 3. `Connection Succeeded` 被解析成 unknown，因为只匹配 `success/connected`，没匹配 `succeed`。

### 11.4 修复

> 证据优先：日志 marker 是 DNS 证据，不管 TCP 是否失败；`not tcp_observed` → UNAVAILABLE，不读成 NO_DNS_FAULT；`_workload_name` 解析 pod → workload；`check_tcp` 解析 `Connection Succeeded`。

### 11.5 验证

> 同样的 27 个 (case, rep, profile) 复跑：22/27 → 27/27；18 次 `net_assess_dns` 全部 `DNS_MISCONFIGURED`；禁止结论 0。BC-009 状态 REGRESSION_VERIFIED，有回归测试。

### 11.6 反思

> Agent 的错误结论不一定是模型的问题，可能是工具给了它错误的证据。所以评测必须能区分“模型错”和“工具错”；这就是为什么要有 trace、tool status、badcase 和复跑。

---

## 12. 白板画图脚本

面试官说“画一下架构”时，按这个顺序画，不要一上来画全部。

### 第一步：画故障域

```text
Pod A ──→ Service B
            ├── selector / port / targetPort / protocol
            ├── Endpoints / Pod readiness
            ├── DNS
            └── NetworkPolicy
```

说：“我把故障域收窄到这四层，根因枚举成 7 类，每类绑定必需证据。”

### 第二步：画三个 Specialist + 共享 Loop

```text
Incident
  → Coordinator（规则路由）
  → Service Specialist ─┐
  → Backend Specialist ─┼→ Shared AgentLoop → ToolGuard → Tools
  → DNS Specialist ─────┘
  → Verifier → Report（三态）
```

说：“三个 Specialist 共用一套循环，差异只在 spec；工具权限在执行前强制。”

### 第三步：画证据流

```text
ToolResult → Evidence → Finding → SpecialistResult → Handoff → Verdict → Report
```

说：“每次工具调用生成带 provenance 的 Evidence；Finding 必须引用 evidence id；Verifier 按根因→必需证据检查。”

### 第四步：画评测

```text
8 cases × 3 reps × 3 profiles = 72 runs
  → Grader 2.2：diagnosis / team coverage / citation / efficiency
  → 主对比：Enhanced Single vs Full Multi
```

说：“主对比只差是否分解；诊断持平，team coverage 提升；门槛未触发如实报告。”

### 第五步：画边界

```text
已实现：Runtime / Guard / Evidence / Verifier / Eval / Badcase
未实现：真实 K8s / RAG / MCP / 并行 / checkpoint / HITL
```

说：“边界清楚，才知道下一步做什么。”

---

## 13. 反问面试官

1. 你们现在更关注 Agent 的“准确率”还是“可观测 / 可审计”？
2. 你们的工具权限是 prompt 约束还是执行前强制？有没有 red-team？
3. 你们怎么定义 Agent 的成功？有没有组件化指标？
4. 你们的多 Agent 是并行还是串行？handoff 是文本还是共享状态？
5. 你们有没有 badcase 闭环？失败 run 会不会进回归集？
6. 如果要做真实 K8s 诊断，你们更担心权限、数据量还是误报？
7. 团队现在更缺“把 Agent 做稳”的人，还是“把 Agent 做大”的人？

---

## 14. 自检清单（Agent 开发岗）

> FDE 版自检见 §15.11。

- [ ] 30 秒版能不看稿说完。
- [ ] 1 分钟版能说清“诊断持平”而不心虚。
- [ ] 3 分钟版能画出五层架构。
- [ ] 5 分钟版能讲 BC-009 的“现象 → 奇怪 → 定位 → 修复 → 验证”。
- [ ] 能解释 91.7% 的分母（macro 平均，不是 22/24）。
- [ ] 能解释 token -37% 和延迟 +32% 的原因（上下文隔离 / 顺序执行）。
- [ ] 能主动说出五个边界（真实 K8s / RAG / MCP / 并行 / checkpoint）。
- [ ] 被问“多 Agent 有什么用”时，不吹准确率，讲调查完整性。
- [ ] 被问“零越权”时，不吹拦截，讲结构性保证 + attempted=0。
- [ ] 被问“压缩有效吗”时，说 72 runs 触发 0 次，不包装。

---

# 15. FDE / 理想汽车视角（60 秒 + 2 分钟）

> 适用：理想汽车 AI 解决方案实习生（FDE）。面试官不只看你“会不会做 Agent”，更看你能不能把业务问题变成可验证的方案，并且知道它值不值。
> 这一节不改变项目事实，只换叙事重心：从“Runtime 技术细节”换成“场景 → 选型 → 原型 → 评测 → 采用”。
> 汽车研发场景都是**练习假设**，不要说“我访谈过车企工程师”。

## 15.1 FDE 面试官在听什么

| 他在判断 | 你要给什么 | 不要给什么 |
|---|---|---|
| 你会不会选场景 | 为什么这个场景值得做、边界在哪 | “因为 AI 很火” |
| 你会不会拆需求 | 目标 / 流程 / 输入 / 输出 / 约束 / 验收 | 一上来讲架构 |
| 你会不会选方案 | 先排除规则 / 产品 / RAG / Workflow，再解释为什么 Agent | “Multi-Agent 更高级” |
| 你会不会做原型 | 复用 Harness + 业务 Tool + 小评测集 | 从头写 Runtime |
| 你会不会评价值 | 功能 / 质量 / 业务三层指标 | 只报模型分数 |
| 你会不会落地 | 试点、反馈、Badcase、采用 | “上线就有人用” |

## 15.2 60 秒 FDE 版

> 我做了一个 Kubernetes Service 连通性诊断的多 Agent 原型。它更像一次 FDE 小闭环：先收窄场景，把“Pod 访问不了 Service”拆成 Service 配置、后端 Pod、DNS/网络三个可验证的子问题；再用三个 Specialist + 共享 Runtime 做原型；工具全部只读，权限在执行前强制，每次调用留下证据；最后用三态报告和 72 次离线评测验证。
>
> 结果不是“多 Agent 更准”：诊断和单 Agent 持平，团队证据覆盖率从 91.7% 到 100%，引用覆盖率 60.4% 到 76.4%，token 低 37%，延迟高 32%。这段经历让我练的是“场景收窄 → 方案选型 → 原型 → 评测 → Badcase → 迭代”的闭环，而不是堆 Agent。它没有真实用户，也没有生产落地，我不会把它说成企业成果。

**Delivery notes**：

- 开头说“原型 / 小闭环”，不要说“平台 / 系统”；
- 数字只报三个：91.7→100、诊断持平、token -37%；
- 结尾主动说“没有真实用户”，比被追问更好。

## 15.3 2 分钟 FDE 版

> 我分四段讲：业务问题、方案选型、评测、边界。

**业务问题**：

> 假设用户是平台 / on-call 工程师，面对“Pod A 访问不了 Service B”，要逐层 describe、看 Endpoints、看 Pod、看 DNS、看 NetworkPolicy。证据散、耗时长、容易凭经验下结论；LLM 直接诊断又会编证据、越权、上下文失控。我的目标不是“自动修”，而是“证据可追溯 + 结论强度可控”。

**方案选型**：

> 我先判断这是不是 Agent 问题。它不是固定规则，也不是单纯知识检索；它需要根据上一步结果动态选工具，所以是 Agent。但要不要 Multi-Agent？有三个证据域、不同工具权限、上下文可以隔离，所以我拆成三个 Specialist；如果只是一个简单查询，我不会拆。工具全部只读，namespace 限定，执行前过五道门；这是为了安全和可评测，不是为了“看起来工程化”。

**评测**：

> 我做了 8 个案例 × 3 次重复 × 3 个 Profile = 72 次运行。主指标是 diagnosis_success 和 team_evidence_coverage；引用质量单独报告；预注册门槛；manifest 记录 commit / model / prompt hash / dataset hash。结果是诊断 22/24 vs 21/24，按预注册读法持平；team coverage 91.7%→100%；token 低 37%，延迟高 32%。中间抓到 BC-009：5 个 DNS 失败，追查是工具判定顺序 + 适配器解析，修复后 27/27。

**边界**：

> 它只有快照 / fixture，没有真实 K8s adapter、没有真实用户、没有多轮产品形态、没有持久化 Session、没有长期记忆、没有 RAG/MCP。它是一个可复现的领域 Agent 原型和方法验证，不是生产工具。如果放到企业，我会先复用成熟 Harness，重点做业务 Tool、Connector、Workflow、Evaluator 和试点。

## 15.4 业务问题 → 技术方案（面试官最爱追问的链路）

按这个顺序讲，不要跳步：

```text
用户是谁
  → 现在怎么做（流程 / 工具 / 交接）
  → 哪一步最痛（时间 / 错误 / 返工）
  → 什么叫成功（业务指标）
  → 这个场景适不适合 AI（频率 / 数据 / 可验证 / 错误代价）
  → 有没有更简单的方案（规则 / 产品 / RAG / Workflow）
  → 为什么需要 Agent（动态工具选择）
  → 为什么需要 Multi-Agent（多领域 / 权限 / 上下文）
  → 怎么评测（Golden set / 指标 / baseline）
  → 怎么试点（用户 / 埋点 / Badcase）
```

**用 SvcPathfinder 举例**：

| 步骤 | 你的回答 |
|---|---|
| 用户 | 假设是平台 / on-call 工程师 |
| 现在怎么做 | 逐层 kubectl describe、看 Endpoints / Pod / DNS / NetworkPolicy |
| 最痛 | 证据散、耗时长、容易凭经验下结论 |
| 成功 | 诊断正确 + 证据可追溯 + 不乱下结论 |
| 适不适合 AI | 高频、有结构化工具、可验证、错误可复核 |
| 更简单方案 | 规则脚本只能覆盖部分；纯 LLM 不可信；RAG 不解决动态取证 |
| 为什么 Agent | 下一步取决于上一步，需要动态选工具 |
| 为什么 Multi | 三个证据域、工具权限不同、上下文可隔离 |
| 怎么评测 | 72 runs + diagnosis / coverage / citation |
| 怎么试点 | **没有做**；这是项目边界 |

> 最后一行很重要：**不要编试点**。你可以说“如果做试点，我会这样设计”，但不能说“我们试点验证了”。

## 15.5 为什么 Multi-Agent（FDE 版，不吹准确率）

**推荐回答**：

> 我不是因为“Multi-Agent 更准”才拆。实测诊断是持平的：Full Multi 21/24，Enhanced Single 22/24，差 1 个 run，按预注册读法是 ≈。Multi-Agent 的收益是：团队证据覆盖率 91.7%→100%、引用覆盖率 60.4%→76.4%、token 低 37%；代价是延迟 +32%、LLM 调用更多。它适合“多证据域 + 工具权限隔离 + 上下文隔离”的场景，不适合小任务、低延迟场景。

**如果面试官问“那它到底有什么用”**：

> 对业务来说，它的价值是“调查更完整、每个结论有领域归属、权限更小、审计更清楚”；不是“诊断更准”。如果业务只关心准确率，单 Agent 更划算；如果业务关心“有没有漏查、谁得出的结论、能不能审计”，Multi-Agent 才有意义。

## 15.6 技术选型取舍（FDE 版）

| 选择 | 你为什么选 | 你为什么不选更复杂 / 更简单 |
|---|---|---|
| 不用纯规则 | 根因跨四层，规则覆盖不全 | 规则适合确定性强的小场景 |
| 不用纯 RAG | RAG 解决“知识”，不解决“动态取证” | 如果只是查文档，RAG 就够 |
| 不用纯 Workflow | 下一步取决于上一步，步骤不固定 | 如果步骤固定，Workflow 更可控 |
| 用 Agent | 需要动态选工具、多步调查 | 小任务不值得 |
| 用 Multi-Agent | 三个证据域、权限隔离、上下文隔离 | 单领域 / 低延迟不拆 |
| 自研 Runtime | 要精确控制预算、权限、Evidence、Verifier、评测 | 如果只是原型，先用成熟 Harness |
| 不用 CC + Skill | CC 适合文件 / 代码，不提供 K8s 只读工具 / Evidence / 三态报告 | 如果任务是写脚本 / 改配置，CC + Skill 更合适 |

**一句话**：

> “我不是先选 Multi-Agent 再找场景；我是先收窄场景，发现它有三个证据域和权限边界，才用 Multi-Agent。复杂方案不是更高级，能落地、能评测、有人用才是。”

## 15.7 评测与 Badcase（翻译成业务语言）

| 技术指标 | 业务语言 | 面试怎么说 |
|---|---|---|
| `diagnosis_success` | 诊断对不对 | “根因是否正确、状态是否可接受、有没有禁止结论” |
| `team_evidence_coverage` | 该查的证据有没有查 | “不是报告写得多，是 required evidence 有没有被团队拿到” |
| `citation_coverage` | 报告有没有引用证据 | “结论能不能追溯到证据” |
| `evidence_efficiency` | 有没有乱查 | “有效证据调用 / 总调用” |
| token / latency | 成本 / 体验 | “token 低 37%，延迟高 32%” |
| Badcase | 失败样本 | “BC-009：DNS 假阴性，修复后 27/27” |

**业务价值怎么说**：

> “这个项目没有真实用户，所以我没有节省工时 / 采纳率 / 留存数据。我能证明的是评测方法：怎么定义成功、怎么分离指标、怎么把 Badcase 变成回归。业务价值需要试点和埋点，这是我入职后要补的。”

## 15.8 项目边界（FDE 面试必须主动说）

- 个人项目，不是企业落地；
- 只有 Cloud-OpsBench 快照 / fixture，没有真实 K8s adapter；
- 没有真实用户、访谈、试点、采用率、节省工时；
- 没有多轮对话产品形态；
- 没有持久化 Session 恢复、跨任务长期记忆；
- 没有 RAG / MCP / 并行 / checkpoint / HITL；
- 72 runs 压缩 / artifact 触发 0 次；
- Handoff 是文本 relay，下游解析不到上游 evidence id；
- 9 个 badcase，7 个 regression verified，2 个 fixed-only（BC-004 / BC-008）；
- 当前测试 287 passed；Stage 1 时 267；
- 24/24 是 v1.4 pilot，不是 Stage 1。

**一句话**：

> “它是一个可复现的领域 Agent 原型和方法验证，不是生产工具；我不会把 demo 说成落地。”

## 15.9 迁移到真实企业研发场景（不硬类比）

| SvcPathfinder 的做法 | 迁移到研发提效（假设） |
|---|---|
| 收窄故障域 | 先做一个仿真报告初筛场景，不做全研发 |
| 只读工具 + 权限 | 只读仿真平台 / 历史问题库，不写模型 |
| Evidence | 报告段落 / 指标 / 历史问题 ID |
| Verifier | 引用检查、阈值检查、禁止结论 |
| Grader | Golden set + 异常召回 / 引用正确率 |
| Badcase | 误报 / 漏报 / 引用错 |
| 三态报告 | 有结论 / 可能 / 证据不足 |
| 复用 Harness | 不自研 Loop，重点做 Tool / Connector / Workflow / Evaluator |

**面试话术**：

> “我不会把 K8s 和汽车研发硬类比。我练的是‘把开放式问题收窄成可验证任务’的方法：先画流程、找证据、定验收、做小评测；具体业务知识我需要在现场补。”

## 15.10 Agent 开发岗 vs FDE 岗，怎么切换叙事

| 维度 | Agent 开发岗 | FDE 岗 |
|---|---|---|
| 开场 | “我做一个多 Agent Runtime” | “我做了一次 FDE 小闭环：场景收窄 → 原型 → 评测” |
| 重点 | AgentLoop / Guardrails / Context / Verifier | 业务问题 / 选型 / 原型 / 评测 / 采用 |
| 数字 | 72 runs、token、延迟、覆盖率 | 诊断持平、覆盖率、成本；业务价值留白 |
| 失败故事 | BC-009 技术定位 | BC-009 的“现象 → 定位 → 修复 → 回归”方法 |
| 边界 | 真实 K8s / RAG / MCP / 并行 | 没有真实用户 / 试点 / 工时 |
| 结尾 | “Runtime 语义可测” | “方法可迁移，业务经验要现场补” |

> 同一个项目，两种讲法。不要在两场面试里用同一套稿；看岗位调整重心。

## 15.11 FDE 版自检

- [ ] 能用 60 秒讲“场景 → 方案 → 结果 → 边界”。
- [ ] 能用 2 分钟讲“业务问题 → 选型 → 评测 → 边界”。
- [ ] 能解释为什么不是纯规则 / RAG / Workflow。
- [ ] 能解释为什么 Multi-Agent 的收益不是准确率。
- [ ] 能说清“离线分数 ≠ 业务价值”。
- [ ] 能主动说“没有真实用户 / 试点 / 工时”。
- [ ] 能把 SvcPathfinder 的方法迁移到仿真报告 / 文档检查 / 工单分类。
- [ ] 被问“为什么不用 CC + Skill / Pi / DSH”时，不贬低，讲边界。
- [ ] 被问“是不是重复造轮子”时，承认部分重复，讲取舍。
- [ ] 被问“为什么技术背景做 FDE”时，不贬低技术，讲落地。
