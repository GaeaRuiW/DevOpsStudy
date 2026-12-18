# Go 缓存设计与并发回源

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [18 Go 性能与微服务](../../CATALOG.md#unit-18) · 第 11 课

> **学习目标**　多个请求同时缓存未命中时，如何合并回源请求？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 缓存读写模式](#s01)
- [02 · 缓存三大问题](#s02)
- [03 · Go 解决缓存穿透](#s03)
- [04 · Go 解决缓存击穿（singleflight）](#s04)
- [05 · 本地缓存方案对比](#s05)
- [06 · Redis 缓存数据结构选择](#s06)
- [07 · 缓存一致性方案](#s07)
- [08 · 热点 Key 检测与处理](#s08)
- [09 · 多级缓存架构](#s09)

</details>

> **延伸阅读**　[Go 数据库连接池与事务](Day11-Go数据库操作.md) | [Go 限流、熔断与降级](Day24-Go限流熔断降级.md) | [Go 分布式事务与一致性](Day23-分布式事务与一致性.md)

---

<a id="s01"></a>

## 01 · 缓存读写模式

```mermaid
graph LR
    subgraph Cache Aside 旁路缓存
        A1[读: 先查缓存] --> A2{命中?}
        A2 -->|是| A3[返回缓存数据]
        A2 -->|否| A4[查数据库]
        A4 --> A5[写入缓存]
        A5 --> A3
        A6[写: 更新数据库] --> A7[删除缓存]
    end
```

| 模式 | 读流程 | 写流程 | 适用场景 |
|------|--------|--------|---------|
| Cache Aside | 先读缓存，miss 则读 DB 回填 | 先更新 DB，再删除缓存 | 最常用，读多写少 |
| Read Through | 缓存层自动从 DB 加载 | 同 Cache Aside | 对应用透明 |
| Write Through | 同上 | 同时写缓存和 DB | 写入一致性好 |
| Write Behind | 同上 | 只写缓存，异步批量刷 DB | 写入性能极高，数据可能丢失 |

---

<a id="s02"></a>

## 02 · 缓存三大问题

```mermaid
graph TD
    subgraph 缓存穿透
        P1[请求不存在的数据] --> P2[缓存无] --> P3[DB 无]
        P3 --> P4[每次都打到 DB]
    end
    subgraph 缓存击穿
        B1[热点 key 过期] --> B2[大量并发同时查 DB]
        B2 --> B3[DB 瞬间压力飙升]
    end
    subgraph 缓存雪崩
        S1[大量 key 同时过期] --> S2[大量请求打到 DB]
        S2 --> S3[DB 被打垮/级联故障]
    end
```

| 问题 | 原因 | 解决方案 |
|------|------|---------|
| **穿透** | 查询不存在的数据，缓存永远 miss | 缓存空值（短 TTL）、布隆过滤器 |
| **击穿** | 热点 key 过期，并发请求同时查 DB | singleflight 合并请求、互斥锁、热点 key 永不过期 |
| **雪崩** | 大量 key 同时过期或缓存服务宕机 | TTL 加随机偏移、多级缓存、缓存集群高可用 |

---

<a id="s03"></a>

## 03 · Go 解决缓存穿透

### 缓存空值

```go
package cache

import (
	"context"
	"encoding/json"
	"time"

	"github.com/go-redis/redis/v8"
)

const emptyPlaceholder = "__EMPTY__" // 空值占位符

// GetUser 查询用户，缓存空值防穿透
func GetUser(ctx context.Context, rdb *redis.Client, userID string) (*User, error) {
	key := "user:" + userID

	// 步骤1：查缓存
	val, err := rdb.Get(ctx, key).Result()
	if err == nil {
		if val == emptyPlaceholder {
			return nil, nil // 空值缓存命中，直接返回不查 DB
		}
		var user User
		json.Unmarshal([]byte(val), &user)
		return &user, nil
	}

	// 步骤2：缓存未命中，查数据库
	user, err := queryUserFromDB(userID)
	if err != nil {
		return nil, err
	}

	if user == nil {
		// 数据不存在，缓存空值，TTL 设短（防止占用空间）
		rdb.Set(ctx, key, emptyPlaceholder, 2*time.Minute)
		return nil, nil
	}

	// 步骤3：回填缓存
	data, _ := json.Marshal(user)
	rdb.Set(ctx, key, data, 30*time.Minute)
	return user, nil
}
```

### 布隆过滤器

```go
package cache

import (
	"github.com/bits-and-blooms/bloom/v3"
)

// BloomFilter 布隆过滤器：快速判断元素是否存在
type BloomFilter struct {
	filter *bloom.BloomFilter
}

// NewBloomFilter 创建布隆过滤器
// n: 预估元素数量, fp: 误判率
func NewBloomFilter(n uint, fp float64) *BloomFilter {
	return &BloomFilter{filter: bloom.NewWithEstimates(n, fp)}
}

// Add 添加元素到布隆过滤器
func (bf *BloomFilter) Add(key string) {
	bf.filter.AddString(key)
}

// MightExist 检查元素是否可能存在
// 返回 false 则一定不存在，返回 true 则可能存在（有误判）
func (bf *BloomFilter) MightExist(key string) bool {
	return bf.filter.TestString(key)
}

// 使用示例：在查缓存之前先过布隆过滤器
// if !bloomFilter.MightExist(userID) {
//     return nil, nil // 一定不存在，直接返回
// }
```

---

<a id="s04"></a>

## 04 · Go 解决缓存击穿（singleflight）

```go
package cache

import (
	"context"
	"encoding/json"
	"sync"
	"time"

	"github.com/go-redis/redis/v8"
	"golang.org/x/sync/singleflight"
)

var sfGroup singleflight.Group

// GetProductWithSingleflight 使用 singleflight 防击穿
func GetProductWithSingleflight(ctx context.Context, rdb *redis.Client, productID string) (*Product, error) {
	key := "product:" + productID

	// 步骤1：查缓存
	val, err := rdb.Get(ctx, key).Result()
	if err == nil {
		var p Product
		json.Unmarshal([]byte(val), &p)
		return &p, nil
	}

	// 步骤2：缓存未命中，使用 singleflight 合并并发请求
	// 多个 goroutine 同时请求同一 key，只有一个会实际执行，其他等待结果
	result, err, _ := sfGroup.Do(key, func() (interface{}, error) {
		// 双重检查：进入 Do 后再查一次缓存
		val, err := rdb.Get(ctx, key).Result()
		if err == nil {
			var p Product
			json.Unmarshal([]byte(val), &p)
			return &p, nil
		}

		// 查数据库
		product, err := queryProductFromDB(productID)
		if err != nil {
			return nil, err
		}

		// 回填缓存，TTL 加随机偏移防雪崩
		data, _ := json.Marshal(product)
		ttl := 30*time.Minute + time.Duration(rand.Intn(300))*time.Second
		rdb.Set(ctx, key, data, ttl)
		return product, nil
	})

	if err != nil {
		return nil, err
	}
	return result.(*Product), nil
}
```

---

<a id="s05"></a>

## 05 · 本地缓存方案对比

| 库 | 淘汰策略 | 并发安全 | GC 友好 | 特点 |
|-----|---------|---------|---------|------|
| sync.Map | 无淘汰 | 是 | 否 | 内置，读多写少场景 |
| bigcache | 基于时间 | 是 | 是（[]byte 存储） | 零 GC 压力，适合大量数据 |
| ristretto | TinyLFU | 是 | 是 | 高命中率，Dgraph 出品 |
| groupcache | LRU | 是 | 否 | 分布式本地缓存，memcached 作者 |
| freecache | LRU + 近似 | 是 | 是（零 GC） | 预分配内存，零 GC |

### 使用 ristretto 本地缓存

```go
package cache

import (
	"fmt"
	"time"

	"github.com/dgraph-io/ristretto"
)

// NewLocalCache 创建高性能本地缓存
func NewLocalCache() (*ristretto.Cache, error) {
	cache, err := ristretto.NewCache(&ristretto.Config{
		NumCounters: 1e7,     // 用于追踪频率的计数器数量（推荐为最大条目数的 10 倍）
		MaxCost:     1 << 30, // 缓存最大占用字节数（1GB）
		BufferItems: 64,      // 内部写入缓冲区大小
	})
	if err != nil {
		return nil, err
	}
	return cache, nil
}

// 使用示例
func example() {
	cache, _ := NewLocalCache()

	// 写入缓存，cost 为估算的内存占用
	cache.SetWithTTL("user:1001", &User{Name: "张三"}, 1, 10*time.Minute)
	time.Sleep(10 * time.Millisecond) // 等待写入生效

	// 读取缓存
	if val, found := cache.Get("user:1001"); found {
		user := val.(*User)
		fmt.Println("缓存命中:", user.Name)
	}
}
```

---

<a id="s06"></a>

## 06 · Redis 缓存数据结构选择

| 场景 | Redis 数据结构 | 示例 |
|------|---------------|------|
| 简单 KV | String | SET user:1001 '{"name":"张三"}' |
| 对象字段 | Hash | HSET user:1001 name "张三" age 25 |
| 排行榜 | Sorted Set | ZADD leaderboard 100 "player1" |
| 计数器 | String + INCR | INCR article:1001:views |
| 最近访问 | List + LTRIM | LPUSH recent:user1 "product:1001" |
| 去重/存在检查 | Set / Bitmap | SADD online_users "user1001" |
| 布隆过滤器 | BF.ADD/BF.EXISTS | BF.ADD userfilter "user1001" |

---

<a id="s07"></a>

## 07 · 缓存一致性方案

```mermaid
graph TD
    subgraph 延迟双删策略
        W1[更新数据库] --> W2[删除缓存]
        W2 --> W3[等待 500ms]
        W3 --> W4[再次删除缓存]
    end
    subgraph 消息队列同步
        M1[更新数据库] --> M2[发送变更消息到 MQ]
        M2 --> M3[消费者删除/更新缓存]
    end
    subgraph Canal 监听 Binlog
        C1[更新数据库] --> C2[Canal 解析 Binlog]
        C2 --> C3[通知缓存服务更新]
    end
```

| 方案 | 一致性 | 复杂度 | 延迟 |
|------|--------|--------|------|
| 先更新 DB 后删缓存 | 较好 | 低 | 短暂不一致 |
| 延迟双删 | 好 | 中 | 延迟窗口内不一致 |
| MQ 异步通知 | 最终一致 | 中 | 秒级延迟 |
| Canal/Binlog 监听 | 最终一致 | 高 | 秒级延迟 |
| 加分布式锁 | 强一致 | 高 | 性能下降 |

### 延迟双删实现

```go
package cache

import (
	"context"
	"time"

	"github.com/go-redis/redis/v8"
)

// UpdateWithDoubleDelete 延迟双删保证缓存一致性
func UpdateWithDoubleDelete(ctx context.Context, rdb *redis.Client, key string, updateDB func() error) error {
	// 步骤1：先删除缓存
	rdb.Del(ctx, key)

	// 步骤2：更新数据库
	if err := updateDB(); err != nil {
		return err
	}

	// 步骤3：延迟再次删除缓存（防止并发读将旧数据回填缓存）
	go func() {
		time.Sleep(500 * time.Millisecond) // 延迟时间略大于一次读请求的耗时
		rdb.Del(context.Background(), key)
	}()

	return nil
}
```

---

<a id="s08"></a>

## 08 · 热点 Key 检测与处理

```mermaid
graph TD
    Detect[热点 Key 检测] --> M1[客户端统计上报]
    Detect --> M2[Redis hotkeys 命令]
    Detect --> M3[代理层流量分析]
    Handle[热点 Key 处理] --> H1[本地缓存]
    Handle --> H2[Key 分片打散]
    Handle --> H3[读写分离]
```

| 方案 | 实现方式 | 优缺点 |
|------|---------|--------|
| 本地缓存 | 对热点 key 在应用层缓存 | 减少 Redis 压力，但一致性差 |
| Key 分片 | 将 key 拆分为 key_0, key_1...key_N，随机读 | 分散热点，需要写入 N 份 |
| 多副本 | 主从 + 读写分离 | 增加从节点分担读压力 |

```go
// 热点 Key 分片读取
func GetHotKey(ctx context.Context, rdb *redis.Client, key string, shards int) (string, error) {
	// 随机选择一个分片读取，将热点分散到多个 key
	shardKey := fmt.Sprintf("%s:%d", key, rand.Intn(shards))
	return rdb.Get(ctx, shardKey).Result()
}

// 热点 Key 分片写入（需要写入所有分片）
func SetHotKey(ctx context.Context, rdb *redis.Client, key, value string, shards int, ttl time.Duration) error {
	pipe := rdb.Pipeline()
	for i := 0; i < shards; i++ {
		shardKey := fmt.Sprintf("%s:%d", key, i)
		pipe.Set(ctx, shardKey, value, ttl)
	}
	_, err := pipe.Exec(ctx)
	return err
}
```

---

<a id="s09"></a>

## 09 · 多级缓存架构

```mermaid
graph LR
    Client[客户端] --> CDN[CDN 缓存]
    CDN --> Nginx[Nginx 本地缓存]
    Nginx --> App[应用本地缓存 ristretto]
    App --> Redis[Redis 分布式缓存]
    Redis --> DB[(数据库)]
```

| 层级 | 缓存类型 | TTL | 命中率目标 |
|------|---------|-----|-----------|
| L1 | 应用本地缓存 | 秒级 | 50-70% |
| L2 | Redis 分布式缓存 | 分钟级 | 90-99% |
| L3 | CDN/Nginx | 分钟~小时 | 静态资源 95%+ |
| DB | 数据库 | - | 兜底 |

---

[← 上一篇 · Go 限流、熔断与降级](Day24-Go限流熔断降级.md) · [本单元目录](../../CATALOG.md#unit-18) · [下一篇 · Go 服务可观测性 →](Day26-Go可观测性.md)
