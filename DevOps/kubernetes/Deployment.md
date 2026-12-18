# Deployment 与无状态副本

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [06 Kubernetes 控制面与工作负载](../../CATALOG.md#unit-06) · 第 08 课

> **学习目标**　更新 Pod 模板时，为什么会出现新的 ReplicaSet？

## 01 · 本质：无状态应用的最高统帅

Deployment 是 Kubernetes 中最常用的工作负载（Workload）控制器。它专门用来部署**无状态（Stateless）**的应用（如 Web 后端、Nginx、微服务 API 等）。
“无状态”意味着任何一个 Pod 都可以随时被销毁、替换，而不需要担心数据丢失，且所有 Pod 副本之间没有任何区别。

## 02 · 核心能力与底层逻辑

1. **多副本管理**：用户在 YAML 中声明 `replicas: 3`，Deployment 会确保集群中**永远有且仅有 3 个**健康的 Pod。如果挂了一个，它会立刻拉起一个新的补齐。
2. **滚动更新（Rolling Update）**：这是 Deployment 的杀手锏。当更新镜像版本时，它不会把所有 Pod 一次性杀掉，而是**渐进式**的：先起一个新版本的 Pod，等它 Ready 后，再杀掉一个老版本的 Pod。确保服务零停机（Zero Downtime）。详细的 `maxSurge` / `maxUnavailable` 参数、回滚机制及 QoS 资源管理见 [发布策略与资源管理](发布策略与资源管理.md)。
3. **底层实现（通过 ReplicaSet）**：Deployment 其实**并不直接管理 Pod**。它管理的是中间层控制器 **ReplicaSet**。每次发布新版本，Deployment 会创建一个全新的 ReplicaSet，慢慢把新 ReplicaSet 的副本数调大，同时把老 ReplicaSet 的副本数调小，从而实现无缝滚动更新和版本回滚。

---

[← 上一篇 · kubelet 与节点执行](Kubelet.md) · [本单元目录](../../CATALOG.md#unit-06) · [下一篇 · DaemonSet 与节点级服务 →](DaemonSet.md)
