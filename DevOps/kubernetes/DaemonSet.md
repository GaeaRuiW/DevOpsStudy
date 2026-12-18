## DaemonSet

### 本质：每个节点的“常驻保安”
DaemonSet 是 Kubernetes 中一种特殊的控制器。它的唯一使命是：**确保集群中的“每一个”计算节点（Node）上，都有且仅有一个指定的 Pod 副本在运行。**

### 典型应用场景
如果你需要在宿主机级别做一些“基础设施层”的拦截、收集和管控，就必须用 DaemonSet。
1. **日志收集 Agent**：如 Filebeat、Fluentd。它们作为 DaemonSet 跑在每个节点上，收集宿主机和所有容器输出到 `/var/log/containers` 的日志。
2. **监控 Agent**：如 Prometheus Node Exporter、Datadog Agent。它们需要贴近宿主机，收集该节点的 CPU、内存、网络吞吐等物理指标。详见 [[安全与可观测性|Prometheus 监控体系]]。
3. **网络与存储插件**：如 [[CNI|Calico / Flannel]] 的路由配置组件（详见 [[Ingress 与 CNI]]），或是 **[[CSI]] 的 Node Plugin**（负责在每个节点上执行格式化和挂载盘的那个组件）。

### 核心调度特性
- 当有一个新的 Node 加入集群时，K8s 会自动在这个新节点上立刻调度起一个 DaemonSet Pod，你什么都不用管。
- 当 Node 被移除时，上面的 DaemonSet Pod 也会被自动回收。
- 默认情况下，DaemonSet 也会遵守节点上的 [[Taint]]（污点），除非你在 DaemonSet 的 YAML 里写了极高的 [[Toleration]]（例如容忍所有污点）。
