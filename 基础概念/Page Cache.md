# Page Cache 与文件读写

[首页](../README.md) / [课程目录](../CATALOG.md) / [03 Linux I/O 与排障](../CATALOG.md#unit-03) · 第 03 课

> **学习目标**　重复读同一个文件时，如何判断数据是否来自内存？

## 01 · 本质：操作系统的磁盘 I/O 加速器

Page Cache 是 Linux 操作系统层面最核心的缓存机制。它的基本逻辑是：**利用宿主机空闲的物理内存，把曾经读写过的磁盘文件数据缓存起来**。
- **读加速**：当你第二次读取同一个文件时，OS 直接从内存里的 Page Cache 把数据塞给你，完全不需要去碰缓慢的机械硬盘或 SSD。
- **写加速**：当程序写入文件时，其实是先写到内存的 Page Cache 里（这部分页被称为 **Dirty Pages 脏页**），程序会立刻以为写入成功了。随后操作系统会在后台慢慢把这些脏页刷入（Flush）真正的物理磁盘中。

## 02 · 容器与 DevOps 视角的“致命坑点”

在传统的虚拟机时代，Page Cache 是大功臣。但在 Docker 和 Kubernetes 的 [Cgroup](../DevOps/操作系统/Cgroup.md) 资源限制时代，它却是一个极容易让人踩坑的隐形杀手。

1. **引发莫名的 [Cgroup OOM](Cgroup%20OOM.md)**：
   Cgroup 在计算一个容器“究竟用了多少内存”时，**默认是把业务进程驻留内存（RSS）和该容器产生的 Page Cache 算在一起的**。
   如果你在容器里疯狂刷写日志（例如 Java 日志没做滚动），或者跑 AI 推理时高频读取几十 GB 的大模型权重，会产生巨量的 Page Cache。当 `RSS + Page Cache > limits.memory` 时，容器就会瞬间被 K8s **OOMKilled**。
2. **如何破局？**：
   - 现代较新的 Linux 内核在触碰 Cgroup 极限时，会优先尝试回收 Page Cache，而不是直接杀进程。但在突发的极高 I/O 情况下依然容易翻车。
   - 正确做法是：如果是应用的高频日志，必须使用 `emptyDir` 或外挂 [PVC](../DevOps/kubernetes/PVC.md)。如果你把文件写在通过 [OverlayFS](OverlayFS.md) 挂载的容器可写层里，不仅会引发极其严重的 I/O 性能灾难，还会导致不可控的 Page Cache 膨胀。对于大型模型文件，尽量使用 **[mmap](mmap.md)** 进行零拷贝映射并由宿主机统一管理缓存，避免多容器重复计算 Cache。

---

[← 上一篇 · 阻塞 I/O、非阻塞 I/O 与 epoll](../DevOps/操作系统/IO模型.md) · [本单元目录](../CATALOG.md#unit-03) · [下一篇 · DMA 与设备数据传输 →](DMA.md)
