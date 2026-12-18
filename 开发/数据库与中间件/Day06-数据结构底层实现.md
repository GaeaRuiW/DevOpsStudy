# Redis 数据结构与底层编码

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [13 数据库与中间件](../../CATALOG.md#unit-13) · 第 06 课

> **学习目标**　不同数据量下，同一种 Redis 类型为何采用不同编码？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · 全景：五大数据类型 → 底层编码映射](#s01)
- [02 · SDS（Simple Dynamic String）](#s02)
- [03 · ziplist / listpack](#s03)
- [04 · quicklist](#s04)
- [05 · dict（哈希表）](#s05)
- [06 · intset](#s06)
- [07 · skiplist（跳表）](#s07)
- [08 · 编码转换规则](#s08)
- [09 · Redis 线程模型](#s09)
- [10 · 知识地图](#s10)

</details>

> **延伸阅读**　[Redis 持久化与高可用](Day07-持久化与高可用.md) · [Redis 性能调优与故障排查](Day08-实战与性能优化.md) · [IO模型](../../DevOps/操作系统/IO模型.md) · [分布式锁](../分布式系统/分布式锁.md) · [缓存三大灾难](../分布式系统/缓存三大灾难.md) · [内存管理与淘汰策略](Day08-实战与性能优化.md)

---

<a id="s01"></a>

## 01 · 全景：五大数据类型 → 底层编码映射

### 类型-编码映射总览

| 数据类型 | 底层编码 | 适用场景 |
|---------|---------|---------|
| **String** | `int` / `embstr` / `raw` | 整数值 / 短字符串 ≤44B / 长字符串 |
| **List** | `ziplist` → `quicklist`（3.2+）→ `listpack`（7.0+） | 元素少且小 / 通用 |
| **Hash** | `ziplist` / `listpack`（7.0+）/ `hashtable` | 字段少且值小 / 字段多或值大 |
| **Set** | `intset` / `hashtable` | 全整数且数量少 / 含非整数或数量大 |
| **Sorted Set** | `ziplist` / `listpack`（7.0+）/ `skiplist + hashtable` | 元素少且值小 / 元素多或值大 |

### redisObject 结构

```c
typedef struct redisObject {
    unsigned type:4;      // STRING, LIST, HASH, SET, ZSET
    unsigned encoding:4;  // int, embstr, raw, ziplist, skiplist...
    unsigned lru:24;      // LRU 时间戳 或 LFU 计数器
    int refcount;         // 引用计数
    void *ptr;            // 指向实际数据结构
} robj;  // 共 16 字节
```

```mermaid
graph LR
    subgraph redisObject["redisObject（16 字节）"]
        style redisObject fill:#d6eaf8,stroke:#2980b9
        A["type:4bit"] --> B["encoding:4bit"]
        B --> C["lru:24bit"]
        C --> D["refcount:32bit"]
        D --> E["*ptr:64bit"]
    end
    E -->|int| F["直接存整数值"]
    E -->|embstr| G["sdshdr8 + buf"]
    E -->|raw| H["sdshdr16/32/64"]
    E -->|ziplist| I["连续内存块"]
    E -->|skiplist| J["zskiplist"]
    style F fill:#d5f5e3,stroke:#27ae60
    style G fill:#d5f5e3,stroke:#27ae60
    style H fill:#fdebd0,stroke:#e67e22
    style I fill:#fdebd0,stroke:#e67e22
    style J fill:#fadbd8,stroke:#e74c3c
```

---

<a id="s02"></a>

## 02 · SDS（Simple Dynamic String）

### 为什么不用 C 的 char*

| 对比维度 | **C 字符串（char\*）** | **SDS** |
|---------|----------------------|---------|
| 获取长度 | ❌ O(N) 遍历到 `\0` | ✅ O(1) 直接读 `len` 字段 |
| 二进制安全 | ❌ `\0` 截断，无法存图片/序列化数据 | ✅ 用 `len` 判断结束，可存任意二进制 |
| 缓冲区溢出 | ❌ `strcat` 不检查空间，可能越界 | ✅ API 自动检查并扩容 |
| 内存分配 | ❌ 每次修改都要 `realloc` | ✅ 空间预分配 + 惰性释放 |
| 兼容 C 函数 | ✅ 天然兼容 | ✅ `buf` 末尾保留 `\0`，兼容部分 C 函数 |

### SDS 结构体定义

```c
struct __attribute__ ((__packed__)) sdshdr8 {  // packed 取消内存对齐，节省空间
    uint8_t len;        // 已使用长度
    uint8_t alloc;      // 分配总长度（不含 header 和 \0）
    unsigned char flags; // 低 3 位标识类型（sdshdr8/16/32/64）
    char buf[];         // 柔性数组，实际存储数据
};
// sdshdr16/32/64: len 和 alloc 分别用 2/4/8 字节，适配不同长度字符串
```

### 空间预分配规则

```python
def sds_alloc_strategy(new_len):
    if new_len < 1024 * 1024:   # < 1MB：翻倍分配
        return new_len * 2
    return new_len + 1024 * 1024  # >= 1MB：多加 1MB
# 惰性释放：缩短时只更新 len，不立即 realloc
```

### 三种 String 编码

```mermaid
graph TD
    A["SET key value"] --> B{"value 是整数？"}
    B -->|是且 ≤ LONG_MAX| C["int 编码"]
    B -->|否| D{"长度 ≤ 44 字节？"}
    D -->|是| E["embstr 编码"]
    D -->|否| F["raw 编码"]
    style C fill:#d5f5e3,stroke:#27ae60
    style E fill:#fdebd0,stroke:#e67e22
    style F fill:#fadbd8,stroke:#e74c3c
```

**embstr 与 raw 分界点 = 44 字节**：`redisObject`(16B) + `sdshdr8`(3B) + `\0`(1B) = 20B，jemalloc 分配 64B cache line，剩余 64 - 20 = **44B**。

| 编码 | **内存分配** | **特点** |
|-----|-------------|---------|
| **int** | ✅ `ptr` 直接存整数 | 支持 `INCR` 等操作 |
| **embstr** | ✅ 一次 `malloc`，robj + SDS 连续 | cache 友好，只读（修改自动转 raw） |
| **raw** | ⚠️ 两次 `malloc`，robj 和 SDS 分离 | 灵活，可独立修改 |

```bash
127.0.0.1:6379> SET num 12345 && OBJECT ENCODING num        # "int"
127.0.0.1:6379> SET s "hello" && OBJECT ENCODING s           # "embstr"
127.0.0.1:6379> SET l "this is a string that exceeds forty-four bytes limit!!" && OBJECT ENCODING l  # "raw"
```

---

<a id="s03"></a>

## 03 · ziplist / listpack

### ziplist 内存布局

```
┌──────────┬──────────┬───────┬─────────┬─────────┬───┬─────────┬───────┐
│ zlbytes  │  zltail  │ zllen │ entry_1 │ entry_2 │...│ entry_N │ zlend │
│ (4B)     │  (4B)    │ (2B)  │         │         │   │         │ (1B)  │
└──────────┴──────────┴───────┴─────────┴─────────┴───┴─────────┴───────┘

每个 entry: ┌──prevlen(1B/5B)──┬──encoding(变长)──┬──data(变长)──┐
```

- **zlbytes**：整个 ziplist 占用字节数；**zltail**：尾部偏移（支持反向遍历）
- **zllen**：entry 数量（≤ 65534 精确，否则需遍历）；**zlend**：`0xFF` 标记结束

### 连锁更新（Cascade Update）

`prevlen` 用 1B 存 < 254 的长度，否则 5B。某 entry 扩容越过 254 阈值 → 后续 entry 的 `prevlen` 被迫 1B→5B → 可能继续触发后续 entry 扩容：

```mermaid
graph LR
    subgraph 连锁更新
        style 连锁更新 fill:#fadbd8,stroke:#e74c3c
        A["entry_1 扩容<br/>253B → 260B"] -->|prevlen 1B→5B| B["entry_2 被迫扩容<br/>253B → 257B"]
        B -->|prevlen 1B→5B| C["entry_3 被迫扩容"]
        C -->|prevlen 1B→5B| D["entry_N ..."]
    end
```

> ⚠️ 最坏 O(N²)，但实际概率极低（需连续多个 entry 长度恰在 250~253B）。

### listpack（Redis 7.0 替代方案）

```
每个 entry: ┌──encoding(变长)──┬──data(变长)──┬──element-total-len(变长)──┐
```

- **去掉 `prevlen`**，改为末尾存自身总长度 `element-total-len`
- 反向遍历通过当前 entry 末尾的总长度向前跳转
- **每个 entry 独立，修改不影响其他 entry**，彻底杜绝连锁更新

### 为什么小数据用 ziplist / listpack

| 特性 | **ziplist / listpack** | **链表 / 哈希表** |
|-----|----------------------|-----------------|
| 内存连续性 | ✅ CPU cache 友好 | ❌ 指针跳跃，cache miss |
| 指针开销 | ✅ 零额外开销 | ❌ 每节点 16~24 字节指针 |
| 内存碎片 | ✅ 一次 malloc | ❌ 多次 malloc |
| 单次查找 | ⚠️ O(N) 线性扫描 | ✅ O(1) / O(logN) |

> 💡 数据量小时 O(N) 绝对耗时远低于 cache miss 惩罚，紧凑结构反而更快。

---

<a id="s04"></a>

## 04 · quicklist

### 设计思路

Redis 3.2+ List 底层实现 = **双向链表 + ziplist 节点**，兼顾灵活性与内存紧凑性。

```mermaid
graph LR
    subgraph quicklist["quicklist（双向链表）"]
        style quicklist fill:#d6eaf8,stroke:#2980b9
        H["head"] --> N1
        N1["Node: ziplist≤8KB<br/>压缩:否"] -->|next| N2["Node: ziplist≤8KB<br/>压缩:是(LZF)"]
        N2 -->|next| N3["Node: ziplist≤8KB<br/>压缩:是(LZF)"]
        N3 -->|next| N4["Node: ziplist≤8KB<br/>压缩:否"]
        N4 --> T["tail"]
    end
    style N1 fill:#d5f5e3,stroke:#27ae60
    style N2 fill:#fdebd0,stroke:#e67e22
    style N3 fill:#fdebd0,stroke:#e67e22
    style N4 fill:#d5f5e3,stroke:#27ae60
```

### 核心配置与结构

```bash
list-max-ziplist-size -2   # -1:4KB -2:8KB(默认) -3:16KB -4:32KB -5:64KB; 正数:entry上限
list-compress-depth 1      # 0:不压缩; N:首尾各N个节点不压缩，中间LZF压缩
```

```c
typedef struct quicklistNode {
    struct quicklistNode *prev, *next;
    unsigned char *zl;           // ziplist 指针
    unsigned int sz;             // ziplist 字节数
    unsigned int count : 16;     // entry 数量
    unsigned int encoding : 2;   // RAW=1 / LZF=2
    unsigned int recompress : 1; // 临时解压标记
} quicklistNode;
```

> 💡 首尾不压缩：`LPUSH`/`RPUSH`/`LPOP`/`RPOP` 集中在首尾，避免频繁解压缩。

---

<a id="s05"></a>

## 05 · dict（哈希表）

### 整体结构

```c
typedef struct dict {
    dictht ht[2];        // ⭐ 双哈希表：ht[0]常用，ht[1] rehash 时使用
    long rehashidx;      // -1 未 rehash，≥0 表示当前迁移桶索引
} dict;
typedef struct dictht {
    dictEntry **table;   // 哈希桶数组（大小始终为 2^N）
    unsigned long size, sizemask, used;
} dictht;
typedef struct dictEntry {
    void *key;
    union { void *val; uint64_t u64; int64_t s64; double d; } v;
    struct dictEntry *next; // 链地址法（头插）
} dictEntry;
```

### 哈希冲突：链地址法

```mermaid
graph TD
    subgraph hashtable["ht[0] 哈希桶数组"]
        style hashtable fill:#d6eaf8,stroke:#2980b9
        B0["bucket[0]"] --> E1["key:name → val:Tom"]
        E1 --> E2["key:age → val:25"]
        B1["bucket[1]"] --> NULL2["NULL"]
        B2["bucket[2]"] --> E3["key:city → val:BJ"]
        B3["bucket[3]"] --> E4["key:job → val:dev"]
        E4 --> E5["key:lang → val:Go"]
    end
    style E1 fill:#d5f5e3,stroke:#27ae60
    style E2 fill:#d5f5e3,stroke:#27ae60
    style E3 fill:#fdebd0,stroke:#e67e22
    style E4 fill:#fadbd8,stroke:#e74c3c
    style E5 fill:#fadbd8,stroke:#e74c3c
```

### 渐进式 rehash

```python
def rehash_step(d):
    """每次 CRUD 操作额外迁移一个桶"""
    if d.rehashidx == -1: return
    bucket = d.ht[0].table[d.rehashidx]
    while bucket:
        nxt = bucket.next
        idx = hash(bucket.key) & d.ht[1].sizemask
        bucket.next = d.ht[1].table[idx]   # 头插到 ht[1]
        d.ht[1].table[idx] = bucket
        d.ht[0].used -= 1; d.ht[1].used += 1
        bucket = nxt
    d.rehashidx += 1
    if d.ht[0].used == 0:                  # 迁移完成
        d.ht[0] = d.ht[1]; reset(d.ht[1]); d.rehashidx = -1
```

| 操作 | **rehash 期间行为** |
|-----|-------------------|
| **读 GET** | 先查 `ht[0]`，未命中查 `ht[1]` |
| **写 SET** | ✅ 只写 `ht[1]`（保证 ht[0] 只减不增） |
| **删 DEL** | 两个表都查，找到就删 |

### 扩容与缩容

```python
load_factor = ht[0].used / ht[0].size
# 扩容：load_factor >= 1（无 BGSAVE）或 >= 5（有 BGSAVE，强制）
# 缩容：load_factor < 0.1
# 新表大小：第一个 >= used*2 的 2^N（扩容）/ >= used 的 2^N（缩容）
```

> 💡 BGSAVE 时提高阈值：`fork()` + COW 下 rehash 触发大量页面复制，浪费内存。

---

<a id="s06"></a>

## 06 · intset

### 结构与编码升级

```c
typedef struct intset {
    uint32_t encoding;  // INTSET_ENC_INT16 / 32 / 64
    uint32_t length;
    int8_t contents[];  // 有序整数数组（支持二分查找）
} intset;
```

```mermaid
graph LR
    subgraph upgrade["编码升级（不可降级）"]
        style upgrade fill:#fdebd0,stroke:#e67e22
        A["INT16<br/>每元素 2B"] -->|插入超范围值| B["INT32<br/>每元素 4B"]
        B -->|插入超范围值| C["INT64<br/>每元素 8B"]
    end
    style A fill:#d5f5e3,stroke:#27ae60
    style B fill:#fdebd0,stroke:#e67e22
    style C fill:#fadbd8,stroke:#e74c3c
```

升级过程：`realloc` 扩容 → 从后向前转换现有元素（避免覆盖）→ 插入新元素 → 更新 encoding。**不支持降级**，避免频繁升降级开销。

```bash
127.0.0.1:6379> SADD myset 1 2 3 && OBJECT ENCODING myset     # "intset"
127.0.0.1:6379> SADD myset "hello" && OBJECT ENCODING myset    # "hashtable"
# 条件：全整数 且 数量 ≤ set-max-intset-entries（默认 512）
```

---

<a id="s07"></a>

## 07 · skiplist（跳表）

### 为什么 Sorted Set 用跳表而不用红黑树

| 对比维度 | **跳表** | **红黑树** |
|---------|---------|----------|
| 范围查询 | ✅ O(logN) 定位 + O(M) 顺序遍历 | ⚠️ 中序遍历，实现复杂 |
| 实现难度 | ✅ ~200 行，逻辑清晰 | ❌ 旋转+变色，调试困难 |
| 内存占用 | ✅ 平均 1.33 指针/节点（p=0.25） | ⚠️ 固定 3 指针/节点 |
| 并发扩展 | ✅ 局部锁 / CAS 无锁优化容易 | ❌ 旋转涉及多节点 |
| 查找效率 | ✅ O(logN) 平均 | ✅ O(logN) 最坏 |

### 跳表结构

```mermaid
graph TB
    subgraph skiplist["Redis 跳表多层结构"]
        style skiplist fill:#d6eaf8,stroke:#2980b9
        L3["Level 3"] --> H3["HEAD →"] --> N13["score:1 →"] --> N43["score:4 →"] --> TAIL3["TAIL"]
        L2["Level 2"] --> H2["HEAD →"] --> N12["score:1 →"] --> N32["score:3 →"] --> N42["score:4 →"] --> TAIL2["TAIL"]
        L1["Level 1"] --> H1["HEAD →"] --> N11["score:1<br/>member:a"] --> N21["score:2<br/>member:b"] --> N31["score:3<br/>member:c"] --> N41["score:4<br/>member:d"] --> TAIL1["TAIL"]
    end
    N41 -.->|backward| N31
    N31 -.->|backward| N21
    N21 -.->|backward| N11
    style N13 fill:#d5f5e3,stroke:#27ae60
    style N12 fill:#d5f5e3,stroke:#27ae60
    style N11 fill:#d5f5e3,stroke:#27ae60
    style N43 fill:#fadbd8,stroke:#e74c3c
    style N42 fill:#fadbd8,stroke:#e74c3c
    style N41 fill:#fadbd8,stroke:#e74c3c
```

### 核心实现

```c
typedef struct zskiplistNode {
    sds ele;                         // member（SDS 字符串）
    double score;                    // 分值
    struct zskiplistNode *backward;  // 后退指针（支持 ZREVRANGE）
    struct zskiplistLevel {
        struct zskiplistNode *forward;
        unsigned long span;          // 跨度（用于 ZRANK）
    } level[];
} zskiplistNode;
```

### 随机层高与排序规则

```c
#define ZSKIPLIST_MAXLEVEL 32
#define ZSKIPLIST_P 0.25
int zslRandomLevel(void) {
    int level = 1;
    while ((random() & 0xFFFF) < (ZSKIPLIST_P * 0xFFFF)) level++;
    return (level < ZSKIPLIST_MAXLEVEL) ? level : ZSKIPLIST_MAXLEVEL;
}
// 平均层高 1/(1-p) ≈ 1.33，平均每节点 1.33 个指针
```

排序规则：①先比 score（小的在前）；②score 相同按 member 字典序。Sorted Set 同时维护 `dict`（member→score），`ZSCORE` 为 O(1)。

---

<a id="s08"></a>

## 08 · 编码转换规则

### 完整阈值表

| 类型 | **紧凑编码** | **转换条件（任一触发）** | **标准编码** | **配置参数** |
|-----|------------|----------------------|------------|------------|
| **String** | int / embstr | 非整数 / >44B / embstr 被修改 | raw | — |
| **Hash** | ziplist/listpack | 字段数>128 **或** 单值>64B | hashtable | `hash-max-ziplist-entries` / `value` |
| **List** | ziplist/listpack | 元素>128 **或** 单元素>64B | quicklist | `list-max-ziplist-size` |
| **Set** | intset | 含非整数 **或** 数量>512 | hashtable | `set-max-intset-entries` |
| **ZSet** | ziplist/listpack | 元素>128 **或** 单值>64B | skiplist+dict | `zset-max-ziplist-entries` / `value` |

> ⚠️ Redis 7.0+ 配置名改为 `*-max-listpack-*` 形式。

### 验证与生产建议

```bash
# 查看编码
127.0.0.1:6379> OBJECT ENCODING mykey
127.0.0.1:6379> DEBUG OBJECT mykey

# 验证 Hash 编码升级
127.0.0.1:6379> HSET myhash f1 v1 && OBJECT ENCODING myhash   # "ziplist"
127.0.0.1:6379> EVAL "for i=1,129 do redis.call('HSET','myhash','f'..i,'v'..i) end" 0
127.0.0.1:6379> OBJECT ENCODING myhash                         # "hashtable"

# ❌ 大 value 导致整个 Hash 转 hashtable
HSET user:1001 bio "超长内容..."
# ✅ 大值拆分存储
HSET user:1001 bio_key "user:1001:bio"
SET user:1001:bio "超长内容..."
```

---

<a id="s09"></a>

## 09 · Redis 线程模型

### "单线程"的准确含义

| 线程 | **职责** |
|-----|---------|
| **主线程** | ✅ 命令解析 + 执行 + 返回（核心单线程） |
| **BIO 线程** | 关闭 fd、AOF fsync、lazyfree 惰性删除 |
| **IO 线程（6.0+）** | 网络读写（多线程 IO） |

### Redis 6.0 多线程 IO

```mermaid
graph TB
    subgraph multi_io["Redis 6.0 多线程 IO"]
        style multi_io fill:#d6eaf8,stroke:#2980b9
        C["客户端请求"] --> R["IO 线程池<br/>多线程读取"]
        R --> E["主线程<br/>串行执行命令"]
        E --> W["IO 线程池<br/>多线程写回"]
        W --> C
    end
    style R fill:#d5f5e3,stroke:#27ae60
    style E fill:#fadbd8,stroke:#e74c3c
    style W fill:#fdebd0,stroke:#e67e22
```

多线程只负责网络 Socket 读写，命令执行仍单线程 → 无需加锁。

### 单线程高性能四大原因

| 原因 | **说明** |
|-----|---------|
| **纯内存操作** | 内存 ~100ns vs 磁盘 ~10ms，差 5 个数量级 |
| **IO 多路复用** | epoll/kqueue 单线程监听数万连接 |
| **高效数据结构** | 哈希 O(1)、跳表 O(logN)、紧凑编码减少 cache miss |
| **无锁无切换** | 无锁竞争、无上下文切换、无死锁 |

### io-threads 配置

```bash
io-threads-do-reads yes   # 开启多线程读（默认关闭）
io-threads 4              # IO 线程数（建议 CPU核-1，不超过 8）
# 适用：高并发小请求；不适用：Pipeline 批量 / 大 key 场景
```

---

<a id="s10"></a>

## 10 · 知识地图

| 主题 | 关键内容 | 关联笔记 |
|-----|---------|---------|
| SDS 与编码 | int / embstr / raw 转换规则 | [Redis 性能调优与故障排查](Day08-实战与性能优化.md) |
| ziplist → listpack | 连锁更新与 7.0 解决方案 | [版本演进与新特性](../Python后端/Day01-Python语言内核.md) |
| quicklist | 双向链表 + ziplist + LZF 压缩 | [内存管理与淘汰策略](Day08-实战与性能优化.md) |
| dict 与 rehash | 渐进式 rehash、BGSAVE 影响 | [Redis 持久化与高可用](Day07-持久化与高可用.md) |
| intset | 编码升级（不可降级） | [Redis 性能调优与故障排查](Day08-实战与性能优化.md) |
| skiplist | 跳表 vs 红黑树、ZRANK 跨度 | [分布式锁](../分布式系统/分布式锁.md) |
| 编码转换 | 阈值参数与 OBJECT ENCODING | [Redis 性能调优与故障排查](Day08-实战与性能优化.md) |
| 线程模型 | 单线程执行 + 6.0 多线程 IO | [IO模型](../../DevOps/操作系统/IO模型.md) |
| 缓存性能 | 紧凑编码 vs 标准编码权衡 | [缓存三大灾难](../分布式系统/缓存三大灾难.md) |
| 内存优化 | redisObject 共享与编码选择 | [内存管理与淘汰策略](Day08-实战与性能优化.md) |

---

[← 上一篇 · MySQL 慢查询与执行计划](Day05-慢查询优化.md) · [本单元目录](../../CATALOG.md#unit-13) · [下一篇 · Redis 持久化与高可用 →](Day07-持久化与高可用.md)
