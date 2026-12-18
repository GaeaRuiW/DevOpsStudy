# Go 内存分配与垃圾回收

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [16 Go 并发与语言基础](../../CATALOG.md#unit-16) · 第 06 课

> **学习目标**　变量何时逃逸到堆上，频繁分配怎样影响 GC？

<details>
<summary>本篇目录 · 11 节</summary>

- [01 · 栈 vs 堆：Go 的内存分配基础](#s01)
- [02 · 常见的逃逸场景](#s02)
- [03 · Go 内存分配器：tcmalloc 启发的多级缓存](#s03)
- [04 · GC 演进：从全量 STW 到并发三色标记](#s04)
- [05 · 三色标记算法详解](#s05)
- [06 · 写屏障：为什么需要，怎么工作](#s06)
- [07 · GC 触发条件与 GOGC 调优](#s07)
- [08 · sync.Pool 与 GC](#s08)
- [09 · 容器中的 Go 内存行为与 OOM 排查](#s09)
- [10 · runtime.MemStats 关键字段速查](#s10)
- [11 · 减少 GC 压力的实战策略](#s11)

</details>

> 关联知识：[Go 接口与错误处理](Day05-interface与error.md)（interface 导致逃逸）、[内存管理](../../DevOps/操作系统/内存管理.md)（OS 层面虚拟内存/Page Cache）、[Cgroup](../../DevOps/操作系统/Cgroup.md)（容器内存限制）

---

<a id="s01"></a>

## 01 · 栈 vs 堆：Go 的内存分配基础

Go 编译器在编译期通过**逃逸分析（Escape Analysis）**决定变量分配在栈还是堆：

| 对比 | 栈（Stack） | 堆（Heap） |
|------|-------------|------------|
| 分配速度 | 极快，移动栈指针即可 | 较慢，需要内存分配器介入 |
| 回收方式 | 函数返回自动回收 | 需要 GC 回收 |
| 生命周期 | 函数作用域内 | 跨越函数作用域 |
| GC 压力 | 无 | 有 |

**逃逸分析实战**：用 `go build -gcflags="-m"` 查看编译器决策：

```go
// escape_demo.go
package main

func noEscape() int {
    x := 42       // x 分配在栈上，函数返回后自动回收
    return x       // 返回值拷贝，x 不逃逸
}

func escapeToHeap() *int {
    x := 42       // x 会逃逸到堆！因为返回了指向它的指针
    return &x      // 编译器: "moved to heap: x"
}

func escapeViaInterface() {
    x := 42
    fmt.Println(x) // x 逃逸！因为 Println 参数是 interface{}
}
```

```bash
$ go build -gcflags="-m" escape_demo.go
# 输出示例:
# ./escape_demo.go:8:2: moved to heap: x     (返回指针导致逃逸)
# ./escape_demo.go:13:13: x escapes to heap   (interface{} 转换导致逃逸)
```

<a id="s02"></a>

## 02 · 常见的逃逸场景

| 场景 | 示例 | 原因 |
|------|------|------|
| 返回局部变量指针 | `return &x` | 调用方需要访问，不能在栈上回收 |
| 赋值给 interface | `var i interface{} = x` | interface 的 data 字段是指针 |
| 闭包引用局部变量 | `func() { use(x) }` | 闭包生命周期可能超过函数 |
| 发送指针到 channel | `ch <- &x` | 编译器无法确定接收方 |
| slice/map 存储指针 | `s = append(s, &x)` | 底层数组可能在堆上 |
| 栈空间不足 | 超大数组或深递归 | 超出 goroutine 初始栈大小 |

---

<a id="s03"></a>

## 03 · Go 内存分配器：tcmalloc 启发的多级缓存

Go 的内存分配器受 Google tcmalloc 启发，采用**多级缓存**架构来减少锁竞争：

```mermaid
graph TB
    subgraph "每个 P（逻辑处理器）"
        A[mcache<br/>无锁本地缓存]
    end
    A -->|"本地缓存用尽"| B[mcentral<br/>全局中心缓存，按 size class 管理<br/>有锁但粒度细]
    B -->|"中心缓存也不够"| C[mheap<br/>全局堆，管理所有 span<br/>向 OS 申请/归还内存]
    C -->|"mmap/sysCall"| D[操作系统]

    style A fill:#4CAF50,color:#fff
    style B fill:#FF9800,color:#fff
    style C fill:#f44336,color:#fff
```

**分配流程**：

1. **微对象（<16B）**：使用 mcache 的 tiny allocator，多个微对象合并到一个 16B 块中
2. **小对象（16B-32KB）**：根据大小找到对应的 size class，从 mcache 的 mspan 空闲列表分配
3. **大对象（>32KB）**：直接从 mheap 分配，跳过 mcache 和 mcentral

| 对象大小 | 分配路径 | 特点 |
|----------|----------|------|
| < 16 字节 | mcache tiny allocator | 合并分配，极快 |
| 16B ~ 32KB | mcache → mcentral → mheap | 按 size class 分配 |
| > 32KB | 直接 mheap | 大对象单独管理 |

---

<a id="s04"></a>

## 04 · GC 演进：从全量 STW 到并发三色标记

```mermaid
timeline
    title Go GC 演进历程
    Go 1.1 : 全量 STW 标记清除<br/>暂停时间可达秒级
    Go 1.3 : 标记阶段并发化<br/>但仍有较长 STW
    Go 1.5 : 并发三色标记清除<br/>STW 降至 10ms 级别
    Go 1.8 : 混合写屏障<br/>STW 降至亚毫秒级
    Go 1.19 : GOMEMLIMIT<br/>soft memory limit
```

当前 Go（1.8+）使用的是**并发三色标记清除 + 混合写屏障**。

---

<a id="s05"></a>

## 05 · 三色标记算法详解

GC 将堆上的对象标记为三种颜色：

| 颜色 | 含义 | 状态 |
|------|------|------|
| **白色** | 未被访问 | GC 结束后如果仍为白色，将被回收 |
| **灰色** | 已被发现，但子引用尚未扫描 | 在工作队列中待处理 |
| **黑色** | 已被发现且子引用已全部扫描 | 确认存活 |

```mermaid
graph TD
    subgraph "三色标记过程"
        A["1. 初始状态<br/>所有对象为白色"] --> B["2. 从根集出发<br/>根引用的对象标灰"]
        B --> C["3. 扫描灰色对象<br/>子引用标灰，自身变黑"]
        C --> D{"还有灰色对象？"}
        D -->|"有"| C
        D -->|"没有"| E["4. 清除所有白色对象<br/>（不可达，回收）"]
    end
```

**根集（Root Set）**：全局变量、goroutine 栈上的指针、寄存器中的指针。

**关键不变量（Tri-color Invariant）**：黑色对象不能直接指向白色对象。如果违反这个约束，会导致存活对象被错误回收。

---

<a id="s06"></a>

## 06 · 写屏障：为什么需要，怎么工作

GC 和应用程序（mutator）并发运行时，mutator 可能修改引用关系，破坏三色不变量：

```
场景：GC 扫描过程中
1. 黑色对象 A 的一个字段本来指向灰色对象 B
2. mutator 把 A 的字段改为指向白色对象 C
3. mutator 删除了 B 对 C 的引用
4. GC 扫描 B 时不再发现 C → C 被误回收！
```

**写屏障（Write Barrier）** 在指针赋值时插入一小段代码，通知 GC 引用关系的变化：

| 写屏障类型 | 原理 | 使用版本 |
|-----------|------|---------|
| 插入屏障（Dijkstra） | 新引用的对象标灰 | Go 1.5~1.7 |
| 删除屏障（Yuasa） | 被删除引用的对象标灰 | — |
| **混合写屏障** | 同时兼顾插入和删除，栈上无需重扫描 | **Go 1.8+** |

Go 1.8 引入混合写屏障后，**栈上的指针操作不需要写屏障**（因为栈是精确扫描的），大幅减少了 STW 时间。

---

<a id="s07"></a>

## 07 · GC 触发条件与 GOGC 调优

| 触发方式 | 说明 |
|----------|------|
| **堆增长触发** | 当堆大小达到上次 GC 后存活大小 x (1 + GOGC/100) 时触发 |
| **定时触发** | 超过 2 分钟没有 GC，强制触发 |
| **手动触发** | `runtime.GC()` |

**GOGC 详解**：默认值 100，意思是堆增长 100%（翻倍）时触发 GC。

```
存活对象 = 50MB，GOGC = 100
→ 下次 GC 触发点 = 50MB x (1 + 100/100) = 100MB

GOGC = 200 → 触发点 = 50 x 3 = 150MB（GC 更少，但用更多内存）
GOGC = 50  → 触发点 = 50 x 1.5 = 75MB （GC 更频繁，但内存更省）
GOGC = off → 关闭 GC（危险！仅用于特殊场景）
```

**Go 1.19+ GOMEMLIMIT**：设置软内存上限，GC 会在接近该上限时更积极地回收。

```bash
# 容器中推荐设置（假设容器 memory limit = 512Mi）
GOMEMLIMIT=450MiB  # 留出余量给非堆内存（栈、内核缓存等）
GOGC=100            # 保持默认或适当调高
```

这对运行在 K8s 中的 Go 服务特别重要——直接关联 [Cgroup](../../DevOps/操作系统/Cgroup.md) 的 memory.limit。

---

<a id="s08"></a>

## 08 · sync.Pool 与 GC

`sync.Pool` 是对象复用池，**每次 GC 后 Pool 中的对象会被全部清除**：

```go
var bufPool = sync.Pool{
    New: func() interface{} {
        return new(bytes.Buffer)
    },
}

func processRequest(data []byte) {
    buf := bufPool.Get().(*bytes.Buffer) // 从池中获取
    buf.Reset()                          // 重置状态
    defer bufPool.Put(buf)               // 用完归还

    buf.Write(data)
    // 处理逻辑...
}
```

| 特性 | 说明 |
|------|------|
| GC 清除 | 每次 GC 后 Pool 中的对象会被清空（实际是两轮 GC：victim cache 机制） |
| 并发安全 | 是，内部使用 per-P 本地缓存减少竞争 |
| 适用场景 | 频繁创建销毁的临时对象（如 buffer、encoder） |
| 不适用 | 需要持久化的对象、连接池（应该用专门的连接池） |

---

<a id="s09"></a>

## 09 · 容器中的 Go 内存行为与 OOM 排查

这是 DevOps 背景的你最需要掌握的部分，关联 [内存管理](../../DevOps/操作系统/内存管理.md)、[Cgroup](../../DevOps/操作系统/Cgroup.md)：

**问题**：Go 服务在 K8s Pod 中被 OOMKilled，但 `HeapAlloc` 远小于容器 memory limit，为什么？

```mermaid
graph TD
    A["容器 memory limit = 512Mi"] --> B["Cgroup memory.usage_in_bytes 包括："]
    B --> C["RSS（Go heap + stack + runtime）"]
    B --> D["Page Cache（文件 I/O 缓存）"]
    B --> E["内核 slab 等"]
    C --> F["Go 的 HeapSys 不等于 RSS<br/>HeapSys 包含已向 OS 申请但未用的"]
    D --> G["大量日志写入/文件读取<br/>→ Page Cache 膨胀"]
```

**排查步骤**：

```go
// 1. 在代码中定期打印内存统计
func logMemStats() {
    var m runtime.MemStats
    runtime.ReadMemStats(&m)
    log.Printf("HeapAlloc=%dMB HeapSys=%dMB NumGC=%d PauseTotalNs=%dms",
        m.HeapAlloc/1024/1024,   // 当前堆上已分配且在用的内存
        m.HeapSys/1024/1024,     // 从 OS 申请的堆内存总量
        m.NumGC,                  // GC 执行次数
        m.PauseTotalNs/1e6,      // GC 总暂停时间
    )
}
```

```bash
# 2. 容器内直接查看 cgroup 内存
cat /sys/fs/cgroup/memory/memory.usage_in_bytes
cat /sys/fs/cgroup/memory/memory.stat  # 详细分类（rss, cache, swap...）

# 3. 使用 GODEBUG 查看 GC 详情
GODEBUG=gctrace=1 ./myservice

# 4. pprof 分析
go tool pprof http://localhost:6060/debug/pprof/heap
```

**常见 OOM 原因与解决**：

| 原因 | 排查方式 | 解决方案 |
|------|----------|----------|
| goroutine 泄漏 | `pprof goroutine` | 检查 goroutine 是否正确退出 |
| 堆内存增长 | `pprof heap` | 查找分配热点，减少分配 |
| Page Cache 占用 | `/sys/fs/cgroup/memory/memory.stat` | 控制文件 I/O，或设 memory.limit 时考虑 cache |
| Go 不归还内存 | `HeapSys >> HeapAlloc` | Go 1.16+ 默认用 MADV_DONTNEED，会更积极归还 |
| `GOMEMLIMIT` 未设置 | GC 不够积极 | 设置 `GOMEMLIMIT` < container limit |

---

<a id="s10"></a>

## 10 · runtime.MemStats 关键字段速查

```go
type MemStats struct {
    // 堆内存
    HeapAlloc    uint64 // 当前堆上已分配的对象占用的字节数（最常关注）
    HeapSys      uint64 // 从 OS 申请的堆内存总量（含未用的 span）
    HeapIdle     uint64 // 空闲的 span 字节数
    HeapInuse    uint64 // 使用中的 span 字节数
    HeapReleased uint64 // 已归还给 OS 的内存

    // GC 统计
    NumGC        uint32 // GC 执行总次数
    PauseTotalNs uint64 // GC 总暂停时间（纳秒）
    LastGC       uint64 // 上次 GC 的 Unix 纳秒时间戳

    // 总体
    Sys          uint64 // 从 OS 获取的总内存
    TotalAlloc   uint64 // 累计分配的字节数（只增不减）
    Mallocs      uint64 // 累计分配的对象数
    Frees        uint64 // 累计释放的对象数
}
```

**经验公式**：

- `HeapAlloc` 是当前活跃堆内存，直接影响 GC 触发
- `HeapSys - HeapReleased` 约等于 Go 进程实际占用的虚拟内存（堆部分）
- `Mallocs - Frees` = 当前堆上的活跃对象数
- `PauseTotalNs / NumGC` = 平均每次 GC 暂停时间

---

<a id="s11"></a>

## 11 · 减少 GC 压力的实战策略

```go
// 1. 预分配 slice 容量
data := make([]Record, 0, expectedSize) // 避免多次扩容和拷贝

// 2. 使用 sync.Pool 复用对象
buf := bufPool.Get().(*bytes.Buffer)
defer bufPool.Put(buf)

// 3. 避免不必要的指针（减少 GC 扫描量）
type Good struct {
    X, Y, Z int64   // 值类型，GC 不需要扫描
}
type Bad struct {
    X, Y, Z *int64  // 指针类型，GC 需要扫描每个指针
}

// 4. 字符串拼接用 strings.Builder
var b strings.Builder
for _, s := range items {
    b.WriteString(s) // 比 += 减少大量临时分配
}

// 5. 小对象避免逃逸
// 不要随意返回指针，如果对象不大，返回值拷贝更高效
func createConfig() Config { // 返回值，分配在栈上
    return Config{Port: 8080}
}
```

---

[← 上一篇 · Go 接口与错误处理](Day05-interface与error.md) · [本单元目录](../../CATALOG.md#unit-16) · [下一篇 · slice、map 与底层存储 →](Day07-slice与map底层.md)
