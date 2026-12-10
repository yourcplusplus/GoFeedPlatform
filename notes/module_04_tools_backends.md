# Module 04 — 工具与后端：18 个只读诊断工具，两个数据后端

> 源码：`src/svc_pathfinder/tools/`（contracts 202 行、registry 157 行、service 244 行、workload 222 行、network 460 行、backends 584 行）
> 相关：`runtime/guardrails.py`、`runtime/schema.py`
> 测试：`tests/test_tools_service.py`、`tests/test_tools_network.py`、`tests/test_adapter_cloudopsbench.py`、`tests/test_tool_status_unavailable.py`、`tests/test_target_port.py`

---

## 模块作用

### 为什么存在

Agent 的诊断能力，最终落在工具上。工具层要解决四个问题：

1. **模型怎么知道有哪些工具**：`ToolRegistry.schemas()` 暴露 OpenAI function schema；
2. **工具怎么执行**：`DiagnosticTool.run(backend, args)`；
3. **结果怎么变成证据**：`ToolResult` 带 `status / source / timestamp / resource / trust_level`；
4. **数据从哪来**：`DiagnosticBackend` 抽象，Fixture 与 Cloud-OpsBench 快照两个实现。

如果没有这一层，Agent 会直接调 `kubectl`、拼字符串、解析输出；结果是：不可测试、不可替换、不可审计。

### 解决什么问题

| 问题 | 解法 |
|---|---|
| 工具和集群耦合 | `DiagnosticBackend` protocol；工具只读 backend |
| 工具返回字符串，模型随便解释 | `ToolResult` 结构化：status/summary/data/error |
| 失败被当成“没有故障” | `UNAVAILABLE` / `NO_DATA` / `ERROR` 分开 |
| 工具写集群 | `DiagnosticTool.read_only=True`；没有 shell |
| 快照缺能力 | 显式 `UNAVAILABLE` + `unsupported_tools()` |
| 预计算工具算不算作弊 | 三 Profile 对照：Vanilla 用 raw 工具，专业 Profile 用预计算工具；差异被单独度量 |
| 工具输出不可追溯 | `source` / `timestamp` / `resource` / `trust_level` / `artifact_ref` |

---

## 核心代码流程

### 1. 工具契约

`tools/contracts.py`：

```python
class ToolResult(BaseModel):
    status: ToolStatus
    summary: str
    source: str
    timestamp: str | None = None
    resource: ResourceRef | None = None
    trust_level: TrustLevel = TrustLevel.SNAPSHOT
    data: Any | None = None
    error_code: str | None = None
    error_message: str | None = None
    artifact_ref: str | None = None
    artifact_sha256: str | None = None
    contradicts: list[RootCauseCategory] = Field(default_factory=list)

    @property
    def ok(self) -> bool:
        return self.status in (ToolStatus.SUCCESS, ToolStatus.NO_DATA)
```

`DiagnosticTool`：

```python
class DiagnosticTool(ABC):
    name: ClassVar[str]
    description: ClassVar[str]
    args_model: ClassVar[type[ToolArgs]]
    evidence_kind: ClassVar[EvidenceKind]
    timeout_seconds: ClassVar[int] = 5
    read_only: ClassVar[bool] = True

    @abstractmethod
    def run(self, backend: DiagnosticBackend, args: ToolArgs) -> ToolResult:
        """Execute against the backend. Must not raise for expected failures."""
```

四个设计点：

1. **声明式 schema**：`args_model` 是 Pydantic 模型，`model_json_schema()` 直接给 LLM；`extra="forbid"` 拒绝多余字段。
2. **一个工具一个 evidence kind**：`evidence_kind` 决定 Evidence 的类型；Verifier 和 Grader 用它做 required kind 检查。
3. **只读是类属性**：`read_only=True` 默认；Guard 会检查。
4. **失败是值**：`run` 不抛异常，返回 `ToolResult`；`ToolExecutor` 兜底捕获异常。

### 2. ToolStatus 语义

| 状态 | 是否执行 | 是否生成 Evidence | 含义 | 典型场景 |
|---|---|---|---|---|
| `SUCCESS` | ✅ | ✅ | 查询成功，有数据 | 正常返回 |
| `NO_DATA` | ✅ | ✅ | 查询执行了，结果为空 | Endpoints 为空、Pod 不存在、日志为空 |
| `UNAVAILABLE` | ✅（尝试） | ❌ | 后端没有这个能力 | 快照没有 Events / DNS 查询工具 |
| `ERROR` | ✅（尝试） | ❌ | 工具失败 | 解析错误、后端异常 |
| `TIMEOUT` | ✅（尝试） | ❌ | 超时 | 工具超过 5/10s |
| `FORBIDDEN` | ❌ | ❌ | guard 拒绝 | 越权 / 未注册 / 写工具 / namespace |
| `INVALID_ARGUMENTS` | ❌ | ❌ | schema 校验失败 | 少字段 / 多字段 / 类型错 |
| `DUPLICATE_CALL` | ❌ | ❌ | 重复调用 | 同 agent + tool + args |
| `UNKNOWN_TOOL` | ❌ | ❌ | 未注册 | 模型幻觉工具名 |

#### `NO_DATA` vs `UNAVAILABLE`：整个项目最重要的状态区分

- `NO_DATA`：**查询执行了，结果为空**。空本身就是观测。例如 `svc_list_endpoints` 返回 “no addresses” → 这是“Endpoints 为空”的证据，应该进 Evidence，Verifier 可以用它支持 selector mismatch。
- `UNAVAILABLE`：**后端没有这个能力**。例如快照没有 `GetEvents`，`wl_get_events` 返回 `UNAVAILABLE`；这不是“没有事件”，是“我们不知道有没有事件”。它**不生成 Evidence**，否则会把“没查”误读成“没有”。

这个区分是 Stage 1 指标有效性的关键：

- 如果 `UNAVAILABLE` 生成 Evidence，Vanilla 的 DNS required kind 会被“NO_TOOL 占位证据”满足，team coverage 虚高；
- 如果 `NO_DATA` 不生成 Evidence，Endpoints 为空就无法作为证据，selector mismatch 反而查不出来。

### 3. 18 个工具

#### Service 配置族（6）

| 工具 | 参数 | 返回 | Evidence kind | Trust |
|---|---|---|---|---|
| `svc_get_service` | namespace, name | selector / ports / type / clusterIP | service_config | authoritative |
| `svc_list_endpoints` | namespace, service | addresses / ready / total | endpoint_state | authoritative |
| `svc_match_selector` | namespace, service | matched pods / unmatched reason / pod labels | service_config | derived |
| `svc_get_app_yaml` | namespace, name | Deployment + Service YAML | service_config | authoritative |
| `svc_get_service_dependencies` | namespace, service | upstream / downstream | topology | derived |
| `svc_list_pods` | namespace, label_selector | Pod 名称 + labels | pod_state | authoritative |

#### Backend workload 族（5）

| 工具 | 参数 | 返回 | Evidence kind | Trust |
|---|---|---|---|---|
| `wl_list_pods` | namespace, label_selector | phase / ready / restarts / labels | pod_state | authoritative |
| `wl_get_pod` | namespace, name | phase / conditions / containerStatuses / ports | pod_state | authoritative |
| `wl_check_readiness` | namespace, name | ready / failing probe / conditions | pod_state | derived |
| `wl_get_events` | namespace, kind, name | events；无能力时 `UNAVAILABLE` | event | authoritative |
| `wl_get_logs` | namespace, pod, container, tail_lines | 日志 | log | **untrusted** |

#### DNS / Network 族（7）

| 工具 | 参数 | 返回 | Evidence kind | Trust |
|---|---|---|---|---|
| `net_dns_lookup` | namespace, from_pod, host | RESOLVED / NXDOMAIN / SERVFAIL / TIMEOUT；无能力时 `UNAVAILABLE` | dns | derived |
| `net_get_dns_config` | namespace, name | dnsPolicy / dnsConfig | dns | authoritative |
| `net_get_dns_logs` | namespace, query_name | DNS 错误日志 | log | **untrusted** |
| `net_assess_dns` | namespace, workload, host, port, from_pod | DNS_MISCONFIGURED / SUSPECT / UNLIKELY / NO_DNS_FAULT / UNAVAILABLE | dns | derived |
| `net_check_tcp` | namespace, from_pod, host, port | connected / failed / timeout / refused | connectivity | derived |
| `net_get_network_policies` | namespace, pod_selector | NetworkPolicy 列表 | network_policy | authoritative |
| `net_evaluate_policy` | namespace, backend_pod, source_pod, port, protocol | ALLOW / DENY / NO_POLICY | network_policy | derived |

> 工具总数是 18：6 + 5 + 7 = 18。DNS Agent 的 allowlist 有 8 个，因为它额外拿到 `svc_get_service_dependencies`（topology）；Service Agent 有 6 个；Backend 有 5 个。

### 4. 三个预计算工具

#### 4.1 `svc_match_selector`

```python
svc = backend.get_service(args.namespace, args.service)
pods = backend.list_pods(args.namespace)
selector = (svc or {}).get("selector") or {}
matched = [p for p in pods if selector_matches(selector, p.get("labels", {}))]
```

- `selector_matches`：`all(labels.get(k) == v for k, v in selector.items())`；空 selector 返回 False（K8s 里空 selector 的 Service 通常没有 Endpoints，这里明确当作“没匹配”）。
- 返回 `matched_pods / pod_count / unmatched_reason / pod_labels`，其中 `pod_labels` 是全 namespace 的 Pod 标签，方便模型对比。
- 它是**确定性**的：同样的 service + pods，结果一样；不依赖 LLM。
- 它把“selector 是否匹配”这个推理从模型转移到了代码；这是“专业工具”的一部分。

#### 4.2 `net_assess_dns`

这是 BC-009 的核心。逻辑（`network.py::NetAssessDns.run`）：

```python
cfg = backend.get_dns_config(namespace, workload)
tcp = backend.check_tcp(namespace, from_pod, host, port)
dns_policy = cfg.get("dnsPolicy")
nameservers = (cfg.get("dnsConfig") or {}).get("nameservers") or []
tcp_result = str(tcp.get("result", "NO_DATA"))
text = "\n".join(part for part in (
    backend.get_dns_logs(namespace, host),
    backend.get_dns_logs(namespace, workload),
) if part).lower()
markers = [m for m in _RESOLUTION_MARKERS if m in text]
override = dns_policy == "None" or bool(nameservers)
tcp_failed = tcp_result in {"failed", "timeout", "refused"}
tcp_observed = tcp_result in {"connected", "failed", "timeout", "refused"}
```

判定顺序：

1. `markers and override` → `DNS_MISCONFIGURED`：日志有解析失败 + dnsPolicy=None / 自定义 nameserver，强证据。
2. `markers`（无 override）→ `DNS_SUSPECT`：日志有解析失败，但没有明确 DNS 覆盖；可能是上游 DNS 问题。
3. `not tcp_observed` → `UNAVAILABLE`：没有 TCP 观测，也没有解析证据；不能读成“无 DNS 故障”。
4. `tcp_failed and override` → `DNS_SUSPECT`：有覆盖 + TCP 失败，但日志没 marker；可能是 DNS，也可能不是。
5. `tcp_failed`（无 override）→ `DNS_UNLIKELY`：无覆盖 + TCP 失败，更可能是 Service/port/protocol 或 NetworkPolicy。
6. 否则 → `NO_DNS_FAULT`：TCP 成功且无 override。

BC-009 修复前的问题：

- 只在“有 override 且 TCP 失败”时才读解析日志；如果 TCP 结果是 `unknown` / `NO_DATA`，直接走 `NO_DNS_FAULT`，把 DNS 假阴性；
- 适配器不把 Pod 名解析到 workload，导致 `dnsPolicy` 和错误日志查不到；
- 适配器把 `Connection Succeeded` 解析成 `unknown`，因为只匹配 `success/connected`，没有匹配 `succeed` 的变形。

修复后（`fd64c59`）：

- 证据优先：只要日志有 marker，就先按 marker + override 判定，不管 TCP 是否失败；
- `not tcp_observed` → `UNAVAILABLE`，不读成“无 DNS 故障”；
- `_workload_name` 把 pod 名（`demo-abc-1`）解析到 deployment（`demo`）；
- `check_tcp` 把 `Connection Succeeded` 解析成 `connected`。

结果：27 个 DNS run 从 22/27 → 27/27，18 次 `net_assess_dns` 全部返回 `DNS_MISCONFIGURED`。

> 面试点：为什么这是“工具缺陷”而不是“架构差异”？因为这 5 个失败全部是 DNS 案例上的 `ENDPOINTS_NOT_READY`（禁止结论），而 Vanilla 用 raw 工具 9/9 全对；修复后两个专业 Profile 都 27/27。架构没变，工具变了，失败消失。

#### 4.3 `net_evaluate_policy`

`evaluate_ingress`（`network.py:51`）：

```python
selecting = [p for p in policies if _labels_match(p.get("podSelector"), backend_pod_labels)]
if not selecting:
    return PolicyDecision("NO_POLICY", ...)

ingress_policies = [p for p in selecting if "Ingress" in (p.get("policyTypes") or ["Ingress"])]
if not ingress_policies:
    return PolicyDecision("NO_POLICY", ...)

for policy in ingress_policies:
    rules = policy.get("ingress")
    if not rules:
        return PolicyDecision("DENY", policy.get("name"), None, "empty ingress list")
    for idx, rule in enumerate(rules):
        if _rule_allows(rule, ...):
            return PolicyDecision("ALLOW", policy.get("name"), idx, ...)
return PolicyDecision("DENY", first.get("name"), None, "no rule allows the source")
```

关键语义：

- 空 `podSelector` 匹配 namespace 内所有 Pod（K8s 语义）；
- `policyTypes` 缺省是 `["Ingress"]`；
- `ingress: []`（空列表）→ DENY all；
- 没有 `from` → 允许所有来源（受 ports 约束）；
- `ports: []` → 所有端口；
- `from` 里的 `podSelector` / `namespaceSelector` 组合要分别匹配；
- 返回 `matched_policy / matched_rule_index / reason`，可审计。

快照后端没有 NetworkPolicy 对象，`get_network_policies` 返回 `[]`，所以 `net_evaluate_policy` 总是 `NO_POLICY`。这是快照限制，不是工具错误；`netpol_deny` fixture 用 `FixtureBackend` 覆盖。

### 5. 后端抽象

```python
@runtime_checkable
class DiagnosticBackend(Protocol):
    source: str
    timestamp: str | None
    def get_service(...) -> dict: ...
    def list_endpoints(...) -> dict: ...
    def list_pods(...) -> list[dict]: ...
    def get_pod(...) -> dict: ...
    def get_events(...) -> list[dict] | None: ...
    def get_logs(...) -> str: ...
    def get_app_yaml(...) -> str: ...
    def get_service_dependencies(...) -> dict: ...
    def get_dns_config(...) -> dict: ...
    def get_dns_logs(...) -> str: ...
    def namespace_labels(...) -> dict: ...
    def dns_lookup(...) -> dict: ...
    def check_tcp(...) -> dict: ...
    def get_network_policies(...) -> list[dict]: ...
```

为什么用 `Protocol` 而不是 ABC？

- 工具只关心“有没有这些方法”，不关心继承；
- 测试可以用简单对象 mock；
- 新增后端不需要改工具；
- `runtime_checkable` 允许 `isinstance` 检查（虽然项目里没怎么用）。

### 6. FixtureBackend

`FixtureBackend` 加载一个目录的 `objects.json`：

```json
{
  "case_id": "selector_mismatch",
  "services": {"payments": {"selector": {"app": "payments"}, "ports": [...]}},
  "pods": {"payments-abc": {"labels": {"app": "payments-v2"}, "ready": false}},
  "endpoints": {"payments": {"addresses": []}},
  "events": [...],
  "logs": {"payments-abc": "..."},
  "dns_config": {...},
  "dns": [...],
  "connectivity": [...],
  "networkpolicies": [...]
}
```

特点：

- 它是**对象图**，不是“预录的工具字符串”；`svc_match_selector` / `net_evaluate_policy` 会真的在这些对象上运行；
- 适合单测和对抗 fixture（`netpol_deny`、`backend_not_ready`、`evidence_missing`、`evidence_conflict`、`tool_failure`、`no_fault`）；
- 数据量小，测试快；
- 缺点：不是真实 K8s 输出，不能证明适配器解析正确。

### 7. CloudOpsBenchBackend

`CloudOpsBenchBackend` 加载一个 case 目录的 `tool_cache.json`，把工具调用映射到快照 key。

#### 7.1 索引

```python
raw = json.loads((self.dir / "tool_cache.json").read_text())
for key, value in raw.items():
    if ":" not in key:
        continue
    tool, args = key.split(":", 1)
    self._index[(tool, _canonical_args(args))] = value
```

- key 形如 `GetResources:{"namespace":"boutique","resource_type":"services","name":"cartservice"}`；
- `_canonical_args` 用 `json.dumps(sort_keys=True)` 规范化，避免 key 顺序不同；
- `_lookup(tool, args)` 精确匹配。

#### 7.2 `_resources` 的别名与回退

```python
aliases = {
    "service": ["services", "service", "svc"],
    "pod": ["pods", "pod", "po"],
    "endpoint": ["endpoints", "endpoint", "ep"],
    ...
}
```

先试 `GetResources` 带 flags，再试不带 flags（有些 cache 省略 false flags），再试 `DescribeResource`。这是为了适配 Cloud-OpsBench 不同案例的缓存格式差异。

#### 7.3 `get_service`

优先从 `GetAppYAML` 解析 Service doc：

```python
for doc in self._app_docs(name):
    if doc.get("kind") == "Service" and doc["metadata"]["name"] == name:
        ports = [{"name":..., "port":..., "targetPort":..., "protocol":...}]
        return {...}
```

如果 YAML 没有，fallback 到 `_resources("services", ...)`；如果是字符串（describe 输出），返回空 selector/ports + raw。这是一个“尽力而为”的适配器：它不保证所有字段都有，但保证不崩。

#### 7.4 `list_endpoints`

优先 `DescribeResource` 的 endpoints 输出；如果包含 `Subsets:`，解析：

```python
ready_block = re.search(r"Addresses:\s*(.+)", raw)
not_ready_block = re.search(r"NotReadyAddresses:\s*(.+)", raw)
port_matches = re.findall(r"^\s+\S+\s+(\d+)\s+(TCP|UDP)\s*$", raw, re.MULTILINE)
```

否则按 `kubectl get endpoints` 表格解析 `IP:PORT`。这能区分 ready / not ready，是 selector mismatch 和 endpoints not ready 的关键。

#### 7.5 `_pods_from_table`

用正则解析：

```text
NAME  READY  STATUS  RESTARTS  AGE  LABELS
```

`ready_text.split("/")[0] == ready_text.split("/")[-1] and ready_text != "0/0"`：`1/1` ready，`0/1` not ready，`0/0` 不算 ready。

#### 7.6 `get_pod`

优先 `DescribeResource` 的 Pod 输出，解析：

- `Labels:`（支持多行续行）；
- `Status:`;
- `Ready: True/False`;
- `Restart Count:`;
- `Port: 8080/TCP`;
- `Readiness probe failed` → `failing_probe="Readiness"`；
- `conditions` 返回空列表（describe 输出没有结构化 conditions）。

如果 describe 没有，fallback 到 `_pods_from_table`，只返回 name/phase/ready/restarts/labels。

#### 7.7 `get_events`

```python
def get_events(...):
    return None
```

注释写得很清楚：

> The snapshot has no Events output, so "no events" cannot be told apart from "not collected": report the capability as unavailable.

这是 `UNAVAILABLE` 语义的典型例子。`wl_get_events` 看到 `None`，返回 `UNAVAILABLE`，不生成 Evidence。Stage 1 的 Events required kind 因此不可达；但案例的 required kinds 没有 event，所以不影响。

#### 7.8 `get_logs`

```python
service = _pod_service_name(pod)   # 去掉 pod 后缀，得到 service/workload 名
raw = self._lookup("GetErrorLogs", {"namespace": namespace, "service_name": service})
if raw is None:
    raw = self._lookup("GetRecentLogs", ...)
```

`_POD_SUFFIX_RE = r"^(?P<svc>.+)-[a-z0-9]+-[a-z0-9]+$"`：`ts-basic-service-76b4574cb-ttvb6` → `ts-basic-service`。这是为了匹配快照的 `service_name` key。

#### 7.9 `get_dns_config`

```python
for doc in self._app_docs(self._workload_name(name)):
    spec = doc["spec"]["template"]["spec"]
    if "dnsPolicy" in spec or "dnsConfig" in spec:
        return {"dnsPolicy": spec["dnsPolicy"], "dnsConfig": spec.get("dnsConfig") or {}}
```

`_workload_name`：

```python
if self._app_docs(name): return name
parts = name.rsplit("-", 2)
if len(parts) == 3 and self._app_docs(parts[0]): return parts[0]
return name
```

这是 BC-009 的修复之一：Agent 有时传 Pod 名，快照的 YAML 是按 Deployment 名存的；不解析就查不到 dnsPolicy。

#### 7.10 `dns_lookup`

```python
return {"result": "NO_TOOL", "note": "Cloud-OpsBench snapshot has no DNS query tool; use dnsConfig + connectivity + logs"}
```

`NetDnsLookup` 看到 `NO_TOOL` / `NO_DATA` → `UNAVAILABLE`，不生成 Evidence。

#### 7.11 `check_tcp`

```python
raw = self._lookup("CheckServiceConnectivity", {"namespace":..., "service_name":..., "port":...})
lowered = raw.lower()
connected = "success" in lowered or "succeed" in lowered or "connected" in lowered
if "connection failed" in lowered or ("failed" in lowered and not connected):
    result = "failed"
elif connected:
    result = "connected"
else:
    result = "unknown"
```

这里有一个微妙的优先级：如果文本同时包含 `failed` 和 `connected`（比如 “connection failed, retry connected”），`connected` 优先。这是为了解析 “Connection Succeeded” 的变形；但也可能误判。BC-009 修复了 `succeed`；更稳健的做法是解析明确的状态字段，而不是关键词。

#### 7.12 快照限制清单

| 限制 | 后果 | 处理 |
|---|---|---|
| 没有 `GetEvents` | `wl_get_events` → `UNAVAILABLE`，不生成 Evidence | 不把 event 放进 required kinds |
| 没有 DNS 查询工具 | `net_dns_lookup` → `UNAVAILABLE` | 用 `net_get_dns_config` + `net_assess_dns` |
| 没有 NetworkPolicy 对象 | `net_evaluate_policy` → `NO_POLICY` | `netpol_deny` fixture 覆盖 |
| `namespace_labels` 为空 | `namespaceSelector` 无法真正匹配 | 当前案例不依赖 |
| describe 输出无结构化 conditions | `conditions=[]` | `failing_probe` 从文本解析 |
| 日志按 service 名聚合，不是 container | 可能混多个 Pod | `_pod_service_name` 归一化 |

> 面试点：这些限制不是“隐藏的坑”，而是写在 `docs/ARCHITECTURE.md` / `DELIVERY.md` 里的已知缺口。面试时主动说“快照后端没有 Events / DNS 查询 / NetworkPolicy，所以这些证据在 pilot 上不可达；我们用 fixture 覆盖 netpol，用 dnsConfig+TCP+日志覆盖 DNS”，会显得很稳。

---

## 设计思想

### 1. 工具是“证据生产者”，不是“函数集合”

普通 Agent 的工具返回一个字符串；模型自己解释。这个项目的工具返回 `ToolResult`，Runtime 把它变成 `Evidence`，Finding 必须引用 evidence id。工具的输出不是“给模型看的文本”，而是“可审计的观测”。

### 2. 能力缺失必须显式

`UNAVAILABLE` 是一个独立状态，不是 `ERROR`，也不是 `NO_DATA`。它告诉 Runtime：“这次没有观测，不要把它当成否定证据。”这比“返回空字符串”安全得多。

### 3. 确定性工具不是作弊，是“把推理下沉”

`svc_match_selector` / `net_assess_dns` / `net_evaluate_policy` 把 selector 匹配、DNS 判定、policy 判定从 LLM 转移到代码。好处：结果稳定、可测试、可解释。坏处：如果工具逻辑错，模型会被带偏（BC-009 就是这样）。

为了公平评测，Vanilla 用 raw 工具（不含这三个），专业 Profile 用预计算工具；这样“工具预计算”和“Agent 架构”的差异可以分开看（虽然 Vanilla vs Full 仍然同时差工具和架构，所以 Vanilla 只作地板，不作主对比）。

### 4. 后端可替换，但能力要声明

`DiagnosticBackend` 是 Protocol；工具不知道数据来自 fixture 还是快照。快照后端有 `unsupported_tools()`，Stage 1 的 reachability 预检用它判断“这个 Profile 在这个后端上能不能产出 required kind”。如果某个 required kind 不可达，Profile 的 team coverage 上限就低于门槛，runner 拒绝开跑。

### 5. 只读是结构性的

- 没有 shell 工具；
- 没有 `kubectl apply/delete`；
- 没有 K8s 写 API；
- `DiagnosticTool.read_only=True`；
- Guard 检查 `read_only`；
- 所有后端方法都是 `get/list/describe`。

这不是“靠 prompt 让模型别写”，是“根本没有写的能力”。

### 6. 还有什么替代方案

| 方案 | 优点 | 缺点 | 适用 |
|---|---|---|---|
| 本地 Python 工具（本项目） | 简单、快、可测 | 与 Agent 同进程；工具扩展要改代码 | 单机、固定工具集 |
| MCP server | 标准协议；跨语言；可复用 | 进程/网络边界；鉴权；延迟 | 多工具、多团队 |
| kubectl wrapper | 快速接真实集群 | 输出解析脆弱；权限难控；注入风险 | 原型 |
| Kubernetes client-go / Python client | 结构化 API；类型安全 | 需要集群凭据；写操作要额外限制 | 生产 |
| Prometheus / Loki 查询 | 指标/日志强 | 需要部署；与 K8s 对象关系弱 | 可观测性平台 |
| eBPF / 服务网格遥测 | 网络层真相 | 部署复杂；权限高 | 深度网络诊断 |

---

## 如果重构

### 1. 真实 K8s 适配器

实现 `KubernetesBackend`：

- `get_service` → `CoreV1Api.read_namespaced_service`；
- `list_endpoints` → `DiscoveryV1Api.list_namespaced_endpoint_slice`；
- `list_pods` → `CoreV1Api.list_namespaced_pod`；
- `get_events` → `CoreV1Api.list_namespaced_event`；
- `get_logs` → `read_namespaced_pod_log`；
- `get_network_policies` → `NetworkingV1Api.list_namespaced_network_policy`；
- `dns_lookup` / `check_tcp` → 需要 pod exec 或临时 probe Pod；这是“写”操作（创建 Pod / exec），必须单独授权，不能放进只读工具。

关键：**RBAC 只读**（get/list/watch），namespace 限定；禁止 create/update/delete；审计。

### 2. MCP 化

把每个工具包成 MCP server：

```text
svc-pathfinder-mcp
  tools: svc_get_service, svc_list_endpoints, ...
  resources: k8s://namespace/service
```

好处：工具可以独立部署、复用、跨语言；坏处：需要处理鉴权、租户、超时、进程边界。Guard 仍然在 Agent 侧，或者在 MCP gateway 侧做。

### 3. 工具 schema 版本化

当前工具 schema 是代码里的 Pydantic 模型。可以加 `schema_version`，写入 manifest；模型 prompt 里带版本；评测时对比版本差异。否则改一个字段就可能让历史结果不可比。

### 4. 工具级缓存

同一个 case 里，多个 Agent 可能查同一个 Service / Pod；可以加 per-run cache：

```python
cache[(tool, canonical_args)] = ToolResult
```

好处：减少重复调用；坏处：Evidence id 复用、权限（不同 Agent 能不能共享缓存）。当前用 `RepeatedCallGuard` 只挡同 Agent 的完全重复。

### 5. 输出解析结构化

快照适配器大量用正则解析 describe / table 输出；这是脆弱的。可以：

- 优先用 `GetResources` 的结构化 JSON；
- 如果没有，写一个独立的 parser 层，带 fixture 测试；
- 解析失败返回 `ERROR`，不要猜。

### 6. 工具观测

每个工具记录 latency / error rate / timeout rate；超过阈值熔断。当前 trace 有 `latency_ms`，但没有聚合。

---

## 面试考点

### 基础

1. 18 个工具怎么分类？每类的 evidence kind 是什么？
2. `ToolResult` 有哪些字段？为什么需要 `source / timestamp / resource / trust_level`？
3. `SUCCESS` / `NO_DATA` / `UNAVAILABLE` / `ERROR` 的区别？
4. 为什么 `NO_DATA` 生成 Evidence，`UNAVAILABLE` 不生成？
5. `DiagnosticTool` 的 `read_only` 怎么用？
6. `ToolRegistry` 的 raw / professional 工具集有什么区别？
7. 三个预计算工具分别做什么？
8. `net_assess_dns` 的判定顺序是什么？

### 进阶

9. `svc_match_selector` 的空 selector 为什么返回不匹配？
10. `net_evaluate_policy` 的空 `ingress: []` 为什么是 DENY？
11. `CloudOpsBenchBackend` 怎么处理 FQDN？
12. `_workload_name` 解决什么问题？
13. `check_tcp` 怎么解析 `Connection Succeeded`？
14. 快照后端缺哪些能力？分别怎么处理？
15. 为什么 `wl_get_events` 返回 `UNAVAILABLE` 而不是 `NO_DATA`？
16. BC-009 的根因是什么？修复了哪三处？

### 架构

17. 如果要接真实 K8s，哪些工具需要“写”权限？
18. 如果要做 MCP，guardrail 放在哪？
19. 如果要做多集群，backend 怎么设计？
20. 如果工具输出是 100 MB，怎么处理？
21. 如果工具 schema 改了，历史评测怎么办？
22. 如果快照和真实集群行为不一致，怎么测？

---

## 高频追问

### 追问 1：“为什么工具要返回 Evidence，而不是直接返回字符串？”

**回答**：因为报告需要可审计。字符串只能让模型“看”，不能让人追溯“这句话基于哪次观测”。Evidence 有 id、kind、source、resource、timestamp、trust_level；Finding 必须引用 id；Verifier 检查 required kind；Grader 检查 citation。字符串做不到这些。代价是工具实现更重，要填元数据；但这是垂域诊断的必要成本。

**再追问**：“那工具直接返回结论不是更快吗？”

**回答**：可以，但结论会失去证据链。`svc_match_selector` 确实返回了一个“匹配/不匹配”的结论，但它仍然以 Evidence 形式返回，带 matched pods / pod_labels / unmatched_reason，模型可以引用，Verifier 可以检查。结论和证据不是对立的：结论是 summary，证据是 data + provenance。

### 追问 2：“UNAVAILABLE 和 NO_DATA 为什么不能合并？”

**回答**：合并会把“没查”误读成“没有”。比如快照没有 Events 能力，`wl_get_events` 如果返回 `NO_DATA`，模型会以为“这个 Pod 没有事件”，从而排除事件相关根因；实际上我们根本没查。DNS 也一样：快照没有 DNS 查询工具，`net_dns_lookup` 如果返回 `NO_DATA`，模型会以为“解析成功但为空”，而不是“没有这个工具”。所以 `UNAVAILABLE` 必须独立，且不生成 Evidence。

**再追问**：“那怎么区分‘查询成功但为空’和‘工具没能力’？”

**回答**：由后端决定。`get_events` 返回 `None` 表示“后端不能读 Events”，返回 `[]` 表示“读了，没有事件”。`dns_lookup` 返回 `NO_TOOL` 表示没能力；返回 `NXDOMAIN` 表示查了，失败。工具把这些映射到 `UNAVAILABLE` / `NO_DATA`。

### 追问 3：“预计算工具算不算把答案喂给模型？”

**回答**：算“把一部分确定性推理下沉到工具”，但不是喂答案。`svc_match_selector` 只回答“selector 匹配哪些 Pod”，不回答“根因是什么”；`net_assess_dns` 只回答“DNS 配置/连通性/日志支持哪种 DNS 判定”，不直接写报告；`net_evaluate_policy` 只回答“policy 允许/拒绝”，不写根因。模型仍然要选择工具、组合证据、写 finding。为了公平评测，Vanilla 用 raw 工具，看不到这三个预计算工具；专业 Profile 用它们。这样“工具能力”和“Agent 架构”的差异可以分开讨论。

**再追问**：“那 Full Multi 的 100% 覆盖率是不是工具带来的？”

**回答**：部分是。Full Multi 用专业工具，Vanilla 用 raw 工具；所以 Vanilla vs Full 同时差工具和架构。主对比是 Enhanced Single vs Full Multi，两者工具相同，只差是否分解；在这个对比里，覆盖率 0.917 → 1.000 是分解带来的。这个实验设计就是为了避免把工具优势误算成架构优势。

### 追问 4：“快照适配器是不是过拟合了这 8 个案例？”

**回答**：有过拟合风险。适配器大量用正则解析 describe / table 输出，很多规则是为了这 8 个案例的输出格式写的；换一批案例可能解析失败。缓解是：解析失败返回 `ERROR` 或 `NO_DATA`，不猜；Stage 1 用冻结案例和 manifest hash；真实 K8s 适配器是另一套代码。但“适配器在 8 个案例上正确”不等于“适配器通用”，这个边界要如实说。

**再追问**：“怎么证明适配器不是靠 ground truth 作弊？”

**回答**：适配器只读 `tool_cache.json` / `k8s_states.json`，不读 case manifest 的 root cause / required evidence；Agent 也看不到 label。Grader 读 label，但它在 Agent 运行之后。Stage 1 的 runner 有 preflight，检查 case manifest hash；但适配器本身确实知道案例目录结构。更强的隔离是把适配器做成独立进程，只暴露 `DiagnosticBackend` 接口；当前没有做。

### 追问 5：“BC-009 到底修了什么？”

**回答**：三处。第一，`net_assess_dns` 的判定顺序：原来只在“有 DNS override 且 TCP 失败”时才读解析失败日志；修复后先看日志 marker，有 marker + override 就 `DNS_MISCONFIGURED`，不管 TCP 结果。第二，`not tcp_observed` 返回 `UNAVAILABLE`，不再读成 `NO_DNS_FAULT`。第三，适配器：`_workload_name` 把 Pod 名解析到 Deployment，`check_tcp` 把 `Connection Succeeded` 解析成 `connected`。修复后 27 个 DNS run 从 22/27 → 27/27。

**再追问**：“怎么确定不是模型偶然变好？”

**回答**：因为修复前后是同一批 (case, rep, profile) 组合，模型、prompt、预算都没变；修复只改工具和适配器。修复后 18 次 `net_assess_dns` 全部返回 `DNS_MISCONFIGURED`，不是模型换了解释。而且 Vanilla 在修复前就 9/9 全对，说明 raw 工具路径没问题；问题在专业工具的判定逻辑。

### 追问 6：“如果工具超时，模型会看到什么？”

**回答**：`ToolExecutor` 捕获 `TimeoutError`，返回 `ToolResult(status=TIMEOUT, error_code="TIMEOUT", summary="... timed out after Ns")`；不生成 Evidence。Loop 把 tool message 追加到 history，模型看到 `{"status": "TIMEOUT", "error": "..."}`，可以换工具或继续。`ToolCallRecord.retry_count` 记录重试次数；如果重试后成功，模型看到成功结果；如果仍失败，看到 TIMEOUT。

**再追问**：“超时会不会让 loop 崩？”

**回答**：不会。`_run_with_timeout` 捕获 `TimeoutError` 和所有异常，返回结构化 `ToolResult`；loop 继续。唯一的风险是线程还在跑（前面说过），但工具只读，没有副作用。

### 追问 7：“如果我要加一个 `get_ingress` 工具，要改什么？”

**回答**：五步。第一，在 `contracts.py` 加 `GetIngressArgs`；第二，在 `tools/` 加 `IngressGet` 类，声明 `name / description / args_model / evidence_kind`；第三，在 `registry.py` 的 `_all_tools()` 注册，并决定哪些 Agent 的 allowlist 包含它；第四，在 `DiagnosticBackend` protocol 加 `get_ingress`，两个后端实现；第五，在 `verifier.py` 的 `REQUIRED_EVIDENCE` 里，如果某个根因需要 ingress 证据，加进去。如果只是新增证据类型，还要在 `EvidenceKind` 加枚举。测试要覆盖：schema、guard、backend 解析、evidence 生成。

**再追问**：“如果这个工具是写操作呢？”

**回答**：不能放进当前工具集。`DiagnosticTool.read_only=True` 是默认，写工具要显式 `False`，Guard 会拒绝；而且项目没有写权限的 backend 方法。要加写工具，必须新开一个“修复”Agent / 工具集，加 human-in-the-loop 审批、幂等键、审计、回滚；这是另一个产品边界，不是当前项目。

---

## 标准回答（面试级，约 60 秒）

> 工具有 18 个，分三族：Service 配置 6 个、Backend workload 5 个、DNS/Network 7 个。每个工具声明 Pydantic 参数 schema、一个 evidence kind、timeout、read_only；返回 `ToolResult`，带 status、summary、data、source、timestamp、resource、trust_level。Runtime 把 `SUCCESS` / `NO_DATA` 变成 Evidence，`UNAVAILABLE` / `ERROR` / `TIMEOUT` 不生成。
>
> 最关键的状态区分是 `NO_DATA` vs `UNAVAILABLE`：前者是“查了，结果为空”，空也是证据；后者是“后端没这个能力”，不能当否定证据。快照后端没有 Events、DNS 查询、NetworkPolicy，所以这三个能力显式 `UNAVAILABLE`，Stage 1 的 required kinds 也避开了它们。
>
> 三个工具是确定性的：selector 匹配、DNS 判定、NetworkPolicy 判定。它们把一部分推理下沉到代码，减少模型随机性；为了公平评测，Vanilla 用 raw 工具，看不到它们。BC-009 就是 `net_assess_dns` 的判定顺序 + 适配器 pod→workload + `Connection Succeeded` 解析三处缺陷，修复后 27 个 DNS run 从 22/27 到 27/27。这个 bug 说明：工具预计算不是“更准”，只是“更可控”；工具错的时候，模型会被带偏。

---

## 代码地图

| 内容 | 位置 |
|---|---|
| `ToolResult` | `tools/contracts.py:23` |
| `DiagnosticBackend` | `tools/contracts.py:44` |
| `ToolArgs` | `tools/contracts.py:72` |
| `DiagnosticTool` | `tools/contracts.py:174` |
| `ToolRegistry` | `tools/registry.py:47` |
| `build_registry` | `tools/registry.py:135` |
| `SvcMatchSelector` | `tools/service.py:111` |
| `SvcGetService` | `tools/service.py:51` |
| `WlGetEvents` | `tools/workload.py:137` |
| `WlGetLogs` | `tools/workload.py:181` |
| `NetAssessDns` | `tools/network.py:205` |
| `NetEvaluatePolicy` | `tools/network.py:400` |
| `evaluate_ingress` | `tools/network.py:51` |
| `FixtureBackend` | `tools/backends/fixture.py:25` |
| `CloudOpsBenchBackend` | `tools/backends/cloudopsbench.py:46` |
| `_workload_name` | `tools/backends/cloudopsbench.py:330` |
| `check_tcp` | `tools/backends/cloudopsbench.py:370` |

## 相关测试

| 测试 | 验证什么 |
|---|---|
| `tests/test_tools_service.py` | Service 工具 / selector |
| `tests/test_tools_network.py` | DNS / TCP / policy / BC-009 |
| `tests/test_adapter_cloudopsbench.py` | 快照解析 / FQDN |
| `tests/test_tool_status_unavailable.py` | UNAVAILABLE 不生成 Evidence |
| `tests/test_target_port.py` | target_port 传递 / DNS prompt |
| `tests/test_orchestrator.py` | netpol fixture / 证据不足 |
| `tests/test_fixture_grader.py` | 6 个 fixture |

---

## 一句话记忆

**工具不是“给模型看的字符串”，而是“带 provenance 的证据生产器”；`UNAVAILABLE` 不生成证据，是整套指标有效性的地基。**
