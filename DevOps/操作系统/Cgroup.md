# cgroups 与资源限制

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [05 容器隔离与运行时](../../CATALOG.md#unit-05) · 第 02 课

> **学习目标**　CPU 超限与内存超限时，内核的处理有何不同？

## 01 · 核心本质：限制你“能用多少”

如果说 [Namespace](Namespace.md) 解决了“隔离视野”，那么 **Cgroups (Control Groups)** 解决的就是“限制配额”。
作为一个层级树（Hierarchy Tree）结构的内核特性，Cgroups 负责对一组进程的资源（CPU、内存、磁盘 I/O 等）进行严格的限制、优先级分配和监控。

## 02 · K8s Request 与 Limit 的底层翻译

在 Kubernetes 调度与部署中，我们在 YAML 中写的 `resources.requests` 和 `limits`，最终都会被 kubelet 翻译成宿主机 Linux 系统上的 Cgroup 配置（通常位于 `/sys/fs/cgroup/kubepods/` 路径下）。
- **Request（请求量）**：**主要用于 Scheduler 调度器**。它告诉 K8s 这个 Pod 至少需要多少资源，用来决定把这个 Pod 丢到哪个节点上。
- **Limit（限制量）**：**真正落实到 Cgroup 子系统的硬性限制**。它决定了容器在宿主机上实际上线能跑多高。

## 03 · 可压缩资源 vs 不可压缩资源

### CPU（可压缩资源 / Compressible Resource）

CPU 是时间片资源。即使容器超过了限制，也不会被杀，只是会被“变慢”。
- **Limit 映射 -> `cpu.cfs_quota_us` / `cpu.cfs_period_us`**：
  CFS (完全公平调度器) 的硬性时间片限制。例如 period=100ms，quota=50ms，意味着容器在每 100ms 的周期内，最多只能占用 50ms 的 CPU。一旦用完，就会遭遇 **Throttling（CPU 限流）**，进程会被系统强制暂停挂起，直到下一个 100ms 周期到来。表现为 API 延迟飙升。
- **Request 映射 -> `cpu.shares`**：
  这是一种“相对权重”。比如容器 A 设为 1024，容器 B 设为 512。当宿主机 CPU **空闲时**，A 和 B 都能跑满；但当宿主机 CPU **满载争抢时**，调度器会保证 A 拿到的 CPU 时间是 B 的两倍。

### Memory（不可压缩资源 / Incompressible Resource）

内存是实打实的物理硬件。被用掉的内存不能像 CPU 时间片那样被凭空压缩或者抢回来。
- **Limit 映射 -> `memory.limit_in_bytes`**：
  当容器（及其内部的 Page Cache）使用的内存总和超过了这个限制值，Cgroups 的内存子系统会毫不留情地立即触发 **[Cgroup OOM](../../基础概念/Cgroup%20OOM.md)**。Linux 内核会直接 `kill` 掉容器内消耗内存最大的进程。在 K8s 的表现就是 Pod 出现 **`OOMKilled`** 并不断重启。

## 04 · 生产与 DevOps 视角的坑

1. **GPU 并不受 Cgroup 管辖**：在 AI 训练与推理中，GPU 资源其实**不是** Cgroup 原生的子系统。K8s 调度 GPU 依赖的是 [Device Plugin](../kubernetes/Device%20Plugin.md)（例如 nvidia-device-plugin），它是通过向容器挂载特定的设备描述符（如 `/dev/nvidia0`）来实现隔离的。
2. **Page Cache 导致误杀**：在排查 [Cgroup OOM](../../基础概念/Cgroup%20OOM.md) 时一定要注意，Cgroup 统计的内存不仅包含业务驻留内存（RSS），还包含容器读写文件产生的缓存（Page Cache）。如果容器疯狂刷日志或读取几十 GB 的 AI 模型文件，极易因为 Page Cache 撑爆 Limit 而导致程序被无辜杀掉。

---

[← 上一篇 · Linux Namespace 与资源隔离](Namespace.md) · [本单元目录](../../CATALOG.md#unit-05) · [下一篇 · 容器内存限制与 cgroup OOM →](../../基础概念/Cgroup%20OOM.md)
