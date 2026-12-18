# Pod 与容器协作

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [06 Kubernetes 控制面与工作负载](../../CATALOG.md#unit-06) · 第 01 课

> **学习目标**　同一个 Pod 中的容器为什么可以通过 localhost 通信？

## 01 · 本质：Kubernetes 的最小调度单元

在 K8s 的世界里，**我们永远不会直接操作容器，调度的最小单位是 Pod。**
一个 Pod 就像是一个“逻辑主机”或“豌豆荚”，里面可以包含一个或多个紧密相关的容器（比如一个主要的业务容器 + 几个辅助的 Sidecar 容器）。

## 02 · 核心特性

1. **共享 Namespace**：在同一个 Pod 内的所有容器，默认共享底层的 **Network Namespace** 和 **IPC Namespace**（由 [Pause 容器](../../基础概念/Pause%20容器.md) 负责持有）。这意味着它们可以使用 `localhost` 互相通信，并且具有相同的 IP 地址和端口空间。
2. **共享存储**：Pod 级别定义的 Volume 可以被 Pod 内的多个容器共同挂载并读写。
3. **同生共死**：Pod 是一次性的、不可变的基础实体。如果 Pod 所在的宿主机宕机，Pod 会被销毁，控制器会在其他节点拉起一个**全新的 Pod**（拥有新的 IP 和 UID），而不会“迁移”旧的 Pod。

---

[← 上一篇 · dockershim 与运行时迁移](../容器/dockershim.md) · [本单元目录](../../CATALOG.md#unit-06) · [下一篇 · Pause 容器与 Pod 沙箱 →](../../基础概念/Pause%20容器.md)
