# map 与 slice 的性能陷阱

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [18 Go 性能与微服务](../../CATALOG.md#unit-18) · 第 06 课

> **学习目标**　检查切片引用、扩容和 map 使用方式对内存的影响。

> **延伸阅读**　map 的并发安全需要锁——详见 [锁](../../基础概念/锁.md)。`sync.Map` 的实现涉及 atomic 操作。slice 的内存分配涉及逃逸分析——详见 [Go GC 调优与 pprof 分析](Day19-GC与性能调优.md)。

---

## 01 · Slice 深度剖析

### Slice 的内部结构

```go
// runtime/slice.go 中的定义
type slice struct {
    array unsafe.Pointer // 底层数组指针
    len   int            // 当前元素个数
    cap   int            // 底层数组容量
}
```

> Slice 本身只是一个**24 字节的 header**（指针 8B + len 8B + cap 8B），不包含数据。数据在底层数组中。

### Q1："slice append 什么时候触发扩容？"

**当 `len == cap` 时**，`append` 会分配新的底层数组并拷贝旧数据：

| 旧容量 | 新容量规则（Go 1.18+） |
|--------|----------------------|
| < 256 | 直接翻倍（oldCap * 2） |
| >= 256 | `newCap = oldCap + (oldCap + 3*256) / 4`，约 1.25 倍增长 |

```go
s := make([]int, 0)
for i := 0; i < 10; i++ {
    s = append(s, i)
    fmt.Printf("len=%d cap=%d\n", len(s), cap(s))
}
// len=1 cap=1
// len=2 cap=2
// len=3 cap=4    ← 翻倍
// len=4 cap=4
// len=5 cap=8    ← 翻倍
// ...
```

### Q2："slice 作为参数传递是值传递还是引用传递？"

**值传递**——拷贝的是 24 字节的 header（array 指针 + len + cap），不是底层数组。

```go
func modify(s []int) {
    s[0] = 999    // 修改成功——因为共享底层数组
    s = append(s, 1000) // 主调方看不到——append 可能扩容创建新数组
}

func main() {
    s := []int{1, 2, 3}
    modify(s)
    fmt.Println(s) // [999 2 3] —— s[0] 被改了，但 append 的 1000 看不到
}
```

| 操作 | 主调方能否看到 | 原因 |
|------|-------------|------|
| `s[i] = v` | 能 | 共享底层数组 |
| `append(s, v)` 未扩容 | **不能** | 主调方的 len 没变（值拷贝） |
| `append(s, v)` 扩容 | 不能 | 新数组，完全脱钩 |

### Q3："子切片会导致内存泄漏吗？"

**会**。子切片引用了原数组的一部分，但底层数组不会被 GC 回收：

```go
// 内存泄漏：大数组被小子切片引用，无法 GC
func getLast3(data []byte) []byte {
    return data[len(data)-3:] // 子切片仍引用整个大数组！
}

// 修复：用 copy 创建独立副本
func getLast3Fixed(data []byte) []byte {
    result := make([]byte, 3)
    copy(result, data[len(data)-3:])
    return result // 新数组，旧大数组可被 GC
}
```

### Q4："nil slice 和空 slice 区别？"

```go
var s1 []int         // nil slice: s1 == nil → true
s2 := []int{}        // 空 slice: s2 == nil → false
s3 := make([]int, 0) // 空 slice: s3 == nil → false
```

| 维度 | nil slice | 空 slice |
|------|-----------|---------|
| `== nil` | true | false |
| `len()` | 0 | 0 |
| `cap()` | 0 | 0 |
| `append` 可用 | 是 | 是 |
| **JSON 序列化** | `"null"` | `"[]"` |

> **实战坑**：API 返回列表时，如果用 nil slice，前端收到 `null` 而非 `[]`，可能导致前端 crash。初始化为 `[]T{}` 或 `make([]T, 0)` 可避免。

---

## 02 · Map 深度剖析

### Map 底层结构

```mermaid
graph TB
    subgraph HMAP ["hmap 结构体"]
        H["count: 元素数<br/>B: 桶数 = 2^B<br/>buckets: 桶数组指针"]
    end

    subgraph BUCKETS ["桶数组 (2^B 个桶)"]
        B0["bucket 0"]
        B1["bucket 1"]
        B2["bucket 2"]
        BN["..."]
    end

    subgraph BUCKET ["单个 bucket 结构"]
        TOP["tophash[8]<br/>每个 key hash 的高 8 位"]
        KEYS["keys[8]<br/>8 个 key"]
        VALS["values[8]<br/>8 个 value"]
        OVF["overflow pointer<br/>→ 溢出桶"]
    end

    H --> BUCKETS
    B0 --> BUCKET

    style HMAP fill:#d6eaf8,stroke:#2980b9
    style BUCKET fill:#d5f5e3,stroke:#27ae60
```

**关键设计**：
- 每个 bucket 存 **8 个 key-value 对**（不是 1 个！）
- `tophash[8]` 存每个 key 的 hash 高 8 位，用于**快速筛选**避免逐个比较 key
- 8 个槽满了 → 链接**溢出桶（overflow bucket）**

### Q1："map 扩容机制？"

| 触发条件 | 扩容方式 | 目的 |
|---------|---------|------|
| 负载因子 > 6.5（元素数 / 桶数） | **翻倍扩容**：桶数 × 2 | 减少哈希冲突 |
| 溢出桶太多（≈ 桶数） | **等量扩容**：桶数不变，重新排列 | 整理碎片（大量删除后） |

> 扩容是**渐进式**的（类似 Redis rehash）——不是一次性迁移所有数据，每次读写操作迁移 1-2 个桶，避免长时间 STW。

### Q2："map 遍历为什么是无序的？"

```go
m := map[string]int{"a": 1, "b": 2, "c": 3}
for k, v := range m {
    fmt.Println(k, v) // 每次运行顺序不同！
}
```

**故意设计**：Go 在 `range` 开始时**随机选择起始桶和桶内偏移**。这是为了**防止程序员依赖遍历顺序**——因为扩容会改变顺序，如果代码依赖顺序就是潜在 bug。

### Q3："并发读写 map 会怎样？"

```go
m := make(map[string]int)

// goroutine 1：写
go func() {
    for { m["key"] = 1 }
}()

// goroutine 2：读
go func() {
    for { _ = m["key"] }
}()

// 结果：fatal error: concurrent map read and map write
// 注意：这是 fatal error，不是 panic，不能 recover！
```

**检测机制**：runtime 在 map 的 `hmap.flags` 中设置写标志位，并发读时检测到标志位 → 直接 fatal。这**不是 data race**（不需要 `-race` 就能检测），是 runtime 的硬保护。

### Q4："怎么实现并发安全的 map？"

| 方案 | 适用场景 | 性能 |
|------|---------|------|
| `sync.Mutex` + 普通 map | 通用场景 | 中等（写多读少也 OK） |
| `sync.RWMutex` + 普通 map | 读多写少 | 较好（读锁不互斥） |
| `sync.Map` | 读多写少，key 稳定 | 读极快（无锁），写较慢 |
| **分片锁（Sharded Map）** | 高并发写 | 最好（锁粒度最小） |

```go
// 方案 1：sync.RWMutex
type SafeMap struct {
    mu sync.RWMutex
    m  map[string]int
}

func (s *SafeMap) Get(key string) (int, bool) {
    s.mu.RLock()
    defer s.mu.RUnlock()
    v, ok := s.m[key]
    return v, ok
}

func (s *SafeMap) Set(key string, val int) {
    s.mu.Lock()
    defer s.mu.Unlock()
    s.m[key] = val
}
```

```go
// 方案 2：分片锁（高并发写场景首选）
const shardCount = 32

type ShardedMap struct {
    shards [shardCount]struct {
        mu sync.RWMutex
        m  map[string]int
    }
}

func (s *ShardedMap) getShard(key string) int {
    h := fnv.New32a()
    h.Write([]byte(key))
    return int(h.Sum32()) % shardCount
}

func (s *ShardedMap) Set(key string, val int) {
    idx := s.getShard(key)
    s.shards[idx].mu.Lock()
    s.shards[idx].m[key] = val
    s.shards[idx].mu.Unlock()
}
```

**`sync.Map` 内部原理**：两份 map（read map + dirty map）。read map 用 `atomic.Value` 存储，读操作无锁；写操作先写 dirty map，定期 promote 为 read map。**key 稳定（读多写少）时很快，频繁增删 key 时反而比 mutex 慢**。

---

## 03 · `make` vs `new` vs 字面量

| 方式 | 返回类型 | 适用类型 | 初始化 |
|------|---------|---------|--------|
| `make(T, args)` | `T` | slice, map, channel | 初始化内部结构（可用） |
| `new(T)` | `*T` | 任何类型 | 零值（指针指向零值） |
| `T{}` | `T` | struct, slice, map | 零值或指定字段 |
| `&T{}` | `*T` | struct | 等价于 `new(T)` + 赋值 |

```go
// 常见错误：用 new 创建 map → 零值 map 是 nil → 写入 panic
m := new(map[string]int) // *map[string]int，*m == nil
(*m)["key"] = 1          // panic: assignment to entry in nil map

// 正确
m := make(map[string]int) // 已初始化，可直接使用
```

---

## 04 · 预分配最佳实践

```go
// benchmark 对比：预分配 vs 不预分配
// BenchmarkNoPrealloc     1000000    1500 ns/op    4080 B/op    10 allocs/op
// BenchmarkPrealloc       3000000     400 ns/op     896 B/op     1 allocs/op

func BenchmarkPrealloc(b *testing.B) {
    for i := 0; i < b.N; i++ {
        s := make([]int, 0, 100) // 预分配
        for j := 0; j < 100; j++ {
            s = append(s, j)
        }
    }
}
```

| 优化 | 手段 | 效果 |
|------|------|------|
| Slice 预分配 | `make([]T, 0, estimatedCap)` | 避免多次扩容和拷贝 |
| Map 预分配 | `make(map[K]V, estimatedSize)` | 减少 rehash 次数 |
| 避免 map 值为指针 | `map[K]V` 而非 `map[K]*V` | 减少 GC 扫描压力 |

---

[← 上一篇 · Go GC 调优与 pprof 分析](Day19-GC与性能调优.md) · [本单元目录](../../CATALOG.md#unit-18) · [下一篇 · Go 接口表示与反射 →](Day21-interface与反射.md)
