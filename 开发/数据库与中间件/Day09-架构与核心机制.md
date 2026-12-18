# Kafka 分区、副本与消费组

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [13 数据库与中间件](../../CATALOG.md#unit-13) · 第 09 课

> **学习目标**　消息顺序和消费并行度如何受分区数量影响？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · 全景：Kafka 生态知识地图](#s01)
- [02 · 整体架构](#s02)
- [03 · 分区（Partition）](#s03)
- [04 · 副本与 ISR](#s04)
- [05 · 消费者组（Consumer Group）](#s05)
- [06 · Rebalance（重平衡）](#s06)
- [07 · Offset 管理](#s07)
- [08 · Kafka 高性能秘密](#s08)
- [09 · Controller 与选举](#s09)
- [10 · 知识地图](#s10)

</details>

> **延伸阅读**　Kafka 是后端系统的消息中枢。副本机制与 [CAP与BASE](../分布式系统/CAP与BASE.md) 的 AP/CP 取舍相关。消费幂等依赖 [幂等性](../分布式系统/幂等性.md) 设计。零拷贝关联 [内存管理](../../DevOps/操作系统/内存管理.md) 的 Page Cache 与 DMA。日志管道是 [分布式追踪与日志架构](../分布式系统/分布式追踪与日志架构.md) 的核心。限流与背压关联 [限流算法](../分布式系统/限流算法.md) 和 [熔断与降级](../分布式系统/熔断与降级.md)。选举机制可对比 [Raft](../分布式系统/Raft.md) 共识算法。

---

<a id="s01"></a>

## 01 · 全景：Kafka 生态知识地图

```mermaid
graph TB
    subgraph PRODUCER ["Producer 生产者"]
        P1["业务应用"] & P2["日志采集<br/>Filebeat/Fluentd"]
    end
    subgraph CLUSTER ["Kafka Broker 集群"]
        subgraph TOPIC ["Topic: order-events"]
            PA0["Partition 0<br/>Leader:B0 Follower:B1,B2"]
            PA1["Partition 1<br/>Leader:B1 Follower:B0,B2"]
            PA2["Partition 2<br/>Leader:B2 Follower:B0,B1"]
        end
        CTRL["Controller（某 Broker 担任）"]
    end
    subgraph CONSUMER ["Consumer Group"]
        C1["Consumer 0"] & C2["Consumer 1"] & C3["Consumer 2"]
    end
    subgraph COORD ["协调层"]
        ZK["ZooKeeper（旧）"] & KR["KRaft（3.x+）"]
    end
    P1 & P2 --> PA0 & PA1 & PA2
    PA0 --> C1; PA1 --> C2; PA2 --> C3
    CTRL --> ZK; CTRL -.-> KR
    style PRODUCER fill:#d5f5e3,stroke:#27ae60
    style CLUSTER fill:#d6eaf8,stroke:#2980b9
    style CONSUMER fill:#fdebd0,stroke:#e67e22
    style COORD fill:#fadbd8,stroke:#e74c3c
```

### 核心概念速查表

| 概念 | 说明 | 类比 |
|------|------|------|
| **Broker** | Kafka 服务节点，存储和转发消息 | 邮局分拣中心 |
| **Topic** | 消息的逻辑分类 | 邮箱地址 |
| **Partition** | Topic 物理分片，有序不可变的消息序列 | 邮箱分格 |
| **Replica** | 分区副本（Leader + Follower） | 备份邮箱 |
| **Consumer Group** | 组内负载均衡，组间广播 | 部门共用收件箱 |
| **Offset** | 消息在分区内的唯一位置标识 | 信件编号 |
| **ISR** | In-Sync Replicas，与 Leader 保持同步的副本集合 | 合格备份列表 |

---

<a id="s02"></a>

## 02 · 整体架构

### 分布式提交日志（Distributed Commit Log）

Kafka 本质是**分布式、持久化、有序的提交日志系统**。每个 Partition 是 append-only 日志文件，消息写入后不可修改。

```
Partition 0:  [msg0][msg1][msg2][msg3][msg4][msg5]...
                ↑                        ↑        ↑
              offset=0               offset=4   offset=5 (LEO)
```

| 设计理念 | 说明 |
|---------|------|
| **日志即数据** | 顺序追加，不做随机修改 |
| **分区并行** | 多 Partition 并行读写，水平扩展 |
| **副本容灾** | Leader 挂了 Follower 顶上 |
| **拉模型** | Consumer 主动 pull，自控消费速度 |

### Broker / Topic / Partition / Replica 关系

```mermaid
graph TB
    subgraph B0 ["Broker 0"]
        P0L["Partition 0 🟢Leader"] & P1F1["Partition 1 Follower"] & P2F1["Partition 2 Follower"]
    end
    subgraph B1 ["Broker 1"]
        P0F1["Partition 0 Follower"] & P1L["Partition 1 🟢Leader"] & P2F2["Partition 2 Follower"]
    end
    subgraph B2 ["Broker 2"]
        P0F2["Partition 0 Follower"] & P1F2["Partition 1 Follower"] & P2L["Partition 2 🟢Leader"]
    end
    P0L -.->|"同步"| P0F1 & P0F2
    P1L -.->|"同步"| P1F1 & P1F2
    P2L -.->|"同步"| P2F1 & P2F2
    style B0 fill:#d6eaf8,stroke:#2980b9
    style B1 fill:#d5f5e3,stroke:#27ae60
    style B2 fill:#fdebd0,stroke:#e67e22
```

### ZooKeeper 角色与 KRaft 替代趋势

| 功能 | ZooKeeper 模式 | KRaft 模式（3.x+） |
|------|---------------|-------------------|
| **Controller 选举** | 抢占 ZK 临时节点 | ✅ Raft 选举 |
| **元数据存储** | ZK 节点 | ✅ 内部 `__cluster_metadata` Topic |
| **外部依赖** | ❌ 需独立 ZK 集群 | ✅ **无外部依赖** |
| **性能瓶颈** | ⚠️ 分区多时 ZK 压力大 | ✅ 支持百万分区 |

```properties
# KRaft 模式配置（server.properties）
process.roles=broker,controller
node.id=1
controller.quorum.voters=1@node1:9093,2@node2:9093,3@node3:9093
listeners=PLAINTEXT://:9092,CONTROLLER://:9093
```

> **趋势**：Kafka 3.3 KRaft Production Ready，4.0 将移除 ZK。新集群建议直接 KRaft。

---

<a id="s03"></a>

## 03 · 分区（Partition）

### 为什么需要分区 & 有序性

| 价值 | 说明 |
|------|------|
| **并行度** | 多 Consumer 同时消费不同 Partition |
| **水平扩展** | 增加 Partition = 增加吞吐 |
| **有序保证** | **分区内有序，跨分区无序**（同 key 到同一分区保证顺序） |

### 分区策略

| 策略 | 触发条件 | 行为 | 适用场景 |
|------|---------|------|---------|
| **指定 Partition** | 显式指定 partition | 直发指定分区 | 特殊路由 |
| **Key Hash** | 指定 key | `hash(key) % N` | ✅ **同 key 有序**（最常用） |
| **Round-Robin** | 无 key（2.4 前） | 轮询分配 | 均匀分布 |
| **Sticky** | 无 key（2.4+） | 粘在同分区直到 batch 满 | ✅ **提升吞吐** |

```java
// 自定义分区器：按 user_id hash 保证同用户消息有序
public class UserPartitioner implements Partitioner {
    @Override
    public int partition(String topic, Object key, byte[] keyBytes,
                         Object value, byte[] valueBytes, Cluster cluster) {
        int numPartitions = cluster.partitionsForTopic(topic).size();
        if (keyBytes == null) return ThreadLocalRandom.current().nextInt(numPartitions);
        return Math.abs(Utils.murmur2(keyBytes)) % numPartitions;
    }
}
```

### 分区数量选择

| 考量因素 | 建议 |
|---------|------|
| **吞吐量** | 单 Partition ≈ 10-20 MB/s，目标 200 MB/s → 至少 10-20 个 |
| **消费者数** | 分区数 ≥ 消费者数（多余消费者空闲） |
| **文件句柄** | 每分区 2 FD，万级分区需调 ulimit |
| **经验值** | 中等流量 **6-12**；高流量 **20-50** |

```bash
# 创建 Topic
kafka-topics.sh --bootstrap-server localhost:9092 \
  --create --topic order-events --partitions 12 --replication-factor 3
```

---

<a id="s04"></a>

## 04 · 副本与 ISR

### Leader / Follower 模型

```mermaid
graph LR
    PROD["Producer"] -->|"写入"| LEADER["Partition 0<br/>🟢 Leader"]
    LEADER -->|"同步"| F1["Follower 1"] & F2["Follower 2"]
    LEADER -->|"读取"| CONS["Consumer"]
    style LEADER fill:#d5f5e3,stroke:#27ae60
    style F1 fill:#d6eaf8,stroke:#2980b9
    style F2 fill:#d6eaf8,stroke:#2980b9
```

**核心规则**：所有读写请求只发给 Leader（与 MySQL 不同，Follower 不接受读）。Follower 主动 fetch 同步。

### ISR / OSR / AR

| 概念 | 说明 |
|------|------|
| **ISR** | 与 Leader 保持同步的副本集合（含 Leader） |
| **OSR** | 落后被移出 ISR 的副本 |
| **AR** | 全部副本 = ISR + OSR |

> **ISR vs 多数派**：Kafka 不用 Majority。5 副本时多数派需 3 确认（容忍 2 故障），ISR 设 `min.insync.replicas=2` 只需 2 确认（容忍 3 故障）——**同样副本数容忍更多故障**。

### LEO 与 HW（高水位线）

```mermaid
graph LR
    subgraph LEADER_LOG ["Leader LEO=6"]
        L0["0"] --> L1["1"] --> L2["2"] --> L3["3"] --> L4["4"] --> L5["5"]
    end
    subgraph F1_LOG ["Follower1 LEO=5"]
        F10["0"] --> F11["1"] --> F12["2"] --> F13["3"] --> F14["4"]
    end
    subgraph F2_LOG ["Follower2 LEO=4"]
        F20["0"] --> F21["1"] --> F22["2"] --> F23["3"]
    end
    style LEADER_LOG fill:#d5f5e3,stroke:#27ae60
    style F1_LOG fill:#d6eaf8,stroke:#2980b9
    style F2_LOG fill:#fdebd0,stroke:#e67e22
```

| 概念 | 含义 |
|------|------|
| **LEO** | Log End Offset，日志末尾偏移量 |
| **HW** | High Watermark = min(所有 ISR 的 LEO)，**消费者只能读到 HW 之前** |

### Leader Epoch（解决 HW 截断丢数据）

```
旧版问题：Leader A 有 [m0~m3]，HW=2。A 宕机 → Follower B 成为新 Leader。
A 恢复后按 HW=2 截断 → m2、m3 永久丢失！
Leader Epoch（0.11+）：Follower 重启不按 HW 截断，而是向新 Leader 请求 Epoch 对应的 LEO 再截断。
```

### acks + min.insync.replicas

| 配置组合 | 数据安全 | 性能 |
|---------|---------|------|
| `acks=0` | ❌ 可能丢消息 | 🚀 最快 |
| `acks=1` | ⚠️ Leader 挂可能丢 | 🏃 折中 |
| **`acks=all` + `min.insync.replicas=2`** | ✅ **最安全** | 🐌 最慢 |

```properties
# 生产推荐（3 副本）
acks=all
min.insync.replicas=2
unclean.leader.election.enable=false  # 禁止 OSR 当 Leader
```

---

<a id="s05"></a>

## 05 · 消费者组（Consumer Group）

```mermaid
graph TB
    subgraph TOPIC ["Topic（3 分区）"]
        P0["P0"] & P1T["P1"] & P2T["P2"]
    end
    subgraph GA ["Group A（订单服务）"]
        CA1["Consumer A1"] & CA2["Consumer A2"] & CA3["Consumer A3"]
    end
    subgraph GB ["Group B（分析服务）"]
        CB1["Consumer B1"] & CB2["Consumer B2"]
    end
    P0 --> CA1; P1T --> CA2; P2T --> CA3
    P0 --> CB1; P1T --> CB1; P2T --> CB2
    style TOPIC fill:#d6eaf8,stroke:#2980b9
    style GA fill:#d5f5e3,stroke:#27ae60
    style GB fill:#fdebd0,stroke:#e67e22
```

| 规则 | 说明 |
|------|------|
| **组内互斥** | 一个 Partition 只被组内一个 Consumer 消费 |
| **组间独立** | 不同组各自独立消费（广播效果） |
| **Consumer > Partition** | 多余 Consumer 空闲 ❌ |
| **最佳实践** | Consumer 数 = Partition 数 ✅ |

---

<a id="s06"></a>

## 06 · Rebalance（重平衡）

### 触发条件与分配策略

触发：消费者加入/离开组、Topic 分区数变化、订阅 Topic 变化。

| 策略 | 算法 | 优缺点 |
|------|------|--------|
| **Range** | 按 Topic 分区范围均分 | 简单，多 Topic 分配不均 ❌ |
| **RoundRobin** | 所有分区轮询分配 | 均匀，Rebalance 全量重分配 ❌ |
| **Sticky** | 保持原有分配 | ✅ **最小化迁移**（推荐） |

### STW 问题与 Cooperative Rebalance

```mermaid
graph LR
    subgraph EAGER ["Eager（旧版）"]
        E1["全部撤销"] --> E2["全部停止"] --> E3["重新分配"]
    end
    subgraph COOP ["Cooperative（2.4+）"]
        C1R["只撤销变更分区"] --> C2R["未变更继续消费"] --> C3R["增量分配"]
    end
    style EAGER fill:#fadbd8,stroke:#e74c3c
    style COOP fill:#d5f5e3,stroke:#27ae60
```

### 避免不必要 Rebalance

| 参数 | 建议值 | 说明 |
|------|--------|------|
| `session.timeout.ms` | **15000** | Consumer 死亡判定超时 |
| `heartbeat.interval.ms` | **5000** | ≤ session.timeout 的 1/3 |
| `max.poll.interval.ms` | **按业务调** | 两次 poll 最大间隔，超时被踢 |
| `max.poll.records` | **100-500** | 防处理太慢超时 |

> **常见雪崩**：Consumer 处理慢超过 `max.poll.interval.ms` → 踢出 → Rebalance → 其他 Consumer 也受影响。解决：减小 `max.poll.records` 或用 CooperativeStickyAssignor。

---

<a id="s07"></a>

## 07 · Offset 管理

### 存储演进

Kafka 0.8 存 ZK（性能瓶颈）→ 0.9+ 存 **`__consumer_offsets`** 内部 Topic（50 分区，高性能）。

### 自动提交 vs 手动提交

| 方式 | 优点 | 缺点 |
|------|------|------|
| **自动提交** `enable.auto.commit=true` | ✅ 简单 | ❌ 可能重复消费或丢消息 |
| **手动同步** `commitSync()` | ✅ 精确 | ⚠️ 阻塞 |
| **手动异步** `commitAsync()` | ✅ 非阻塞 | ⚠️ 失败不重试 |
| **混合提交**（正常异步+关闭同步） | ✅ **生产推荐** | ⚠️ 编码稍复杂 |

```java
// 最佳实践：正常异步 + 关闭时同步
try {
    while (running) {
        ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(1000));
        for (ConsumerRecord<String, String> record : records) processRecord(record);
        consumer.commitAsync();
    }
} finally {
    consumer.commitSync();  // 关闭前同步提交
    consumer.close();
}
```

### Offset 重置策略

| `auto.offset.reset` | 行为 |
|---------------------|------|
| **earliest** | 从最早消息开始（全量消费） |
| **latest** | 从最新消息开始（**默认**） |
| **none** | 无已提交 Offset 则抛异常 |

```bash
# 运维重置 Offset
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group order-service --topic order-events \
  --reset-offsets --to-earliest --execute
```

### 重复消费问题

消费到一半崩溃 → Offset 未提交 → Rebalance 后从旧 Offset 重新消费。**解决**：消费者实现 [幂等性](../分布式系统/幂等性.md)。Kafka 保证 At-Least-Once，Exactly-Once 需消费者自己保证。

---

<a id="s08"></a>

## 08 · Kafka 高性能秘密

### 顺序写磁盘

随机写 ≈ 100 KB/s，顺序写 ≈ 600 MB/s。Kafka append-only 追加写，性能接近内存。

### 零拷贝（sendfile）

```mermaid
graph TB
    subgraph TRAD ["传统（4 次拷贝）"]
        T1["磁盘→内核(DMA)"] --> T2["内核→用户态(CPU)"] --> T3["用户态→Socket(CPU)"] --> T4["Socket→网卡(DMA)"]
    end
    subgraph ZERO ["零拷贝（2 次拷贝）"]
        Z1["磁盘→Page Cache(DMA)"] --> Z2["Page Cache→网卡(DMA)"]
    end
    style TRAD fill:#fadbd8,stroke:#e74c3c
    style ZERO fill:#d5f5e3,stroke:#27ae60
```

Kafka 调用 `FileChannel.transferTo()` → Linux `sendfile()` → 数据不经用户态直达网卡 → 链接 [内存管理](../../DevOps/操作系统/内存管理.md)。

### Page Cache

Kafka 不自己管缓存，依赖 OS Page Cache。Producer 写入先进 Page Cache，Consumer 热数据直接从内存读——**不要给 Broker 太大 JVM 堆，把内存留给 Page Cache**。

### 批量 + 压缩

```properties
# Producer 批量与压缩
batch.size=65536        # 64KB 批量
linger.ms=10            # 最多等 10ms 凑批
compression.type=lz4    # LZ4 压缩（最快）
```

| 环节 | 批量操作 | 效果 |
|------|---------|------|
| **Producer** | `batch.size` + `linger.ms` | 减少网络请求 |
| **Broker** | 批量顺序写盘 | 减少磁盘 IO |
| **Consumer** | `fetch.min.bytes` 批量拉取 | 减少网络往返 |

### 高性能总结

```mermaid
graph LR
    subgraph SECRET ["Kafka 高性能五大秘密"]
        S1["① 顺序写磁盘"] & S2["② 零拷贝 sendfile"] & S3["③ Page Cache"] & S4["④ 批量+压缩"] & S5["⑤ 分区并行"]
    end
    style S1 fill:#d5f5e3,stroke:#27ae60
    style S2 fill:#d6eaf8,stroke:#2980b9
    style S3 fill:#fdebd0,stroke:#e67e22
    style S4 fill:#fadbd8,stroke:#e74c3c
    style S5 fill:#d5f5e3,stroke:#27ae60
```

> 单 Broker 百万+ msg/s（100B 消息），端到端 P99 < 5ms。

---

<a id="s09"></a>

## 09 · Controller 与选举

### Controller 职责

分区 Leader 选举、ISR 变更管理、Topic 创建删除、元数据广播、Broker 上下线感知。

### Controller 选举

| 维度 | ZooKeeper 模式 | KRaft 模式 |
|------|---------------|-----------|
| **选举方式** | 抢注 ZK 临时节点 | Raft 协议选举 |
| **脑裂风险** | ⚠️ Session 过期短暂脑裂 | ✅ Raft 保证 |
| **切换速度** | 秒级 | 毫秒级 |

### 分区 Leader 选举流程

```
1. Controller 检测到 Broker 宕机
2. 找到该 Broker 上所有 Leader Partition
3. 对每个 Partition：从 ISR 中选第一个存活副本（Preferred Replica）
4. ISR 为空 → unclean=true 则选 OSR，false 则分区不可用
5. 更新元数据，广播给所有 Broker
```

```bash
# 手动触发 Preferred Replica 选举
kafka-leader-election.sh --bootstrap-server localhost:9092 \
  --election-type PREFERRED --all-topic-partitions
```

---

<a id="s10"></a>

## 10 · 知识地图

| 本文主题 | 关联知识点 | 关联笔记 | 关系说明 |
|---------|----------|---------|---------|
| 副本与 ISR | AP/CP 权衡 | [CAP与BASE](../分布式系统/CAP与BASE.md) | acks=all 偏 CP，acks=1 偏 AP |
| Offset 管理 | 消费幂等 | [幂等性](../分布式系统/幂等性.md) | 重复消费需消费者实现幂等 |
| 零拷贝 | sendfile/DMA/Page Cache | [内存管理](../../DevOps/操作系统/内存管理.md) | 依赖 OS 内存管理 |
| 日志管道 | ELK/EFK 日志链路 | [分布式追踪与日志架构](../分布式系统/分布式追踪与日志架构.md) | Kafka 作为日志缓冲层 |
| Controller 选举 | Raft 共识 | [Raft](../分布式系统/Raft.md) | KRaft 基于 Raft 协议 |
| 消息可靠性 | 熔断降级 | [熔断与降级](../分布式系统/熔断与降级.md) | Producer 重试 + 死信队列 |
| 生产部署 | 集群调优监控 | [Kafka 可靠投递与积压处理](Day10-生产实战.md) | JMX 指标、磁盘容量规划 |
| 秒杀场景 | 削峰填谷 | [百万并发秒杀系统](../../DevOps/系统设计/百万并发秒杀系统.md) | Kafka 异步削峰 |

---

> **13.09 学习检查清单**：
> - [ ] 能画出 Kafka 架构图（Producer → Broker → Consumer Group）
> - [ ] 能解释分布式提交日志的设计哲学
> - [ ] 能说出分区策略（Key Hash / Round-Robin / Sticky）及适用场景
> - [ ] 能详细解释 ISR、LEO、HW 的关系
> - [ ] 能对比 ZooKeeper 和 KRaft 模式的差异
> - [ ] 能说清 Rebalance 的 STW 问题和 Cooperative 优化
> - [ ] 能回答 Offset 自动提交 vs 手动提交的最佳实践
> - [ ] 能结构化回答"Kafka 为什么这么快"（五大秘密）
> - [ ] 能解释零拷贝 sendfile 的数据流和优势
> - [ ] 能描述 Controller 和分区 Leader 选举流程

---

[← 上一篇 · Redis 性能调优与故障排查](Day08-实战与性能优化.md) · [本单元目录](../../CATALOG.md#unit-13) · [下一篇 · Kafka 可靠投递与积压处理 →](Day10-生产实战.md)
