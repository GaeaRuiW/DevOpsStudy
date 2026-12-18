# Redis 性能调优与故障排查

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [13 数据库与中间件](../../CATALOG.md#unit-13) · 第 08 课

> **学习目标**　如何区分大键、热点键和慢命令导致的延迟？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 全景：Redis 性能优化四维模型](#s01)
- [02 · Pipeline 批量操作](#s02)
- [03 · Lua 脚本](#s03)
- [04 · 大 Key 问题](#s04)
- [05 · 热 Key 问题](#s05)
- [06 · 内存淘汰策略](#s06)
- [07 · 内存优化](#s07)
- [08 · 缓存设计模式](#s08)
- [09 · 知识地图](#s09)

</details>

> **延伸阅读**　[Redis 数据结构与底层编码](Day06-数据结构底层实现.md) · [Redis 持久化与高可用](Day07-持久化与高可用.md) · [分布式锁](../分布式系统/分布式锁.md) · [缓存三大灾难](../分布式系统/缓存三大灾难.md) · [百万并发秒杀系统](../../DevOps/系统设计/百万并发秒杀系统.md) · [限流算法](../分布式系统/限流算法.md) · [幂等性](../分布式系统/幂等性.md)

---

<a id="s01"></a>

## 01 · 全景：Redis 性能优化四维模型

```mermaid
graph LR
    subgraph L1["命令优化"]
        style L1 fill:#d5f5e3,stroke:#27ae60
        A1["Pipeline 批量"]
        A2["Lua 原子脚本"]
        A3["避免 O(N) 命令"]
    end
    subgraph L2["内存优化"]
        style L2 fill:#fdebd0,stroke:#e67e22
        B1["大 Key 拆分"]
        B2["编码优化 ziplist"]
        B3["碎片整理"]
    end
    subgraph L3["网络优化"]
        style L3 fill:#d6eaf8,stroke:#2980b9
        C1["减少 RTT"]
        C2["连接池复用"]
        C3["多线程 IO 6.0+"]
    end
    subgraph L4["架构优化"]
        style L4 fill:#fadbd8,stroke:#e74c3c
        D1["热 Key 打散"]
        D2["本地缓存 L1"]
        D3["读写分离 / Cluster"]
    end
    L1 --> L2 --> L3 --> L4
```

| 优先级 | 维度 | 投入产出比 | 典型收益 |
|--------|------|-----------|---------|
| ⭐⭐⭐⭐⭐ | **命令优化** | ✅ 改几行代码 | Pipeline 提升 5-10x 吞吐 |
| ⭐⭐⭐⭐ | **内存优化** | ✅ 运维配合 | 内存占用减少 30-50% |
| ⭐⭐⭐ | **网络优化** | ⚠️ 需基础设施 | 延迟降低 50%+ |
| ⭐⭐⭐ | **架构优化** | ⚠️ 需要重构 | 扛住百万级 QPS |

```bash
# 性能基准测试
redis-benchmark -h 127.0.0.1 -p 6379 -c 100 -n 100000 -q
# SET: ~150,000 req/s | GET: ~170,000 req/s | Pipeline 50: ~1,200,000 req/s

# 慢查询日志
CONFIG SET slowlog-log-slower-than 10000  # 超过 10ms 记录
SLOWLOG GET 10                            # 查看最近 10 条慢查询
```

---

<a id="s02"></a>

## 02 · Pipeline 批量操作

### 为什么需要 Pipeline

客户端将多条命令打包一次发送，服务端依次执行后一次性返回。省掉 **N-1 次 RTT**。

| 对比维度 | **逐条发送** | **Pipeline** | **MGET/MSET** |
|---------|------------|-------------|---------------|
| RTT 次数 | ❌ N 次 | ✅ 1 次 | ✅ 1 次 |
| 原子性 | ❌ 无 | ❌ 无 | ✅ 原子（单条命令） |
| 命令类型 | 任意 | ✅ 任意组合 | ⚠️ 仅 GET/SET 系列 |
| Cluster 兼容 | ✅ 自动路由 | ⚠️ 需按 slot 分组 | ⚠️ 所有 key 须同 slot |

### Python 实战代码

```python
import redis, time

r = redis.Redis(host='localhost', port=6379, decode_responses=True)

# ❌ 逐条写入 10000 key —— 约 2.5s（RTT=0.25ms × 10000）
for i in range(10000):
    r.set(f"key:{i}", f"value:{i}")

# ✅ Pipeline 写入 —— 约 0.08s（提升 30x）
pipe = r.pipeline(transaction=False)  # 禁用 MULTI/EXEC 开销
for i in range(10000):
    pipe.set(f"key:{i}", f"value:{i}")
results = pipe.execute()

# ✅ 分批 Pipeline（推荐：单次 batch ≤ 1000 条）
def batch_pipeline(r, commands, batch_size=1000):
    all_results = []
    for i in range(0, len(commands), batch_size):
        pipe = r.pipeline(transaction=False)
        for cmd, args in commands[i:i + batch_size]:
            getattr(pipe, cmd)(*args)
        all_results.extend(pipe.execute())
    return all_results
```

### Go 实战代码

```go
ctx := context.Background()
rdb := redis.NewClient(&redis.Options{Addr: "localhost:6379", PoolSize: 100})

pipe := rdb.Pipeline()
for i := 0; i < 10000; i++ {
    pipe.Set(ctx, fmt.Sprintf("key:%d", i), fmt.Sprintf("val:%d", i), time.Hour)
}
cmds, err := pipe.Exec(ctx)
// Cluster 模式：go-redis 自动按 slot 分组
```

### Pipeline 最佳实践

| 要点 | 说明 |
|------|------|
| **单批 ≤ 1000 条** | 过多占内存 buffer，增加单次阻塞时间 |
| **transaction=False** | 不需要原子性时关闭事务开销 |
| **Cluster 按 slot 分组** | go-redis 自动；redis-py 需 ClusterPipeline |
| **错误逐条检查** | 某条失败不影响其他，需遍历 results |

---

<a id="s03"></a>

## 03 · Lua 脚本

### 为什么用 Lua

Redis 单线程模型保证 Lua 脚本**原子执行**：执行期间不会有其他命令插入。

| 对比维度 | **MULTI/EXEC** | **Lua 脚本** | **Pipeline** |
|---------|---------------|-------------|-------------|
| 原子性 | ✅ 排队后一起执行 | ✅ 整个脚本原子 | ❌ 无 |
| 条件判断 | ❌ 入队后不能读中间结果 | ✅ if/else/循环 | ❌ |
| CAS 操作 | ❌ 需 WATCH（竞争高重试多） | ✅ 天然 CAS | ❌ |

### EVAL 与 EVALSHA

```bash
# EVAL：直接执行（每次传输完整脚本）
EVAL "return redis.call('SET', KEYS[1], ARGV[1])" 1 mykey myvalue

# EVALSHA：SHA1 摘要执行（节省带宽）
SCRIPT LOAD "return redis.call('SET', KEYS[1], ARGV[1])"
# → "a42059b356c875f0717db19a51f6aaa9161571a2"
EVALSHA a42059b356c875f0717db19a51f6aaa9161571a2 1 mykey myvalue
```

### 经典场景一：滑动窗口限流

```lua
-- 滑动窗口限流（链接 [[限流算法]]）
-- KEYS[1]=限流key  ARGV[1]=窗口ms  ARGV[2]=最大请求数  ARGV[3]=当前时间戳ms
local key = KEYS[1]
local window = tonumber(ARGV[1])
local max_count = tonumber(ARGV[2])
local now = tonumber(ARGV[3])

redis.call('ZREMRANGEBYSCORE', key, 0, now - window)
local count = redis.call('ZCARD', key)
if count < max_count then
    redis.call('ZADD', key, now, now .. ':' .. math.random(1000000))
    redis.call('PEXPIRE', key, window)
    return 1  -- 放行
else
    return 0  -- 限流
end
```

### 经典场景二：原子扣库存

```lua
-- 秒杀扣库存 check-and-set（链接 [[百万并发秒杀系统]]）
-- KEYS[1] = stock:sku:10001   ARGV[1] = 扣减数量
local stock = tonumber(redis.call('GET', KEYS[1]))
if stock == nil then return -1 end
if stock < tonumber(ARGV[1]) then return -2 end
return redis.call('DECRBY', KEYS[1], ARGV[1])
```

```python
# Python 调用：register_script 自动 EVALSHA + 降级 EVAL
deduct = r.register_script(LUA_SCRIPT)
remaining = deduct(keys=["stock:sku:10001"], args=[1])
```

### 经典场景三：分布式锁安全释放

```lua
-- check owner then delete（链接 [[分布式锁]]）
if redis.call('GET', KEYS[1]) == ARGV[1] then
    return redis.call('DEL', KEYS[1])
else
    return 0  -- 不是自己的锁
end
```

### Lua 注意事项

| 注意事项 | 后果 |
|---------|------|
| **不要耗时操作** | ⚠️ 阻塞整个 Redis，所有客户端卡住 |
| **确保幂等性** | ❌ 超时重试导致重复执行 |
| **KEYS vs ARGV** | KEYS 传 key（Cluster 路由依赖），ARGV 传参数 |
| **Cluster 同 slot** | ❌ 否则 CROSSSLOT 错误；用 Hash Tag `{tag}` 解决 |
| **脚本超时** | `lua-time-limit 5000`（5s），超时只能 SCRIPT KILL |

```bash
# Hash Tag 保证同 slot
SET {seckill}:stock:10001 100
SET {seckill}:orders:10001 0
EVAL "..." 2 {seckill}:stock:10001 {seckill}:orders:10001 1
```

---

<a id="s04"></a>

## 04 · 大 Key 问题

### 什么是大 Key

| 数据类型 | **大 Key 阈值** | 示例 |
|---------|----------------|------|
| String | > **10KB** | 序列化用户画像 JSON |
| Hash/Set/ZSet/List | 元素 > **5000** | 粉丝列表、全站排行榜 |

### 大 Key 的危害

```mermaid
graph TD
    subgraph BIG["大 Key 危害链"]
        style BIG fill:#fadbd8,stroke:#e74c3c
        A["大 Key"] --> B["网络带宽<br/>单次传输占满"]
        A --> C["内存不均<br/>Cluster 分片倾斜"]
        A --> D["阻塞主线程<br/>DEL O(N)"]
        A --> E["持久化延迟<br/>AOF 大 entry"]
        D --> F["全部客户端卡住"]
        C --> G["单节点 OOM"]
    end
```

| 危害 | 量化影响 |
|------|---------|
| **网络带宽** | ❌ 50MB GET → 万兆网卡 40ms+，其他请求排队 |
| **内存不均** | ❌ Cluster 单节点内存耗尽，其他空闲 |
| **阻塞** | ❌ DEL 100 万 Hash field → 1-2s 不可用 |
| **持久化** | ⚠️ AOF fsync 延迟增大 |

### 发现大 Key

```bash
# 方法一：在线扫描（基于 SCAN，不阻塞）
redis-cli --bigkeys -i 0.1   # 每种类型报告最大的 1 个

# 方法二：精确测量单个 key
MEMORY USAGE user:profile:10001

# 方法三：RDB 离线分析（最全面）
pip install rdbtools python-lzf
rdb -c memory dump.rdb --bytes 10240 -f big_keys.csv
```

### 删除大 Key

```mermaid
graph LR
    subgraph DEL_SYNC["DEL（同步）"]
        style DEL_SYNC fill:#fadbd8,stroke:#e74c3c
        DS1["主线程释放 O(N)"] --> DS2["⚠️ 阻塞"]
    end
    subgraph UNLINK["UNLINK（异步 4.0+）"]
        style UNLINK fill:#d5f5e3,stroke:#27ae60
        UL1["主线程摘链 O(1)"] --> UL2["后台线程释放"]
    end
```

| 方式 | 阻塞 | 版本 | 推荐 |
|------|------|------|------|
| **UNLINK** | ✅ 不阻塞 | 4.0+ | ✅ 首选 |
| **DEL** | ❌ 阻塞 | 所有 | ⚠️ 仅小 key |
| **SCAN + 分批删** | ✅ 分摊 | 所有 | ✅ 4.0 以下替代 |

```python
# 分批删除大 Hash（兼容 4.0 以下）
def delete_big_hash(key, batch_size=100):
    cursor = 0
    while True:
        cursor, fields = r.hscan(key, cursor=cursor, count=batch_size)
        if fields:
            r.hdel(key, *fields.keys())
        if cursor == 0:
            break
```

### 预防：设计阶段拆分

| 场景 | 拆分方案 |
|------|---------|
| 用户画像（100 字段 Hash） | **Hash 分组**：`user:basic:1001` + `user:pref:1001` |
| 粉丝列表（千万 Set） | **Set 分桶**：`fans:uid:{0..99}` 按 uid%100 |
| 排行榜（百万 ZSet） | **ZSet 分段**：`rank:0-999`、`rank:1000-1999` |
| 消息列表（百万 List） | **List 分页**：`msg:1001:20240101` 按日期 |

---

<a id="s05"></a>

## 05 · 热 Key 问题

### 什么是热 Key

QPS 极高的单个 Key，所有请求集中到 Cluster 同一节点。典型：秒杀商品、明星微博、热门直播间。

```mermaid
graph TD
    subgraph CLUSTER["Redis Cluster"]
        style CLUSTER fill:#d6eaf8,stroke:#2980b9
        N1["Node 1<br/>CPU 15%"]
        N2["Node 2<br/>CPU 15%"]
        N3["Node 3<br/>💥 CPU 99%"]
    end
    C["100万 QPS"] --> N3
    N3 --> E1["❌ 其他 key 超时"]
    N3 --> E2["❌ 触发 failover"]
```

### 发现热 Key

| 方法 | 优点 | 缺点 |
|------|------|------|
| `redis-cli --hotkeys` | ✅ 官方工具 | ⚠️ 需 allkeys-lfu 策略 |
| `MONITOR` | ✅ 实时 | ❌ 吞吐下降 50%+，慎用 |
| 代理层统计（Twemproxy/Codis） | ✅ 无侵入 | ⚠️ 需代理架构 |
| SDK 埋点 | ✅ 最精确 | ⚠️ 改业务代码 |

### 解决方案

```mermaid
graph TB
    subgraph S1["方案一：本地缓存"]
        style S1 fill:#d5f5e3,stroke:#27ae60
        A1["App 1（本地缓存 TTL=1s）"] --> R["Redis"]
        A2["App 2（本地缓存 TTL=1s）"] --> R
    end
    subgraph S2["方案二：Key 分片"]
        style S2 fill:#d6eaf8,stroke:#2980b9
        LB["随机 key_{rand(N)}"] --> K1["key_0 → Node1"]
        LB --> K2["key_1 → Node2"]
        LB --> K3["key_2 → Node3"]
    end
```

| 方案 | 一致性 | 适用场景 |
|------|--------|---------|
| **本地缓存**（bigcache/Caffeine） | ⚠️ 短 TTL 容忍秒级延迟 | ✅ 读多写少 |
| **读副本分散**（READONLY） | ✅ 最终一致 | ✅ 读写比 > 10:1 |
| **Key 分片**（key_0~key_N 随机读） | ⚠️ 更新需写 N 份 | ✅ 极端百万 QPS |

```go
// Go 二级缓存：本地 bigcache + Redis
func GetHotKey(ctx context.Context, key string) (string, error) {
    if val, err := localCache.Get(key); err == nil {
        return string(val), nil  // L1 命中
    }
    val, err := rdb.Get(ctx, key).Result()  // L2 Redis
    if err != nil { return "", err }
    localCache.Set(key, []byte(val))  // 回填 L1
    return val, nil
}
```

---

<a id="s06"></a>

## 06 · 内存淘汰策略

### 八种策略（Redis 4.0+）

```mermaid
graph TB
    subgraph SCOPE["作用范围"]
        style SCOPE fill:#d6eaf8,stroke:#2980b9
        ALL["allkeys-*<br/>所有 key"]
        VOL["volatile-*<br/>仅有过期时间的 key"]
    end
    subgraph ALGO["淘汰算法"]
        style ALGO fill:#fdebd0,stroke:#e67e22
        LRU["LRU"] --- LFU["LFU"] --- RND["random"] --- TTL["ttl"]
    end
    subgraph NO["noeviction"]
        style NO fill:#fadbd8,stroke:#e74c3c
        N["不淘汰，写入报错"]
    end
```

| 策略 | 范围 | 算法 | 推荐度 |
|------|------|------|--------|
| **noeviction** | — | 写入报 OOM | ⚠️ 数据不能丢场景 |
| **allkeys-lru** | 所有 key | 近似 LRU | ✅✅✅ 通用缓存 |
| **allkeys-lfu** | 所有 key | 近似 LFU（4.0+） | ✅✅✅✅ **推荐** |
| **allkeys-random** | 所有 key | 随机 | ⚠️ 访问均匀时 |
| **volatile-lru** | 有过期 | 近似 LRU | ✅✅ 缓存+持久共存 |
| **volatile-lfu** | 有过期 | 近似 LFU | ✅✅✅ |
| **volatile-ttl** | 有过期 | TTL 最短 | ✅ 按重要性设 TTL |
| **volatile-random** | 有过期 | 随机 | ❌ 不推荐 |

### LRU vs LFU

| 维度 | **LRU（最近最少使用）** | **LFU（最不经常使用）** |
|------|--------------------|--------------------|
| 核心 | 淘汰**最久没访问**的 | 淘汰**访问频率最低**的 |
| 编码 | `lru:24` 存时间戳 | 拆为 `16bit 时间 + 8bit 计数器` |
| 优势 | ✅ 实现简单 | ✅ 热数据不被冷数据挤掉 |
| 劣势 | ❌ 全表扫描污染缓存 | ⚠️ 新 key 计数低可能被误删 |
| 推荐 | 访问均匀 | ✅ **有冷热分层时首选** |

### Redis 近似 LRU：采样淘汰

Redis **不维护**全局链表，用**随机采样** `maxmemory-samples` 个 key（默认 5），淘汰其中 LRU 值最小的。

```bash
CONFIG SET maxmemory-samples 10   # samples=5 ≈91% | samples=10 ≈99%
# 生产推荐配置
CONFIG SET maxmemory 8gb
CONFIG SET maxmemory-policy allkeys-lfu
```

---

<a id="s07"></a>

## 07 · 内存优化

### 内存分析与碎片

```bash
INFO memory
# used_memory:            分配器分配的内存
# used_memory_rss:        OS 看到的进程内存（含碎片）
# mem_fragmentation_ratio: RSS / used_memory
#   1.0~1.5 ✅ 正常 | >1.5 ⚠️ 碎片高 | <1.0 ❌ 用了 swap
```

```mermaid
graph TD
    subgraph FRAG["碎片处理"]
        style FRAG fill:#fdebd0,stroke:#e67e22
        A["ratio > 1.5?"]
        A -->|是| B["activedefrag yes<br/>在线整理 4.0+"]
        A -->|是| C["安全重启<br/>RDB 重新加载"]
        A -->|否| D["✅ 正常"]
    end
```

```bash
# 在线碎片整理（4.0+）
CONFIG SET activedefrag yes
CONFIG SET active-defrag-threshold-lower 10   # >10% 开始
CONFIG SET active-defrag-cycle-max 25         # 最大 CPU 25%
```

### 过期 Key 清理

| 机制 | 触发时机 | 策略 |
|------|---------|------|
| **惰性删除** | 访问 key 时 | 读写前检查 TTL，过期删除 |
| **定期删除** | 每 100ms | 随机抽 20 key，>25% 过期则继续 |
| **淘汰策略** | 内存达 maxmemory | LRU/LFU 等策略淘汰 |

> ⚠️ 大量 key 同时过期 = "缓存雪崩"根因之一 → TTL 加随机偏移（链接 [缓存三大灾难](../分布式系统/缓存三大灾难.md)）

### 编码优化

紧凑编码（ziplist/listpack）比标准编码省 **3-10 倍**内存：

| 类型 | 紧凑编码条件 | 配置参数 |
|------|------------|---------|
| **Hash** | 字段 ≤128 且 value ≤64B | `hash-max-ziplist-entries 128` |
| **ZSet** | 元素 ≤128 且 value ≤64B | `zset-max-ziplist-entries 128` |
| **Set** | 全整数且 ≤512 | `set-max-intset-entries 512` |

```bash
OBJECT ENCODING mykey   # "ziplist" ✅ | "hashtable" ⚠️

# ❌ 多个 String（N 个 redisObject 开销）
SET user:1001:name "张三"
SET user:1001:age "25"
# ✅ 一个 Hash（触发 ziplist，省 50%+ 内存）
HSET user:1001 name "张三" age "25" city "北京"
```

---

<a id="s08"></a>

## 08 · 缓存设计模式

### Cache Aside（旁路缓存）—— 90% 场景首选

```mermaid
graph TB
    subgraph READ["读流程"]
        style READ fill:#d5f5e3,stroke:#27ae60
        R1["1.读缓存"] --> R2{"命中？"}
        R2 -->|✅| R3["返回"]
        R2 -->|❌| R4["2.读DB → 3.写缓存"]
    end
    subgraph WRITE["写流程"]
        style WRITE fill:#fdebd0,stroke:#e67e22
        W1["1.更新DB"] --> W2["2.删缓存"]
    end
```

**先更新 DB 还是先删缓存？**

| 方案 | 风险 | 结论 |
|------|------|------|
| ❌ 先更新缓存，再更新 DB | 💥 DB 失败 → 脏数据 | **绝不使用** |
| ❌ 先删缓存，再更新 DB | 💥 并发读写回填旧值 | **不安全** |
| ✅ **先更新 DB，再删缓存** | ⚠️ 极小概率不一致 | **推荐** |
| ✅✅ **延迟双删** | ✅ 二次删除兜底 | **高并发推荐** |

```python
# 延迟双删
def update_with_double_delete(key, db_update_func, delay_ms=500):
    r.delete(key)                          # 第一次删
    db_update_func()                       # 更新 DB
    threading.Timer(delay_ms/1000, r.delete, [key]).start()  # 延迟再删
```

### Read/Write Through

应用只与缓存层交互，缓存层封装 DB 读写。读未命中 → 缓存层自动查 DB 回填。代表：Spring `@Cacheable`。

### Write Behind（异步写回）

写缓存即返回，后台异步批量写 DB。极高写性能，但 ❌ 缓存宕机丢数据。适合计数器、浏览量。

### 三种模式对比

| 维度 | **Cache Aside** | **Read/Write Through** | **Write Behind** |
|------|----------------|----------------------|-----------------|
| 复杂度 | ✅ 简单 | ⚠️ 需中间层 | ❌ 异步+合并 |
| 一致性 | ⚠️ 短暂不一致 | ✅ 较强 | ❌ 可能丢数据 |
| 写性能 | ⚠️ 同步写 DB | ⚠️ 同步写 DB | ✅ 极快 |
| 适用 | ✅ **90% 首选** | 框架封装 | 容忍丢失 |

---

<a id="s09"></a>

## 09 · 知识地图

| 主题 | 关键内容 | 关联笔记 |
|------|---------|---------|
| Pipeline 批量 | RTT 优化、分批执行、Cluster slot 分组 | [Redis 数据结构与底层编码](Day06-数据结构底层实现.md) |
| Lua 脚本 | EVAL/EVALSHA、限流/扣库存/释放锁 | [分布式锁](../分布式系统/分布式锁.md) |
| 大 Key 治理 | bigkeys 扫描、UNLINK 异步删、分桶拆分 | [Redis 持久化与高可用](Day07-持久化与高可用.md) |
| 热 Key 方案 | 本地缓存、Key 分片、读副本分散 | [百万并发秒杀系统](../../DevOps/系统设计/百万并发秒杀系统.md) |
| 八种淘汰策略 | LRU/LFU 近似算法、采样淘汰 | [Redis 数据结构与底层编码](Day06-数据结构底层实现.md) |
| 内存碎片 | activedefrag、安全重启、碎片监控 | [Redis 持久化与高可用](Day07-持久化与高可用.md) |
| 过期 Key 清理 | 惰性删除 + 定期删除 | [缓存三大灾难](../分布式系统/缓存三大灾难.md) |
| 编码优化 | ziplist/listpack、Hash 替代 String | [Redis 数据结构与底层编码](Day06-数据结构底层实现.md) |
| Cache Aside | 先更新 DB 再删缓存、延迟双删 | [缓存三大灾难](../分布式系统/缓存三大灾难.md) |
| 缓存三模式 | Cache Aside / Read Through / Write Behind | [百万并发秒杀系统](../../DevOps/系统设计/百万并发秒杀系统.md) |
| 滑动窗口限流 | Lua 实现、Cluster Hash Tag | [限流算法](../分布式系统/限流算法.md) |
| 秒杀扣库存 | check-and-set 原子操作 | [幂等性](../分布式系统/幂等性.md) |

---

[← 上一篇 · Redis 持久化与高可用](Day07-持久化与高可用.md) · [本单元目录](../../CATALOG.md#unit-13) · [下一篇 · Kafka 分区、副本与消费组 →](Day09-架构与核心机制.md)
