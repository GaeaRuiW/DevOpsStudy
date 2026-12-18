# Kafka 可靠投递与积压处理

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [13 数据库与中间件](../../CATALOG.md#unit-13) · 第 10 课

> **学习目标**　从生产、存储和消费三端排查消息丢失或积压。

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 全景：Kafka 生产问题全景图](#s01)
- [02 · 消息丢失三环节排查](#s02)
- [03 · Exactly-Once 语义](#s03)
- [04 · 消息顺序性](#s04)
- [05 · 消费积压处理](#s05)
- [06 · 性能调优](#s06)
- [07 · MQ 选型对比](#s07)
- [08 · Kafka Connect 与 Streams 简介](#s08)
- [09 · 知识地图](#s09)

</details>

> **延伸阅读**　消息不丢失依赖 acks + ISR 机制，参见 [Kafka 分区、副本与消费组](Day09-架构与核心机制.md)。消费幂等是端到端 Exactly-Once 的关键，关联 [幂等性](../分布式系统/幂等性.md)。消费积压降级方案关联 [熔断与降级](../分布式系统/熔断与降级.md)。日志管道场景关联 [分布式追踪与日志架构](../分布式系统/分布式追踪与日志架构.md)。秒杀削峰参见 [百万并发秒杀系统](../../DevOps/系统设计/百万并发秒杀系统.md)。消息事务关联 [CAP与BASE](../分布式系统/CAP与BASE.md)。

---

<a id="s01"></a>

## 01 · 全景：Kafka 生产问题全景图

```mermaid
graph TB
    subgraph LOSS ["消息丢失"]
        L1["Producer acks 不足"] & L2["Broker 副本不足"] & L3["Consumer 自动提交"]
    end
    subgraph DUP ["重复消费"]
        D1["Producer 重试重复"] & D2["Rebalance 重复消费"]
    end
    subgraph LAG ["消费积压"]
        G1["消费慢于生产"] & G2["消费端异常阻塞"]
    end
    subgraph ORDER ["顺序性"]
        O1["多分区无全局序"] & O2["重试乱序"] & O3["多线程消费乱序"]
    end
    subgraph SELECT ["MQ 选型"]
        S1["Kafka vs RabbitMQ vs RocketMQ vs Pulsar"]
    end
    style LOSS fill:#fadbd8,stroke:#e74c3c
    style DUP fill:#fdebd0,stroke:#e67e22
    style LAG fill:#d6eaf8,stroke:#2980b9
    style ORDER fill:#d5f5e3,stroke:#27ae60
    style SELECT fill:#fdebd0,stroke:#e67e22
```

| 问题类型 | 严重程度 | 复习优先级 | 章节 |
|---------|---------|---------|------|
| **消息丢失** | ⭐⭐⭐⭐⭐ 致命 | ✅ 重点 | 一 |
| **Exactly-Once** | ⭐⭐⭐⭐ 高 | ✅ 重点 | 二 |
| **消息顺序性** | ⭐⭐⭐⭐ 高 | ✅ 高频 | 三 |
| **消费积压** | ⭐⭐⭐⭐ 高 | ✅ 高频 | 四 |
| **性能调优** | ⭐⭐⭐ 中 | ⚠️ 中频 | 五 |
| **MQ 选型** | ⭐⭐⭐ 中 | ✅ 高频 | 六 |

---

<a id="s02"></a>

## 02 · 消息丢失三环节排查

消息从 Producer → Broker → Consumer，**每个环节都可能丢失**。

```mermaid
graph LR
    subgraph P ["Producer 端"]
        style P fill:#fadbd8,stroke:#e74c3c
        P1["acks=0/1<br/>Leader 宕机"] & P2["网络超时<br/>未重试"]
    end
    subgraph B ["Broker 端"]
        style B fill:#fdebd0,stroke:#e67e22
        B1["min.insync.replicas=1<br/>副本不足"] & B2["unclean=true<br/>OSR 上位"]
    end
    subgraph C ["Consumer 端"]
        style C fill:#d6eaf8,stroke:#2980b9
        C1["自动提交 offset<br/>消费失败被跳过"]
    end
    P -- "发送" --> B -- "拉取" --> C
```

### Producer 端丢失

| 场景 | 原因 | 解决方案 |
|------|------|---------|
| **acks=0** | 发送后不等确认 | ❌ 生产禁用 |
| **acks=1 + Leader 宕机** | Follower 未同步 | `acks=all` |
| **网络超时不重试** | 连接断开 | `retries=MAX_VALUE` |
| **缓冲区满丢弃** | `buffer.memory` 耗尽 | 增大缓冲 + 回调检查 |

```java
// ✅ 不丢消息的 Producer 配置 + 回调确认
Properties props = new Properties();
props.put("bootstrap.servers", "kafka1:9092,kafka2:9092,kafka3:9092");
props.put("acks", "all");                           // 所有 ISR 副本确认
props.put("retries", Integer.MAX_VALUE);             // 无限重试
props.put("enable.idempotence", true);               // 幂等去重
props.put("max.in.flight.requests.per.connection", 5);

// ✅ 回调确认 —— 必须检查发送结果
producer.send(new ProducerRecord<>("order-topic", key, value), (metadata, ex) -> {
    if (ex != null) {
        log.error("发送失败: key={}", key, ex);
        compensationService.saveForRetry(key, value); // 本地补偿表
    }
});
```

### Broker 端丢失

| 场景 | 原因 | 解决方案 |
|------|------|---------|
| **min.insync.replicas=1** | 仅 Leader 一份 | `min.insync.replicas=2` |
| **unclean.leader.election=true** | OSR 副本当 Leader | `unclean=false` |
| **replication.factor=1** | 无副本 | `replication.factor=3` |

```properties
# ✅ Broker 端不丢消息配置
min.insync.replicas=2
unclean.leader.election.enable=false
default.replication.factor=3
```

> ⚠️ `acks=all` + `min.insync.replicas=1` 时，ISR 可能只剩 Leader，`acks=all` 退化为 `acks=1`。

### Consumer 端丢失

```java
// ✅ 手动提交 offset —— 消费成功后才提交
props.put("enable.auto.commit", "false");
props.put("isolation.level", "read_committed");

while (true) {
    ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
    for (ConsumerRecord<String, String> record : records) {
        try {
            orderService.process(record.value());  // 业务处理（必须幂等）
        } catch (Exception e) {
            deadLetterProducer.send(new ProducerRecord<>("order-DLQ", record.key(), record.value()));
        }
    }
    consumer.commitSync();  // ✅ 全部处理完再提交
}
```

### 不丢消息完整配置清单

| 组件 | 参数 | 值 | 说明 |
|------|-----|----|------|
| **Producer** | `acks` | `all` | 所有 ISR 确认 |
| **Producer** | `retries` | `MAX_VALUE` | 无限重试 |
| **Producer** | `enable.idempotence` | `true` | 幂等去重 |
| **Broker** | `min.insync.replicas` | `2` | 最少 2 个 ISR |
| **Broker** | `unclean.leader.election.enable` | `false` | 禁止 OSR 上位 |
| **Broker** | `replication.factor` | `3` | 三副本 |
| **Consumer** | `enable.auto.commit` | `false` | 手动提交 |
| **Consumer** | `isolation.level` | `read_committed` | 读已提交 |

---

<a id="s03"></a>

## 03 · Exactly-Once 语义

### 三种消息语义对比

| 语义 | 含义 | 丢消息 | 重复消费 | 实现难度 |
|------|------|--------|---------|---------|
| **At-Most-Once** | 最多一次 | ✅ 可能丢 | ❌ 不重复 | ⭐ 简单 |
| **At-Least-Once** | 至少一次 | ❌ 不丢 | ✅ 可能重复 | ⭐⭐ 中等 |
| **Exactly-Once** | 精确一次 | ❌ 不丢 | ❌ 不重复 | ⭐⭐⭐⭐ 最难 |

### Producer 幂等性（enable.idempotence=true）

```mermaid
graph LR
    subgraph PRODUCER ["Producer"]
        style PRODUCER fill:#d5f5e3,stroke:#27ae60
        PP["PID=1<br/>Seq: 0,1,2,3..."]
    end
    subgraph BROKER ["Broker Partition 0"]
        style BROKER fill:#d6eaf8,stroke:#2980b9
        CACHE["去重缓存<br/>{PID=1, Part=0} → lastSeq=2"]
        LOG["msg(seq=0) msg(seq=1) msg(seq=2)"]
    end
    PP -- "send(seq=2) 重试" --> CACHE
    CACHE -- "seq ≤ lastSeq → 丢弃重复" --> LOG
```

| 特性 | 说明 |
|------|------|
| **原理** | 每个 Producer 分配唯一 PID，消息携带递增 Sequence Number |
| **去重范围** | ✅ 单分区内去重，❌ 不支持跨分区 |
| **重启后** | ❌ PID 变化无法去重（需事务升级） |
| **性能** | 极低开销，Broker 内存缓存最近 5 个 Seq |

### Kafka 事务（Transactional API）

事务支持**跨分区原子写入** + **Consumer 端只读已提交消息**。

```java
// ✅ Kafka 事务 —— 跨分区原子写入
props.put("transactional.id", "order-tx-001");  // 重启后可恢复
props.put("enable.idempotence", true);

KafkaProducer<String, String> producer = new KafkaProducer<>(props);
producer.initTransactions();

try {
    producer.beginTransaction();
    producer.send(new ProducerRecord<>("order-topic", orderId, orderJson));
    producer.send(new ProducerRecord<>("inventory-topic", skuId, inventoryJson));
    // Consume-Transform-Produce：同时提交 Consumer offset
    producer.sendOffsetsToTransaction(offsets, consumerGroupId);
    producer.commitTransaction();
} catch (Exception e) {
    producer.abortTransaction();
}
```

| 对比维度 | **幂等 Producer** | **Kafka 事务** |
|---------|-----------------|---------------|
| 去重范围 | ✅ 单分区 | ✅ 跨分区 |
| 原子性 | ❌ 单条消息 | ✅ 多条原子提交/回滚 |
| Consumer 隔离 | ❌ 无 | ✅ `read_committed` |
| 重启恢复 | ❌ PID 变化 | ✅ `transactional.id` 恢复 |
| 性能开销 | ⭐ 极低 | ⭐⭐⭐ 事务协调开销 |
| 适用场景 | 简单去重 | Consume-Transform-Produce |

### 端到端 Exactly-Once 三件套

```
端到端 Exactly-Once = 幂等 Producer + 事务 API + Consumer 幂等消费
                       (Producer 去重)   (原子提交)    (业务层去重)
```

> ⚠️ Kafka 内部 Exactly-Once 只保证 **Kafka 链路内**不丢不重。Consumer 到外部系统仍需**业务层幂等**——数据库唯一索引 / Redis SETNX。参见 [幂等性](../分布式系统/幂等性.md)。

---

<a id="s04"></a>

## 04 · 消息顺序性

### 顺序性保证三层次

| 层次 | 方案 | 优点 | 缺点 |
|------|------|------|------|
| **全局有序** | 单分区 Topic | ✅ 严格全局序 | ❌ 吞吐受限 |
| **分区有序** | 按 Key 分区 | ✅ 相同 Key 有序 + 并行 | ⚠️ 热 Key 倾斜 |
| **最终有序** | 消费端排序 | ✅ 最灵活 | ⚠️ 实现复杂 |

```java
// ✅ 按 Key 分区 —— 同一订单所有事件发到同一分区
producer.send(new ProducerRecord<>("order-events", orderId, eventJson));
// hash(orderId) % partitionCount → 固定分区
```

### Producer 端乱序与解决

`max.in.flight.requests.per.connection > 1` + `retries` 时可能乱序：

```
请求1(seq=0) → 成功 | 请求2(seq=1) → 超时 | 请求3(seq=2) → 成功
请求2 重试 → 成功 → Broker 写入顺序: 0, 2, 1 ← 乱序！
```

| 方案 | 配置 | 代价 |
|------|------|------|
| **A** | `max.in.flight=1` | ❌ 吞吐大幅下降 |
| **B（推荐）** | `enable.idempotence=true` | ✅ max.in.flight ≤ 5 自动重排序 |

### Consumer 端乱序：多线程按 Key 分桶

```mermaid
graph LR
    subgraph CONSUMER ["Consumer 拉取"]
        style CONSUMER fill:#d5f5e3,stroke:#27ae60
        POLL["poll()"]
    end
    subgraph DISPATCH ["分发层"]
        style DISPATCH fill:#fdebd0,stroke:#e67e22
        HASH["hash(key) % N"]
    end
    subgraph WORKERS ["Worker 线程池"]
        style WORKERS fill:#d6eaf8,stroke:#2980b9
        W0["Queue 0"] & W1["Queue 1"] & W2["Queue 2"]
    end
    POLL --> HASH --> W0 & W1 & W2
```

```java
// ✅ 按 Key 分桶 → 同一 Key 进入同一队列 → 队列内有序
int workerCount = 16;
BlockingQueue<ConsumerRecord>[] queues = new LinkedBlockingQueue[workerCount];
for (int i = 0; i < workerCount; i++) {
    queues[i] = new LinkedBlockingQueue<>(1000);
    new Thread(new WorkerRunnable(queues[i])).start();
}
while (true) {
    for (ConsumerRecord<String, String> r : consumer.poll(Duration.ofMillis(500))) {
        queues[Math.abs(r.key().hashCode()) % workerCount].put(r);
    }
}
```

---

<a id="s05"></a>

## 05 · 消费积压处理

### 积压监控

```bash
# 查看 Consumer Lag
kafka-consumer-groups.sh --bootstrap-server kafka:9092 \
    --group order-group --describe
# TOPIC        PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
# order-topic  0          1000000         1500000         500000  ← 积压 50 万
```

| 告警阈值 | LAG 值 | 动作 |
|---------|--------|------|
| ✅ 正常 | < 1,000 | 无需处理 |
| ⚠️ 预警 | 1K ~ 10 万 | 关注消费速度 |
| ❌ 告警 | 10 万 ~ 100 万 | 紧急扩容 |
| 🔥 严重 | > 100 万 | 启动应急预案 |

### 紧急处理 SOP

```mermaid
graph TD
    START["发现积压"] --> CHECK{"根因？"}
    CHECK -- "消费异常" --> FIX["修 Bug / 重启"]
    CHECK -- "能力不足" --> SCALE["扩消费者<br/>（≤ 分区数）"]
    CHECK -- "分区不足" --> EXPAND["新建临时 Topic<br/>30 分区"]
    FIX & SCALE --> MONITOR["监控 LAG↓"]
    EXPAND --> FORWARD["转发到新 Topic"] --> MULTI["30 消费者并行"] --> MONITOR
    MONITOR -- "LAG=0" --> RESTORE["恢复原架构"]
    style START fill:#fadbd8,stroke:#e74c3c
    style FIX fill:#d5f5e3,stroke:#27ae60
    style SCALE fill:#d5f5e3,stroke:#27ae60
    style EXPAND fill:#fdebd0,stroke:#e67e22
    style RESTORE fill:#d6eaf8,stroke:#2980b9
```

### 消费端优化（长期）

```java
// ✅ 批量写入：攒 500 条再 batchInsert
List<Order> batch = new ArrayList<>(500);
for (ConsumerRecord<String, String> r : records) {
    batch.add(JSON.parseObject(r.value(), Order.class));
    if (batch.size() >= 500) { orderMapper.batchInsert(batch); batch.clear(); }
}
// ✅ 异步化非核心逻辑
CompletableFuture.runAsync(() -> notificationService.sendEmail(order), asyncExecutor);
```

### 根因分析矩阵

| 根因 | 表现 | 解决方案 |
|------|------|---------|
| **消费能力不足** | LAG 持续缓慢增长 | 扩消费者 + 优化逻辑 |
| **生产突增** | LAG 突然飙升 | 临时扩容 + 限流上游 |
| **消费异常** | LAG 不变或激增 | 修复 Bug + 重启 |
| **Rebalance** | LAG 周期性波动 | 调大 `session.timeout.ms` |
| **GC 停顿** | LAG 间歇增长 | JVM 调优 |

---

<a id="s06"></a>

## 06 · 性能调优

### Producer 调优

| 参数 | 默认值 | 推荐值 | 说明 |
|------|--------|--------|------|
| `batch.size` | 16KB | **64KB** | 增大提高吞吐 |
| `linger.ms` | 0 | **10~50** | 等待凑批时间 |
| `buffer.memory` | 32MB | **64MB** | 缓冲区总大小 |
| `compression.type` | none | **lz4** | 减少网络与磁盘 IO |

| 压缩算法 | 压缩率 | 速度 | 推荐场景 |
|---------|--------|------|---------|
| **gzip** | ✅ 最高 | ❌ 最慢 | 带宽受限 |
| **snappy** | ⚠️ 中 | ✅ 快 | 通用 |
| **lz4** | ⚠️ 中 | ✅ 最快 | ✅ **生产首选** |
| **zstd** | ✅ 高 | ⚠️ 中 | 高压缩率场景 |

### Broker 调优

```properties
# ✅ Broker 性能关键参数
num.network.threads=8          # 网络 IO 线程（默认 3）
num.io.threads=16              # 磁盘 IO 线程（默认 8）
log.segment.bytes=1073741824   # 1GB 段大小
replica.fetch.max.bytes=10485760  # Follower 拉取最大 10MB
num.replica.fetchers=4         # 副本拉取线程数
```

### Consumer 调优

| 参数 | 默认值 | 推荐值 | 说明 |
|------|--------|--------|------|
| `fetch.min.bytes` | 1 | **1K~64K** | 攒够再返回 |
| `fetch.max.wait.ms` | 500 | **200~500** | 最大等待 |
| `max.poll.records` | 500 | **100~1000** | 单次 poll 量 |
| `max.poll.interval.ms` | 300s | **按需调整** | 两次 poll 间隔 |
| `session.timeout.ms` | 45s | **15~30s** | 心跳超时 |

### JVM 与 OS 调优

```bash
# ✅ JVM：G1GC，堆不超过物理内存 50%
export KAFKA_HEAP_OPTS="-Xms6g -Xmx6g"
export KAFKA_JVM_PERFORMANCE_OPTS="-XX:+UseG1GC -XX:MaxGCPauseMillis=20 \
  -XX:InitiatingHeapOccupancyPercent=35 -XX:G1HeapRegionSize=16M"
```

| OS 调优项 | 配置 | 原因 |
|----------|------|------|
| **Page Cache** | `vm.dirty_ratio=60` | Kafka 重度依赖 Page Cache |
| **文件句柄** | `nofile 100000` | 每 Partition 多个 segment 文件 |
| **网络缓冲** | `rmem_max/wmem_max=16MB` | 大吞吐需要大缓冲区 |

---

<a id="s07"></a>

## 07 · MQ 选型对比

### 四大 MQ 横向对比

| 维度 | **Kafka** | **RabbitMQ** | **RocketMQ** | **Pulsar** |
|------|----------|-------------|-------------|-----------|
| **吞吐量** | ✅ 百万级/s | ⚠️ 万级/s | ✅ 十万级/s | ✅ 百万级/s |
| **延迟** | ⚠️ ms 级 | ✅ μs 级 | ⚠️ ms 级 | ✅ ms 级 |
| **顺序消息** | ✅ 分区有序 | ❌ 不保证 | ✅ 队列有序 | ✅ 分区有序 |
| **延迟消息** | ❌ 不原生支持 | ✅ TTL+死信 | ✅ 18 级延迟 | ✅ 延迟投递 |
| **事务消息** | ✅ Kafka 事务 | ❌ | ✅ 半消息事务 | ✅ 支持 |
| **消息回溯** | ✅ 按 offset | ❌ 消费即删 | ✅ 按时间 | ✅ 按时间 |
| **协议** | 自定义 | ✅ AMQP | 自定义 | 自定义 |
| **运维** | ⚠️ ZK/KRaft | ✅ 简单 | ⚠️ NameServer | ❌ ZK+BK |
| **典型用户** | LinkedIn/Uber | 中小企业 | 阿里/字节 | Yahoo/腾讯 |

### 选型决策树

```mermaid
graph TD
    START["MQ 选型"] --> Q1{"核心需求？"}
    Q1 -- "日志/大数据<br/>超高吞吐" --> KAFKA["✅ Kafka"]
    Q1 -- "业务消息<br/>复杂路由" --> Q2{"团队规模？"}
    Q1 -- "电商/金融<br/>事务消息" --> ROCKETMQ["✅ RocketMQ"]
    Q1 -- "多租户/云原生" --> PULSAR["✅ Pulsar"]
    Q2 -- "中小团队" --> RABBITMQ["✅ RabbitMQ"]
    Q2 -- "大团队" --> ROCKETMQ
    style KAFKA fill:#d5f5e3,stroke:#27ae60
    style RABBITMQ fill:#d6eaf8,stroke:#2980b9
    style ROCKETMQ fill:#fdebd0,stroke:#e67e22
    style PULSAR fill:#fadbd8,stroke:#e74c3c
```

### 典型场景推荐

| 场景 | 推荐 | 理由 |
|------|------|------|
| **日志/大数据** | ✅ Kafka | 超高吞吐，对接 Flink/Spark |
| **微服务通信** | ✅ RabbitMQ | 灵活路由，运维简单 |
| **电商/金融** | ✅ RocketMQ | 事务消息，延迟消息，回溯 |
| **多租户 SaaS** | ✅ Pulsar | 存算分离，弹性伸缩 |

---

<a id="s08"></a>

## 08 · Kafka Connect 与 Streams 简介

### Kafka Connect：数据集成框架

```mermaid
graph LR
    subgraph SOURCE ["数据源"]
        style SOURCE fill:#d5f5e3,stroke:#27ae60
        MySQL["MySQL JDBC"] & File["日志 FileStream"]
    end
    subgraph KAFKA ["Kafka"]
        style KAFKA fill:#d6eaf8,stroke:#2980b9
        T1["Topic"] & T2["Topic"]
    end
    subgraph SINK ["目标"]
        style SINK fill:#fdebd0,stroke:#e67e22
        ES["Elasticsearch"] & S3["S3"] & HDFS["HDFS"]
    end
    MySQL --> T1; File --> T2; T1 --> ES & S3; T2 --> HDFS
```

| 组件 | 说明 |
|------|------|
| **Source Connector** | 外部 → Kafka（JDBC、Debezium CDC、FileStream） |
| **Sink Connector** | Kafka → 外部（ES、S3、HDFS、MySQL） |
| **分布式模式** | 多 Worker 负载均衡，自动 Rebalance |
| **Schema Registry** | 配合 Avro/Protobuf 做 Schema 管理 |

```yaml
# ✅ Debezium MySQL CDC 配置示例
name: mysql-cdc-source
config:
  connector.class: io.debezium.connector.mysql.MySqlConnector
  database.hostname: mysql-master
  table.include.list: mydb.orders,mydb.payments
  topic.prefix: cdc
  snapshot.mode: initial
```

### Kafka Streams vs Flink vs Spark Streaming

| 维度 | **Kafka Streams** | **Flink** | **Spark Streaming** |
|------|------------------|----------|-------------------|
| **部署** | ✅ 嵌入应用 | ❌ 独立集群 | ❌ 独立集群 |
| **延迟** | ✅ ms 级 | ✅ ms 级 | ⚠️ 秒级 |
| **状态管理** | RocksDB 本地 | ✅ RocksDB+Ckpt | ⚠️ 依赖外部 |
| **SQL** | ❌（KSQL 独立） | ✅ Flink SQL | ✅ Spark SQL |
| **场景** | 简单 ETL/聚合 | 复杂事件处理 | 批流一体 |

---

<a id="s09"></a>

## 09 · 知识地图

| 本文主题 | 关键内容 | 关联笔记 | 关系说明 |
|---------|---------|---------|---------|
| 消息不丢失 | acks + ISR + 手动提交 | [Kafka 分区、副本与消费组](Day09-架构与核心机制.md) | 依赖 ISR / HW / LEO 机制 |
| Exactly-Once | 幂等 + 事务 API | [幂等性](../分布式系统/幂等性.md) | 端到端需业务层幂等兜底 |
| 消费积压 | LAG 监控 + 扩容 SOP | [熔断与降级](../分布式系统/熔断与降级.md) | 积压时降级非核心逻辑 |
| 性能调优 | batch / linger / 压缩 | [Kafka 分区、副本与消费组](Day09-架构与核心机制.md) | 零拷贝 + Page Cache 是基础 |
| MQ 选型 | 四大 MQ 对比 | [百万并发秒杀系统](../../DevOps/系统设计/百万并发秒杀系统.md) | 秒杀用 Kafka 削峰 |
| Connect | Debezium CDC | [分布式追踪与日志架构](../分布式系统/分布式追踪与日志架构.md) | 日志管道数据集成 |
| 顺序性 | Key 分区 + 幂等重排 | [Kafka 分区、副本与消费组](Day09-架构与核心机制.md) | 分区策略与顺序直接相关 |
| 事务消息 | Transactional API | [CAP与BASE](../分布式系统/CAP与BASE.md) | 消息驱动分布式事务 |

---

---

> **13.10 学习检查清单**：
> - [ ] 能结构化回答"如何保证 Kafka 消息不丢失"（三环节 + 9 参数）
> - [ ] 能解释 At-Most-Once / At-Least-Once / Exactly-Once 的区别
> - [ ] 能说清幂等 Producer 的 PID+Seq 机制与事务的区别
> - [ ] 能回答消息顺序性的三层保证方案
> - [ ] 能描述消费积压的监控、根因分析、紧急处理 SOP
> - [ ] 能对比 Kafka / RabbitMQ / RocketMQ / Pulsar 选型
> - [ ] 能说出 Producer / Broker / Consumer 关键调优参数
> - [ ] 能区分 Kafka Streams 与 Flink 的定位差异

---

[← 上一篇 · Kafka 分区、副本与消费组](Day09-架构与核心机制.md) · [本单元目录](../../CATALOG.md#unit-13) · [下一篇 · MongoDB 文档建模与存储引擎 →](Day11-MongoDB文档模型与引擎.md)
