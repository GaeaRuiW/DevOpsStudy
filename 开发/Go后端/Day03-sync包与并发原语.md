# sync 包与并发原语

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [16 Go 并发与语言基础](../../CATALOG.md#unit-16) · 第 03 课

> **学习目标**　共享状态、等待任务和一次性初始化各该选什么工具？

<details>
<summary>本篇目录 · 7 节</summary>

- [01 · sync.Mutex：互斥锁](#s01)
- [02 · sync.RWMutex：读写锁](#s02)
- [03 · sync.WaitGroup：等待一组 goroutine 完成](#s03)
- [04 · sync.Once：只执行一次](#s04)
- [05 · sync.Map：并发安全的 map](#s05)
- [06 · sync.Pool：对象复用，减少 GC 压力](#s06)
- [07 · 并发原语选型决策表](#s07)

</details>

> **延伸阅读**　[锁](../../基础概念/锁.md)、[分布式锁](../分布式系统/分布式锁.md)、[goroutine 与 GMP 调度模型](Day01-goroutine与GMP调度.md)、[channel 与 CSP 并发模型](Day02-channel与CSP并发模型.md)

---

<a id="s01"></a>

## 01 · sync.Mutex：互斥锁

`sync.Mutex` 是 Go 中最基础的锁，保证同一时刻只有一个 goroutine 进入临界区。

```go
var mu sync.Mutex
var count int

func increment() {
    mu.Lock()
    count++
    mu.Unlock()
}
```

### 正常模式 vs 饥饿模式

```mermaid
stateDiagram-v2
    [*] --> Normal : 默认
    Normal --> Starvation : 某个 waiter 等待超过 1ms
    Starvation --> Normal : 等待队列清空或当前 waiter 等待不足 1ms

    state Normal {
        [*] --> 自旋竞争
        自旋竞争 : 新来的 goroutine 自旋抢锁
        自旋竞争 : 吞吐量高，但可能饿死老 waiter
    }

    state Starvation {
        [*] --> 严格FIFO
        严格FIFO : 锁直接交给队列头部的 waiter
        严格FIFO : 新来的 goroutine 直接排队尾
    }
```

| 模式 | 行为 | 优点 | 缺点 |
|------|------|------|------|
| **正常模式** | 唤醒的 waiter 和新来的 goroutine **一起竞争** | 吞吐量高 | 可能饿死长时间等待的 goroutine |
| **饥饿模式** | 锁**直接交给**等待队列头部的 goroutine | 保证公平 | 吞吐量略降 |

---

<a id="s02"></a>

## 02 · sync.RWMutex：读写锁

读多写少的场景，用 `RWMutex` 比 `Mutex` 更高效：

```go
var rwmu sync.RWMutex
var config map[string]string

func readConfig(key string) string {
    rwmu.RLock()
    defer rwmu.RUnlock()
    return config[key]
}

func updateConfig(key, val string) {
    rwmu.Lock()
    defer rwmu.Unlock()
    config[key] = val
}
```

| 操作 | 已有读锁 | 已有写锁 |
|------|---------|---------|
| **再加读锁** | 可以（共享） | 阻塞 |
| **再加写锁** | 阻塞 | 阻塞 |

---

<a id="s03"></a>

## 03 · sync.WaitGroup：等待一组 goroutine 完成

```go
var wg sync.WaitGroup

for i := 0; i < 5; i++ {
    wg.Add(1) // 必须在 go 之前调用！
    go func(id int) {
        defer wg.Done()
        fmt.Printf("worker %d 完成\n", id)
    }(i)
}

wg.Wait() // 阻塞，直到计数器归零
```

| 坑 | 后果 | 正确做法 |
|----|------|---------|
| `wg.Add(1)` 放在 `go func()` 里面 | main 可能在 goroutine 启动前就 Wait() 返回 | 在启动 goroutine **之前**调用 Add |
| 忘记 `wg.Done()` | Wait() 永远阻塞 | 用 `defer wg.Done()` |
| 计数器变成负数 | **panic** | Done 次数不能超过 Add 次数 |

---

<a id="s04"></a>

## 04 · sync.Once：只执行一次

```go
var once sync.Once
var db *sql.DB

func GetDB() *sql.DB {
    once.Do(func() {
        db, _ = sql.Open("postgres", "...")
        fmt.Println("数据库连接已初始化")
    })
    return db
}
```

### 底层实现

```go
type Once struct {
    done uint32
    m    Mutex
}

func (o *Once) Do(f func()) {
    if atomic.LoadUint32(&o.done) == 0 { // 快路径
        o.doSlow(f)
    }
}

func (o *Once) doSlow(f func()) {
    o.m.Lock()
    defer o.m.Unlock()
    if o.done == 0 { // double-check
        defer atomic.StoreUint32(&o.done, 1)
        f()
    }
}
```

> **为什么不直接用 CAS？** 因为 `Do` 的语义是：当 `Do` 返回时，`f()` **一定已经执行完毕**。必须用 Mutex 保证所有人等到 `f()` 执行完毕。

---

<a id="s05"></a>

## 05 · sync.Map：并发安全的 map

### 内部双 map 架构

```mermaid
graph TB
    subgraph SYNCMAP ["sync.Map 内部结构"]
        READ["read map（只读，原子访问）<br/>无需加锁，极快"]
        DIRTY["dirty map（读写，需加锁）<br/>存放新写入的 key-value"]
        MISSES["misses: read 未命中计数器"]
    end

    READ -->|"miss 次数 >= dirty 长度"| PROMOTE["dirty 提升为新的 read"]

    style READ fill:#d5f5e3,stroke:#27ae60
    style DIRTY fill:#fdebd0,stroke:#e67e22
```

| 场景 | 适用？ | 原因 |
|------|--------|------|
| **读多写少** | 适用 | 大部分读走 read map，无锁 |
| **key 集合稳定** | 适用 | 新 key 写入 dirty，提升后读走 read |
| **频繁增删 key** | **不适用** | dirty 频繁重建，不如 `map + RWMutex` |

---

<a id="s06"></a>

## 06 · sync.Pool：对象复用，减少 GC 压力

```go
var bufPool = sync.Pool{
    New: func() interface{} {
        return new(bytes.Buffer)
    },
}

func handleRequest() {
    buf := bufPool.Get().(*bytes.Buffer)
    buf.Reset() // 复用前清空状态
    buf.WriteString("处理请求...")
    bufPool.Put(buf) // 用完放回
}
```

| 特性 | 说明 |
|------|------|
| **GC 时清空** | 每次 GC 都会清空 Pool 中的所有对象 |
| **P-local 缓存** | 每个 P 有自己的本地缓存，减少锁竞争 |
| **典型用途** | bytes.Buffer、JSON encoder、HTTP Context 复用 |

---

<a id="s07"></a>

## 07 · 并发原语选型决策表

| 需求 | 推荐原语 |
|------|---------|
| **互斥访问共享变量** | `sync.Mutex` |
| **读多写少** | `sync.RWMutex` |
| **等待一组 goroutine** | `sync.WaitGroup` |
| **只初始化一次** | `sync.Once` |
| **并发安全 map（读多/key 稳定）** | `sync.Map` |
| **并发安全 map（通用）** | `map + RWMutex` |
| **减少 GC（复用临时对象）** | `sync.Pool` |
| **原子计数器** | `sync/atomic` |
| **goroutine 间传递数据** | channel |
| **取消/超时传播** | context |

---

[← 上一篇 · channel 与 CSP 并发模型](Day02-channel与CSP并发模型.md) · [本单元目录](../../CATALOG.md#unit-16) · [下一篇 · context 与任务取消 →](Day04-context包.md)
