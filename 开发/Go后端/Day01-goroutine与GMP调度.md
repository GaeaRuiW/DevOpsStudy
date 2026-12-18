# goroutine 与 GMP 调度模型

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [16 Go 并发与语言基础](../../CATALOG.md#unit-16) · 第 01 课

> **学习目标**　用 G、M、P 描述一个 goroutine 从创建到执行的过程。

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · goroutine 的本质：用户态协程](#s01)
- [02 · GMP 模型详解](#s02)
- [03 · 调度流程：G 从哪里来，到哪里去](#s03)
- [04 · goroutine 的生命周期](#s04)
- [05 · 系统调用时 P 的解绑与交接](#s05)
- [06 · GOMAXPROCS 的含义与调优](#s06)
- [07 · 异步抢占（Go 1.14+）](#s07)
- [08 · goroutine 泄漏排查](#s08)
- [09 · 代码示例：观察 GMP 行为](#s09)

</details>

> **延伸阅读**　[进程线程协程](../../DevOps/操作系统/进程线程协程.md)、[上下文切换](../../DevOps/操作系统/上下文切换.md)、[channel 与 CSP 并发模型](Day02-channel与CSP并发模型.md)、[context 与任务取消](Day04-context包.md)

---

<a id="s01"></a>

## 01 · goroutine 的本质：用户态协程

goroutine 是 Go runtime 管理的**用户态轻量级线程**。它不是 OS 线程，内核对其一无所知——创建、调度、销毁全部由 Go runtime 在用户态完成。

| 维度 | OS 线程 | goroutine |
|------|---------|-----------|
| **创建者** | 内核（`pthread_create` / `clone`） | Go runtime（`go` 关键字） |
| **初始栈大小** | 1~8 MB（固定） | **2 KB**（动态增长，最大可达 1 GB） |
| **切换开销** | ~1-3 μs（陷入内核，保存/恢复寄存器，参见 [上下文切换](../../DevOps/操作系统/上下文切换.md)） | **~200 ns**（纯用户态，只切几个寄存器 + 栈指针） |
| **调度方式** | 内核抢占式调度 | Go runtime 协作式 + 异步抢占（Go 1.14+） |
| **单机并发量** | 数千~万级（受内存限制） | **百万级**（2KB × 100万 ≈ 2GB） |
| **标识** | 有 TID（线程 ID） | **没有 ID**（Go 故意不暴露，防止滥用 thread-local） |

### 栈的动态增长机制

goroutine 初始栈只有 2KB。当函数调用深度增加导致栈空间不够时，Go runtime 会触发 **栈扩容**：分配一块更大的栈（通常 2 倍），把旧栈内容拷贝过去，更新所有指向旧栈的指针。

```mermaid
graph LR
    subgraph INIT ["初始状态"]
        S1["goroutine 栈<br/>2 KB"]
    end
    subgraph GROW1 ["第一次扩容"]
        S2["goroutine 栈<br/>4 KB<br/>（copy + 指针修正）"]
    end
    subgraph GROW2 ["第二次扩容"]
        S3["goroutine 栈<br/>8 KB"]
    end
    S1 -->|"栈空间不足"| S2 -->|"继续不足"| S3

    style S1 fill:#d6eaf8,stroke:#2980b9
    style S2 fill:#d5f5e3,stroke:#27ae60
    style S3 fill:#fdebd0,stroke:#e67e22
```

> **对比 OS 线程**：线程栈大小在创建时就固定了（默认 8MB on Linux）。开 1000 个线程 = 8GB 栈内存。而 1000 个 goroutine 只需 2MB，差了 4000 倍。

---

<a id="s02"></a>

## 02 · GMP 模型详解

Go 的调度器是 **M:N 调度**——将 M 个 goroutine 映射到 N 个 OS 线程上运行。核心由三个实体组成：

```mermaid
graph TB
    subgraph GMP ["GMP 调度模型"]
        direction TB

        subgraph P1 ["P0（逻辑处理器）"]
            LQ1["本地队列<br/>G1 → G2 → G3"]
            M1["M0（OS 线程）"]
            G_RUN1["G1（运行中）"]
            M1 --- G_RUN1
        end

        subgraph P2 ["P1（逻辑处理器）"]
            LQ2["本地队列<br/>G4 → G5"]
            M2["M1（OS 线程）"]
            G_RUN2["G4（运行中）"]
            M2 --- G_RUN2
        end

        GQ["全局队列<br/>G6 → G7 → G8 → ..."]
    end

    style P1 fill:#d6eaf8,stroke:#2980b9
    style P2 fill:#d5f5e3,stroke:#27ae60
    style GQ fill:#fdebd0,stroke:#e67e22
```

| 实体 | 全称 | 说明 |
|------|------|------|
| **G**（Goroutine） | Goroutine | goroutine 本身，包含栈、程序计数器、状态等信息 |
| **M**（Machine） | OS Thread | 真正的操作系统线程，由内核调度，执行 G 的代码 |
| **P**（Processor） | 逻辑处理器 | **调度上下文**，持有本地运行队列。数量默认 = `GOMAXPROCS` = CPU 核心数 |

### 核心关系

- **G 必须绑定到 P 上才能被调度**。P 是 G 和 M 之间的桥梁。
- **M 必须持有一个 P 才能执行 G**。没有 P 的 M 会休眠。
- **P 的数量决定了并行度**。`GOMAXPROCS=4` 意味着最多同时有 4 个 goroutine 在物理 CPU 上并行执行。

---

<a id="s03"></a>

## 03 · 调度流程：G 从哪里来，到哪里去

```mermaid
flowchart TB
    NEW["go func() 创建新 G"] --> LOCAL{"当前 P 的本地队列满了？<br/>（容量 256）"}
    LOCAL -->|"没满"| PUSH_LOCAL["放入当前 P 的本地队列尾部"]
    LOCAL -->|"满了"| SPLIT["把本地队列前半部分 + 新 G<br/>一起放入全局队列"]

    subgraph SCHEDULE ["M 寻找可运行的 G（调度循环）"]
        direction TB
        S1["1. 从绑定的 P 的本地队列取"] --> S1_OK{"有吗？"}
        S1_OK -->|"有"| RUN["执行！"]
        S1_OK -->|"没有"| S2["2. 从全局队列取一批"]
        S2 --> S2_OK{"有吗？"}
        S2_OK -->|"有"| RUN
        S2_OK -->|"没有"| S3["3. 从其他 P 偷一半过来<br/>（Work Stealing）"]
        S3 --> S3_OK{"偷到了？"}
        S3_OK -->|"偷到了"| RUN
        S3_OK -->|"没偷到"| SLEEP["M 休眠，等待唤醒"]
    end

    style RUN fill:#d5f5e3,stroke:#27ae60
    style SLEEP fill:#fadbd8,stroke:#e74c3c
```

**调度优先级**：本地队列 → 全局队列 → Work Stealing（偷其他 P 的一半）

---

<a id="s04"></a>

## 04 · goroutine 的生命周期

```mermaid
stateDiagram-v2
    [*] --> Grunnable : go func() 创建
    Grunnable --> Grunning : 被 P 调度到 M 上执行
    Grunning --> Gwaiting : channel 阻塞 / IO / 锁 / sleep
    Gwaiting --> Grunnable : 条件满足，重新入队
    Grunning --> Grunnable : 时间片用完 / runtime.Gosched()
    Grunning --> Gdead : 函数执行完毕
    Gdead --> [*] : 被回收（放入 gFree 复用池）
```

| 状态 | 含义 | 触发场景 |
|------|------|---------|
| **Grunnable** | 可运行，排队等待调度 | 刚创建、被唤醒、被抢占 |
| **Grunning** | 正在某个 M 上执行 | 被调度器选中执行 |
| **Gwaiting** | 阻塞等待 | channel 操作、IO、`time.Sleep`、sync.Mutex |
| **Gdead** | 执行完毕 | 函数 return |

---

<a id="s05"></a>

## 05 · 系统调用时 P 的解绑与交接

这是常见要点。当 goroutine 执行**阻塞型系统调用**（如文件 IO、CGO 调用）时：

```mermaid
sequenceDiagram
    participant G1 as G1（goroutine）
    participant M1 as M1（OS 线程）
    participant P0 as P0（逻辑处理器）
    participant M2 as M2（新/空闲 OS 线程）

    Note over G1,P0: 正常运行：G1 在 M1 上执行，M1 持有 P0

    G1 ->> M1: 发起阻塞 syscall（如 read()）
    Note over M1: M1 陷入内核，被阻塞

    P0 ->> P0: sysmon 监控到 P0 被阻塞超过 10ms
    P0 ->> M2: P0 与 M1 解绑<br/>绑定到 M2（从空闲列表取或新建）

    Note over M2,P0: M2 + P0 继续调度<br/>本地队列里的 G2、G3...

    M1 -->> G1: syscall 返回
    Note over M1: M1 苏醒，尝试获取一个空闲 P
    M1 ->> M1: 如果没有空闲 P<br/>G1 放入全局队列<br/>M1 休眠
```

> **核心思想**：M 被阻塞不要紧，但 **P 绝不能被浪费**。P 是调度资源，必须第一时间被交给能干活的 M。

---

<a id="s06"></a>

## 06 · GOMAXPROCS 的含义与调优

`GOMAXPROCS` 设置的是 **P 的数量**，即最大并行执行 goroutine 的数量。

| 场景 | 建议值 | 原因 |
|------|--------|------|
| **纯 CPU 计算** | = CPU 核心数（默认值） | P 数量 = 核心数，每个核心跑满一个 G |
| **IO 密集型服务** | = CPU 核心数（默认值即可） | Go 的 netpoll 是非阻塞 IO，不会占用 M |
| **容器内（K8s Pod）** | 注意 [Cgroup](../../DevOps/操作系统/Cgroup.md) 限制！ | `runtime.NumCPU()` 可能返回宿主机核心数 |

### 容器环境的坑

在 [Cgroup](../../DevOps/操作系统/Cgroup.md) 限制了 CPU 的容器中，Go 默认的 `GOMAXPROCS` 会读取宿主机的 CPU 核心数，而不是容器分配的核心数。

**解决方案**：使用 Uber 开源的 `automaxprocs`：

```go
import _ "go.uber.org/automaxprocs"

// 自动读取 Cgroup 限制，设置正确的 GOMAXPROCS
// 容器 CPU limit = 4 → GOMAXPROCS = 4
```

---

<a id="s07"></a>

## 07 · 异步抢占（Go 1.14+）

Go 1.14 之前，调度器是**协作式**的——只在函数调用时插入调度检查点。如果一个 goroutine 跑一个死循环（无函数调用），它会霸占 M 永远不让出。

Go 1.14 引入**基于信号的异步抢占**：sysmon 监控线程发现某个 G 运行超过 10ms，会给对应的 M 发送 `SIGURG` 信号，强制触发调度。

---

<a id="s08"></a>

## 08 · goroutine 泄漏排查

goroutine 泄漏是 Go 后端服务的常见问题——goroutine 创建后永远不退出，内存持续增长。

```go
package main

import (
    "fmt"
    "runtime"
    "time"
)

func leakyFunction() {
    ch := make(chan int) // unbuffered channel
    go func() {
        val := <-ch // 永远没人往 ch 里发数据 → 永远阻塞 → 泄漏！
        fmt.Println(val)
    }()
    // 函数返回，但上面的 goroutine 还活着，永远阻塞
}

func main() {
    for i := 0; i < 10000; i++ {
        leakyFunction()
    }
    fmt.Println("goroutine 数量:", runtime.NumGoroutine()) // 10001！
    time.Sleep(time.Minute)
}
```

**排查手段**：

| 方法 | 说明 |
|------|------|
| `runtime.NumGoroutine()` | 打点上报到 Prometheus，持续增长 = 泄漏 |
| `pprof` | `go tool pprof http://localhost:6060/debug/pprof/goroutine`，查看哪些函数卡住了 |
| `goleak`（Uber 开源） | 单元测试中检测 goroutine 泄漏 |

**预防**：所有 goroutine 必须有退出机制——用 [context.WithCancel/Timeout](Day04-context包.md) 或 done channel 控制生命周期。

---

<a id="s09"></a>

## 09 · 代码示例：观察 GMP 行为

```go
package main

import (
    "fmt"
    "runtime"
    "sync"
    "time"
)

func main() {
    runtime.GOMAXPROCS(2)

    var wg sync.WaitGroup

    fmt.Printf("P 的数量 (GOMAXPROCS): %d\n", runtime.GOMAXPROCS(0))
    fmt.Printf("CPU 核心数: %d\n", runtime.NumCPU())
    fmt.Printf("启动前 goroutine 数: %d\n", runtime.NumGoroutine())

    for i := 0; i < 5; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            fmt.Printf("G%d 运行中, goroutine 总数: %d\n", id, runtime.NumGoroutine())
            time.Sleep(100 * time.Millisecond)
        }(i)
    }

    fmt.Printf("启动后 goroutine 数: %d\n", runtime.NumGoroutine())
    wg.Wait()
    fmt.Printf("结束后 goroutine 数: %d\n", runtime.NumGoroutine())
}
```

---

[← 学习路线](../../README.md) · [本单元目录](../../CATALOG.md#unit-16) · [下一篇 · channel 与 CSP 并发模型 →](Day02-channel与CSP并发模型.md)
