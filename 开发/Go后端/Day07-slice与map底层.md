# slice、map 与底层存储

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [16 Go 并发与语言基础](../../CATALOG.md#unit-16) · 第 07 课

> **学习目标**　切片扩容前后，哪些操作会影响原数组？

<details>
<summary>本篇目录 · 12 节</summary>

- [01 · Slice 底层结构：三元组](#s01)
- [02 · Slice 的创建方式对比](#s02)
- [03 · Append 与扩容机制](#s03)
- [04 · Sub-slice 陷阱：共享底层数组导致内存泄漏](#s04)
- [05 · Slice 作为函数参数](#s05)
- [06 · Map 底层结构：哈希桶](#s06)
- [07 · Map 扩容：负载因子与渐进式搬迁](#s07)
- [08 · Map 非线程安全：并发读写会 fatal](#s08)
- [09 · 并发安全的 Map 方案对比](#s09)
- [10 · make vs new](#s10)
- [11 · 预分配：减少扩容开销](#s11)
- [12 · 常见陷阱代码](#s12)

</details>

> 关联知识：[Go 内存分配与垃圾回收](Day06-Go内存管理与GC.md)（slice/map 的堆分配与逃逸）、[Go 接口与错误处理](Day05-interface与error.md)（类型系统基础）、[sync 包与并发原语](Day03-sync包与并发原语.md)（map 并发安全方案）

---

<a id="s01"></a>

## 01 · Slice 底层结构：三元组

Slice 在 runtime 中是一个**三字段结构体**（`reflect.SliceHeader`）：

```go
// runtime/slice.go 中的实际结构
type slice struct {
    array unsafe.Pointer // 指向底层数组的指针
    len   int            // 当前元素个数
    cap   int            // 底层数组的总容量
}
```

```mermaid
graph LR
    subgraph "slice 变量（24字节）"
        A[array: *底层数组]
        B[len: 3]
        C[cap: 5]
    end
    A --> D["[10, 20, 30, _, _]<br/>底层数组（连续内存）"]
    style D fill:#E3F2FD
```

**核心理解**：slice 本身是一个轻量级描述符（3 个字，24 字节），它**不拥有数据**，只是底层数组的一个窗口/视图。

---

<a id="s02"></a>

## 02 · Slice 的创建方式对比

```go
// 方式 1: 声明但不初始化 → nil slice
var s1 []int           // ptr=nil, len=0, cap=0

// 方式 2: make 创建 → 非 nil，已分配底层数组
s2 := make([]int, 0)   // ptr=非nil, len=0, cap=0
s3 := make([]int, 3, 5) // ptr=非nil, len=3, cap=5

// 方式 3: 字面量 → 非 nil
s4 := []int{}           // ptr=非nil, len=0, cap=0
s5 := []int{1, 2, 3}   // ptr=非nil, len=3, cap=3
```

| 创建方式 | ptr | len | cap | == nil | JSON 序列化 |
|----------|-----|-----|-----|--------|-------------|
| `var s []int` | nil | 0 | 0 | `true` | `null` |
| `make([]int, 0)` | 非 nil | 0 | 0 | `false` | `[]` |
| `[]int{}` | 非 nil | 0 | 0 | `false` | `[]` |

**重要区别**：nil slice 和空 slice 在 `len()`、`cap()`、`append()` 行为上完全一致，但 **JSON 序列化不同**！API 开发时需特别注意。

```go
import "encoding/json"

var nilSlice []int
emptySlice := []int{}

j1, _ := json.Marshal(nilSlice)   // "null"
j2, _ := json.Marshal(emptySlice) // "[]"
// API 返回 null vs [] 对前端的影响可能很大
```

---

<a id="s03"></a>

## 03 · Append 与扩容机制

当 `append` 超过当前 cap 时，Go 会分配新的底层数组并拷贝数据：

```go
s := make([]int, 0, 2) // len=0, cap=2
s = append(s, 1)       // len=1, cap=2 —— 未扩容
s = append(s, 2)       // len=2, cap=2 —— 未扩容
s = append(s, 3)       // len=3, cap=4 —— 扩容！新数组，cap 翻倍
```

**扩容策略**（Go 1.18+ 更新版）：

```mermaid
graph TD
    A["需要新容量 newCap"] --> B{"当前 cap < 256？"}
    B -->|"是"| C["newCap = oldCap x 2<br/>（直接翻倍）"]
    B -->|"否"| D["newCap = oldCap + oldCap/4 + 192<br/>（约 1.25x 增长 + 平滑过渡常数）"]
    C --> E["按 size class 对齐<br/>实际 cap 可能更大"]
    D --> E
```

**注意**：Go 1.18 之前的规则是 cap < 1024 翻倍，>= 1024 增长 25%。1.18+ 改为更平滑的公式。而且最终容量还会被内存分配器的 size class 对齐（参见 [Go 内存分配与垃圾回收](Day06-Go内存管理与GC.md)），所以实际 cap 可能比计算值更大。

---

<a id="s04"></a>

## 04 · Sub-slice 陷阱：共享底层数组导致内存泄漏

```go
// 经典内存泄漏场景
func getFirstThree(data []int) []int {
    return data[:3] // 返回的 slice 仍然引用 data 的整个底层数组！
}

func main() {
    // 假设 bigData 是一个 1GB 的大 slice
    bigData := make([]int, 100_000_000) // ~800MB
    small := getFirstThree(bigData)

    // 你以为只保留了 3 个元素
    // 但 small 的底层数组指针仍指向 bigData 的底层数组
    // bigData 即使设为 nil，底层 800MB 的数组也不会被 GC 回收！
    bigData = nil  // 没用！small 仍然引用底层数组
    _ = small
}
```

**正确做法：用 `copy` 断开引用**：

```go
func getFirstThreeSafe(data []int) []int {
    result := make([]int, 3)  // 新分配底层数组
    copy(result, data[:3])    // 拷贝数据
    return result             // result 有自己独立的底层数组
}

// 或者使用 Go 1.21+ 的 slices.Clone
import "slices"
small := slices.Clone(data[:3])
```

---

<a id="s05"></a>

## 05 · Slice 作为函数参数

Slice 是**值传递**，但传递的是 header（3 个字段）的拷贝，底层数组是共享的：

```go
func modify(s []int) {
    s[0] = 999       // 修改了底层数组，调用方可见
    s = append(s, 4) // 如果触发扩容，新数组和调用方无关
}

func main() {
    data := []int{1, 2, 3}
    modify(data)
    fmt.Println(data) // [999 2 3] —— [0] 被改了，但 append 的 4 看不到
}
```

| 操作 | 调用方是否可见 | 原因 |
|------|--------------|------|
| 修改已有元素 `s[i]=v` | 可见 | 共享底层数组 |
| `append` 未扩容 | 数据可见但 len 变化不可见 | 数据写入共享数组，但 header 是副本 |
| `append` 触发扩容 | 不可见 | 新底层数组，调用方 header 仍指向旧数组 |

**如果需要修改 slice 本身（长度/容量变化），传指针或返回新 slice**。

---

<a id="s06"></a>

## 06 · Map 底层结构：哈希桶

Go 的 map 底层是一个**哈希表**，由 `runtime.hmap` 结构管理：

```go
// runtime/map.go（简化）
type hmap struct {
    count     int    // 当前元素个数，len(map) 返回这个值
    B         uint8  // 桶数量 = 2^B
    hash0     uint32 // 哈希种子（随机化，防 hash 攻击）
    buckets   unsafe.Pointer // 桶数组
    oldbuckets unsafe.Pointer // 扩容时的旧桶
    nevacuate uintptr        // 渐进式搬迁进度
}

// 每个桶（bmap）存储 8 个键值对
type bmap struct {
    tophash [8]uint8         // 每个 key 的哈希高 8 位，用于快速比较
    // 之后是 8 个 key 和 8 个 value（编译期确定布局）
    // 最后是 overflow 指针（溢出桶链表）
}
```

```mermaid
graph TD
    subgraph "hmap"
        A["count=5, B=2<br/>桶数量=2^2=4"]
    end
    A --> B["buckets 数组"]
    B --> C["bucket 0<br/>tophash[8] + 8keys + 8vals + overflow"]
    B --> D["bucket 1"]
    B --> E["bucket 2"]
    B --> F["bucket 3"]
    C --> G["overflow bucket<br/>（溢出桶链表）"]
```

**查找过程**：
1. 计算 key 的 hash 值
2. 用 hash 的低 B 位确定落在哪个桶
3. 用 hash 的高 8 位（tophash）在桶内快速比较
4. tophash 匹配后，再做完整的 key 比较
5. 当前桶没找到，沿着 overflow 链表继续找

---

<a id="s07"></a>

## 07 · Map 扩容：负载因子与渐进式搬迁

| 触发条件 | 扩容类型 | 说明 |
|----------|----------|------|
| 负载因子 > 6.5（元素数/桶数） | **翻倍扩容** | 桶数量 x 2，减少冲突 |
| overflow 桶过多（等量扩容） | **等量扩容** | 桶数量不变，但重新整理排列，消除碎片 |

**渐进式搬迁**：扩容时不会一次性搬迁所有数据（这会导致长时间暂停），而是每次读写 map 时顺便搬迁 1-2 个桶，直到旧桶全部搬完。

---

<a id="s08"></a>

## 08 · Map 非线程安全：并发读写会 fatal

这不是普通的 data race，而是 Go runtime 主动检测并 **fatal 崩溃**：

```go
// 这段代码会 panic: fatal error: concurrent map writes
func main() {
    m := make(map[int]int)

    // 两个 goroutine 同时写
    go func() {
        for i := 0; i < 10000; i++ {
            m[i] = i
        }
    }()
    go func() {
        for i := 0; i < 10000; i++ {
            m[i] = i * 10
        }
    }()

    time.Sleep(time.Second)
}
// fatal error: concurrent map writes
// （这不是 panic，不能被 recover 捕获！）
```

**为什么 Go 选择 fatal 而不是加锁？** 因为 map 的使用频率极高，内置锁会在所有场景下带来性能损耗，而绝大多数场景下 map 是单 goroutine 使用的。

---

<a id="s09"></a>

## 09 · 并发安全的 Map 方案对比

| 方案 | 适用场景 | 优点 | 缺点 |
|------|----------|------|------|
| `sync.Mutex` + map | 通用场景 | 简单直接 | 写多时锁竞争大 |
| `sync.RWMutex` + map | 读多写少 | 多读不阻塞 | 写时仍阻塞所有读写 |
| `sync.Map` | 读多写少、key 稳定 | 读无锁（fast path） | 写多时反而比 Mutex 慢 |
| 分片 map（sharded map） | 高并发大量读写 | 减少锁粒度 | 实现复杂度高 |

```go
// 方案 1: Mutex 保护
type SafeMap struct {
    mu sync.RWMutex
    m  map[string]int
}

func (sm *SafeMap) Get(key string) (int, bool) {
    sm.mu.RLock()
    defer sm.mu.RUnlock()
    v, ok := sm.m[key]
    return v, ok
}

func (sm *SafeMap) Set(key string, val int) {
    sm.mu.Lock()
    defer sm.mu.Unlock()
    sm.m[key] = val
}

// 方案 2: sync.Map（适合读多写少）
var cache sync.Map

cache.Store("key1", "value1")              // 写
val, ok := cache.Load("key1")              // 读
cache.LoadOrStore("key2", "default")       // 不存在则写入
cache.Range(func(k, v interface{}) bool {  // 遍历
    fmt.Printf("%v: %v\n", k, v)
    return true // 返回 false 停止遍历
})

// 方案 3: 分片 map（减少锁粒度）
const shardCount = 32

type ShardedMap struct {
    shards [shardCount]struct {
        mu sync.RWMutex
        m  map[string]int
    }
}

func (sm *ShardedMap) getShard(key string) int {
    h := fnv.New32a()
    h.Write([]byte(key))
    return int(h.Sum32()) % shardCount
}

func (sm *ShardedMap) Set(key string, val int) {
    idx := sm.getShard(key)
    sm.shards[idx].mu.Lock()
    sm.shards[idx].m[key] = val
    sm.shards[idx].mu.Unlock()
}
```

---

<a id="s10"></a>

## 10 · make vs new

| 函数 | 适用类型 | 返回值 | 说明 |
|------|----------|--------|------|
| `make` | slice, map, channel | 初始化后的值（非指针） | 分配并初始化内部结构 |
| `new` | 任何类型 | `*T`（指针，指向零值） | 只分配内存，填充零值 |

```go
// make —— 返回初始化好的值
s := make([]int, 0, 10)   // 底层数组已分配
m := make(map[string]int)  // hmap 已初始化
ch := make(chan int, 5)    // channel 已初始化

// new —— 返回指针，指向零值
p := new(int)     // *int, *p == 0
sm := new(sync.Mutex) // *sync.Mutex, 零值就可用

// 常见错误
var m map[string]int
m["key"] = 1  // panic: assignment to entry in nil map
// map 必须 make 初始化后才能使用！
```

---

<a id="s11"></a>

## 11 · 预分配：减少扩容开销

```go
// 不预分配：多次扩容，每次扩容都要分配新数组 + 拷贝
func bad() []int {
    var s []int
    for i := 0; i < 10000; i++ {
        s = append(s, i) // 扩容约 14 次
    }
    return s
}

// 预分配：一次到位
func good() []int {
    s := make([]int, 0, 10000)
    for i := 0; i < 10000; i++ {
        s = append(s, i) // 零次扩容
    }
    return s
}

// map 同理
m := make(map[string]int, 1000) // 预分配 1000 个元素的空间
```

---

<a id="s12"></a>

## 12 · 常见陷阱代码

**陷阱 1：range 中修改 slice**

```go
s := []int{1, 2, 3, 4, 5}
for i, v := range s {
    // v 是值的拷贝！修改 v 不影响原 slice
    _ = i
    v *= 2  // 这不会修改 s[i]
}
// s 仍然是 [1, 2, 3, 4, 5]

// 正确写法
for i := range s {
    s[i] *= 2
}
```

**陷阱 2：for range 中取地址**

```go
type Item struct{ Name string }
items := []Item{{"a"}, {"b"}, {"c"}}

ptrs := make([]*Item, 0, len(items))
for _, item := range items {
    ptrs = append(ptrs, &item) // 所有指针都指向同一个 item 变量！
}
// ptrs 中所有元素都是 "c"（最后一次循环的值）

// 正确写法（Go 1.22 之前）
for i := range items {
    ptrs = append(ptrs, &items[i]) // 取 slice 元素的地址
}
// Go 1.22+ 每次循环迭代变量是独立的，上面的问题已修复
```

**陷阱 3：map 遍历顺序不确定**

```go
m := map[string]int{"a": 1, "b": 2, "c": 3}
for k, v := range m {
    fmt.Println(k, v) // 每次运行顺序可能不同！Go 故意随机化
}
// 如果需要有序遍历，先取 keys 排序
```

**陷阱 4：map 的 value 是结构体时不能直接修改字段**

```go
type User struct{ Name string }
m := map[int]User{1: {"Alice"}}

// m[1].Name = "Bob" // 编译错误：cannot assign to struct field in map

// 正确写法 1：取出、修改、放回
u := m[1]
u.Name = "Bob"
m[1] = u

// 正确写法 2：存指针
m2 := map[int]*User{1: {"Alice"}}
m2[1].Name = "Bob" // 通过指针可以直接修改
```

---

[← 上一篇 · Go 内存分配与垃圾回收](Day06-Go内存管理与GC.md) · [本单元目录](../../CATALOG.md#unit-16) · [下一篇 · net/http 请求处理与连接复用 →](Day08-net-http标准库.md)
