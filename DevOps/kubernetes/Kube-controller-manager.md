# kube-controller-manager 与控制器

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [06 Kubernetes 控制面与工作负载](../../CATALOG.md#unit-06) · 第 06 课

> **学习目标**　副本数不足时，控制器如何发现差异并纠正？

## 01 · 本质：Kubernetes 的“中枢神经系统”

Kube-controller-manager 是运行在 K8s Master 节点上的核心控制面组件。它本质上是一个由无数个**控制循环（Control Loop / Reconcile Loop）**组成的后台守护进程大集合。多副本部署时通过 [Leader Election](../../开发/分布式系统/分布式锁.md)（基于 [etcd](etcd.md) Lease）保证只有 1 个实例执行控制循环，其余热备待命。

## 02 · 核心工作原理：声明式 API 的推手

K8s 采用的是“声明式 API”。用户只告诉系统“我期望有 3 个副本的 Nginx”，而不管怎么实现。
Controller-manager 就是负责让**“实际状态”向“期望状态”靠拢**的那个执行者。
- 它通过 [List-Watch 机制](Kube-APIServer%20与%20etcd.md)从 [APIServer](Kube-apiserver.md) 获取资源当前的状态。
- 如果发现实际状态（当前只有 2 个 Pod）不符合期望状态（YAML 里写了 3 个），它就会触发相应的操作（请求创建 1 个新 Pod）。

## 03 · 控制循环（Reconciliation Loop）—— 面向终态的自愈核心

这是 K8s 声明式设计的灵魂。公式：**Actual State != Desired State → Action → 重新对比 → 循环往复**。

1. 用户在 YAML 里写 `replicas: 3`（期望状态），提交给 [APIServer](Kube-apiserver.md)，存入 [etcd](etcd.md)。
2. ReplicaSet Controller 通过 List-Watch 监听到事件，发现当前只有 2 个 Pod（实际状态）。
3. 立即执行调谐动作：向 APIServer 请求新建 1 个 Pod，直到实际状态 = 期望状态。
4. 即使 Node 宕机导致 Pod 丢失，Controller 会再次发现偏差并补齐——**只要 Controller 活着，就会永远固执地维持期望**。

详见 [控制循环与调度](控制循环与调度.md)。

## 04 · 常见内部控制器

它内部其实打包了几十个 Controller，常见的有：
- **Node Controller**：监控节点状态。如果 [Kubelet](Kubelet.md) 停止心跳汇报（默认 40s 超时），它负责把节点标记为 NotReady、添加驱逐污点（`node.kubernetes.io/unreachable:NoExecute`）并触发 Pod 的驱逐。
- **ReplicaSet Controller**：确保永远有指定数量的 Pod 副本在运行（比如当某个 Pod 被驱逐了，它负责补齐）。
- **Deployment Controller**：管理 ReplicaSet 的版本，实现滚动更新与回滚。
- **Endpoints Controller**：监听 [Service](Service.md) 和 [Pod](Pod.md) 的变化，将健康的 Pod IP 动态加入到 [Endpoints](Endpoints.md) 列表里。详见 [Service 与 Endpoints](Service%20与%20Endpoints.md)。

---

[← 上一篇 · API Server 与 etcd 的读写链路](Kube-APIServer%20与%20etcd.md) · [本单元目录](../../CATALOG.md#unit-06) · [下一篇 · kubelet 与节点执行 →](Kubelet.md)
