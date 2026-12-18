# Go 并发故障与泄漏排查

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [18 Go 性能与微服务](../../CATALOG.md#unit-18) · 第 03 课

> **学习目标**　如何判断死锁、数据竞争和 goroutine 泄漏？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · Goroutine 泄漏：最隐蔽的生产事故](#s01)
- [02 · Data Race：并发读写同一变量](#s02)
- [03 · 死锁：channel + mutex 的致命组合](#s03)
- [04 · `sync.WaitGroup` 计数器错误](#s04)
- [05 · 循环变量捕获陷阱](#s05)
- [06 · Channel 操作的致命错误](#s06)
- [07 · `select` 无 `default` 的隐患](#s07)
- [08 · `sync.Mutex` 拷贝陷阱](#s08)
- [09 · 陷阱速查表](#s09)

</details>

> **延伸阅读**　死锁的四个必要条件回顾 [锁](../../基础概念/锁.md)。goroutine 泄漏的本质是调度器无法回收——涉及 [GMP 调度器、Netpoll 与系统监控线程](Day18-GMP调度深度.md)。data race 检测依赖编译器插桩和 runtime 支持。

---

<a id="s01"></a>

## 01 · Goroutine 泄漏：最隐蔽的生产事故

Goroutine 泄漏 = **启动了 goroutine 却永远不会退出**，持续占用内存和调度资源，最终 OOM。

### 三大泄漏根因

```go
// 根因 1：忘记关闭 channel —— 接收方永远阻塞
func leak1() {
    ch := make(chan int)
    go func() {
        val := <-ch // 永远阻塞！因为没人往 ch 写数据，也没 close
        fmt.Println(val)
    }()
    // main 退出了，但那个 goroutine 还活着
}

// 根因 2：忘记取消 context —— goroutine 等 ctx.Done() 但 ctx 没人 cancel
func leak2() {
    ctx, cancel := context.WithCancel(context.Background())
    _ = cancel // cancel 从未被调用！
    go func() {
        <-ctx.Done() // 永远阻塞
    }()
}

// 根因 3：往无缓冲 channel 写入但没接收者
func leak3() {
    ch := make(chan int) // 无缓冲
    go func() {
        ch <- 42 // 永远阻塞！没人读
    }()
    // 主 goroutine 直接返回了
}
```

### 检测手段

| 手段 | 用途 | 示例 |
|------|------|------|
| `runtime.NumGoroutine()` | 运行时检查 goroutine 数量 | 在定时任务中打印，数量只增不减 = 泄漏 |
| `net/http/pprof` | HTTP 端点查看 goroutine 堆栈 | `curl localhost:6060/debug/pprof/goroutine?debug=2` |
| `go tool pprof` | 分析 goroutine profile | `go tool pprof http://localhost:6060/debug/pprof/goroutine` |
| `goleak` 库 | 单元测试自动检测泄漏 | `defer goleak.VerifyNone(t)` 放在测试开头 |

```go
// 使用 goleak 在单测中检测泄漏
import "go.uber.org/goleak"

func TestNoLeak(t *testing.T) {
    defer goleak.VerifyNone(t) // 测试结束时检查是否有残留 goroutine
    // ... 你的测试代码 ...
}
```

---

<a id="s02"></a>

## 02 · Data Race：并发读写同一变量

```go
// 经典 data race：两个 goroutine 同时读写 counter
func raceExample() {
    counter := 0
    var wg sync.WaitGroup
    for i := 0; i < 1000; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            counter++ // DATA RACE：非原子操作（读-改-写三步）
        }()
    }
    wg.Wait()
    fmt.Println(counter) // 结果不确定，可能远小于 1000
}
```

**检测**：`go build -race` 或 `go test -race` —— 编译器插桩，运行时检测并发访问冲突。

**三种修复方案对比**：

| 方案 | 代码 | 适用场景 |
|------|------|---------|
| `sync.Mutex` | `mu.Lock(); counter++; mu.Unlock()` | 通用场景 |
| `sync/atomic` | `atomic.AddInt64(&counter, 1)` | 简单计数器（无锁，性能最好） |
| Channel | 通过 channel 串行化操作 | 复杂逻辑需要顺序保证 |

---

<a id="s03"></a>

## 03 · 死锁：channel + mutex 的致命组合

```go
// 经典死锁：两个 goroutine 互等对方的 channel
func deadlockExample() {
    ch1 := make(chan int)
    ch2 := make(chan int)

    go func() {
        val := <-ch1  // 等 ch1 有数据
        ch2 <- val    // 然后往 ch2 写
    }()

    go func() {
        val := <-ch2  // 等 ch2 有数据
        ch1 <- val    // 然后往 ch1 写
    }()
    // 两个 goroutine 互相等待 → 死锁
}
```

**Go 的死锁检测**：runtime 检测到**所有 goroutine 都在阻塞**时报 `fatal error: all goroutines are asleep - deadlock!`。但如果只有部分 goroutine 死锁，runtime **检测不到** —— 这才是生产中的隐患。

---

<a id="s04"></a>

## 04 · `sync.WaitGroup` 计数器错误

```go
// 错误 1：Add 放在 goroutine 内部（可能 Wait 先于 Add 执行）
func wrongWG() {
    var wg sync.WaitGroup
    for i := 0; i < 10; i++ {
        go func() {
            wg.Add(1) // 太晚了！main 可能已经 Wait 返回
            defer wg.Done()
            doWork()
        }()
    }
    wg.Wait() // 可能在所有 Add 之前就返回了
}

// 正确写法：Add 必须在 go 之前
func correctWG() {
    var wg sync.WaitGroup
    for i := 0; i < 10; i++ {
        wg.Add(1) // 在主 goroutine 中 Add
        go func() {
            defer wg.Done()
            doWork()
        }()
    }
    wg.Wait()
}
```

| 错误 | 后果 | 修复 |
|------|------|------|
| `Add` 在 goroutine 内部 | `Wait` 提前返回 | `Add` 必须在 `go` 语句之前 |
| `Done` 忘记调用 | `Wait` 永远阻塞 | 用 `defer wg.Done()` 放函数开头 |
| 计数器变负数 | panic | 确保 `Add` 和 `Done` 数量匹配 |

---

<a id="s05"></a>

## 05 · 循环变量捕获陷阱

```go
// 经典 bug：所有 goroutine 打印同一个值
func loopTrap() {
    items := []string{"a", "b", "c", "d"}

    for _, v := range items {
        go func() {
            fmt.Println(v) // 所有 goroutine 共享同一个 v 变量！
        }()                // 打印结果：大概率全是 "d"（循环最后一个值）
    }
    time.Sleep(time.Second)
}
```

**原因**：Go 的 `for range` 循环中 `v` 是**同一个变量**，每次迭代只是被赋予新值。goroutine 闭包捕获的是变量的**地址**（引用），不是值。等 goroutine 实际执行时，循环早已结束，`v` 停留在最后一个值。

**修复方案**：

```go
// 方案 1：参数传值（Go 1.22 之前的标准做法）
for _, v := range items {
    go func(val string) { // 值拷贝到参数
        fmt.Println(val)
    }(v) // 将 v 的当前值传入
}

// 方案 2：局部变量拷贝
for _, v := range items {
    v := v // 创建新的局部变量 v，shadowing 外层的 v
    go func() {
        fmt.Println(v)
    }()
}

// 方案 3：Go 1.22+ 自动修复（推荐）
// Go 1.22 起，for range 每次迭代创建新变量，闭包捕获安全
// 但要理解 1.22 之前的行为！
```

---

<a id="s06"></a>

## 06 · Channel 操作的致命错误

| 操作 | 结果 | 场景 |
|------|------|------|
| 写入已关闭的 channel | **panic**: send on closed channel | 生产者不知道 channel 已被关闭 |
| 读取已关闭的 channel | 返回零值 + false | `val, ok := <-ch`，ok == false |
| 关闭已关闭的 channel | **panic**: close of closed channel | 多个 goroutine 都尝试关闭 |
| 读取 nil channel | **永远阻塞** | 未初始化的 channel |
| 写入 nil channel | **永远阻塞** | 未初始化的 channel |
| 关闭 nil channel | **panic** | 未初始化的 channel |

```go
// 安全关闭原则：只由发送方关闭 channel，接收方永远不关闭
// 多个发送方的情况：用 sync.Once 保证只关一次
var once sync.Once
closeCh := func() { once.Do(func() { close(ch) }) }
```

---

<a id="s07"></a>

## 07 · `select` 无 `default` 的隐患

```go
// 没有 default：阻塞直到某个 case 就绪
select {
case val := <-ch1:
    process(val)
case val := <-ch2:
    process(val)
// 如果 ch1 和 ch2 都没数据，goroutine 永远阻塞在这里
}

// 加 default：非阻塞检查
select {
case val := <-ch1:
    process(val)
default:
    // ch1 没数据，立即返回，不阻塞
}
```

---

<a id="s08"></a>

## 08 · `sync.Mutex` 拷贝陷阱

```go
type SafeCounter struct {
    mu sync.Mutex // 内嵌 mutex
    n  int
}

// 值传递会拷贝 mutex → 拷贝出的锁和原锁无关 → 失去保护
func wrongPass(c SafeCounter) { // 值拷贝！mutex 被复制
    c.mu.Lock()   // 锁的是副本，不是原件
    c.n++
    c.mu.Unlock()
}

// 正确：传指针
func rightPass(c *SafeCounter) {
    c.mu.Lock()
    c.n++
    c.mu.Unlock()
}
```

**检测**：`go vet` 会检测 mutex 拷贝（`passes lock by value: sync.Mutex`）。

---

<a id="s09"></a>

## 09 · 陷阱速查表

| 陷阱 | 检测方式 | 修复方案 |
|------|---------|---------|
| Goroutine 泄漏 | `goleak`、pprof | 确保 channel 关闭 / context 取消 |
| Data Race | `go test -race` | mutex / atomic / channel 串行化 |
| 死锁 | runtime 检测（全阻塞时） | 固定加锁顺序、超时机制 |
| WaitGroup 错误 | 逻辑审查 | `Add` 在 `go` 前，`defer Done` |
| 循环变量捕获 | `go vet`（部分） | 参数传值 / 局部变量拷贝 / Go 1.22+ |
| 写关闭 channel | runtime panic | 只由发送方关闭，`sync.Once` |
| 读 nil channel | 永远阻塞 | 初始化检查 |
| Mutex 拷贝 | `go vet` | 传指针 |

---

[← 上一篇 · Fan-in、Fan-out 与并发流水线](Day16-Fan-in%20Fan-out%20Pipeline.md) · [本单元目录](../../CATALOG.md#unit-18) · [下一篇 · GMP 调度器、Netpoll 与系统监控线程 →](Day18-GMP调度深度.md)
