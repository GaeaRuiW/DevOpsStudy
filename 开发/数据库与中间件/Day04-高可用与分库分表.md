# MySQL 高可用与分库分表

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [13 数据库与中间件](../../CATALOG.md#unit-13) · 第 04 课

> **学习目标**　区分复制延迟、读写分离和分片各自要解决的问题。

<details>
<summary>本篇目录 · 8 节</summary>

- [01 · 全景：MySQL 高可用架构知识地图](#s01)
- [02 · 主从复制原理](#s02)
- [03 · 主从延迟](#s03)
- [04 · 读写分离](#s04)
- [05 · 分库分表](#s05)
- [06 · 数据迁移](#s06)
- [07 · 其他 HA 方案](#s07)
- [08 · 知识地图](#s08)

</details>

> **延伸阅读**　高可用是数据库生产部署的核心。主从复制依赖 [MySQL 事务与 MVCC](Day02-事务与MVCC.md) 中的 binlog 两阶段提交。分库分表后的锁问题关联 [MySQL 锁与并发控制](Day03-锁机制.md)。分片键的索引设计关联 [MySQL 索引与 B+ 树](Day01-索引与B+树.md)。慢查询在分库分表后更复杂，见 [MySQL 慢查询与执行计划](Day05-慢查询优化.md)。分布式事务关联 [CAP与BASE](../分布式系统/CAP与BASE.md)。分布式 ID 和幂等关联 [幂等性](../分布式系统/幂等性.md)。跨服务数据一致性关联 [分布式锁](../分布式系统/分布式锁.md)。

---

<a id="s01"></a>

## 01 · 全景：MySQL 高可用架构知识地图

```mermaid
graph TB
    ROOT["MySQL 高可用 & 分库分表"]
    ROOT --> REPL["主从复制<br/>异步/半同步/MGR"]
    ROOT --> RW["读写分离<br/>应用层/中间件层"]
    ROOT --> SHARD["分库分表<br/>垂直分库/水平分表"]
    ROOT --> HA["HA 方案<br/>MHA/InnoDB Cluster/云RDS"]
    ROOT --> MIGRATE["数据迁移<br/>双写/binlog同步"]

    REPL --> BINLOG["binlog 格式<br/>Statement/Row/Mixed"]
    REPL --> GTID["GTID 全局事务标识"]
    SHARD --> PROBLEMS["四大难题<br/>JOIN/分页/ID/事务"]
    SHARD --> SS["ShardingSphere<br/>JDBC/Proxy"]

    style ROOT fill:#d6eaf8,stroke:#2980b9,stroke-width:2px
    style REPL fill:#d5f5e3,stroke:#27ae60
    style RW fill:#fdebd0,stroke:#e67e22
    style SHARD fill:#fadbd8,stroke:#e74c3c
    style HA fill:#d6eaf8,stroke:#2980b9
    style MIGRATE fill:#fdebd0,stroke:#e67e22
    style PROBLEMS fill:#fadbd8,stroke:#e74c3c
    style SS fill:#fadbd8,stroke:#e74c3c
```

---

<a id="s02"></a>

## 02 · 主从复制原理

### 三步链路：binlog → relay log → SQL apply

```mermaid
sequenceDiagram
    participant M as Master 主库
    participant IO as Slave IO Thread
    participant RELAY as Relay Log
    participant SQL as Slave SQL Thread
    participant S as Slave 数据

    M ->> M: ① 事务提交，写 binlog
    IO ->> M: ② IO 线程拉取 binlog（dump 协议）
    M -->> IO: 返回 binlog events
    IO ->> RELAY: ③ 写入 relay log
    SQL ->> RELAY: ④ SQL 线程读取 relay log
    SQL ->> S: ⑤ 回放 SQL/行变更，应用到从库
    Note over M,S: 整条链路任何环节延迟都会导致主从不一致
```

```sql
-- 从库查看复制状态
SHOW SLAVE STATUS\G
-- Slave_IO_Running: Yes / Slave_SQL_Running: Yes
-- Seconds_Behind_Master: 0
-- Retrieved_Gtid_Set / Executed_Gtid_Set
```

### 三种复制模式对比

| 维度 | **异步复制** | **半同步复制** | **组复制（MGR）** |
|------|-------------|---------------|------------------|
| **数据安全** | ❌ 主库崩溃可能丢数据 | ⚠️ 至少 1 个从库收到 relay log | ✅ 多数派确认，不丢数据 |
| **性能** | ✅ 最快，不等从库 | ⚠️ 提交需等 ACK（网络延迟影响） | ⚠️ Paxos 共识有额外开销 |
| **故障转移** | ❌ 手动，可能数据不一致 | ⚠️ 需额外工具（MHA） | ✅ 自动选主 |
| **适用场景** | 报表从库、非关键业务 | **生产主流**（金融、电商） | 强一致要求、MySQL 8.0+ |

```sql
-- 半同步复制配置（主库）
INSTALL PLUGIN rpl_semi_sync_master SONAME 'semisync_master.so';
SET GLOBAL rpl_semi_sync_master_enabled = 1;
SET GLOBAL rpl_semi_sync_master_timeout = 1000;  -- 超时 1s 降级为异步
-- 半同步复制配置（从库）
INSTALL PLUGIN rpl_semi_sync_slave SONAME 'semisync_slave.so';
SET GLOBAL rpl_semi_sync_slave_enabled = 1;
```

### binlog 三种格式

| 格式 | 记录内容 | 优点 | 缺点 |
|------|---------|------|------|
| **Statement** | SQL 语句原文 | ✅ 日志小 | ❌ NOW()/RAND() 不安全，几乎已淘汰 |
| **Row** | 行变更前后数据 | ✅ **最安全，生产推荐** | ⚠️ 大批量 UPDATE 日志量大 |
| **Mixed** | 自动选择 | ⚠️ 折中 | ⚠️ 边界 case 仍不安全 |

### GTID 全局事务标识

GTID = `server_uuid:transaction_id`，每个事务全局唯一，故障切换时自动找到断点。

```sql
-- my.cnf 开启 GTID
-- gtid_mode = ON
-- enforce_gtid_consistency = ON
SELECT @@GLOBAL.gtid_executed;
-- 3e11fa47-71ca-11e1-9e33-c80aa9429562:1-77
```

| 维度 | 传统 File+Position | GTID |
|------|-------------------|------|
| **故障切换** | ❌ 需手动计算 Position | ✅ 自动找到断点 |
| **推荐** | 旧版本兼容 | **MySQL 5.6+ 强烈推荐** |

---

<a id="s03"></a>

## 03 · 主从延迟

### 延迟原因

```mermaid
graph TB
    DELAY["主从延迟"] --> SINGLE["单线程回放<br/>5.5 及以前"]
    DELAY --> BIG_TRX["大事务<br/>DELETE 百万行"]
    DELAY --> DDL["DDL 操作<br/>ALTER TABLE 数小时"]
    DELAY --> NET["网络延迟<br/>跨机房/跨地域"]
    DELAY --> LOAD["从库负载高<br/>读查询抢 CPU"]
    style DELAY fill:#fadbd8,stroke:#e74c3c
    style SINGLE fill:#fdebd0,stroke:#e67e22
    style BIG_TRX fill:#fdebd0,stroke:#e67e22
    style DDL fill:#fdebd0,stroke:#e67e22
    style NET fill:#fdebd0,stroke:#e67e22
    style LOAD fill:#fdebd0,stroke:#e67e22
```

### 并行复制演进

| 版本 | 并行策略 | 限制 |
|------|---------|------|
| **5.6** | database 级别并行 | ❌ 单库无效（大部分业务就一个库） |
| **5.7** | logical clock（组提交） | ⚠️ 依赖主库组提交效率 |
| **8.0** | **writeset**（写集合依赖检测） | ✅ **最细粒度，推荐** |

```sql
-- MySQL 8.0 配置 writeset 并行复制
SET GLOBAL binlog_transaction_dependency_tracking = 'WRITESET';  -- 主库
SET GLOBAL slave_parallel_type = 'LOGICAL_CLOCK';                -- 从库
SET GLOBAL slave_parallel_workers = 16;
SET GLOBAL slave_preserve_commit_order = 1;
```

### 监控与解决

```bash
# pt-heartbeat（最精确）：主库每秒写入心跳，从库计算差值
pt-heartbeat --update --database heartbeat --create-table --daemonize  # 主库
pt-heartbeat --monitor --database heartbeat --master-server-id=1       # 从库
```

| 方案 | 实现方式 | 适用场景 |
|------|---------|---------|
| **强制走主库** | 关键查询加路由标记 | 写后立即读（订单详情） |
| **等待 GTID** | `WAIT_FOR_EXECUTED_GTID_SET(gtid, 1)` | 需要强一致的读 |
| **缓存过渡** | 写入后同时写 Redis，短时间从缓存读 | 高频读场景 |
| **半同步复制** | relay log 到达从库才返回 | 金融级一致性 |

```sql
-- GTID 等待方案
BEGIN; INSERT INTO orders (...) VALUES (...); COMMIT;
SELECT @@GLOBAL.gtid_executed;  -- 获取 GTID：uuid:1-500
-- 从库
SELECT WAIT_FOR_EXECUTED_GTID_SET('uuid:1-500', 1);  -- 0=追上，1=超时降级走主库
```

---

<a id="s04"></a>

## 04 · 读写分离

### 应用层 vs 中间件层

```mermaid
graph LR
    subgraph APP_LAYER ["应用层：代码控制路由"]
        APP["应用"] -->|"写"| M1["Master"]
        APP -->|"读"| S1["Slave"]
    end
    subgraph PROXY_LAYER ["中间件层：ProxySQL / MySQL Router"]
        APP2["应用"] --> P["Proxy"]
        P -->|"写"| M2["Master"]
        P -->|"读"| S2["Slave"]
    end
    style APP_LAYER fill:#d5f5e3,stroke:#27ae60
    style PROXY_LAYER fill:#d6eaf8,stroke:#2980b9
```

| 维度 | **应用层** | **中间件层** |
|------|-----------|------------|
| **侵入性** | ⚠️ 代码标注读写 | ✅ 应用无感知 |
| **性能** | ✅ 无额外网络跳转 | ⚠️ 多一跳（< 1ms） |
| **适用** | 中小团队、微服务 | 大团队、统一管控 |

### 一致性问题与解决

写后立即读从库 → 从库未同步 → **查不到数据！** 解决：①写后读强制走主库；②GTID 等待；③缓存过渡；④会话粘性。

### 连接池与 ProxySQL 配置

```yaml
# HikariCP 读写分离（Spring Boot）
spring:
  datasource:
    master:
      jdbc-url: jdbc:mysql://master:3306/mydb
      maximum-pool-size: 20
    slave:
      jdbc-url: jdbc:mysql://slave1:3306/mydb
      maximum-pool-size: 50
      read-only: true
```

```sql
-- ProxySQL 读写分离规则
INSERT INTO mysql_query_rules (rule_id, match_pattern, destination_hostgroup, apply) VALUES
  (1, '^SELECT .* FOR UPDATE', 10, 1),  -- FOR UPDATE → 主库
  (2, '^SELECT', 20, 1),                 -- SELECT → 从库
  (3, '.*', 10, 1);                       -- 其他 → 主库
```

---

<a id="s05"></a>

## 05 · 分库分表

### 垂直分库 vs 水平分表

```mermaid
graph LR
    subgraph V ["垂直分库：按业务拆"]
        BIG["单体大库"] --> U["用户库"] & O["订单库"] & P["商品库"]
    end
    subgraph H ["水平分表：按行拆"]
        T["orders 5000万行"] --> T0["orders_0"] & T1["orders_1"] & T2["orders_2"] & T3["orders_3"]
    end
    style V fill:#d6eaf8,stroke:#2980b9
    style H fill:#d5f5e3,stroke:#27ae60
```

| 维度 | **垂直分库** | **水平分表** |
|------|-------------|-------------|
| **拆分维度** | 按**业务模块** | 按**数据行** |
| **目的** | 业务解耦、独立扩展 | 单表过大（>2000万行 / >10GB） |
| **难点** | ⚠️ 跨库 JOIN、分布式事务 | ⚠️ 跨分片查询、分布式 ID |

> **经验阈值**：单表超 **2000 万行**或 **10GB** → 水平分表；单库超 **5000 QPS 写入** → 分库。

### 分片键选择原则

| 原则 | 说明 | 反例 |
|------|------|------|
| **均匀散列** | 数据均匀分布 | ❌ 用 `status` 分片 → 90% 在 status=1 |
| **避免热点** | 写入不集中 | ❌ `create_date` Range → 最新日期永远热点 |
| **查询友好** | 核心查询含分片键 | ❌ 用 `user_id` 分但常按 `order_id` 查 |
| **稳定不变** | 分片键不可修改 | ❌ 用可变字段 → 数据迁移噩梦 |

### 分片算法

| 算法 | 原理 | 优点 | 缺点 |
|------|------|------|------|
| **Hash 取模** | `shard = hash(key) % N` | ✅ 分布均匀 | ❌ 扩容需全量迁移 |
| **Range** | 按范围分段 | ✅ 范围查询友好 | ❌ 热点集中在最新分片 |
| **一致性哈希** | 哈希环 + 虚拟节点 | ✅ 扩容只迁相邻数据 | ⚠️ 实现复杂 |

### 分表后的四大难题

**难题一：跨分片 JOIN**

| 方案 | 适用 |
|------|------|
| **应用层聚合** | 分别查两表，代码 Map 拼装（通用） |
| **全局表** | 小表每分片冗余一份（地区表、字典表） |
| **数据冗余** | 订单表冗余 `user_name`（查询频繁、更新少） |
| **ES 搜索引擎** | 复杂跨维度查询走 ES |

**难题二：跨分片排序分页**

```mermaid
graph TB
    APP["应用层"] -->|"LIMIT 0,30"| S0["分片0: 30条"]
    APP -->|"LIMIT 0,30"| S1["分片1: 30条"]
    APP -->|"LIMIT 0,30"| S2["分片2: 30条"]
    S0 & S1 & S2 --> MERGE["归并排序 → 取第21~30条"]
    style MERGE fill:#fdebd0,stroke:#e67e22
```

> **深页问题**：第 1000 页 → 每分片查 10000 条 → 内存爆炸！**解决**：游标分页 `WHERE id > last_id LIMIT 10`。

**难题三：分布式 ID**

| 方案 | 优点 | 缺点 |
|------|------|------|
| **Snowflake** | ✅ 高性能、趋势递增、64位 | ⚠️ 时钟回拨 |
| **号段模式** | ✅ 简单、无时钟依赖 | ⚠️ DB 是瓶颈 |
| **UUID** | ✅ 无协调 | ❌ 无序、128位、索引差 |
| **Redis INCR** | ✅ 简单高性能 | ⚠️ Redis 可用性依赖 |

```
Snowflake 64-bit: [0][41bit 时间戳][10bit 机器ID][12bit 序列号]
                        ~69年        1024节点      4096/ms
```

```sql
-- 号段模式表设计
CREATE TABLE id_generator (
    biz_tag VARCHAR(64) PRIMARY KEY,
    max_id BIGINT NOT NULL,
    step INT NOT NULL DEFAULT 1000,
    update_time TIMESTAMP
);
-- 原子获取号段
UPDATE id_generator SET max_id = max_id + step WHERE biz_tag = 'order';
-- 应用缓存 [max_id-step+1, max_id]，用完再取
```

**难题四：跨分片事务**

| 方案 | 一致性 | 性能 | 适用 |
|------|--------|------|------|
| **XA 两阶段** | ✅ 强一致 | ❌ 长锁 | 金融转账 |
| **TCC** | ✅ 最终一致 | ⚠️ 编码复杂 | 订单支付 |
| **本地消息表** | ✅ 最终一致 | ✅ 简单可靠 | **推荐方案** |
| **Seata AT** | ✅ 最终一致 | ⚠️ 框架开销 | Java 生态 |

### ShardingSphere 架构

```mermaid
graph TB
    subgraph JDBC ["Sharding-JDBC（JAR 嵌入）"]
        A1["Java 应用"] --> J["JDBC Driver"] --> D1["分片1"] & D2["分片2"]
    end
    subgraph PROXY ["Sharding-Proxy（独立进程）"]
        A2["任意语言"] --> P["MySQL 协议代理"] --> D3["分片1"] & D4["分片2"]
    end
    style JDBC fill:#d5f5e3,stroke:#27ae60
    style PROXY fill:#d6eaf8,stroke:#2980b9
```

| 维度 | **Sharding-JDBC** | **Sharding-Proxy** |
|------|-------------------|-------------------|
| **语言** | ⚠️ 仅 Java | ✅ 任意语言 |
| **性能** | ✅ 无额外网络跳转 | ⚠️ 多一跳 |
| **运维** | ⚠️ 每应用配置 | ✅ 集中管理 |

```yaml
# ShardingSphere-JDBC 分片配置
spring:
  shardingsphere:
    rules:
      sharding:
        tables:
          orders:
            actual-data-nodes: ds$->{0..1}.orders_$->{0..3}
            table-strategy:
              standard:
                sharding-column: user_id
                sharding-algorithm-name: orders-inline
        sharding-algorithms:
          orders-inline:
            type: INLINE
            props:
              algorithm-expression: orders_$->{user_id % 4}
```

---

<a id="s06"></a>

## 06 · 数据迁移

### 双写迁移方案（不停机四阶段）

```mermaid
graph LR
    P1["① 双写<br/>新旧库同时写"] --> P2["② 历史迁移<br/>+ 数据校验"]
    P2 --> P3["③ 灰度切读<br/>10%→50%→100%"]
    P3 --> P4["④ 切写<br/>下线旧库"]
    style P1 fill:#d6eaf8,stroke:#2980b9
    style P2 fill:#fdebd0,stroke:#e67e22
    style P3 fill:#d5f5e3,stroke:#27ae60
    style P4 fill:#d5f5e3,stroke:#27ae60
```

> **关键风险**：旧库写成功、新库写失败 → 记录补偿队列，异步重试 + 定时对账。

### binlog 增量同步

```bash
# Canal（阿里开源）：伪装从库，实时解析 binlog → 写入新库
# Debezium：CDC 平台，支持 Kafka Connect
# 数据校验
pt-table-checksum --databases=mydb --tables=orders h=master,u=root,p=xxx
```

---

<a id="s07"></a>

## 07 · 其他 HA 方案

### MHA（Master High Availability）

```mermaid
graph TB
    MGR["MHA Manager"] -->|"心跳监控"| M["Master"]
    M -->|"复制"| SA["Slave A"] & SB["Slave B"]
    M -.->|"💥宕机"| DOWN["不可用"]
    MGR -->|"补齐relay log → 提升新Master"| SA
    style MGR fill:#d6eaf8,stroke:#2980b9
    style M fill:#fadbd8,stroke:#e74c3c
    style SA fill:#d5f5e3,stroke:#27ae60
```

切换速度 10-30s。局限：Manager 单点、不支持自动扩展。

### InnoDB Cluster（MySQL 8.0 原生 HA）

| 组件 | 角色 |
|------|------|
| **Group Replication** | 多节点 Paxos 共识，自动选主，强一致 |
| **MySQL Router** | 透明路由，自动感知主从切换 |
| **MySQL Shell** | AdminAPI 管理集群 |

```bash
mysqlsh root@primary:3306
dba.createCluster('myCluster')
cluster.addInstance('root@secondary1:3306')
cluster.status()
```

### 云 RDS HA

| 能力 | 说明 |
|------|------|
| **多 AZ 部署** | 主从跨可用区，单 AZ 故障不影响 |
| **自动故障转移** | DNS 切换 30s 内，应用无需改连接串 |
| **PITR** | 定时快照 + binlog 连续备份，任意时间点恢复 |

---

<a id="s08"></a>

## 08 · 知识地图

| 课次 | 主题 | 笔记链接 | 与本文关联 |
|-----|------|---------|-----------|
| 13.01 | 索引与 B+ 树 | [MySQL 索引与 B+ 树](Day01-索引与B+树.md) | 分片键的索引设计影响查询性能 |
| 13.02 | 事务与 MVCC | [MySQL 事务与 MVCC](Day02-事务与MVCC.md) | binlog 两阶段提交是主从复制基础 |
| 13.03 | 锁机制 | [MySQL 锁与并发控制](Day03-锁机制.md) | 分库分表后跨分片无法用行锁保证一致性 |
| **13.04** | **高可用与分库分表** | **📍 当前文档** | — |
| 13.05 | 慢查询优化 | [MySQL 慢查询与执行计划](Day05-慢查询优化.md) | 分表后 EXPLAIN 需关注分片路由 |
| 主 Vault | 分布式锁 | [分布式锁](../分布式系统/分布式锁.md) | 跨分片操作需分布式锁协调 |
| 主 Vault | CAP 与 BASE | [CAP与BASE](../分布式系统/CAP与BASE.md) | 分库分表本质是分布式系统 |
| 主 Vault | 幂等性 | [幂等性](../分布式系统/幂等性.md) | 分布式 ID + 幂等保证跨分片安全 |

---

> 📝 **13.04 学习检查清单**：
> - [ ] 能画出主从复制三步链路（binlog → relay log → SQL apply）
> - [ ] 能说清异步、半同步、组复制的区别及适用场景
> - [ ] 能列举主从延迟的 5 个原因和对应解决方案
> - [ ] 能区分垂直分库和水平分表的适用场景
> - [ ] 能说出分片键选择的 4 个原则
> - [ ] 能回答分表后 JOIN、分页、分布式 ID、事务四大难题
> - [ ] 能对比 ShardingSphere-JDBC 和 Proxy 的优劣
> - [ ] 能描述不停机双写迁移的四个阶段

---

[← 上一篇 · MySQL 锁与并发控制](Day03-锁机制.md) · [本单元目录](../../CATALOG.md#unit-13) · [下一篇 · MySQL 慢查询与执行计划 →](Day05-慢查询优化.md)
