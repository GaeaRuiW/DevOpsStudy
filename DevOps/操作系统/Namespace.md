# Linux Namespace 与资源隔离

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [05 容器隔离与运行时](../../CATALOG.md#unit-05) · 第 01 课

> **学习目标**　同一进程在容器内外为什么可以看到不同的 PID？

## 01 · 核心本质：并不是虚拟机，而是“障眼法”

很多初学者认为容器是轻量级的虚拟机。但在系统架构层面，**容器只不过是一个被打上了各种 Namespace 标签的普通 Linux [进程](进程线程协程.md)**。
虚拟机是通过 Hypervisor 虚拟化了完整的硬件和 OS，开销极大。而容器则是通过 Linux Namespace 实现了**资源视图上的隔离**，让进程误以为自己独占了整个操作系统。
> **一句话总结**：Namespace 解决的是“**你能看见什么**”（隔离），而不是“你能用多少”（限制，这是 [Cgroup](Cgroup.md) 的工作）。

## 02 · Linux 的 8 大 Namespace

在现代 Linux 内核中，一共有 8 种 Namespace。在 DevOps 日常中最常遇到的是前 4 种：
1. **PID Namespace（进程隔离）**：容器里的第一个进程 PID 是 1，但它在宿主机上其实对应着一个普通的 PID（如 12345）。
2. **Mount Namespace（文件系统隔离）**：给容器提供独立的 `/` 根目录。真正的容器 rootfs 是 Mount Namespace 和 **[OverlayFS](../../基础概念/OverlayFS.md) (联合文件系统)** 的结合，底层是只读的镜像层（lowerdir），上层是容器可写层（upperdir）。
3. **Network Namespace（网络隔离）**：提供独立的网卡（eth0）、IP、路由表。容器内部的网络通常通过 **veth pair** 技术打通：veth 的一端是容器内的 `eth0`，另一端挂在宿主机的网桥（如 `docker0` 或 `cni0`）上。
4. **User Namespace（安全与用户隔离）**：提供了 UID/GID 映射机制。容器内虽然看起来是 `root` (UID 0)，但在宿主机视角下，可能只是个权限极低的普通用户（如 UID 100000），这是容器防逃逸的最核心安全机制。
5. **IPC Namespace**：隔离进程间通信（如信号量、消息队列）。
6. **UTS Namespace**：隔离主机名（Hostname）和域名。
7. **Cgroup Namespace**：隐藏宿主机的 [Cgroup](Cgroup.md) 拓扑，防止容器内部越权修改限制。
8. **Time Namespace**：隔离系统时间，常用于容器的热迁移（Checkpoint/Restore）。

## 03 · Kubernetes Pod 视角的 Namespace

在 K8s 架构中，**Pod 并不是一个单独的物理容器，而是一组共享了某些 Namespace 的容器集合**。
- K8s 启动一个 Pod 时，会最先拉起一个极其微小的 **[Pause 容器](../../基础概念/Pause%20容器.md)**（也叫 Infra 容器）。
- [Pause 容器](../../基础概念/Pause%20容器.md)唯一的核心作用，就是去向系统申请并**持有一个 Network Namespace 和 IPC Namespace**。
- 随后启动的业务容器和 Sidecar 容器，**都不会自己去申请独立网络，而是全部加入到 [Pause 容器](../../基础概念/Pause%20容器.md)的 Namespace 里**。
- **结论**：这就是为什么同一个 Pod 里的多个容器可以通过 `localhost` 互相访问，因为它们在底层实际上共享着同一张虚拟网卡和网络协议栈。

---

[← 上一篇 · RDMA 与 RoCEv2 网络](../网络/RDMA与RoCEv2.md) · [本单元目录](../../CATALOG.md#unit-05) · [下一篇 · cgroups 与资源限制 →](Cgroup.md)
