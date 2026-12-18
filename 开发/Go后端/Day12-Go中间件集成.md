# Go 与消息队列、缓存集成

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [17 Go 服务开发与部署](../../CATALOG.md#unit-17) · 第 05 课

> **学习目标**　消息重复投递时，消费端应如何保护业务状态？

<details>
<summary>本篇目录 · 8 节</summary>

- [01 · 消息队列核心概念](#s01)
- [02 · Kafka 在 Go 中的集成（sarama）](#s02)
- [03 · Consumer Group Rebalance 机制](#s03)
- [04 · 消息投递语义对比](#s04)
- [05 · Redis Pub/Sub vs Streams](#s05)
- [06 · 消息重试与死信队列模式](#s06)
- [07 · 事件驱动架构模式](#s07)
- [08 · 中间件选型对比](#s08)

</details>

> 在现代微服务架构中，消息队列和缓存中间件是实现 **异步解耦、流量削峰、事件驱动** 的核心基础设施。本篇覆盖 Kafka、Redis、RabbitMQ 在 Go 中的集成方式，重点讲解消费语义、幂等设计与死信队列模式。
> **延伸阅读**　[Go 数据库连接池与事务](Day11-Go数据库操作.md) | [Go 分布式事务与一致性](Day23-分布式事务与一致性.md) | [Go 缓存设计与并发回源](Day25-Go缓存设计.md) | [Go 微服务通信与服务发现](Day22-微服务通信与服务发现.md)

---

<a id="s01"></a>

## 01 · 消息队列核心概念

```mermaid
graph LR
    P[Producer 生产者] -->|发送消息| T[Topic 主题]
    T --> PA1[Partition 0]
    T --> PA2[Partition 1]
    T --> PA3[Partition 2]
    PA1 --> C1[Consumer A<br/>Group-1]
    PA2 --> C2[Consumer B<br/>Group-1]
    PA3 --> C3[Consumer C<br/>Group-1]
    PA1 -.-> C4[Consumer D<br/>Group-2]
    PA2 -.-> C4
    PA3 -.-> C4
```

| 概念 | 说明 | Kafka 对应 |
|------|------|-----------|
| Producer | 消息生产者，负责将消息发送到指定 Topic | `sarama.SyncProducer` |
| Consumer | 消息消费者，从 Topic 拉取消息进行处理 | `sarama.ConsumerGroup` |
| Topic | 消息的逻辑分类，类似数据库中的表 | `topic` 配置 |
| Partition | Topic 的物理分片，保证分区内有序 | `partition` |
| Offset | 消费者在分区中的消费位置 | `offset` |
| Consumer Group | 一组消费者共同消费一个 Topic，实现负载均衡 | `group.id` |

---

<a id="s02"></a>

## 02 · Kafka 在 Go 中的集成（sarama）

### 生产者示例

```go
package kafka

import (
	"log"
	"github.com/IBM/sarama"
)

// NewSyncProducer 创建同步生产者，确保消息发送成功后才返回
func NewSyncProducer(brokers []string) sarama.SyncProducer {
	config := sarama.NewConfig()
	// 要求所有 ISR 副本确认写入，保证消息不丢
	config.Producer.RequiredAcks = sarama.WaitForAll
	// 开启幂等生产者，防止网络重试导致消息重复
	config.Producer.Idempotent = true
	config.Producer.Return.Successes = true
	config.Net.MaxOpenRequests = 1 // 幂等模式要求

	producer, err := sarama.NewSyncProducer(brokers, config)
	if err != nil {
		log.Fatalf("创建 Kafka 生产者失败: %v", err)
	}
	return producer
}

// SendMessage 发送消息到指定 Topic，返回分区和偏移量
func SendMessage(producer sarama.SyncProducer, topic, key, value string) (int32, int64, error) {
	msg := &sarama.ProducerMessage{
		Topic: topic,
		Key:   sarama.StringEncoder(key),   // 相同 key 路由到相同分区，保证顺序
		Value: sarama.StringEncoder(value),
	}
	partition, offset, err := producer.SendMessage(msg)
	if err != nil {
		log.Printf("发送消息失败: %v", err)
		return 0, 0, err
	}
	log.Printf("消息发送成功: partition=%d, offset=%d", partition, offset)
	return partition, offset, nil
}
```

### 消费者组示例

```go
package kafka

import (
	"context"
	"log"
	"github.com/IBM/sarama"
)

// ConsumerHandler 实现 sarama.ConsumerGroupHandler 接口
type ConsumerHandler struct{}

// Setup 在 rebalance 开始时调用，可用于初始化资源
func (h *ConsumerHandler) Setup(sarama.ConsumerGroupSession) error {
	log.Println("消费者组 rebalance: Setup 阶段")
	return nil
}

// Cleanup 在 rebalance 结束时调用，可用于清理资源
func (h *ConsumerHandler) Cleanup(sarama.ConsumerGroupSession) error {
	log.Println("消费者组 rebalance: Cleanup 阶段")
	return nil
}

// ConsumeClaim 核心消费逻辑：逐条处理消息并手动提交 offset
func (h *ConsumerHandler) ConsumeClaim(session sarama.ConsumerGroupSession, claim sarama.ConsumerGroupClaim) error {
	for msg := range claim.Messages() {
		log.Printf("收到消息: topic=%s, partition=%d, offset=%d, value=%s",
			msg.Topic, msg.Partition, msg.Offset, string(msg.Value))

		// 业务处理逻辑（需保证幂等）
		if err := processMessage(msg); err != nil {
			log.Printf("处理消息失败，进入重试队列: %v", err)
			sendToRetryTopic(msg) // 失败消息发送到重试 Topic
			continue
		}

		// 处理成功后手动标记 offset，防止消息丢失
		session.MarkMessage(msg, "")
	}
	return nil
}

// StartConsumerGroup 启动消费者组
func StartConsumerGroup(brokers []string, groupID string, topics []string) {
	config := sarama.NewConfig()
	config.Consumer.Group.Rebalance.GroupStrategies = []sarama.BalanceStrategy{
		sarama.NewBalanceStrategyRange(), // 范围分配策略
	}
	// 手动提交 offset，确保消息处理完成后才提交
	config.Consumer.Offsets.AutoCommit.Enable = false
	config.Consumer.Offsets.Initial = sarama.OffsetOldest

	group, err := sarama.NewConsumerGroup(brokers, groupID, config)
	if err != nil {
		log.Fatalf("创建消费者组失败: %v", err)
	}
	defer group.Close()

	handler := &ConsumerHandler{}
	ctx := context.Background()
	for {
		// Consume 会在 rebalance 时阻塞，循环确保持续消费
		if err := group.Consume(ctx, topics, handler); err != nil {
			log.Printf("消费异常: %v", err)
		}
	}
}
```

---

<a id="s03"></a>

## 03 · Consumer Group Rebalance 机制

```mermaid
sequenceDiagram
    participant C1 as Consumer-1
    participant C2 as Consumer-2
    participant GC as GroupCoordinator
    participant C3 as Consumer-3(新加入)

    C1->>GC: Heartbeat
    C2->>GC: Heartbeat
    C3->>GC: JoinGroup 请求
    GC->>C1: Rebalance 触发 (Revoke Partitions)
    GC->>C2: Rebalance 触发 (Revoke Partitions)
    Note over C1,C2: 暂停消费，提交当前 offset
    GC->>GC: 重新分配分区
    GC->>C1: 分配 Partition 0
    GC->>C2: 分配 Partition 1
    GC->>C3: 分配 Partition 2
    Note over C1,C3: 恢复消费
```

| 触发条件 | 说明 |
|---------|------|
| 新消费者加入 | 新实例 JoinGroup，触发重新分配 |
| 消费者退出/崩溃 | 心跳超时，Coordinator 踢出 |
| Topic 分区数变化 | 增加分区后触发 rebalance |
| 消费者处理超时 | `max.poll.interval.ms` 超时 |

**避免频繁 Rebalance 的策略：**
- 合理设置 `session.timeout.ms`（默认 10s）和 `heartbeat.interval.ms`（默认 3s）
- 增大 `max.poll.interval.ms` 以适应长时间处理
- 使用 CooperativeStickyAssignor 减少分区迁移

---

<a id="s04"></a>

## 04 · 消息投递语义对比

| 语义 | 说明 | 实现方式 | 适用场景 |
|------|------|---------|---------|
| At-Most-Once | 最多一次，可能丢消息 | 先提交 offset 再处理 | 日志采集等容忍丢失 |
| At-Least-Once | 至少一次，可能重复 | 先处理再提交 offset | 大多数业务场景 |
| Exactly-Once | 精确一次 | 事务性生产 + 幂等消费 | 金融、支付 |

```go
// 幂等消费示例：利用 Redis 去重
func processWithIdempotency(msg *sarama.ConsumerMessage) error {
	// 用消息的唯一标识作为幂等键
	idempotencyKey := fmt.Sprintf("msg:%s:%d:%d", msg.Topic, msg.Partition, msg.Offset)

	// SETNX：只有 key 不存在时才设置，返回 true 表示首次处理
	ok, err := redisClient.SetNX(ctx, idempotencyKey, "1", 24*time.Hour).Result()
	if err != nil {
		return fmt.Errorf("Redis 幂等检查失败: %w", err)
	}
	if !ok {
		log.Printf("消息已处理过，跳过: %s", idempotencyKey)
		return nil // 重复消息，直接跳过
	}

	// 执行实际业务逻辑
	if err := doBusiness(msg); err != nil {
		// 业务失败时删除幂等键，允许重试
		redisClient.Del(ctx, idempotencyKey)
		return err
	}
	return nil
}
```

---

<a id="s05"></a>

## 05 · Redis Pub/Sub vs Streams

```mermaid
graph TB
    subgraph "Pub/Sub（发布订阅）"
        PUB[Publisher] -->|PUBLISH channel msg| CH[Channel]
        CH -->|实时推送| SUB1[Subscriber 1]
        CH -->|实时推送| SUB2[Subscriber 2]
        style CH fill:#f9f,stroke:#333
    end

    subgraph "Streams（持久化流）"
        XADD[Producer] -->|XADD stream msg| ST[Stream]
        ST -->|XREADGROUP| CG1[Consumer Group A]
        ST -->|XREADGROUP| CG2[Consumer Group B]
        CG1 --> CC1[Consumer 1]
        CG1 --> CC2[Consumer 2]
        style ST fill:#9ff,stroke:#333
    end
```

| 特性 | Pub/Sub | Streams |
|------|---------|---------|
| 消息持久化 | 否，离线消息丢失 | 是，消息持久化在 Stream 中 |
| 消费者组 | 不支持 | 支持，类似 Kafka |
| 消息确认 | 无 ACK 机制 | XACK 确认机制 |
| 历史消息 | 不可回溯 | 可按 ID/时间回溯 |
| 适用场景 | 实时通知、聊天 | 任务队列、事件流 |

```go
// Redis Streams 消费者组示例
func consumeStream(rdb *redis.Client, stream, group, consumer string) {
	// 创建消费者组（如果不存在）
	rdb.XGroupCreateMkStream(ctx, stream, group, "0")

	for {
		// 从消费者组读取消息，">" 表示读取未分配的新消息
		results, err := rdb.XReadGroup(ctx, &redis.XReadGroupArgs{
			Group:    group,
			Consumer: consumer,
			Streams:  []string{stream, ">"},
			Count:    10,
			Block:    5 * time.Second,
		}).Result()
		if err != nil {
			continue
		}

		for _, msg := range results[0].Messages {
			// 处理消息
			log.Printf("Stream 消息: ID=%s, Values=%v", msg.ID, msg.Values)

			// 处理成功后确认消息
			rdb.XAck(ctx, stream, group, msg.ID)
		}
	}
}
```

---

<a id="s06"></a>

## 06 · 消息重试与死信队列模式

```mermaid
graph LR
    MQ[主 Topic<br/>order.created] -->|消费失败| R1[重试 Topic 1<br/>延迟 1s]
    R1 -->|再次失败| R2[重试 Topic 2<br/>延迟 10s]
    R2 -->|再次失败| R3[重试 Topic 3<br/>延迟 60s]
    R3 -->|最终失败| DLQ[死信队列 DLQ<br/>人工介入]
    DLQ -->|人工排查后| MQ
```

```go
// 重试与死信队列的实现
const maxRetries = 3

// RetryableConsumer 带重试逻辑的消费者
type RetryableConsumer struct {
	producer sarama.SyncProducer
	retryDelays []time.Duration
}

func NewRetryableConsumer(producer sarama.SyncProducer) *RetryableConsumer {
	return &RetryableConsumer{
		producer: producer,
		retryDelays: []time.Duration{
			1 * time.Second,   // 第一次重试延迟 1 秒
			10 * time.Second,  // 第二次重试延迟 10 秒
			60 * time.Second,  // 第三次重试延迟 60 秒
		},
	}
}

// HandleMessage 处理消息，失败时进入重试或死信队列
func (rc *RetryableConsumer) HandleMessage(msg *sarama.ConsumerMessage) error {
	// 从消息 Header 中获取重试次数
	retryCount := getRetryCount(msg)

	err := doBusiness(msg)
	if err == nil {
		return nil
	}

	if retryCount >= maxRetries {
		// 超过最大重试次数，发送到死信队列
		log.Printf("消息进入死信队列: offset=%d, error=%v", msg.Offset, err)
		return rc.sendToDLQ(msg, err)
	}

	// 发送到重试 Topic，携带重试次数和延迟信息
	retryMsg := &sarama.ProducerMessage{
		Topic: fmt.Sprintf("%s.retry.%d", msg.Topic, retryCount+1),
		Key:   sarama.ByteEncoder(msg.Key),
		Value: sarama.ByteEncoder(msg.Value),
		Headers: []sarama.RecordHeader{
			{Key: []byte("retry-count"), Value: []byte(fmt.Sprintf("%d", retryCount+1))},
			{Key: []byte("original-topic"), Value: []byte(msg.Topic)},
		},
	}
	_, _, sendErr := rc.producer.SendMessage(retryMsg)
	return sendErr
}
```

---

<a id="s07"></a>

## 07 · 事件驱动架构模式

```mermaid
graph TB
    SVC1[订单服务] -->|OrderCreated 事件| EB[Event Bus / Kafka]
    EB --> SVC2[库存服务<br/>扣减库存]
    EB --> SVC3[支付服务<br/>创建支付单]
    EB --> SVC4[通知服务<br/>发送确认邮件]
    EB --> SVC5[数据分析服务<br/>更新报表]

    style EB fill:#ff9,stroke:#333
```

```go
// 事件定义：使用结构体统一事件格式
type Event struct {
	ID        string          `json:"id"`         // 事件唯一 ID（UUID）
	Type      string          `json:"type"`       // 事件类型：order.created
	Source    string          `json:"source"`     // 来源服务
	Timestamp time.Time       `json:"timestamp"`  // 事件时间
	Data      json.RawMessage `json:"data"`       // 事件载荷
}

// EventPublisher 事件发布器
type EventPublisher struct {
	producer sarama.SyncProducer
}

// Publish 发布事件到 Kafka
func (ep *EventPublisher) Publish(ctx context.Context, event Event) error {
	event.ID = uuid.New().String()
	event.Timestamp = time.Now()

	payload, err := json.Marshal(event)
	if err != nil {
		return fmt.Errorf("序列化事件失败: %w", err)
	}

	msg := &sarama.ProducerMessage{
		Topic: event.Type,                      // 事件类型作为 Topic
		Key:   sarama.StringEncoder(event.ID),  // 事件 ID 作为 Key
		Value: sarama.ByteEncoder(payload),
	}

	_, _, err = ep.producer.SendMessage(msg)
	return err
}
```

---

<a id="s08"></a>

## 08 · 中间件选型对比

| 维度 | Kafka | RabbitMQ | Redis Streams |
|------|-------|----------|---------------|
| 吞吐量 | 极高（百万级/秒） | 中等（万级/秒） | 高（十万级/秒） |
| 消息持久化 | 磁盘持久化 | 可选持久化 | RDB/AOF |
| 消息顺序 | 分区内有序 | 队列内有序 | Stream 内有序 |
| 消费模式 | Pull 拉取 | Push 推送 | Pull 拉取 |
| 消息回溯 | 支持按 offset | 不支持 | 支持按 ID |
| 运维复杂度 | 高（依赖 ZK/KRaft） | 中 | 低 |
| 适用场景 | 大数据流、日志、事件溯源 | 业务消息、RPC | 轻量级队列、缓存旁路 |

---

[← 上一篇 · Go 数据库连接池与事务](Day11-Go数据库操作.md) · [本单元目录](../../CATALOG.md#unit-17) · [下一篇 · Go 项目分层与工程化 →](Day13-Go项目结构与工程化.md)
