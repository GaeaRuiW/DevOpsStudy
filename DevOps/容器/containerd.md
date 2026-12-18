# containerd 与容器管理

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [05 容器隔离与运行时](../../CATALOG.md#unit-05) · 第 07 课

> **学习目标**　镜像拉取和容器启动时，containerd 分别负责什么？

## 01 · 本质：高层容器运行时（包工头）

`containerd` 是一种符合 OCI 标准的**高层容器运行时（High-level Runtime）**。
它曾经是 Docker Engine 的核心组件，后来 Docker 为了拥抱开源社区，将它剥离出来并捐赠给了 CNCF。如今，它已经取代 Docker 成为 Kubernetes 默认的底层容器运行时。

## 02 · 核心职责

虽然叫“运行时”，但 `containerd` 自己并不直接去启动容器（那是底层运行时 `runc` 的活）。它的主要职责是“管理和统筹”：
1. **镜像管理**：负责从 Registry（镜像仓库）拉取镜像、解压[分层](Docker%20镜像与容器生命周期.md)文件系统（通过 [OverlayFS](../../基础概念/OverlayFS.md)）并存储在宿主机上。
2. **网络与存储**：配合底层的 CNI（分配 IP）和 [CSI](../kubernetes/CSI.md)（挂载卷）打通容器的周边依赖。
3. **生命周期统筹**：接收来自 [Kubelet](../kubernetes/Kubelet.md) 的 [CRI](CRI.md) 请求，准备好运行环境后，呼叫 `containerd-shim` 和 `runc` 把容器跑起来。

## 03 · 为什么 K8s 选它？

相比于完整的 Docker Engine，`containerd` 去掉了 Swarm 编排、Docker CLI 等 Kubernetes 根本用不到的臃肿功能。它极其轻量、纯粹且稳定，是 K8s 节点上最完美的基础设施底座。

---

[← 上一篇 · 容器运行时与 OCI 规范](容器运行时.md) · [本单元目录](../../CATALOG.md#unit-05) · [下一篇 · containerd-shim 与进程托管 →](containerd-shim.md)
