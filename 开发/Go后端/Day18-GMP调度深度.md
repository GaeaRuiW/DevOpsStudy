# GMP 调度器、Netpoll 与系统监控线程

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [18 Go 性能与微服务](../../CATALOG.md#unit-18) · 第 04 课

> **学习目标**　网络调用阻塞后，调度器如何让其他任务继续运行？

> **延伸阅读**　GMP 模型本质是**用户态调度器**，理解它需要先理解内核态的进程/线程切换——详见 [进程线程协程](../../DevOps/操作系统/进程线程协程.md)、[上下文切换](../../DevOps/操作系统/上下文切换.md)。Go 的网络 I/O 不会阻塞线程，因为底层走 netpoll（基于 [IO模型](../../DevOps/操作系统/IO模型.md) 的 epoll）。

---

## 01 · GMP 核心模型回顾

```mermaid
graph TB
    subgraph GMP ["GMP 调度模型"]
        direction TB
        G1["G (goroutine)<br/>2KB 初始栈<br/>用户态调度"]
        M1["M (Machine/Thread)<br/>OS 线程<br/>执行 G 的载体"]
        P1["P (Processor)<br/>逻辑处理器<br/>持有本地队列"]
    end

    subgraph QUEUE ["队列体系"]
        LQ["P 的本地队列<br/>（max 256 个 G）"]
        GQ["全局队列<br/>（兜底）"]
        NP["Netpoll 队列<br/>（I/O 就绪的 G）"]
    end

    G1 -->|"绑定到"| P1
    P1 -->|"绑定到"| M1
    P1 --> LQ
    GQ -.->|"本地队列空时<br/>偷取"| LQ
    NP -.->|"I/O 就绪"| LQ

    style GMP fill:#d6eaf8,stroke:#2980b9
    style QUEUE fill:#d5f5e3,stroke:#27ae60
```

| 组件 | 数量 | 本质 | 关键属性 |
|------|------|------|---------|
| **G** | 数十万~百万 | goroutine 实例 | 2KB 初始栈，可动态增长到 1GB |
| **M** | 通常几十个 | OS 线程 | 上限默认 10000（`debug.SetMaxThreads`） |
| **P** | = GOMAXPROCS | 逻辑处理器 | 持有本地运行队列，最多 256 个 G |

---

## 02 · Netpoll（网络轮询器）

Go 的 net 包底层全部走 **netpoll**——基于 epoll（Linux）/ kqueue（macOS）的非阻塞 I/O。

```mermaid
sequenceDiagram
    participant G as Goroutine
    participant R as Runtime
    participant NP as Netpoll (epoll)
    participant K as Kernel

    G->>R: 1. conn.Read()
    R->>K: 2. 非阻塞 read() → EAGAIN
    R->>NP: 3. 注册 fd 到 epoll
    R->>R: 4. gopark(G)（G 挂起，M 空闲去执行其他 G）
    K-->>NP: 5. 数据到达，epoll_wait 返回 fd
    NP->>R: 6. goready(G)（G 变为可运行状态）
    R->>G: 7. G 继续执行 Read
```

**关键理解**：Go 的 `conn.Read()` **看起来**是阻塞的（同步编程风格），但**底层是非阻塞的**——goroutine 被挂起（gopark），M 去执行其他 G，完全不浪费线程。这就是 Go 能用同步代码写出异步性能的核心秘密。

---

## 03 · Sysmon 线程：调度器的守护者

sysmon 是一个特殊的 M，**不绑定任何 P**，独立运行。它的职责：

| 功能 | 具体行为 |
|------|---------|
| **抢占长时间运行的 G** | 运行超过 10ms 的 G 被设置抢占标志（Go 1.14+ 发 SIGURG 信号） |
| **回收空闲 P** | 如果 M 被阻塞 syscall 卡住，sysmon 把 P 夺回给其他空闲 M |
| **检查 netpoll** | 如果上次 netpoll 超过 10ms，触发一次轮询，唤醒就绪的 G |
| **强制 GC** | 如果 2 分钟没有 GC，强制触发一次 |

> **连接 [IO模型](../../DevOps/操作系统/IO模型.md)**：sysmon 定期调用 `netpoll` 检查 epoll 就绪队列，将 I/O 就绪的 goroutine 注入 P 的本地队列。这是"Go 的 goroutine 做 I/O 不阻塞线程"的底层保障。

---

## 04 · 调度流程全景

```mermaid
graph TB
    START["新 G 被创建<br/>go func()"] -->|"1"| LQ["放入当前 P 的<br/>本地队列尾部"]
    LQ -->|"本地队列满<br/>（256 个）"| GQ["放入全局队列"]

    SCHED["M 需要找 G 执行"] -->|"2. 优先"| LQ2["从本地队列头部取"]
    LQ2 -->|"本地空了"| GQ2["从全局队列批量取<br/>（取 max(1, len/GOMAXPROCS+1) 个）"]
    GQ2 -->|"全局也空了"| STEAL["从其他 P 偷取一半<br/>（Work Stealing）"]
    STEAL -->|"都偷不到"| NP2["检查 Netpoll<br/>有无 I/O 就绪的 G"]
    NP2 -->|"都没有"| SPIN["自旋等待 / 休眠"]

    style START fill:#fdebd0,stroke:#e67e22
    style STEAL fill:#d6eaf8,stroke:#2980b9
    style NP2 fill:#d5f5e3,stroke:#27ae60
```

**调度顺序优先级**：本地队列 → 全局队列 → Work Stealing → Netpoll → 休眠

---

[← 上一篇 · Go 并发故障与泄漏排查](Day17-Go并发陷阱.md) · [本单元目录](../../CATALOG.md#unit-18) · [下一篇 · Go GC 调优与 pprof 分析 →](Day19-GC与性能调优.md)
