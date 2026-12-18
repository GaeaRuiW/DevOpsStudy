# channel 与 CSP 并发模型

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [16 Go 并发与语言基础](../../CATALOG.md#unit-16) · 第 02 课

> **学习目标**　有缓冲和无缓冲 channel 分别在何时阻塞？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · CSP 哲学：Go 并发的核心思想](#s01)
- [02 · Channel 类型：unbuffered vs buffered](#s02)
- [03 · Channel 底层结构：hchan](#s03)
- [04 · select 多路复用](#s04)
- [05 · for-range 遍历 channel](#s05)
- [06 · Channel 关闭规则](#s06)
- [07 · 方向限定：只发 / 只收](#s07)
- [08 · 常用并发模式](#s08)
- [09 · Channel vs Mutex：怎么选？](#s09)

</details>

> **延伸阅读**　[goroutine 与 GMP 调度模型](Day01-goroutine与GMP调度.md)、[sync 包与并发原语](Day03-sync包与并发原语.md)、[context 与任务取消](Day04-context包.md)、[锁](../../基础概念/锁.md)

---

<a id="s01"></a>

## 01 · CSP 哲学：Go 并发的核心思想

> **"Don't communicate by sharing memory; share memory by communicating."**

这句话是 Go 并发设计的灵魂。传统多线程编程的做法是：多个线程访问共享变量，用 [锁](../../基础概念/锁.md) 保护。Go 的做法是：goroutine 之间通过 channel 发送数据，**数据的所有权随消息传递而转移**。

```mermaid
graph LR
    subgraph SHARED ["传统模型：共享内存 + 锁"]
        T1["线程 A"] -->|"加锁 → 读写"| MEM["共享变量"]
        T2["线程 B"] -->|"加锁 → 读写"| MEM
    end

    subgraph CSP ["Go 模型：CSP + Channel"]
        G1["goroutine A"] -->|"ch <- data"| CH["channel"]
        CH -->|"data = <-ch"| G2["goroutine B"]
    end

    style SHARED fill:#fadbd8,stroke:#e74c3c
    style CSP fill:#d5f5e3,stroke:#27ae60
```

| 维度 | 共享内存 + 锁 | CSP + Channel |
|------|-------------|---------------|
| **数据保护** | 程序员手动加锁，容易忘、容易死锁 | channel 自带同步语义 |
| **耦合度** | 线程直接操作共享状态，强耦合 | goroutine 只通过 channel 交互，松耦合 |
| **心智负担** | 高（锁的粒度、顺序、嵌套） | 低（数据流动方向清晰） |
| **适用场景** | 高频读写同一个变量 | 流水线、扇出扇入、事件通知 |

---

<a id="s02"></a>

## 02 · Channel 类型：unbuffered vs buffered

```go
ch1 := make(chan int)    // unbuffered：容量为 0
ch2 := make(chan int, 5) // buffered：容量为 5
```

```mermaid
graph LR
    subgraph UB ["Unbuffered Channel（同步）"]
        direction LR
        GA["goroutine A<br/>ch <- 42"] ---|"A 阻塞，直到 B 来接收"| GB["goroutine B<br/>v := <-ch"]
    end

    subgraph BF ["Buffered Channel（异步）"]
        direction LR
        GA2["goroutine A<br/>ch <- 1<br/>ch <- 2<br/>ch <- 3"] --> BUF["缓冲区<br/>[1][2][3][ ][ ]<br/>cap=5"] --> GB2["goroutine B<br/>v := <-ch"]
    end

    style UB fill:#d6eaf8,stroke:#2980b9
    style BF fill:#fdebd0,stroke:#e67e22
```

| 特性 | Unbuffered (`make(chan T)`) | Buffered (`make(chan T, N)`) |
|------|----------------------------|----------------------------|
| **发送阻塞** | 直到有接收者 | 缓冲区满了才阻塞 |
| **接收阻塞** | 直到有发送者 | 缓冲区空了才阻塞 |
| **同步语义** | **强同步**——发送和接收必须配对握手 | **异步**——发送者无需等待接收者 |
| **典型用途** | 信号通知、goroutine 间精确同步 | 生产者-消费者、限流信号量 |

### 阻塞规则速记

```
发送 ch <- v：
  unbuffered → 阻塞，直到有人 <-ch 接收
  buffered   → buf 没满就写入，满了就阻塞

接收 v := <-ch：
  unbuffered → 阻塞，直到有人 ch<- 发送
  buffered   → buf 不空就读取，空了就阻塞

对 nil channel 操作 → 永久阻塞
对已关闭 channel 发送 → panic
对已关闭 channel 接收 → 立即返回零值
```

---

<a id="s03"></a>

## 03 · Channel 底层结构：hchan

channel 在 runtime 层是一个 `hchan` 结构体，核心是一个**环形缓冲区 + 互斥锁 + 等待队列**：

| 字段 | 作用 |
|------|------|
| `buf` | 指向环形缓冲区的指针（buffered channel 才有） |
| `sendx` / `recvx` | 环形缓冲区的写/读索引 |
| `qcount` | 缓冲区中当前的元素数量 |
| `dataqsiz` | 缓冲区总容量 |
| `lock` | 保护 hchan 所有字段的互斥锁 |
| `sendq` | 因缓冲区满而阻塞的发送者 goroutine 队列 |
| `recvq` | 因缓冲区空而阻塞的接收者 goroutine 队列 |

### 发送流程（ch <- v）

```mermaid
flowchart TB
    START["ch <- v"] --> LOCK["1. 加锁 hchan.lock"]
    LOCK --> CHECK_RECVQ{"2. recvq 有等待的接收者？"}
    CHECK_RECVQ -->|"有"| DIRECT["直接拷贝数据给接收者<br/>唤醒接收者 goroutine<br/>（跳过缓冲区！）"]
    CHECK_RECVQ -->|"没有"| CHECK_BUF{"3. 缓冲区满了？"}
    CHECK_BUF -->|"没满"| WRITE_BUF["数据写入 buf[sendx]<br/>sendx++, qcount++"]
    CHECK_BUF -->|"满了"| PARK["4. 当前 G 包装成 sudog<br/>挂到 sendq<br/>状态 → Gwaiting"]
    DIRECT --> UNLOCK["5. 解锁"]
    WRITE_BUF --> UNLOCK

    style DIRECT fill:#d5f5e3,stroke:#27ae60
    style PARK fill:#fadbd8,stroke:#e74c3c
```

---

<a id="s04"></a>

## 04 · select 多路复用

`select` 让一个 goroutine **同时等待多个 channel 操作**，哪个先就绪就执行哪个。

```go
select {
case msg := <-ch1:
    fmt.Println("从 ch1 收到:", msg)
case ch2 <- 42:
    fmt.Println("发送到 ch2 成功")
case <-time.After(3 * time.Second):
    fmt.Println("超时！")
default:
    fmt.Println("所有 channel 都没就绪，走 default")
}
```

| 规则 | 说明 |
|------|------|
| **随机选择** | 多个 case 同时就绪时，runtime **随机选一个**执行 |
| **default 分支** | 有 default 时，所有 case 都不就绪就走 default（非阻塞） |
| **无 default** | 所有 case 都不就绪时，goroutine **阻塞等待** |
| **nil channel** | case 中的 nil channel 永远不就绪，等于被禁用 |
| **空 select** | `select {}` 永久阻塞——常用于阻止 main 退出 |

---

<a id="s05"></a>

## 05 · for-range 遍历 channel

```go
ch := make(chan int, 3)

go func() {
    for i := 0; i < 3; i++ {
        ch <- i
    }
    close(ch) // 发送完毕，关闭 channel
}()

for v := range ch {
    fmt.Println(v) // 0, 1, 2
}
// channel 关闭 + 缓冲区读完 → 循环自动退出
```

> **重要**：如果不 `close(ch)`，`for range` 会永远阻塞 → goroutine 泄漏！

---

<a id="s06"></a>

## 06 · Channel 关闭规则

| 操作 | 已关闭的 channel | nil channel |
|------|-----------------|-------------|
| **发送 `ch <- v`** | **panic** | 永久阻塞 |
| **接收 `<-ch`** | 立即返回零值 | 永久阻塞 |
| **关闭 `close(ch)`** | **panic**（重复关闭） | **panic** |

**黄金法则**：
1. **只有发送者关闭 channel**——接收者永远不应该关闭
2. 多个发送者时，用额外的 done channel 或 context 来协调关闭
3. 接收时用双返回值检测关闭：`v, ok := <-ch`，`ok == false` 表示已关闭

---

<a id="s07"></a>

## 07 · 方向限定：只发 / 只收

```go
func producer(ch chan<- int) {
    ch <- 42
    // <-ch  // 编译错误！chan<- 不能接收
}

func consumer(ch <-chan int) {
    v := <-ch
    fmt.Println(v)
    // ch <- 1  // 编译错误！<-chan 不能发送
}

func main() {
    ch := make(chan int, 1) // 双向 channel
    go producer(ch)         // 隐式转换为 chan<-
    consumer(ch)            // 隐式转换为 <-chan
}
```

---

<a id="s08"></a>

## 08 · 常用并发模式

### 模式一：Done Channel（退出信号）

```go
func worker(done <-chan struct{}) {
    for {
        select {
        case <-done:
            fmt.Println("收到退出信号，清理资源...")
            return
        default:
            time.Sleep(100 * time.Millisecond)
        }
    }
}

func main() {
    done := make(chan struct{})
    go worker(done)
    time.Sleep(1 * time.Second)
    close(done) // 广播退出信号
}
```

### 模式二：Semaphore（信号量限流）

```go
sem := make(chan struct{}, 3) // 最多 3 个并发

for i := 0; i < 10; i++ {
    sem <- struct{}{} // 获取令牌
    go func(id int) {
        defer func() { <-sem }() // 归还令牌
        fmt.Printf("worker %d\n", id)
        time.Sleep(time.Second)
    }(i)
}
```

### 模式三：Pipeline（流水线）

```go
func gen(nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        for _, n := range nums {
            out <- n
        }
        close(out)
    }()
    return out
}

func sq(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        for n := range in {
            out <- n * n
        }
        close(out)
    }()
    return out
}

func main() {
    for v := range sq(gen(2, 3, 4)) {
        fmt.Println(v) // 4, 9, 16
    }
}
```

---

<a id="s09"></a>

## 09 · Channel vs Mutex：怎么选？

| 场景 | 推荐 | 原因 |
|------|------|------|
| **goroutine 间传递数据** | channel | 数据所有权转移，无竞态 |
| **保护共享状态（计数器、缓存）** | sync.Mutex | 锁更直接，性能更好 |
| **通知/信号（取消、超时）** | channel / context | close 广播机制天然适合 |
| **控制并发数** | buffered channel | 信号量模式 |
| **等待一组任务完成** | sync.WaitGroup | 专门为此设计 |

---

[← 上一篇 · goroutine 与 GMP 调度模型](Day01-goroutine与GMP调度.md) · [本单元目录](../../CATALOG.md#unit-16) · [下一篇 · sync 包与并发原语 →](Day03-sync包与并发原语.md)
