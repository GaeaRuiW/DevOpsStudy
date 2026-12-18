# Kubernetes 生产排障手册

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [09 Kubernetes 存储与集群运维](../../CATALOG.md#unit-09) · 第 10 课

> **学习目标**　从 Pod 状态、事件和日志中找出下一项检查。

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 全景图](#s01)
- [02 · 排障总原则：先分层，再定位](#s02)
- [03 · Pod 常见故障排查](#s03)
- [04 · 网络故障排查](#s04)
- [05 · Node NotReady 排查](#s05)
- [06 · 控制面故障排查](#s06)
- [07 · CNI 网络故障](#s07)
- [08 · 存储故障排查](#s08)
- [09 · 知识地图](#s09)

</details>

> **延伸阅读**　[Linux网络与系统排障](../操作系统/Linux网络与系统排障.md) · [IncidentResponse与RCA](../可观测性/IncidentResponse与RCA.md) · [CNI底层原理](../网络/CNI底层原理.md) · [Kube-APIServer 与 etcd](Kube-APIServer%20与%20etcd.md) · [Service 与 Endpoints](Service%20与%20Endpoints.md)

---

<a id="s01"></a>

## 01 · 全景图

### 排障决策树

```mermaid
flowchart TD
    START["⚠️ K8s 故障报警"] --> LAYER{"故障分层判断"}

    LAYER -->|"Pod 异常"| POD{"Pod Status?"}
    LAYER -->|"访问不通"| NET{"网络层排查"}
    LAYER -->|"节点异常"| NODE["Node NotReady"]
    LAYER -->|"控制面异常"| CP["控制面排查"]
    LAYER -->|"存储异常"| STOR["存储排查"]

    POD -->|Pending| P1["调度失败 / PVC 未绑定"]
    POD -->|CrashLoopBackOff| P2["应用崩溃 / 配置错误"]
    POD -->|ImagePullBackOff| P3["镜像拉取失败"]
    POD -->|OOMKilled| P4["内存超限"]
    POD -->|Evicted| P5["节点资源压力驱逐"]

    NET -->|DNS 失败| N1["CoreDNS 排查"]
    NET -->|Service 不通| N2["Endpoints / kube-proxy"]
    NET -->|Ingress 502/504| N3["Ingress Controller"]
    NET -->|Pod 间不通| N4["CNI / 路由 / iptables"]

    CP -->|APIServer 慢| C1["APF 限流 / etcd 慢查询"]
    CP -->|Scheduler 失败| C2["Taint / Affinity / 资源碎片"]
    CP -->|etcd 异常| C3["磁盘 IOPS / 数据恢复"]

    STOR -->|PVC Pending| S1["StorageClass / Provisioner"]
    STOR -->|挂载失败| S2["CSI Driver / 权限"]

    style START fill:#e74c3c,stroke:#c0392b,color:#fff
    style LAYER fill:#3498db,stroke:#2980b9,color:#fff
    style POD fill:#f39c12,stroke:#e67e22,color:#fff
    style NET fill:#f39c12,stroke:#e67e22,color:#fff
    style NODE fill:#9b59b6,stroke:#8e44ad,color:#fff
    style CP fill:#9b59b6,stroke:#8e44ad,color:#fff
    style STOR fill:#9b59b6,stroke:#8e44ad,color:#fff
    style P1 fill:#2ecc71,stroke:#27ae60,color:#fff
    style P2 fill:#2ecc71,stroke:#27ae60,color:#fff
    style P3 fill:#2ecc71,stroke:#27ae60,color:#fff
    style P4 fill:#2ecc71,stroke:#27ae60,color:#fff
    style P5 fill:#2ecc71,stroke:#27ae60,color:#fff
    style N1 fill:#2ecc71,stroke:#27ae60,color:#fff
    style N2 fill:#2ecc71,stroke:#27ae60,color:#fff
    style N3 fill:#2ecc71,stroke:#27ae60,color:#fff
    style N4 fill:#2ecc71,stroke:#27ae60,color:#fff
    style C1 fill:#2ecc71,stroke:#27ae60,color:#fff
    style C2 fill:#2ecc71,stroke:#27ae60,color:#fff
    style C3 fill:#2ecc71,stroke:#27ae60,color:#fff
    style S1 fill:#2ecc71,stroke:#27ae60,color:#fff
    style S2 fill:#2ecc71,stroke:#27ae60,color:#fff
```

### 故障分类速查表

| 分类 | 典型现象 | 首要排查命令 |
|------|---------|-------------|
| 💀 Pod 异常 | Pending / CrashLoop / OOMKilled | `kubectl describe pod` + `kubectl logs --previous` |
| 🌐 网络故障 | DNS 失败 / Service 不通 / 502/504 | `kubectl get ep` + `nslookup` + `curl` |
| 🖥️ 节点故障 | NotReady / DiskPressure / PIDPressure | `kubectl describe node` + `journalctl -u kubelet` |
| 🧠 控制面故障 | API 慢 / 调度失败 / etcd 告警 | `etcdctl endpoint health` + APIServer metrics |
| 💾 存储故障 | PVC Pending / 挂载失败 / IO 慢 | `kubectl get pvc` + `kubectl describe pv` |

---

<a id="s02"></a>

## 02 · 排障总原则：先分层，再定位

Kubernetes 故障不要一上来就猜。**先按层次切，逐层排除**：

```text
1. 应用层 (Application)：Pod 状态、容器日志、Exit Code、探针
2. 编排层 (K8s Objects)：Deployment / ReplicaSet / Service / Ingress / Events
3. 节点层 (Node)：kubelet / containerd / 系统资源 / 内核
4. 网络层 (Network)：DNS → Service → Endpoint → Pod IP → CNI → iptables
5. 存储层 (Storage)：PVC / PV / CSI Driver / 挂载点 / 磁盘
6. 控制面 (Control Plane)：APIServer / etcd / Scheduler / Controller Manager
```

**通用排障命令集**（每次故障必须先跑一遍）：

```bash
# 全局概览
kubectl get pod -A -o wide | grep -v Running
kubectl get events -A --sort-by=.lastTimestamp | tail -30
kubectl top node && kubectl top pod -A --sort-by=memory | head -20

# 单 Pod 深入
kubectl describe pod <pod> -n <ns>
kubectl logs <pod> -n <ns> --tail=100
kubectl logs <pod> -n <ns> --previous
kubectl get pod <pod> -n <ns> -o yaml | grep -A10 'state:'

# 全链路快照
kubectl get deploy,rs,pod,svc,ep,ing -n <ns>
```

🔑 **关键句**：*"我排障遵循固定分层路径——对象状态 → Events → Logs → 网络链路 → 节点底层 → 控制面，绝不凭直觉猜。"*

---

<a id="s03"></a>

## 03 · Pod 常见故障排查

### Pod 故障状态速查表

| Status | 含义 | 首要命令 | 常见根因 |
|--------|------|---------|---------|
| **Pending** | 未调度或依赖未就绪 | `kubectl describe pod` 看 Events | 资源不足 / Taint / PVC |
| **CrashLoopBackOff** | 容器反复崩溃 | `kubectl logs --previous` | 启动命令错 / 配置缺失 / OOM |
| **ImagePullBackOff** | 镜像拉取失败 | `kubectl describe pod` 看 Events | Tag 错 / 凭证错 / 网络不通 |
| **OOMKilled** | 内存超出 limit | `kubectl describe pod` 看 Last State | Limit 太低 / 内存泄漏 |
| **Evicted** | 节点压力驱逐 | `kubectl describe pod` 看 Message | DiskPressure / MemoryPressure |
| **Error** | 容器非零退出 | `kubectl logs` | 应用运行时错误 |
| **Init:CrashLoopBackOff** | initContainer 崩溃 | `kubectl logs <pod> -c <init>` | 依赖未就绪 / 脚本错误 |

### Pod Pending 排查

Pending = Pod 还没有成功调度或依赖资源没准备好。

```bash
kubectl describe pod <pod> -n <ns>
# 重点看 Events 中的 FailedScheduling 信息
```

| Event 消息 | 可能原因 | 处理方式 |
|------------|---------|---------|
| `Insufficient cpu/memory` | 节点资源不足 | 降 request、扩节点、检查资源碎片 |
| `node(s) had taint` | 没有 toleration | 加 toleration 或换节点池 |
| `node(s) didn't match node selector` | nodeSelector/affinity 不匹配 | 检查 label 和 affinity 规则 |
| `pod has unbound immediate PVC` | PVC 未绑定 | 检查 StorageClass / PV / CSI |
| `0/N nodes are available` | 多条件同时失败 | 逐条分析 FailedScheduling 原因 |

⚠️ **资源碎片陷阱**：集群总资源充足但每个节点剩余不够。例如 10 个节点各剩 1 CPU，Pod 请求 4 CPU，总计 10 CPU 空闲但调度仍失败。

### CrashLoopBackOff 排查

CrashLoopBackOff = 容器启动后反复退出，kubelet 按指数退避重启。

```bash
kubectl describe pod <pod> -n <ns>       # 看 Last State / Exit Code / Events
kubectl logs <pod> -n <ns> --previous    # 看崩溃前最后日志
kubectl get pod <pod> -n <ns> -o yaml    # 看 restartCount / terminationMessage
```

| 原因 | 现象 | 处理 |
|------|------|------|
| 启动命令错误 | Exit Code 127（找不到命令）/ 1（通用错误） | 检查 command/args/image entrypoint |
| 配置缺失 | 日志报 config not found / env undefined | 检查 ConfigMap / Secret / env / mount |
| 依赖未就绪 | connection refused / timeout | 加 initContainer 等待依赖 / 配置 retry |
| OOMKilled | Last State: OOMKilled, Exit Code 137 | 调大 memory limit / 排查内存泄漏 |
| Liveness 过于激进 | 应用慢启动被杀 | 增加 **startupProbe** 或调大 initialDelaySeconds |
| 权限问题 | permission denied | 检查 securityContext / fsGroup / volume 权限 |

### ImagePullBackOff 排查

```bash
kubectl describe pod <pod> -n <ns>   # 看 Events 中具体错误消息
```

| 错误消息 | 原因 | 解决 |
|---------|------|------|
| `manifest unknown` | 镜像 tag 不存在 | 确认 tag，检查 CI 推送是否成功 |
| `unauthorized` | registry 凭证错误 | 检查 imagePullSecrets 和对应 Secret |
| `i/o timeout` | 节点到 registry 网络不通 | 检查防火墙/代理/节点出口 |
| `x509 certificate` | 私有 registry 证书问题 | 将 CA 配置到 containerd |
| `too many requests` | Docker Hub rate limit | 配置 mirror 或升级 Docker Hub 账户 |

```text
排查路径：image name/tag 是否正确
  → imagePullSecret 是否存在且 namespace 正确
  → 节点能否解析 registry DNS
  → 节点能否访问 registry 443
  → 私有 CA 是否配置到 containerd
  → registry 是否限流或故障
```

### OOMKilled 排查

```bash
kubectl describe pod <pod> -n <ns>
# Last State: Terminated, Reason: OOMKilled, Exit Code: 137
```

排查步骤：
1. 查看 container memory limit 是否过低
2. 通过 Prometheus/Grafana 看内存曲线，是否有泄漏趋势
3. 检查是否 page cache 计入 cgroup（大文件读写/模型加载）
4. 检查 QoS Class——BestEffort 最容易被驱逐

| QoS Class | 条件 | OOM 驱逐优先级 |
|-----------|------|---------------|
| **Guaranteed** | request = limit 且 CPU/Mem 都设置 | 最不容易被驱逐 |
| **Burstable** | 设置了部分 request/limit | 中等 |
| **BestEffort** | 没有 request/limit | ❌ 最容易被驱逐 |

🔑 **排障提示**：*"容器内存不仅是应用 heap，还包括 page cache、tmpfs、内核 slab。模型加载、大文件解压都可能把 page cache 算进 cgroup，导致 heap 不高但 OOM。"*

---

<a id="s04"></a>

## 04 · 网络故障排查

### 网络排障分层图

```mermaid
flowchart LR
    POD["Pod 内 curl"] --> DNS["DNS 解析<br/>resolv.conf"]
    DNS --> SVC["Service ClusterIP<br/>kube-proxy 规则"]
    SVC --> EP["Endpoints<br/>Pod Ready?"]
    EP --> PODIP["Pod IP 直连<br/>CNI 网络"]
    PODIP --> ING["Ingress<br/>Controller → Rule"]
    ING --> LB["外部 LB / DNS"]

    style POD fill:#3498db,stroke:#2980b9,color:#fff
    style DNS fill:#f39c12,stroke:#e67e22,color:#fff
    style SVC fill:#f39c12,stroke:#e67e22,color:#fff
    style EP fill:#f39c12,stroke:#e67e22,color:#fff
    style PODIP fill:#9b59b6,stroke:#8e44ad,color:#fff
    style ING fill:#2ecc71,stroke:#27ae60,color:#fff
    style LB fill:#e74c3c,stroke:#c0392b,color:#fff
```

### Service 能解析但连不上

```bash
nslookup mysvc.ns.svc.cluster.local  # ✅ 成功
curl mysvc.ns.svc.cluster.local:8080 # ❌ 失败
```

**分步排查**：

```bash
kubectl get svc <svc> -n <ns> -o yaml          # 确认 port/targetPort
kubectl get endpoints <svc> -n <ns>             # Endpoints 是否有 IP
kubectl get endpointslice -n <ns> | grep <svc>  # EndpointSlice 检查
kubectl get pod -n <ns> --show-labels           # label 是否匹配 selector
```

| 情况 | 根因 | 修复 |
|------|------|------|
| Endpoints 为空 | selector 不匹配或 Pod not ready | 修正 label / 修 readinessProbe |
| Endpoints 有 IP，curl Service 失败 | kube-proxy / IPVS / iptables 问题 | 检查 kube-proxy Pod 状态 |
| curl Pod IP 成功，curl Service 失败 | Service 转发层问题 | 检查 targetPort / sessionAffinity |
| curl Pod IP 也失败 | 应用没监听 / 端口错 / NetworkPolicy | 检查应用监听地址和端口 |

**最常见 Top 5 根因**：① Service selector 与 Pod label 不匹配 ② targetPort 写错 ③ Readiness Probe 失败导致 Pod 未加入 Endpoints ④ NetworkPolicy 拦截 ⑤ kube-proxy 异常

### Ingress 502/504 排查

```text
完整链路：Client → LB/DNS → Ingress Controller → Ingress Rule → Service → Endpoints → Pod
```

```bash
kubectl describe ingress <ing> -n <ns>
kubectl get svc,ep -n <ns>
kubectl logs -n ingress-nginx deploy/ingress-nginx-controller --tail=100
kubectl exec -n ingress-nginx <ctrl-pod> -- curl <svc>.<ns>.svc.cluster.local:<port>
```

| 检查层 | 排查点 |
|--------|--------|
| DNS / LB | 域名是否解析到正确 LB IP |
| TLS | 证书是否过期 / SNI/SAN 是否匹配 |
| Ingress Rule | host / path / backend service 是否正确 |
| Service | port / targetPort 是否对应 |
| Endpoints | 是否为空（Pod 不 Ready） |
| Pod | 应用是否监听 / readiness 是否通过 |
| Timeout | `proxy-read-timeout` / `proxy-send-timeout` 是否太短 |
| Protocol | backend-protocol 是否配置错误（HTTP vs HTTPS） |

### DNS 失败排查

```bash
# 1. 检查 Pod 内 DNS 配置
kubectl exec -it <pod> -- cat /etc/resolv.conf
# 2. 测试集群内 DNS
kubectl exec -it <pod> -- nslookup kubernetes.default.svc.cluster.local
# 3. 检查 CoreDNS 状态
kubectl get pod -n kube-system -l k8s-app=kube-dns
kubectl logs -n kube-system deploy/coredns --tail=50
# 4. 检查 kube-dns Service
kubectl get svc -n kube-system kube-dns
```

常见原因：❶ CoreDNS Pod 异常（CrashLoop / OOM） ❷ kube-dns Service ClusterIP 不可达 ❸ Pod dnsPolicy 配错（如设成 Default 导致不走集群 DNS） ❹ NetworkPolicy 拦截 UDP 53 端口 ❺ 上游 DNS 故障 ❻ CoreDNS 配置错误（Corefile 语法问题）

```text
排查模板：先在 Pod 内看 resolv.conf，确认 nameserver 指向 kube-dns ClusterIP。
再 nslookup 集群内 Service，如果集群内也失败 → 查 CoreDNS；
如果集群内成功但外部域名失败 → 查 CoreDNS upstream / forward 配置。
```

---

<a id="s05"></a>

## 05 · Node NotReady 排查

```bash
kubectl describe node <node>               # 看 Conditions 和 Events
kubectl get node <node> -o yaml            # 完整状态
ssh <node>
systemctl status kubelet && journalctl -u kubelet --since "10m ago"
systemctl status containerd && journalctl -u containerd --since "10m ago"
```

**Node Conditions 含义**：

| Condition | 含义 | 常见原因 |
|-----------|------|---------|
| Ready=False | kubelet 心跳丢失或运行时异常 | kubelet 挂了 / containerd 挂了 / 内核 panic |
| MemoryPressure=True | 内存压力 | 节点内存不足，kubelet 开始驱逐 |
| DiskPressure=True | 磁盘压力 | 根分区/image 分区使用率过高 |
| PIDPressure=True | PID 耗尽 | 某容器 fork bomb / PID 泄漏 |
| NetworkUnavailable=True | CNI 异常 | CNI 插件未安装或崩溃 |

**处理决策**：

```text
可恢复：重启 kubelet / containerd → 修复 CNI → 清理磁盘
不可恢复：
  kubectl cordon <node>                          # 标记不可调度
  kubectl drain <node> --ignore-daemonsets --delete-emptydir-data  # 驱逐 Pod
  # 替换节点后
  kubectl delete node <node>                     # 移除旧节点
```

⚠️ **生产注意**：drain 前必须检查 **PodDisruptionBudget (PDB)**，否则可能驱逐失败或影响服务可用性。

---

<a id="s06"></a>

## 06 · 控制面故障排查

### 控制面排查流程图

```mermaid
flowchart TD
    ALARM["🚨 控制面告警"] --> ETCD{"etcd 健康?"}
    ETCD -->|"❌ 不健康"| E1["磁盘 IOPS / 数据损坏 / NOSPACE"]
    ETCD -->|"✅ 健康"| API{"APIServer 响应?"}
    API -->|"慢/超时"| A1["APF 限流 / 审计日志 / 连接数"]
    API -->|"正常"| SCHED{"调度正常?"}
    SCHED -->|"❌ 失败"| S1["Taint / Affinity / 资源碎片"]
    SCHED -->|"✅ 正常"| CM{"Controller Manager?"}
    CM -->|"异常"| CM1["Leader 选举 / 控制循环阻塞"]
    CM -->|"正常"| OK["✅ 控制面正常"]

    style ALARM fill:#e74c3c,stroke:#c0392b,color:#fff
    style ETCD fill:#f39c12,stroke:#e67e22,color:#fff
    style API fill:#f39c12,stroke:#e67e22,color:#fff
    style SCHED fill:#f39c12,stroke:#e67e22,color:#fff
    style CM fill:#f39c12,stroke:#e67e22,color:#fff
    style E1 fill:#9b59b6,stroke:#8e44ad,color:#fff
    style A1 fill:#9b59b6,stroke:#8e44ad,color:#fff
    style S1 fill:#9b59b6,stroke:#8e44ad,color:#fff
    style CM1 fill:#9b59b6,stroke:#8e44ad,color:#fff
    style OK fill:#2ecc71,stroke:#27ae60,color:#fff
```

### 控制面组件健康检查表

| 组件 | 健康检查命令 | 关键指标 |
|------|------------|---------|
| **etcd** | `etcdctl endpoint health --cluster` | 延迟 < 10ms，无 NOSPACE 告警 |
| **APIServer** | `kubectl get --raw /healthz` | 所有 check 返回 ok |
| **Scheduler** | `kubectl get --raw /healthz` (scheduler 端口) | Leader 选举正常 |
| **Controller Manager** | `kubectl get --raw /healthz` (cm 端口) | Leader 选举正常 |
| **CoreDNS** | `kubectl get pod -n kube-system -l k8s-app=kube-dns` | Pod Running |
| **kube-proxy** | `kubectl get ds -n kube-system kube-proxy` | 所有节点都有 Pod |

### etcd 故障排查与恢复

**健康检查**：

```bash
# 集群健康
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  endpoint health --cluster -w table

# 集群状态（看 leader、DB size、raft index）
etcdctl endpoint status --cluster -w table

# 成员列表
etcdctl member list -w table
```

**常见故障与处理**：

| 故障 | 现象 | 排查与修复 |
|------|------|-----------|
| 💀 磁盘 IOPS 不足 | etcd 慢日志 `apply request took too long` | `iostat -xz 1` 检查磁盘延迟；迁移到 SSD；调整 `--heartbeat-interval` 和 `--election-timeout` |
| 💀 NOSPACE 告警 | `etcdserver: mvcc: database space exceeded` | `etcdctl alarm list` → `etcdctl compact <rev>` → `etcdctl defrag --cluster` → `etcdctl alarm disarm` |
| 💀 数据损坏 | etcd 启动失败 / 数据不一致 | 从快照恢复（见下方） |
| ⚠️ Leader 频繁切换 | 集群不稳定、请求超时 | 检查网络延迟、磁盘 IO、时钟同步 |
| ⚠️ 成员不健康 | 某节点 unhealthy | `etcdctl member remove` → 重新加入 |

**快照备份与恢复**：

```bash
# 备份（生产定时执行）
etcdctl snapshot save /backup/etcd-$(date +%Y%m%d).db

# 验证快照
etcdctl snapshot status /backup/etcd-20240101.db -w table

# 恢复（⚠️ 需要停止所有 etcd 实例）
etcdctl snapshot restore /backup/etcd-20240101.db \
  --data-dir=/var/lib/etcd-restored \
  --name=etcd-0 \
  --initial-cluster=etcd-0=https://10.0.0.1:2380 \
  --initial-advertise-peer-urls=https://10.0.0.1:2380
# 然后修改 etcd 配置指向新 data-dir 并重启
```

**etcd 成员替换流程**：

```bash
# 1. 移除故障成员
etcdctl member remove <member-id>
# 2. 清理故障节点 etcd 数据目录
rm -rf /var/lib/etcd
# 3. 添加新成员
etcdctl member add etcd-new --peer-urls=https://<new-ip>:2380
# 4. 在新节点启动 etcd（initial-cluster-state=existing）
```

### APIServer 性能与限流

**性能排查命令**：

```bash
# 请求延迟指标
kubectl get --raw /metrics | grep apiserver_request_duration_seconds

# 当前请求并发数
kubectl get --raw /metrics | grep apiserver_current_inflight_requests

# 审计日志中找慢请求（>1s）
grep -E '"requestReceivedTimestamp"' /var/log/kubernetes/audit.log | \
  jq 'select(.stageTimestamp and .requestReceivedTimestamp) |
  {verb, requestURI, user: .user.username}'

# API Priority and Fairness 限流状态
kubectl get --raw /metrics | grep apiserver_flowcontrol
kubectl get flowschema
kubectl get prioritylevelconfiguration
```

**大规模集群 APIServer 调优参数**：

| 参数 | 默认值 | 作用 | 调优建议 |
|------|--------|------|---------|
| `--max-requests-inflight` | 400 | 非 mutating 请求并发上限 | 大集群调到 800-1600 |
| `--max-mutating-requests-inflight` | 200 | mutating 请求并发上限 | 大集群调到 400-600 |
| `--etcd-compaction-interval` | 5m | etcd 压缩间隔 | 根据 DB 增长调整 |
| `--watch-cache-sizes` | 自动 | watch cache 大小 | 对象多时增大 |
| `--audit-log-maxsize` | 100MB | 审计日志大小 | 配合日志轮转 |

**API Priority and Fairness (APF)** 是 K8s 1.20+ 的限流机制，替代了旧的 max-inflight。核心概念：

- **FlowSchema**：匹配请求到 Priority Level
- **PriorityLevelConfiguration**：定义并发共享和排队策略
- 系统请求（system:masters）默认拥有最高优先级（exempt）

### Scheduler 调度失败分析

```bash
# 查看调度失败事件
kubectl get events -A --field-selector reason=FailedScheduling
# 调度器日志
kubectl logs -n kube-system kube-scheduler-<master> --tail=50
# 模拟调度（K8s 1.28+ Scheduling Profiles）
kubectl get pod <pod> -o yaml | grep -A20 'conditions:'
```

**调度失败常见原因分类**：

| 原因 | 排查方式 | 修复 |
|------|---------|------|
| **Taint 不匹配** | `kubectl describe node` 看 Taints | 加 toleration 或移除 taint |
| **NodeAffinity 冲突** | Pod spec 中 nodeAffinity 与节点 label 不匹配 | 修正 label 或 affinity 规则 |
| **PodAffinity 无法满足** | 要求与特定 Pod 同 zone 但目标 zone 无资源 | 放宽 topologyKey 或扩容 |
| **PodAntiAffinity 冲突** | 同一拓扑域已有同类 Pod | 扩展拓扑域或降级为 preferred |
| **TopologySpreadConstraints** | maxSkew 无法满足 | 增加节点或放宽 whenUnsatisfiable |
| **资源碎片** | 单节点剩余不够但集群总量够 | bin-packing 策略 / Descheduler |

⚠️ **资源碎片化**是大规模集群最隐蔽的问题。解决方案：
1. 使用 **Descheduler** 定期平衡
2. 配置 `MostAllocated` 策略（bin-packing）减少碎片
3. 设置合理的 request/limit 比例

---

<a id="s07"></a>

## 07 · CNI 网络故障

### CNI 故障分类表

| 故障类型 | 现象 | 排查命令 |
|---------|------|---------|
| Pod 无 IP | Pod 一直 ContainerCreating | `kubectl describe pod` + 看 CNI 日志 |
| IP 地址池耗尽 | 新 Pod 无法分配 IP | 检查 IPAM（`kubectl get ippools`） |
| 跨节点 Pod 不通 | 同节点通但跨节点不通 | `ip route` / `bridge fdb` / VXLAN 状态 |
| iptables 规则异常 | Service 不通 / 部分流量丢失 | `iptables -t nat -L -n` / `ipvsadm -Ln` |
| kube-proxy 异常 | Service 全部不通 | `kubectl get pod -n kube-system -l k8s-app=kube-proxy` |

### Pod 无 IP（IP 地址池耗尽）

```bash
# 检查 CNI 插件日志
journalctl -u kubelet | grep -i cni
crictl pods | grep -i notready

# Calico 场景
kubectl get ippools.crd.projectcalico.org -o yaml
calicoctl ipam show --show-blocks

# AWS VPC CNI 场景
kubectl get ds -n kube-system aws-node
kubectl logs -n kube-system ds/aws-node --tail=50
# 检查 ENI 和 IP 分配
aws ec2 describe-instances --instance-id <id> --query 'Reservations[].Instances[].NetworkInterfaces'
```

修复：① 扩大 IP CIDR ② 清理已释放但未回收的 IP ③ 配置 `WARM_IP_TARGET` / `MINIMUM_IP_TARGET`

### 跨节点 Pod 不通

```bash
# 在 Pod 内 ping 另一节点的 Pod IP
kubectl exec -it <pod-a> -- ping <pod-b-ip>

# 检查路由（在节点上）
ip route show | grep <pod-subnet>
ip link show type vxlan           # VXLAN overlay
bridge fdb show dev flannel.1     # Flannel

# 抓包定位丢包点
tcpdump -i eth0 host <pod-b-ip> -nn
tcpdump -i flannel.1 -nn         # 在 overlay 接口抓包
```

常见根因：① VXLAN 对端 FDB 表项丢失 ② 节点间 UDP 8472 端口被防火墙拦截 ③ 路由表缺失 ④ MTU 不匹配（overlay 需要减小 MTU）

### iptables/ipvs 规则异常

```bash
# iptables 模式
iptables -t nat -L KUBE-SERVICES -n | head -20
iptables -t nat -L KUBE-SVC-<hash> -n    # 某个 Service 的规则

# ipvs 模式
ipvsadm -Ln
ipvsadm -Ln -t <cluster-ip>:<port>       # 某个 Service 的后端

# kube-proxy 排查
kubectl get pod -n kube-system -l k8s-app=kube-proxy
kubectl logs -n kube-system ds/kube-proxy --tail=50
# 重建 iptables 规则（慎用）
kubectl delete pod -n kube-system -l k8s-app=kube-proxy
```

---

<a id="s08"></a>

## 08 · 存储故障排查

### PVC Pending

```bash
kubectl get pvc -n <ns>
kubectl describe pvc <pvc> -n <ns>       # 看 Events
kubectl get sc                            # 检查 StorageClass
kubectl get pv                            # 检查 PV 状态
kubectl logs -n kube-system deploy/<csi-controller>  # CSI 日志
```

| PVC Pending 原因 | Events 提示 | 修复 |
|-----------------|-------------|------|
| StorageClass 不存在 | `storageclass not found` | 创建对应 SC 或修正 SC 名称 |
| Provisioner 异常 | `waiting for a volume to be created` | 检查 CSI Controller Pod |
| 配额超限 | `exceeded quota` | 调整 ResourceQuota |
| Zone 不匹配 | `volume zone mismatch` | 确保 PVC 和节点在同一可用区 |
| PV 已绑定其他 PVC | `no persistent volumes available` | 创建新 PV 或释放旧 PV |
| accessModes 不匹配 | 无法匹配合适 PV | 检查 PVC 和 PV 的 accessModes |

### Volume 挂载失败

```bash
kubectl describe pod <pod> -n <ns>    # 看 FailedMount / FailedAttachVolume
# 在节点上检查
mount | grep csi                       # 检查 CSI 挂载点
ls -la /var/lib/kubelet/pods/<uid>/volumes/
journalctl -u kubelet | grep -i mount
dmesg | grep -i "xfs\|ext4\|mount"
```

| 挂载失败原因 | 现象 | 修复 |
|-------------|------|------|
| **fsGroup 权限** | Permission denied on volume | 配置正确的 `securityContext.fsGroup` |
| **ReadOnly 文件系统** | `read-only file system` | 检查 PV 的 accessModes 和 readOnly 标记 |
| **设备已被其他节点挂载** | `Multi-Attach error` | RWO 类型存储只能挂载到一个节点 |
| **CSI Driver 未安装** | `unknown driver` | 部署对应的 CSI Driver |
| **文件系统损坏** | mount 失败 / fsck 错误 | 在节点上手动 fsck 修复 |

### CSI Driver 故障

```bash
# 检查 CSI Driver 注册状态
kubectl get csidrivers
kubectl get csinodes

# 检查 CSI Controller 和 Node Plugin
kubectl get pod -n kube-system | grep csi
kubectl logs -n kube-system <csi-controller-pod> -c csi-provisioner
kubectl logs -n kube-system <csi-node-pod> -c csi-driver

# 检查 VolumeAttachment
kubectl get volumeattachment
```

### 存储性能问题

```bash
# 在 Pod 内测试 IO 性能
kubectl exec -it <pod> -- dd if=/dev/zero of=/data/testfile bs=1M count=1024 oflag=direct
kubectl exec -it <pod> -- fio --name=test --rw=randread --bs=4k --numjobs=4 --time_based --runtime=30

# 在节点上检查磁盘
iostat -xz 1 5
iotop -o
```

常见瓶颈：① 云厂商磁盘 IOPS 限额（需升级磁盘类型）② 多个 Pod 共享同一 PV 争抢 IO ③ 文件系统碎片化 ④ 网络存储延迟高（NFS / EFS）

---

<a id="s09"></a>

## 09 · 知识地图

```text
Kubernetes 生产排障
├── Pod 故障 Pod 生命周期
│   ├── Pending → 调度 / PVC / 资源
│   ├── CrashLoopBackOff → 日志 / 配置 / 探针
│   ├── ImagePullBackOff → 镜像 / 凭证 / 网络
│   ├── OOMKilled → Limits / cgroup / QoS 发布策略与资源管理
│   └── Evicted → 节点压力
├── 网络故障 Service 与 Endpoints CNI底层原理
│   ├── DNS → CoreDNS / resolv.conf / 上游
│   ├── Service → Endpoints / kube-proxy / iptables
│   ├── Ingress → Controller / Rule / TLS / Backend
│   └── CNI → IP 分配 / Overlay / 路由 / MTU
├── 节点故障 Linux网络与系统排障
│   ├── NotReady → kubelet / containerd / CNI
│   ├── DiskPressure → 清理镜像 / 日志轮转
│   └── PIDPressure → 定位 fork bomb / 限制 PID
├── 控制面故障 Kube-APIServer 与 etcd 控制循环与调度
│   ├── etcd → 健康检查 / NOSPACE / 快照恢复 / 成员替换
│   ├── APIServer → APF 限流 / 审计日志 / 延迟分析
│   ├── Scheduler → Taint / Affinity / 资源碎片
│   └── Controller Manager → Leader 选举 / 控制循环
├── 存储故障 CSI 与存储架构
│   ├── PVC Pending → StorageClass / Provisioner / AZ
│   ├── 挂载失败 → fsGroup / CSI Driver / 设备冲突
│   └── 性能 → IOPS / 网络存储延迟
└── 方法论 IncidentResponse与RCA
    ├── 分层排障：应用 → K8s → Node → Network → Storage → Control Plane
    ├── 工具链：kubectl describe/logs/events + etcdctl + metrics + tcpdump
    └── 黄金法则：先看 Events，再看 Logs，最后查底层
```

---

[← 上一篇 · 集群容量规划与节点维护](生产运维与集群规划.md) · [本单元目录](../../CATALOG.md#unit-09) · [下一篇 · DAG 流水线与质量门禁 →](../CICD/DAG流水线与质量门禁.md)
