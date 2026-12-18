# Go 分布式事务与一致性

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [18 Go 性能与微服务](../../CATALOG.md#unit-18) · 第 09 课

> **学习目标**　一个跨服务操作只成功了一半，怎样设计补偿？

<details>
<summary>本篇目录 · 8 节</summary>

- [01 · CAP 定理与取舍](#s01)
- [02 · 两阶段提交（2PC）](#s02)
- [03 · Saga 模式](#s03)
- [04 · TCC 模式（Try-Confirm-Cancel）](#s04)
- [05 · Outbox 模式（事务发件箱）](#s05)
- [06 · 幂等性设计](#s06)
- [07 · 分布式锁](#s07)
- [08 · 各模式对比总结](#s08)

</details>

> 在微服务架构下，一个业务操作往往涉及多个服务和数据库，传统的单机事务无法跨服务保证 ACID。**分布式事务**需要在一致性、可用性和分区容错性之间做取舍。本文系统梳理 CAP 理论、2PC/3PC、Saga、TCC、Outbox 等模式，以及幂等性设计和分布式锁的实践。
>
> **延伸阅读**　[Go 数据库连接池与事务](Day11-Go数据库操作.md) | [Go 与消息队列、缓存集成](Day12-Go中间件集成.md) | [Go 微服务通信与服务发现](Day22-微服务通信与服务发现.md) | [分布式锁](../分布式系统/分布式锁.md)

---

<a id="s01"></a>

## 01 · CAP 定理与取舍

```mermaid
graph TD
    CAP[CAP 定理] --> C[Consistency 一致性]
    CAP --> A[Availability 可用性]
    CAP --> P[Partition Tolerance 分区容错]
    C --- CA[CA: 传统关系型数据库]
    C --- CP[CP: etcd / ZooKeeper / HBase]
    A --- AP[AP: Cassandra / DynamoDB / Eureka]
```

| 组合 | 说明 | 典型系统 |
|------|------|---------|
| CP | 分区时保证一致性，牺牲可用性 | etcd、ZooKeeper、MongoDB（强一致模式） |
| AP | 分区时保证可用性，牺牲一致性 | Cassandra、Eureka、DNS |
| CA | 不考虑分区（单机系统） | 单节点 MySQL、PostgreSQL |

> **BASE 理论**：Basically Available（基本可用）、Soft State（软状态）、Eventually Consistent（最终一致）。大部分互联网系统选择 AP + 最终一致性。

---

<a id="s02"></a>

## 02 · 两阶段提交（2PC）

```mermaid
sequenceDiagram
    participant TM as 事务管理器
    participant RM1 as 资源管理器1
    participant RM2 as 资源管理器2

    TM->>RM1: Prepare（预提交）
    TM->>RM2: Prepare（预提交）
    RM1-->>TM: Yes
    RM2-->>TM: Yes
    TM->>RM1: Commit（正式提交）
    TM->>RM2: Commit（正式提交）
    RM1-->>TM: ACK
    RM2-->>TM: ACK
```

| 优点 | 缺点 |
|------|------|
| 强一致性保证 | 同步阻塞，性能差 |
| 实现简单直观 | 协调者单点故障 |
| 数据库原生支持 | Prepare 后宕机导致资源锁定 |

> **3PC** 在 2PC 基础上增加 CanCommit 阶段和超时机制，减少阻塞但复杂度更高，实际中很少使用。

---

<a id="s03"></a>

## 03 · Saga 模式

```mermaid
graph LR
    subgraph 编排式 Choreography
        T1[创建订单] -->|事件| T2[扣减库存]
        T2 -->|事件| T3[扣减余额]
        T3 -->|失败事件| C3[补偿:退还余额]
        C3 -->|补偿事件| C2[补偿:恢复库存]
        C2 -->|补偿事件| C1[补偿:取消订单]
    end
```

```mermaid
graph TB
    subgraph 协调式 Orchestration
        O[Saga 协调器] --> T1[创建订单]
        O --> T2[扣减库存]
        O --> T3[扣减余额]
        T3 -->|失败| O
        O --> C2[补偿:恢复库存]
        O --> C1[补偿:取消订单]
    end
```

| 维度 | 编排式（Choreography） | 协调式（Orchestration） |
|------|----------------------|----------------------|
| 流程控制 | 各服务通过事件驱动 | 中心协调器统一编排 |
| 耦合度 | 低，服务只关心事件 | 中，依赖协调器 |
| 可观测性 | 差，流程分散难追踪 | 好，集中管理 |
| 复杂度 | 简单场景适用 | 复杂流程更适合 |
| 单点风险 | 无 | 协调器需高可用 |

### Go 实现 Saga 协调器

```go
package saga

import (
	"context"
	"fmt"
	"log"
)

// Step 定义 Saga 中的一个步骤
type Step struct {
	Name       string                          // 步骤名称
	Action     func(ctx context.Context) error // 正向操作
	Compensate func(ctx context.Context) error // 补偿操作
}

// Saga 协调器
type Saga struct {
	steps []Step
}

// NewSaga 创建 Saga 实例
func NewSaga() *Saga {
	return &Saga{}
}

// AddStep 添加一个事务步骤
func (s *Saga) AddStep(step Step) {
	s.steps = append(s.steps, step)
}

// Execute 执行 Saga，失败时触发补偿
func (s *Saga) Execute(ctx context.Context) error {
	executed := make([]int, 0, len(s.steps))

	// 依次执行每个步骤
	for i, step := range s.steps {
		log.Printf("执行步骤 [%d] %s", i, step.Name)
		if err := step.Action(ctx); err != nil {
			log.Printf("步骤 [%d] %s 失败: %v，开始补偿", i, step.Name, err)
			// 逆序补偿已执行的步骤
			s.compensate(ctx, executed)
			return fmt.Errorf("saga 在步骤 %s 失败: %w", step.Name, err)
		}
		executed = append(executed, i)
	}
	log.Println("Saga 全部步骤执行成功")
	return nil
}

// compensate 逆序执行补偿操作
func (s *Saga) compensate(ctx context.Context, executed []int) {
	for i := len(executed) - 1; i >= 0; i-- {
		step := s.steps[executed[i]]
		log.Printf("补偿步骤 [%d] %s", executed[i], step.Name)
		if err := step.Compensate(ctx); err != nil {
			// 补偿失败需要记录日志并人工介入
			log.Printf("补偿步骤 %s 失败: %v，需人工介入", step.Name, err)
		}
	}
}
```

---

<a id="s04"></a>

## 04 · TCC 模式（Try-Confirm-Cancel）

```mermaid
sequenceDiagram
    participant App as 业务应用
    participant SvcA as 服务A
    participant SvcB as 服务B

    App->>SvcA: Try（冻结库存）
    App->>SvcB: Try（冻结余额）
    SvcA-->>App: Try 成功
    SvcB-->>App: Try 成功
    App->>SvcA: Confirm（扣减库存）
    App->>SvcB: Confirm（扣减余额）
    Note over App: 若 Try 阶段有失败
    App->>SvcA: Cancel（解冻库存）
    App->>SvcB: Cancel（解冻余额）
```

| 阶段 | 说明 | 数据库操作示例 |
|------|------|-------------|
| Try | 检查并预留资源 | UPDATE stock SET frozen = frozen + 10 WHERE available >= 10 |
| Confirm | 确认提交，使用预留资源 | UPDATE stock SET available = available - 10, frozen = frozen - 10 |
| Cancel | 取消，释放预留资源 | UPDATE stock SET frozen = frozen - 10 |

> **TCC vs Saga**：TCC 在 Try 阶段就锁定资源，隔离性更好但侵入性强，每个服务需实现三个接口。Saga 无资源预留，实现简单但可能出现脏读。

---

<a id="s05"></a>

## 05 · Outbox 模式（事务发件箱）

```mermaid
graph LR
    App[业务服务] -->|1.同一事务| DB[(数据库)]
    DB -->|业务表 + outbox 表| DB
    Poller[轮询/CDC] -->|2.读取 outbox| DB
    Poller -->|3.发送消息| MQ[消息队列]
    MQ -->|4.消费| Consumer[下游服务]
```

### Go 实现 Outbox 模式

```go
package outbox

import (
	"context"
	"database/sql"
	"encoding/json"
	"time"
)

// OutboxMessage 发件箱消息
type OutboxMessage struct {
	ID        int64           `json:"id"`
	Topic     string          `json:"topic"`      // 消息主题
	Payload   json.RawMessage `json:"payload"`     // 消息内容
	CreatedAt time.Time       `json:"created_at"`
	Sent      bool            `json:"sent"`        // 是否已发送
}

// CreateOrderWithOutbox 在同一个事务中写入业务数据和发件箱消息
func CreateOrderWithOutbox(ctx context.Context, db *sql.DB, orderID string, amount float64) error {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()

	// 步骤1：插入订单数据
	_, err = tx.ExecContext(ctx,
		"INSERT INTO orders (id, amount, status) VALUES ($1, $2, 'created')",
		orderID, amount,
	)
	if err != nil {
		return err
	}

	// 步骤2：在同一事务中插入 outbox 消息
	payload, _ := json.Marshal(map[string]interface{}{
		"order_id": orderID,
		"amount":   amount,
		"event":    "order_created",
	})
	_, err = tx.ExecContext(ctx,
		"INSERT INTO outbox (topic, payload, created_at, sent) VALUES ($1, $2, $3, false)",
		"order-events", payload, time.Now(),
	)
	if err != nil {
		return err
	}

	// 事务提交保证业务数据和消息的原子性
	return tx.Commit()
}

// PollAndPublish 轮询发件箱并发送消息
func PollAndPublish(ctx context.Context, db *sql.DB, publish func(topic string, payload []byte) error) error {
	rows, err := db.QueryContext(ctx,
		"SELECT id, topic, payload FROM outbox WHERE sent = false ORDER BY id LIMIT 100",
	)
	if err != nil {
		return err
	}
	defer rows.Close()

	for rows.Next() {
		var msg OutboxMessage
		if err := rows.Scan(&msg.ID, &msg.Topic, &msg.Payload); err != nil {
			return err
		}
		// 发送消息到消息队列
		if err := publish(msg.Topic, msg.Payload); err != nil {
			continue // 发送失败则跳过，下次重试
		}
		// 标记已发送
		db.ExecContext(ctx, "UPDATE outbox SET sent = true WHERE id = $1", msg.ID)
	}
	return nil
}
```

---

<a id="s06"></a>

## 06 · 幂等性设计

| 方案 | 实现方式 | 适用场景 |
|------|---------|---------|
| 唯一请求 ID | 客户端生成 UUID，服务端去重表检查 | 通用 |
| 数据库唯一约束 | UNIQUE INDEX 防止重复插入 | 创建类操作 |
| 乐观锁 | WHERE version = N，UPDATE 时检查版本号 | 更新类操作 |
| 状态机 | 只允许合法的状态转换 | 订单状态变更 |
| Token 机制 | 先获取 Token，操作时带上并校验 | 防重复提交 |

```go
// 基于 Redis 的幂等性检查
func CheckIdempotency(ctx context.Context, rdb *redis.Client, requestID string) (bool, error) {
	// SETNX 设置唯一请求 ID，TTL 24 小时
	ok, err := rdb.SetNX(ctx, "idempotent:"+requestID, "1", 24*time.Hour).Result()
	if err != nil {
		return false, err
	}
	// ok=true 表示首次请求，ok=false 表示重复请求
	return ok, nil
}
```

---

<a id="s07"></a>

## 07 · 分布式锁

```mermaid
graph LR
    subgraph Redis 分布式锁
        C1[客户端1] -->|SET key NX EX| R[Redis]
        C2[客户端2] -->|SET key NX EX 失败| R
    end
    subgraph etcd 分布式锁
        C3[客户端3] -->|创建租约+事务写入| E[etcd]
        C4[客户端4] -->|Revision 排队等待| E
    end
```

| 方案 | 实现 | 优点 | 缺点 |
|------|------|------|------|
| Redis | SET key NX EX + Lua 释放 | 性能高 | 非强一致（RedLock 改善） |
| etcd | Lease + Txn + Revision 排序 | 强一致，可重入 | 性能低于 Redis |
| ZooKeeper | 临时有序节点 | 强一致 | 运维复杂 |

### Go 实现 Redis 分布式锁

```go
package lock

import (
	"context"
	"time"

	"github.com/go-redis/redis/v8"
	"github.com/google/uuid"
)

// RedisLock Redis 分布式锁
type RedisLock struct {
	client *redis.Client
	key    string
	value  string        // 唯一标识，防止误删
	ttl    time.Duration
}

// NewRedisLock 创建锁实例
func NewRedisLock(client *redis.Client, key string, ttl time.Duration) *RedisLock {
	return &RedisLock{
		client: client,
		key:    "lock:" + key,
		value:  uuid.New().String(), // 每次加锁生成唯一 ID
		ttl:    ttl,
	}
}

// Lock 尝试获取锁
func (l *RedisLock) Lock(ctx context.Context) (bool, error) {
	return l.client.SetNX(ctx, l.key, l.value, l.ttl).Result()
}

// Unlock 释放锁（Lua 脚本保证原子性：只能释放自己的锁）
func (l *RedisLock) Unlock(ctx context.Context) error {
	script := `
		if redis.call("GET", KEYS[1]) == ARGV[1] then
			return redis.call("DEL", KEYS[1])
		else
			return 0
		end
	`
	_, err := l.client.Eval(ctx, script, []string{l.key}, l.value).Result()
	return err
}
```

---

<a id="s08"></a>

## 08 · 各模式对比总结

| 模式 | 一致性 | 性能 | 侵入性 | 复杂度 | 适用场景 |
|------|--------|------|--------|--------|---------|
| 2PC | 强一致 | 低 | 低 | 低 | 数据库层面跨库事务 |
| TCC | 强一致 | 中 | 高 | 高 | 资金、库存等强一致场景 |
| Saga | 最终一致 | 高 | 中 | 中 | 长事务、跨多服务流程 |
| Outbox | 最终一致 | 高 | 低 | 中 | 事件驱动、消息可靠投递 |
| 本地消息表 | 最终一致 | 高 | 低 | 低 | 简单的跨服务通知 |

---

[← 上一篇 · Go 微服务通信与服务发现](Day22-微服务通信与服务发现.md) · [本单元目录](../../CATALOG.md#unit-18) · [下一篇 · Go 限流、熔断与降级 →](Day24-Go限流熔断降级.md)
