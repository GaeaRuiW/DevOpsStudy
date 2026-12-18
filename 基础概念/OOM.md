# Linux OOM Killer 与内存回收

[首页](../README.md) / [课程目录](../CATALOG.md) / [02 Linux 进程与内存](../CATALOG.md#unit-02) · 第 16 课

> **学习目标**　内存紧张时，内核在什么条件下会选择终止进程？

## 01 · 本质：操作系统的“断臂求生”

当 Linux 系统的所有可用物理内存（包括可以被回收的 Page Cache 和 Swap 分区）都被彻底耗尽，无法再满足任何新的内存分配请求时，系统就会陷入 OOM 状态。
为了防止操作系统内核因为分配不出内存而直接崩溃（Kernel Panic），Linux 设计了 **OOM Killer** 机制。它的核心逻辑是：**找出一个最占内存、最“不重要”的进程，一刀杀掉它，把它的内存释放出来拯救系统**。

## 02 · OOM Killer 是如何选目标的？(`oom_score`)

内核会为系统中的每个进程打分，存放在 `/proc/<pid>/oom_score` 中。分数越高的进程，越容易被 OOM Killer 选中杀掉。
打分的主要依据包括：
1. **内存消耗（决定性因素）**：进程及其子进程消耗的物理内存越多，分数越高。
2. **存活时间**：运行时间越长的进程（往往是核心服务），分数会稍微降低。
3. **特权级别（Root）**：使用 Root 权限运行的进程，分数会降低，被杀的优先级变低。

## 03 · 如何保护关键服务不被误杀？

在 DevOps 和架构实践中，我们经常遇到如 MySQL、Redis 等核心服务因为某个不知名的脚本吃光内存而被 OOM Killer 误杀的情况。
解决方法是调整进程的 **`oom_score_adj`**（范围是 -1000 到 +1000）：
- 将关键进程的 `oom_score_adj` 设置为负数，降低其被杀的概率。
- 如果设置为 `-1000`，意味着该进程**免疫 OOM Killer**，系统死活都不会杀它。
- `echo -17 > /proc/<pid>/oom_score_adj`。

## 04 · AI 与大数据场景的重灾区

在跑 AI 大模型推理（尤其是并发过高时）、或者运行 Elasticsearch / Kafka 等重度依赖 JVM 的应用时，极易发生宿主机级别的 OOM。
如果发现服务莫名其妙消失，第一时间查看内核日志：
`dmesg -T | grep -i 'killed process'` 或 `grep "Out of memory" /var/log/syslog`。

---

[← 上一篇 · HugePages 与大页内存](HugePages.md) · [本单元目录](../CATALOG.md#unit-02) · [下一篇 · 文件描述符与资源上限 →](文件描述符.md)
