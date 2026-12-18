## Cgroup OOM (K8s 容器的隐形杀手)

### 本质：并非真没内存，而是“额度用光了”
在传统的操作系统中，[[OOM]] 通常意味着整个机器的物理内存都被彻底耗尽了。
但是在容器化（Docker / Kubernetes）时代，更常见的是 **Cgroup OOM**。
它是 Linux 内核通过 Cgroups (Control Groups) 资源限制机制触发的一种**局部 OOM**。

### 触发原理
当你给一个容器（Pod）设置了 `memory.limit` 时，Cgroups 会死死盯着这个容器内所有进程的内存使用总和。
- 如果该容器的内存使用量**超过了限制值**（尽管此时宿主机可能还有几百 GB 的空闲物理内存）。
- Cgroups 的内存子系统会**毫不留情地立即触发 OOM**，直接杀掉容器内占用内存最大的进程。
- 此时在 Kubernetes 中，你会看到该 Pod 被标记为 **`OOMKilled`**，随后被 Kubelet 重启。

### 为什么 Cgroup OOM 让人头疼？（Page Cache 的坑）
很多 DevOps 在排查 Cgroup OOM 时，发现应用的业务内存（RSS）明明只用了 2GB，但容器的 Limit 是 4GB，为什么还是被 `OOMKilled` 了？
**真相：Cgroups 计算内存使用量时，默认把 Page Cache（文件系统缓存）也算进去了！**
- 如果你的应用疯狂读写文件（比如 Java 疯狂打日志、或者 AI 推理时频繁从磁盘读取模型权重），这些文件的数据会进入 Page Cache。
- Page Cache 不断膨胀，当业务内存 + Page Cache > `memory.limit` 时，如果不及时回收，就会触发 Cgroup OOM。
*(在较新的内核版本中，这个问题得到了缓解，内核会尽量先回收 Page Cache 而不是直接杀进程，但突发的大量 I/O 依然可能导致回收不及而触发 OOM)。*

### JVM 与 Cgroup OOM 的世纪恩怨
老版本的 Java (JDK 8u191 之前) **不认识 Cgroups 的限制**。它去读取系统可用内存时，直接读到的是宿主机的物理内存总大小。
结果：一台 64GB 宿主机上的一个分配了 4GB Limit 的 Java 容器，JVM 会误以为自己有 64GB 内存可以用，于是疯狂分配堆内存。一旦超过 4GB，瞬间被 Cgroup OOM 猎杀。
**解法**：升级 JDK，或者加上 `-XX:+UnlockExperimentalVMOptions -XX:+UseCGroupMemoryLimitForHeap`。

### 排查指令
如果容器莫名重启，可以通过查看宿主机的 Kubelet 日志，或者 `dmesg -T` 找到类似 `Memory cgroup out of memory: Killed process 1234 (java)` 的报错。
