# 进程间通信机制

[首页](../README.md) / [课程目录](../CATALOG.md) / [02 Linux 进程与内存](../CATALOG.md#unit-02) · 第 08 课

> **学习目标**　按数据量和通信范围选择管道、共享内存或套接字。

进程间通信（Inter-Process Communication, IPC）用于不同进程间的数据交换与同步。

## 01 · 为什么需要 IPC（本质）

```mermaid
graph TB
    subgraph ProcessA [进程 A - 用户态]
        AppA[业务逻辑 A]
    end

    subgraph ProcessB [进程 B - 用户态]
        AppB[业务逻辑 B]
    end

    subgraph Kernel [内核态 Kernel Space]
        Pipe[管道 / 消息队列]
        Shm[共享内存]
        Signal[信号机制]
    end

    AppA -.->|虚拟内存隔离, 无法直接访问| AppB
    AppA <==>|系统调用| Pipe
    AppB <==>|系统调用| Pipe
    AppA <==>|直接映射| Shm
    AppB <==>|直接映射| Shm
```

操作系统的核心设计之一是进程隔离：每个进程拥有独立的[虚拟内存空间](虚拟内存空间.md)，A 进程无法直接访问 B 进程内存。
但现实业务中进程必须协作（如 Nginx Master/Worker、管道命令 `ps aux | grep java`）。
因此内核提供 IPC 机制，作为隔离墙上的“安全门”，由内核负责仲裁与转发。

## 02 · Linux 六大 IPC 机制（及生产场景）

1. **管道（Pipe/FIFO）**
   - 原理：内核中的单向缓冲区。
   - 特点：匿名管道仅适用于父子进程（依赖 `fork()` 继承 [文件描述符](文件描述符.md) fd）；命名管道可跨无亲缘进程。
   - DevOps 场景：`cat error.log | grep Exception`，`|` 就是匿名管道。

2. **信号（Signal）**
   - 原理：异步通知机制，类似软件层面的中断。
   - DevOps 场景（关键）：
     - K8s 优雅停机：`kubectl delete pod` 发送 `SIGTERM`，未处理会在 grace period 后被 `SIGKILL`。
     - Nginx 热加载：`nginx -s reload` 向 Master 发送 `SIGHUP`。

3. **共享内存（Shared Memory）**
   - 原理：修改[页表](页表.md)，让不同进程的虚拟地址映射到同一块物理内存，零拷贝。
   - 痛点：并发写入需配合信号量或**互斥[锁](锁.md)**。
   - 架构场景：
     - PostgreSQL 的 Shared Buffers。
     - Nginx Worker 的限流统计与 Session 缓存（Slab）。

4. **信号量（Semaphore）**
   - 原理：系统级计数器，用于进程间同步与互斥。
   - 常与共享内存配合，控制并发访问数量。

5. **消息队列（Message Queue - System V / POSIX）**
   - 原理：内核中的消息链表，发送端写入消息块，接收端按需读取。
   - 现状：单机 OS 级 MQ 使用减少，多转向 Kafka/RabbitMQ 等网络 MQ。

6. **套接字（Socket / Unix Domain Socket）**
   - 原理：既可跨主机通信（[TCP](../DevOps/网络/tcp.md)/[UDP](../DevOps/网络/udp.md)），也可同主机通信（UDS）。
   - UDS 无需完整 TCP/IP 栈，性能通常优于 127.0.0.1 回环。
   - DevOps 场景（关键）：
     - Docker Daemon 默认监听 `/var/run/docker.sock`。
     - Service Mesh 中 Sidecar 与本地进程常用 UDS。

## 03 · 3 句话总结（压缩记忆）

- **本质**：IPC 是打破进程隔离墙的合法门路，必须通过内核介入。
- **选型**：最快用共享内存，异步控制用信号，同机流式通信优选 Unix 套接字。
- **云原生**：容器通过 IPC Namespace 限制通信；同一 Pod 可共享 IPC Namespace。

---

[← 上一篇 · 上下文切换与调度开销](../DevOps/操作系统/上下文切换.md) · [本单元目录](../CATALOG.md#unit-02) · [下一篇 · 锁与并发访问 →](锁.md)
