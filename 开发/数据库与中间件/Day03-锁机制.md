# MySQL 锁与并发控制

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [13 数据库与中间件](../../CATALOG.md#unit-13) · 第 03 课

> **学习目标**　根据查询条件和索引，判断哪些记录可能被锁住。

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 全景：MySQL 锁分类体系](#s01)
- [02 · 全局锁](#s02)
- [03 · 表级锁](#s03)
- [04 · 行锁（Row-Level Locks）](#s04)
- [05 · 加锁规则](#s05)
- [06 · 死锁](#s06)
- [07 · 乐观锁与悲观锁](#s07)
- [08 · 生产排查工具](#s08)
- [09 · 知识地图](#s09)

</details>

> **延伸阅读**　锁是事务隔离的实现手段之一，与 [MySQL 事务与 MVCC](Day02-事务与MVCC.md) 互为表里。锁的范围取决于 [MySQL 索引与 B+ 树](Day01-索引与B+树.md) 的命中情况。死锁和慢查询密切相关，见 [MySQL 慢查询与执行计划](Day05-慢查询优化.md)。分布式场景下的锁见 [分布式锁](../分布式系统/分布式锁.md)。库存扣减的锁选型见 [百万并发秒杀系统](../../DevOps/系统设计/百万并发秒杀系统.md)。

---

<a id="s01"></a>

## 01 · 全景：MySQL 锁分类体系

```mermaid
graph TB
    ROOT["MySQL 锁机制"]
    ROOT --> GLOBAL["全局锁<br/>FTWRL"]
    ROOT --> TABLE["表级锁"]
    ROOT --> ROW["行级锁（InnoDB）"]
    TABLE --> TL["表锁<br/>LOCK TABLES"]
    TABLE --> MDL["元数据锁 MDL"]
    TABLE --> INTENT["意向锁 IS / IX"]
    TABLE --> AUTOINC["AUTO-INC 锁"]
    ROW --> RECORD["Record Lock 记录锁"]
    ROW --> GAP["Gap Lock 间隙锁"]
    ROW --> NEXTKEY["Next-Key Lock 临键锁"]
    ROW --> INSERT_INT["Insert Intention Lock<br/>插入意向锁"]
    style ROOT fill:#d6eaf8,stroke:#2980b9
    style GLOBAL fill:#fadbd8,stroke:#e74c3c
    style TABLE fill:#fdebd0,stroke:#e67e22
    style ROW fill:#d5f5e3,stroke:#27ae60
    style TL fill:#fdebd0,stroke:#e67e22
    style MDL fill:#fdebd0,stroke:#e67e22
    style INTENT fill:#fdebd0,stroke:#e67e22
    style AUTOINC fill:#fdebd0,stroke:#e67e22
    style RECORD fill:#d5f5e3,stroke:#27ae60
    style GAP fill:#d5f5e3,stroke:#27ae60
    style NEXTKEY fill:#d5f5e3,stroke:#27ae60
    style INSERT_INT fill:#d5f5e3,stroke:#27ae60
```

> **记忆口诀**：全局锁最粗暴 → 表锁粒度中等 → 行锁最精细。InnoDB 默认用行锁，MyISAM 只有表锁。

---

<a id="s02"></a>

## 02 · 全局锁

### FTWRL（Flush Tables With Read Lock）

```sql
FLUSH TABLES WITH READ LOCK;   -- 整个数据库变为只读，所有写操作阻塞
UNLOCK TABLES;                 -- 释放
```

### 使用场景：全库逻辑备份

```bash
# 方法一：FTWRL（所有引擎通用，但会阻塞写）
mysql -e "FLUSH TABLES WITH READ LOCK;"
mysqldump -A > full_backup.sql
mysql -e "UNLOCK TABLES;"

# 方法二：InnoDB 推荐方案（不阻塞写！利用 MVCC 一致性快照读）
mysqldump --single-transaction -A > full_backup.sql
```

### FTWRL 的生产风险

| 风险 | 说明 |
|------|------|
| **主库加 FTWRL** | 所有业务写操作全部阻塞，等同于停服 |
| **从库加 FTWRL** | 从库无法执行主库同步过来的 binlog → 主从延迟飙升 |
| **备份时间长** | 大库备份几小时 → FTWRL 持续几小时 → 灾难级影响 |

> **生产铁律**：InnoDB 备份永远用 `--single-transaction`，绝不在主库执行 FTWRL。

---

<a id="s03"></a>

## 03 · 表级锁

### 表锁（Table Lock）

```sql
LOCK TABLES t READ;   -- 读锁：当前会话只能读 t，其他会话可读不可写
LOCK TABLES t WRITE;  -- 写锁：当前会话可读写，其他会话不能读也不能写
UNLOCK TABLES;        -- 释放
```

> InnoDB 几乎不需要手动加表锁。如果你在 InnoDB 上用 `LOCK TABLES`，说明设计有问题。

### MDL（Metadata Lock）—— 隐形杀手

MDL 不需要手动加，MySQL 5.5+ **自动**在访问表时加 MDL：

| 操作 | MDL 类型 | 说明 |
|------|---------|------|
| SELECT / INSERT / UPDATE / DELETE | **MDL 读锁** | 防止查询期间表结构被修改 |
| ALTER TABLE / DROP TABLE | **MDL 写锁** | 修改表结构时防止其他会话读写 |

**MDL 的致命连锁阻塞**：

```mermaid
sequenceDiagram
    participant TX1 as 长事务 TX1
    participant MySQL as MySQL
    participant DBA as DBA
    participant TX2 as 后续 SELECT
    TX1 ->> MySQL: BEGIN; SELECT * FROM t WHERE id=1;
    Note over MySQL: TX1 持有 MDL 读锁（事务不提交不释放）
    DBA ->> MySQL: ALTER TABLE t ADD COLUMN age INT;
    Note over MySQL: ❌ 需要 MDL 写锁，被 TX1 阻塞
    TX2 ->> MySQL: SELECT * FROM t WHERE id=2;
    Note over MySQL: ❌ MDL 读锁排在写锁后面，也被阻塞！
    Note over MySQL: 💥 级联效应：所有后续查询全阻塞
```

**安全做 DDL 的方案**：

```sql
-- 方法一：先杀掉长事务
SELECT trx_mysql_thread_id, trx_started FROM information_schema.INNODB_TRX
WHERE TIME_TO_SEC(TIMEDIFF(NOW(), trx_started)) > 60;
-- 找到后 KILL <thread_id>;
```

```bash
# 方法二：pt-online-schema-change（Percona）
pt-online-schema-change --alter "ADD COLUMN age INT" D=mydb,t=mytable --execute
# 方法三：gh-ost（GitHub）
gh-ost --alter "ADD COLUMN age INT" --database=mydb --table=mytable --execute
```

### 意向锁（Intention Lock）

InnoDB **自动加的表级锁**，用于快速判断表中是否有行锁：

| 意向锁 | 触发操作 | 含义 |
|--------|---------|------|
| **IS**（Intention Shared） | `SELECT ... LOCK IN SHARE MODE` | "我要在某些行上加共享锁" |
| **IX**（Intention Exclusive） | `FOR UPDATE` / INSERT / UPDATE / DELETE | "我要在某些行上加排他锁" |

**兼容矩阵**：

|  | IS | IX | S（表锁） | X（表锁） |
|--|----|----|----------|----------|
| **IS** | ✅ | ✅ | ✅ | ❌ |
| **IX** | ✅ | ✅ | ❌ | ❌ |
| **S** | ✅ | ❌ | ✅ | ❌ |
| **X** | ❌ | ❌ | ❌ | ❌ |

> **核心目的**：没有意向锁 → 加表锁前要逐行检查行锁（O(n)）。有意向锁 → 只需检查表上的 IS/IX（O(1)）。

### AUTO-INC 锁

| 模式 | innodb_autoinc_lock_mode | 性能 | 自增连续性 | 主从安全 |
|------|--------------------------|------|-----------|---------|
| 传统 | 0 | ⭐ | ✅ 连续 | ✅ |
| 连续 | 1（5.x 默认） | ⭐⭐ | ✅ 简单INSERT连续 | ✅ |
| 交错 | 2（8.0 默认） | ⭐⭐⭐ | ❌ 可能不连续 | ⚠️ 需 ROW binlog |

---

<a id="s04"></a>

## 04 · 行锁（Row-Level Locks）

> **InnoDB 行锁的本质**：行锁是加在**索引**上的，不是加在数据行上！没用到索引 → 全表扫描 → 锁住所有扫描到的索引记录 ≈ 锁表！

### Record Lock（记录锁）

锁住**某一条索引记录**，不锁间隙。

```sql
-- id 是主键，值有 5, 10, 15。对 id=10 加 Record Lock：
SELECT * FROM t WHERE id = 10 FOR UPDATE;
-- 只锁 id=10，不影响 id=5 或 id=15
```

### Gap Lock（间隙锁）

锁住索引记录之间的**间隙（开区间）**，防止其他事务往间隙里插入新记录。

```sql
-- id 值有 5, 10, 15，间隙为：(-∞,5), (5,10), (10,15), (15,+∞)
SELECT * FROM t WHERE id = 7 FOR UPDATE;
-- id=7 不存在 → 锁住 (5,10) 间隙
-- 其他事务不能 INSERT id=6,7,8,9，但可以操作 id=5 和 id=10
```

> Gap Lock **只在 RR 隔离级别**存在。RC 下没有 Gap Lock。Gap Lock 之间不冲突——唯一目的是**阻止 INSERT**。

### Next-Key Lock = Record Lock + Gap Lock

锁住一个**左开右闭区间**：(前一条记录, 当前记录]。

```sql
-- id 值有 5, 10, 15
-- Next-Key Lock 区间：(-∞, 5], (5, 10], (10, 15], (15, +∞)
-- 对 id=10 的 Next-Key Lock → 锁住 (5, 10] = Gap(5,10) + Record(10)
```

> **InnoDB 在 RR 下的默认加锁类型就是 Next-Key Lock**，这是防止幻读的关键。

### Insert Intention Lock（插入意向锁）

特殊的 Gap Lock，允许**同一间隙不同位置**的并发插入：

```sql
-- 间隙 (5, 10) 中：
-- TX1: INSERT INTO t VALUES (6, ...);  → 位置 6
-- TX2: INSERT INTO t VALUES (8, ...);  → 位置 8
-- ✅ 不冲突！但如果间隙上有 Gap Lock → 插入意向锁被阻塞
```

### 行锁全景对比

```mermaid
graph LR
    subgraph "索引记录：5, 10, 15"
        A["..."] --- B["5"] --- C["10"] --- D["15"] --- E["..."]
    end
    subgraph "三种行锁"
        RL["Record Lock：锁 id=10"]
        GL["Gap Lock：锁 (5,10)"]
        NKL["Next-Key Lock：锁 (5,10]"]
    end
    style RL fill:#d5f5e3,stroke:#27ae60
    style GL fill:#fdebd0,stroke:#e67e22
    style NKL fill:#d6eaf8,stroke:#2980b9
```

---

<a id="s05"></a>

## 05 · 加锁规则

### 两个原则 + 两个优化

| 类型 | 内容 |
|------|------|
| **原则一** | 加锁的基本单位是 **Next-Key Lock**（左开右闭区间） |
| **原则二** | 查找过程中**访问到的对象**才会加锁（覆盖索引不回表就不锁主键） |
| **优化一** | 唯一索引等值查询命中记录 → Next-Key Lock 退化为 **Record Lock** |
| **优化二** | 等值查询向右遍历到不满足条件的记录 → Next-Key Lock 退化为 **Gap Lock** |

### 具体场景分析

```sql
CREATE TABLE t (
    id INT PRIMARY KEY, name VARCHAR(20), age INT, KEY idx_age (age)
) ENGINE=InnoDB;
-- 数据：(5,'A',3), (10,'B',7), (15,'C',11), (20,'D',11), (25,'E',20)
```

**场景一：唯一索引等值 —— 记录存在**

```sql
SELECT * FROM t WHERE id = 10 FOR UPDATE;
-- 原则一：Next-Key Lock (5, 10]
-- 优化一：唯一索引等值命中 → Record Lock on id=10
```

```mermaid
graph LR
    A["5"] --- B["<b>10 🔒</b>"] --- C["15"]
    style B fill:#d5f5e3,stroke:#27ae60
```

**场景二：唯一索引等值 —— 记录不存在**

```sql
SELECT * FROM t WHERE id = 12 FOR UPDATE;
-- 原则一：Next-Key Lock (10, 15]
-- 优化二：id=15 ≠ 12 → Gap Lock (10, 15)
```

```mermaid
graph LR
    A["10"] --- B["<b>(10,15) 🔒</b>"] --- C["15"]
    style B fill:#fdebd0,stroke:#e67e22
```

**场景三：普通索引等值**

```sql
SELECT * FROM t WHERE age = 11 FOR UPDATE;
-- idx_age 上：Next-Key Lock (7, 11]
-- 继续右遍历到 age=20：退化为 Gap Lock (11, 20)
-- 回表主键：Record Lock on id=15, id=20
-- 结论：idx_age (7,11] + (11,20)，主键 Record Lock id=15 和 id=20
```

```mermaid
graph LR
    subgraph "idx_age 索引锁范围"
        L1["Next-Key (7,11]"] --- L2["Gap (11,20)"]
    end
    style L1 fill:#d6eaf8,stroke:#2980b9
    style L2 fill:#fdebd0,stroke:#e67e22
```

**场景四：范围查询**

```sql
SELECT * FROM t WHERE id >= 10 AND id < 15 FOR UPDATE;
-- id=10：等值命中 → Record Lock on id=10
-- 继续右遍历 id=15：Next-Key Lock (10, 15]（范围查询不退化）
-- 结论：Record Lock id=10 + Next-Key Lock (10, 15]
```

```mermaid
graph LR
    A["5"] --- B["<b>10 🔒</b>"] --- C["<b>(10,15] 🔒</b>"] --- D["20"]
    style B fill:#d5f5e3,stroke:#27ae60
    style C fill:#d6eaf8,stroke:#2980b9
```

---

<a id="s06"></a>

## 06 · 死锁

### 死锁产生：两个事务以不同顺序加锁

```sql
-- TX1                                  -- TX2
BEGIN;                                  BEGIN;
UPDATE account SET balance=balance-10   UPDATE account SET balance=balance-10
  WHERE id=1;  -- 锁住 id=1 ✅           WHERE id=2;  -- 锁住 id=2 ✅
UPDATE account SET balance=balance+10   UPDATE account SET balance=balance+10
  WHERE id=2;  -- 等待 id=2 ⏳             WHERE id=1;  -- 等待 id=1 ⏳
-- 💀 死锁！TX1 等 TX2，TX2 等 TX1
```

```mermaid
graph LR
    TX1["TX1：持有 id=1"] -->|"等待 id=2"| TX2["TX2：持有 id=2"]
    TX2 -->|"等待 id=1"| TX1
    style TX1 fill:#fadbd8,stroke:#e74c3c
    style TX2 fill:#fadbd8,stroke:#e74c3c
```

### InnoDB 死锁处理

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `innodb_deadlock_detect` | **ON** | wait-for graph 检测环路，立即回滚代价最小的事务 |
| `innodb_lock_wait_timeout` | **50s** | 兜底超时（检测关闭时生效） |

> **热点行注意**：大量事务更新同一行时，死锁检测本身成为瓶颈（O(n^2)），可在应用层排队。

### 查看死锁信息

```sql
SHOW ENGINE INNODB STATUS\G
-- 找 "LATEST DETECTED DEADLOCK" 段：
--   (1) TRANSACTION ... WAITING FOR THIS LOCK TO BE GRANTED
--   (2) TRANSACTION ... HOLDS THE LOCK(S)
--   WE ROLL BACK TRANSACTION (2)

SET GLOBAL innodb_print_all_deadlocks = ON;  -- 记录所有死锁到错误日志
```

### 死锁预防策略

| 策略 | 说明 | 优先级 |
|------|------|--------|
| **固定加锁顺序** | 所有事务按 id 升序访问行，打破循环等待 | ⭐⭐⭐⭐⭐ |
| **保持事务短小** | 减少持锁时间，缩小死锁窗口 | ⭐⭐⭐⭐⭐ |
| **合理使用索引** | 无索引 → 全表扫描 → 锁一堆行 → 死锁概率飙升 | ⭐⭐⭐⭐ |
| **降低隔离级别** | RR → RC，消除 Gap Lock，减少锁冲突 | ⭐⭐⭐ |
| **应用层重试** | 捕获错误码 1213，随机退避后自动重试 | ⭐⭐⭐⭐ |

---

<a id="s07"></a>

## 07 · 乐观锁与悲观锁

### 悲观锁（Pessimistic Lock）—— "一定会冲突，先加锁"

```sql
-- 排他锁（X Lock）
BEGIN;
SELECT * FROM t WHERE id = 1 FOR UPDATE;
UPDATE t SET stock = stock - 1 WHERE id = 1;
COMMIT;

-- 共享锁（S Lock）
SELECT * FROM t WHERE id = 1 LOCK IN SHARE MODE;

-- MySQL 8.0 新语法
SELECT * FROM t WHERE id = 1 FOR UPDATE NOWAIT;       -- 拿不到锁立即报错
SELECT * FROM t WHERE id = 1 FOR UPDATE SKIP LOCKED;  -- 跳过被锁的行
```

### 乐观锁（Optimistic Lock）—— "不会冲突，提交时检测"

```sql
-- 方式一：版本号机制
SELECT stock, version FROM t WHERE id = 1;  -- 读到 stock=10, version=5
UPDATE t SET stock = stock - 1, version = version + 1
WHERE id = 1 AND version = 5;
-- 影响行数=1→成功，=0→被改过，需重试

-- 方式二：CAS（注意 ABA 问题）
UPDATE t SET stock = stock - 1 WHERE id = 1 AND stock = 10;
```

### 选型决策

```mermaid
graph TB
    Q1{"并发写多还是读多？"}
    Q1 -->|"读多写少"| OPT["乐观锁 version"]
    Q1 -->|"写多冲突频繁"| PESS["悲观锁 FOR UPDATE"]
    Q1 -->|"超高并发秒杀"| SPECIAL["Redis 预扣 + 乐观锁兜底"]
    style OPT fill:#d5f5e3,stroke:#27ae60
    style PESS fill:#fdebd0,stroke:#e67e22
    style SPECIAL fill:#d6eaf8,stroke:#2980b9
```

| 维度 | 悲观锁 | 乐观锁 |
|------|--------|--------|
| **加锁时机** | 操作前加锁 | 提交时检测冲突 |
| **实现方式** | `FOR UPDATE` / `LOCK IN SHARE MODE` | version 字段 / CAS |
| **适用场景** | 写多、冲突频繁 | 读多、冲突罕见 |
| **性能** | 持锁等待，吞吐低 | 无锁，吞吐高 |
| **风险** | ⚠️ 死锁 | ⚠️ 重试风暴 |

> **[百万并发秒杀系统](../../DevOps/系统设计/百万并发秒杀系统.md) 最佳实践**：Redis Lua 原子预扣库存（挡住 99%）→ MQ 削峰 → 消费者悲观锁写 MySQL，冲突概率极低。

---

<a id="s08"></a>

## 08 · 生产排查工具

### 查看当前锁（MySQL 8.0+）

```sql
-- 所有数据锁
SELECT ENGINE_TRANSACTION_ID, OBJECT_NAME, INDEX_NAME,
       LOCK_TYPE, LOCK_MODE, LOCK_STATUS, LOCK_DATA
FROM performance_schema.data_locks;

-- 锁等待关系
SELECT * FROM performance_schema.data_lock_waits;

-- MySQL 5.7（已废弃）
SELECT * FROM information_schema.INNODB_LOCKS;
SELECT * FROM information_schema.INNODB_LOCK_WAITS;
```

### InnoDB 状态 & sys 视图

```sql
-- 最全面的锁诊断
SHOW ENGINE INNODB STATUS\G
-- 关注："LOCK WAIT"=等锁，"locks rec but not gap"=Record Lock
--       "locks gap before rec"=Gap Lock，"lock_mode X"=Next-Key Lock

-- sys 库（最直观：谁在等谁）
SELECT * FROM sys.innodb_lock_waits\G
-- 关键字段：waiting_query / blocking_trx_id / locked_table
```

### 排查流程

```mermaid
graph TB
    START["线上告警：大量查询超时"]
    START --> STEP1["SHOW PROCESSLIST<br/>找 State=Locked 的连接"]
    STEP1 --> STEP2["sys.innodb_lock_waits<br/>找阻塞者和被阻塞者"]
    STEP2 --> STEP3{"阻塞者还在执行？"}
    STEP3 -->|"在执行"| STEP4A["等待或 KILL"]
    STEP3 -->|"空闲事务"| STEP4B["立即 KILL 回收锁"]
    STEP4A --> STEP5["事后复盘：优化索引 / 缩短事务"]
    STEP4B --> STEP5
    style START fill:#fadbd8,stroke:#e74c3c
    style STEP5 fill:#d5f5e3,stroke:#27ae60
```

---

<a id="s09"></a>

## 09 · 知识地图

| 课次 | 主题 | 笔记链接 | 与锁机制的关联 |
|-----|------|---------|---------------|
| 13.01 | 索引与 B+ 树 | [MySQL 索引与 B+ 树](Day01-索引与B+树.md) | 行锁加在索引上，无索引 = 锁表 |
| 13.02 | 事务与 MVCC | [MySQL 事务与 MVCC](Day02-事务与MVCC.md) | MVCC 快照读无锁，当前读才加锁 |
| **13.03** | **锁机制** | **本文** | -- |
| 13.04 | 高可用与分库分表 | [MySQL 高可用与分库分表](Day04-高可用与分库分表.md) | 分库分表后的分布式死锁问题 |
| 13.05 | 慢查询优化 | [MySQL 慢查询与执行计划](Day05-慢查询优化.md) | 锁等待 = 慢查询的常见原因 |
| 主 Vault | 分布式锁 | [分布式锁](../分布式系统/分布式锁.md) | MySQL 行锁 → Redis 分布式锁 → etcd |
| 主 Vault | 秒杀系统 | [百万并发秒杀系统](../../DevOps/系统设计/百万并发秒杀系统.md) | 库存扣减的锁选型：悲观/乐观/Redis |

---

[← 上一篇 · MySQL 事务与 MVCC](Day02-事务与MVCC.md) · [本单元目录](../../CATALOG.md#unit-13) · [下一篇 · MySQL 高可用与分库分表 →](Day04-高可用与分库分表.md)
