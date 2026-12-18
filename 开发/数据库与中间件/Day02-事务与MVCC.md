# MySQL 事务与 MVCC

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [13 数据库与中间件](../../CATALOG.md#unit-13) · 第 02 课

> **学习目标**　同一行数据在两个事务中为什么可能读到不同版本？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 全景：事务知识地图](#s01)
- [02 · ACID 四大特性](#s02)
- [03 · 四种隔离级别](#s03)
- [04 · MVCC 核心原理](#s04)
- [05 · RC vs RR 的 MVCC 差异](#s05)
- [06 · 幻读问题深度](#s06)
- [07 · undo log 与 redo log](#s07)
- [08 · 生产配置建议](#s08)
- [09 · 知识地图](#s09)

</details>

> **延伸阅读**　事务是数据库的心脏。[MySQL 索引与 B+ 树](Day01-索引与B+树.md)决定"怎么快速找到数据"，事务决定"怎么安全地读写数据"。隔离级别的实现依赖 MVCC + [MySQL 锁与并发控制](Day03-锁机制.md)。undo/redo log 影响 [MySQL 慢查询与执行计划](Day05-慢查询优化.md) 和崩溃恢复。事务的正确使用关联 [分布式锁](../分布式系统/分布式锁.md) 和 [幂等性](../分布式系统/幂等性.md) 设计。

---

<a id="s01"></a>

## 01 · 全景：事务知识地图

```mermaid
graph TB
    ACID["ACID 四大特性"] --> A["Atomicity 原子性<br/>undo log"]
    ACID --> C["Consistency 一致性<br/>约束 + 应用逻辑"]
    ACID --> I["Isolation 隔离性<br/>MVCC + 锁"]
    ACID --> D["Durability 持久性<br/>redo log + WAL"]

    I --> ISO["四种隔离级别"]
    ISO --> RU["READ UNCOMMITTED"]
    ISO --> RC["READ COMMITTED"]
    ISO --> RR["REPEATABLE READ<br/>（MySQL 默认）"]
    ISO --> SE["SERIALIZABLE"]

    I --> MVCC["MVCC 实现"]
    MVCC --> HIDDEN["隐藏列<br/>DB_TRX_ID / DB_ROLL_PTR"]
    MVCC --> UNDO["undo log 版本链"]
    MVCC --> RV["Read View<br/>可见性判断"]

    A --> UNDOLOG["undo log"]
    D --> REDOLOG["redo log"]
    REDOLOG --> WAL["Write-Ahead Logging"]
    REDOLOG --> BINLOG["binlog 两阶段提交"]

    style ACID fill:#d6eaf8,stroke:#2980b9
    style MVCC fill:#d5f5e3,stroke:#27ae60
    style ISO fill:#fdebd0,stroke:#e67e22
    style UNDOLOG fill:#fadbd8,stroke:#e74c3c
    style REDOLOG fill:#fadbd8,stroke:#e74c3c
```

---

<a id="s02"></a>

## 02 · ACID 四大特性

### Atomicity（原子性）—— undo log 保证

事务中的操作要么全部成功，要么全部回滚。MySQL 通过 **undo log** 实现：每次修改前先记录旧值，回滚时逆向恢复。

```sql
BEGIN;
UPDATE account SET balance = balance - 100 WHERE user = 'A';  -- undo: balance + 100
UPDATE account SET balance = balance + 100 WHERE user = 'B';  -- undo: balance - 100
ROLLBACK;  -- 用 undo log 把 A 的 balance 恢复
```

### Consistency（一致性）—— 约束 + 应用逻辑

一致性是**目的**，不是手段。数据库层面通过主键、外键、唯一约束保证；应用层面通过业务逻辑保证。AID 三个特性共同服务于 C。

### Isolation（隔离性）—— MVCC + 锁

多个事务并发执行时互不干扰。InnoDB 通过 **MVCC** 实现快照读的隔离，通过**锁**（[MySQL 锁与并发控制](Day03-锁机制.md)）实现当前读的隔离。

### Durability（持久性）—— redo log + WAL

事务一旦提交，数据永久保存。InnoDB 采用 **WAL（Write-Ahead Logging）**：先写 redo log，再修改 Buffer Pool。即使崩溃，也能通过 redo log 恢复已提交事务。

```mermaid
graph LR
    subgraph ACID_MAP ["ACID ↔ 实现机制"]
        direction LR
        A_BOX["A 原子性"] -->|"保证回滚"| UNDO["undo log"]
        C_BOX["C 一致性"] -->|"最终目的"| ALL["AID + 约束"]
        I_BOX["I 隔离性"] -->|"快照读"| MVCC_BOX["MVCC"]
        I_BOX -->|"当前读"| LOCK["锁机制"]
        D_BOX["D 持久性"] -->|"崩溃恢复"| REDO["redo log + WAL"]
    end

    style A_BOX fill:#fadbd8,stroke:#e74c3c
    style C_BOX fill:#d5f5e3,stroke:#27ae60
    style I_BOX fill:#d6eaf8,stroke:#2980b9
    style D_BOX fill:#fdebd0,stroke:#e67e22
```

---

<a id="s03"></a>

## 03 · 四种隔离级别

### 隔离级别总览

| 隔离级别 | 脏读 | 不可重复读 | 幻读 | 实现方式 |
|---------|------|-----------|------|---------|
| **READ UNCOMMITTED** | ✅ 可能 | ✅ 可能 | ✅ 可能 | 无 MVCC，直接读最新版本 |
| **READ COMMITTED (RC)** | ❌ 不会 | ✅ 可能 | ✅ 可能 | 每次 SELECT 生成新 Read View |
| **REPEATABLE READ (RR)** | ❌ 不会 | ❌ 不会 | ⚠️ 部分解决 | 首次 SELECT 生成 Read View，后续复用 |
| **SERIALIZABLE** | ❌ 不会 | ❌ 不会 | ❌ 不会 | 所有读变为 `SELECT ... LOCK IN SHARE MODE` |

> **MySQL InnoDB 默认隔离级别是 RR**。Oracle/PostgreSQL 默认是 RC。

```sql
-- 查看 / 设置隔离级别
SELECT @@transaction_isolation;
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
```

### 脏读（Dirty Read）—— 读到未提交数据

一个事务读到另一个事务**尚未提交**的修改。如果那个事务最终回滚了，读到的就是一个"从未存在过"的幽灵值。

```sql
-- 隔离级别: READ UNCOMMITTED
-- 事务A                                         事务B
BEGIN;
UPDATE account SET balance = 200 WHERE id = 1;  -- 原值 100
                                                 BEGIN;
                                                 SELECT balance FROM account WHERE id = 1;
                                                 -- → 读到 200（脏数据！）
                                                 COMMIT;
ROLLBACK;  -- 事务A 回滚！balance 恢复为 100
-- 事务B 拿到的 200 从未真正存在过 → 脏读
```

### 不可重复读（Non-Repeatable Read）—— 同一行被改了

同一事务内，两次读同一行结果不同——中间被其他**已提交**事务修改了。

```sql
-- 隔离级别: READ COMMITTED
-- 事务A                                         事务B
BEGIN;
SELECT balance FROM account WHERE id = 1;       -- → 100
                                                 BEGIN;
                                                 UPDATE account SET balance = 200 WHERE id = 1;
                                                 COMMIT;
SELECT balance FROM account WHERE id = 1;       -- → 200（不一致！）
COMMIT;
```

### 幻读（Phantom Read）—— 行数变了

同一事务内，两次范围查询返回的**行数不同**——其他事务插入了新行。注意区别：不可重复读是"值变了"，幻读是"行数变了"。

```sql
-- 隔离级别: READ COMMITTED
-- 事务A                                         事务B
BEGIN;
SELECT * FROM account WHERE balance > 100;      -- → 2 行
                                                 BEGIN;
                                                 INSERT INTO account (id, balance) VALUES (99, 500);
                                                 COMMIT;
SELECT * FROM account WHERE balance > 100;      -- → 3 行（幽灵行！）
COMMIT;
```

---

<a id="s04"></a>

## 04 · MVCC 核心原理

MVCC（Multi-Version Concurrency Control）让读操作不加锁，通过版本链 + Read View 实现快照读，大幅提升并发性能。

### 隐藏列

| 隐藏列 | 大小 | 说明 |
|--------|------|------|
| **DB_TRX_ID** | 6 字节 | 最后一次修改该行的事务 ID |
| **DB_ROLL_PTR** | 7 字节 | 回滚指针，指向 undo log 中该行的上一个版本 |
| **DB_ROW_ID** | 6 字节 | 隐藏主键（仅在表没有定义主键时自动生成） |

### undo log 版本链

每次 UPDATE，InnoDB 把旧版本写入 undo log，通过 DB_ROLL_PTR 串成链表：

```mermaid
graph LR
    subgraph CURRENT ["当前行（Buffer Pool）"]
        V3["name='王五'<br/>DB_TRX_ID=300<br/>DB_ROLL_PTR→"]
    end

    subgraph UNDO ["undo log 版本链"]
        V2["name='李四'<br/>DB_TRX_ID=200<br/>DB_ROLL_PTR→"]
        V1["name='张三'<br/>DB_TRX_ID=100<br/>DB_ROLL_PTR=NULL"]
    end

    V3 -->|"roll_ptr"| V2
    V2 -->|"roll_ptr"| V1

    style CURRENT fill:#d6eaf8,stroke:#2980b9
    style UNDO fill:#fdebd0,stroke:#e67e22
```

- 事务 100：INSERT name='张三'
- 事务 200：UPDATE name='李四'（'张三' 进入 undo log）
- 事务 300：UPDATE name='王五'（'李四' 进入 undo log）

### Read View 结构

| 字段 | 含义 |
|------|------|
| **m_ids** | 创建 Read View 时，系统中所有**活跃（未提交）**事务的 ID 列表 |
| **min_trx_id** | m_ids 中的最小值（最早的活跃事务） |
| **max_trx_id** | 系统下一个将要分配的事务 ID（当前最大事务 ID + 1） |
| **creator_trx_id** | 创建该 Read View 的事务自身 ID |

### 可见性判断算法

```mermaid
graph TD
    START["读取行的 DB_TRX_ID"] --> Q1{"trx_id == creator_trx_id ?"}
    Q1 -->|"是"| VISIBLE1["✅ 可见（自己修改的）"]
    Q1 -->|"否"| Q2{"trx_id < min_trx_id ?"}
    Q2 -->|"是"| VISIBLE2["✅ 可见（创建前已提交）"]
    Q2 -->|"否"| Q3{"trx_id >= max_trx_id ?"}
    Q3 -->|"是"| INVISIBLE1["❌ 不可见（创建后才开启）"]
    Q3 -->|"否"| Q4{"trx_id 在 m_ids 中 ?"}
    Q4 -->|"是"| INVISIBLE2["❌ 不可见（还未提交）"]
    Q4 -->|"否"| VISIBLE3["✅ 可见（已提交）"]

    INVISIBLE1 -->|"沿 roll_ptr<br/>找上一版本"| START
    INVISIBLE2 -->|"沿 roll_ptr<br/>找上一版本"| START

    style VISIBLE1 fill:#d5f5e3,stroke:#27ae60
    style VISIBLE2 fill:#d5f5e3,stroke:#27ae60
    style VISIBLE3 fill:#d5f5e3,stroke:#27ae60
    style INVISIBLE1 fill:#fadbd8,stroke:#e74c3c
    style INVISIBLE2 fill:#fadbd8,stroke:#e74c3c
```

**四步口诀**：① 自己改的→可见 ② 老事务→可见 ③ 新事务→不可见 ④ 中间地带→查 m_ids

### 具体示例：三个事务的可见性

| 事务 | 事务 ID | 状态 |
|------|---------|------|
| 事务 A | 100 | 活跃 |
| 事务 B | 200 | 已提交 |
| 事务 C | 300 | 活跃 |

**事务 A 执行 SELECT，生成 Read View**：m_ids=[100,300]，min=100，max=301，creator=100

**某行版本链**：trx_id=300（'王五'）→ trx_id=200（'李四'）→ trx_id=50（'张三'）

**判断过程**：
1. trx_id=300：300 在 m_ids 中 → **不可见**，沿 roll_ptr 往下
2. trx_id=200：200 不在 m_ids 中 → **可见！** 事务 A 读到 **'李四'**

> 事务 B（trx_id=200）在 min 和 max 之间但已提交，不在 m_ids 中，所以可见。这就是 MVCC 的精髓——**不加锁也能读到一致的快照**。

---

<a id="s05"></a>

## 05 · RC vs RR 的 MVCC 差异

| 维度 | RC（Read Committed） | RR（Repeatable Read） |
|------|---------------------|----------------------|
| **Read View** | 每次 SELECT 生成新的 | 首次 SELECT 生成，后续复用 |
| **看到的数据** | 能看到其他事务最新提交 | 始终看到首次 SELECT 时的快照 |

```sql
-- 初始: id=1, balance=100

-- ====== RC ======                          -- ====== RR ======
BEGIN;                                        BEGIN;
SELECT balance ... WHERE id=1; -- → 100       SELECT balance ... WHERE id=1; -- → 100
  -- 事务B: UPDATE balance=200, COMMIT          -- 事务B: UPDATE balance=200, COMMIT
SELECT balance ... WHERE id=1; -- → 200       SELECT balance ... WHERE id=1; -- → 100
-- RC 新建 Read View，看到 200                   -- RR 复用 Read View，看不到 200
COMMIT;                                       COMMIT;
```

---

<a id="s06"></a>

## 06 · 幻读问题深度

### 快照读 vs 当前读

| 读取类型 | SQL 示例 | RR 下幻读？ |
|---------|---------|------------|
| **快照读** | `SELECT ...` | ❌ MVCC 防住了 |
| **当前读** | `SELECT ... FOR UPDATE` / `UPDATE` / `INSERT` | ⚠️ 可能 |

### MVCC 不能完全解决幻读

```sql
-- RR 隔离级别
-- 事务A                                         事务B
BEGIN;                                            BEGIN;
SELECT * FROM account WHERE id=5;                -- → 空
                                                  INSERT INTO account (id, balance) VALUES (5, 500);
                                                  COMMIT;
INSERT INTO account (id, balance) VALUES (5, 500);
-- → ERROR 1062: Duplicate entry '5'
-- 明明刚查不存在，插入却报重复！

SELECT * FROM account WHERE id=5;               -- → 还是空（快照读）
SELECT * FROM account WHERE id=5 FOR UPDATE;     -- → 返回 (5, 500)（当前读！）
```

### InnoDB 终极方案：Next-Key Lock

```mermaid
graph LR
    subgraph LOCK_RANGE ["Next-Key Lock = Gap Lock + Record Lock"]
        GAP["Gap Lock<br/>锁住间隙<br/>防止 INSERT"]
        RECORD["Record Lock<br/>锁住记录<br/>防止 UPDATE/DELETE"]
        NKL["Next-Key Lock<br/>左开右闭区间"]
    end

    style GAP fill:#fdebd0,stroke:#e67e22
    style RECORD fill:#d6eaf8,stroke:#2980b9
    style NKL fill:#d5f5e3,stroke:#27ae60
```

```sql
-- account 表有 id: 1, 5, 10, 15
BEGIN;
SELECT * FROM account WHERE id > 5 AND id < 12 FOR UPDATE;
-- Next-Key Lock 锁住 (5, 10] 和 (10, 15)
-- 事务B INSERT id=8 → 被 Gap Lock 阻塞！→ 参考 [[Day03-锁机制]]
```

> **结论**：RR 下 **MVCC 解决快照读幻读** + **Next-Key Lock 解决当前读幻读**。但"先快照读后写入"的边界 case 需要开发者主动用 `SELECT ... FOR UPDATE` 加锁。

---

<a id="s07"></a>

## 07 · undo log 与 redo log

### undo log

两大作用：**事务回滚** + **MVCC 版本链**。

| 类型 | 触发 | 存储内容 | 回滚方式 |
|------|------|---------|---------|
| **INSERT undo** | INSERT | 新行主键 | 按主键 DELETE |
| **UPDATE undo** | UPDATE / DELETE | 旧列值 | 用旧值还原 |

```sql
-- INSERT 操作的 undo log
INSERT INTO user (id, name) VALUES (1, '张三');
-- undo: DELETE FROM user WHERE id = 1

-- UPDATE 操作的 undo log
UPDATE user SET name = '李四' WHERE id = 1;
-- undo: UPDATE user SET name = '张三' WHERE id = 1
```

**Purge 清理**：当没有 Read View 需要访问某个 undo 版本时，purge 线程清理。**长事务导致 undo log 无法清理 → 磁盘膨胀**。

### redo log 与 WAL

```mermaid
graph TD
    TX["事务 UPDATE"] --> BP["修改 Buffer Pool<br/>（内存脏页）"]
    TX --> RLB["写 redo log buffer"]
    RLB --> OSC["write() → OS Cache"]
    OSC --> DISK["fsync() → 磁盘"]
    BP -.->|"后台 Checkpoint"| DISKPAGE["磁盘数据页"]
    CRASH["💥 崩溃恢复"] -->|"重放 redo log"| DISKPAGE

    style TX fill:#d6eaf8,stroke:#2980b9
    style DISK fill:#d5f5e3,stroke:#27ae60
    style CRASH fill:#fadbd8,stroke:#e74c3c
```

**WAL 意义**：数据页修改是随机 IO，redo log 是顺序写。先写 redo log 再异步刷脏页，随机写变顺序写，性能大增。

**innodb_flush_log_at_trx_commit**：

| 值 | 行为 | 安全 | 性能 |
|----|------|------|------|
| **0** | 每秒 fsync，提交时不操作 | ⚠️ 丢 1 秒 | 🚀 最快 |
| **1** | 每次提交都 fsync | ✅ **不丢** | 🐌 最慢（默认） |
| **2** | 提交时 write 到 OS Cache，每秒 fsync | ⚠️ OS 崩溃丢 1 秒 | 🏃 折中 |

> **口诀**：`0`=啥都不管，`1`=每次都刷（最安全），`2`=交给 OS

### binlog vs redo log

| 维度 | **binlog** | **redo log** |
|------|-----------|-------------|
| **所属层** | Server 层（所有引擎） | InnoDB 引擎层 |
| **日志类型** | 逻辑日志（SQL / 行变更） | 物理日志（数据页修改） |
| **写入方式** | 追加写入（Append-Only） | 循环写入（Circular Write） |
| **用途** | 主从复制、Point-in-Time Recovery | Crash Recovery |

### 两阶段提交（2PC）

```mermaid
sequenceDiagram
    participant TX as 事务
    participant REDO as redo log
    participant BIN as binlog

    TX ->> REDO: ① Prepare：写 redo log（状态=prepare）
    TX ->> BIN: ② 写 binlog 到磁盘
    TX ->> REDO: ③ Commit：redo log 改为 commit

    Note over REDO,BIN: 崩溃恢复：prepare + 有 binlog → 提交
    Note over REDO,BIN: 崩溃恢复：prepare + 无 binlog → 回滚
```

```
先 redo 后 binlog → redo 成功 binlog 没写 → 主库有从库没有 → 不一致！
先 binlog 后 redo → binlog 成功 redo 没写 → 主库没有从库有 → 不一致！
两阶段提交 → 要么都有，要么都没有 → 一致！
```

---

<a id="s08"></a>

## 08 · 生产配置建议

### 关键参数

```sql
-- 数据安全"双 1 配置"（金融场景必选）
SET GLOBAL innodb_flush_log_at_trx_commit = 1;
SET GLOBAL sync_binlog = 1;

-- 事务超时
SET GLOBAL innodb_lock_wait_timeout = 50;    -- 行锁等待超时（秒）
```

### 长事务检测

**危害**：undo log 膨胀 + 行锁阻塞连接池耗尽 + 版本链过长查询变慢

```sql
-- 查找运行超过 60 秒的长事务
SELECT trx_id, trx_state, trx_started,
    TIMESTAMPDIFF(SECOND, trx_started, NOW()) AS running_sec,
    trx_query, trx_rows_locked
FROM information_schema.innodb_trx
WHERE TIMESTAMPDIFF(SECOND, trx_started, NOW()) > 60
ORDER BY trx_started ASC;
```

```bash
#!/bin/bash
# 定时脚本告警长事务
LONG_TRX=$(mysql -e "SELECT COUNT(*) FROM information_schema.innodb_trx
  WHERE TIMESTAMPDIFF(SECOND, trx_started, NOW()) > 60;" -sN)
[ "$LONG_TRX" -gt 0 ] && echo "[ALERT] $LONG_TRX 个长事务超 60s" | \
  curl -X POST "https://webhook.example.com/alert" -d @-
```

### 最佳实践

| 实践 | 说明 |
|------|------|
| **避免大事务** | 单次不超过 1 万行，大批量拆分小事务 |
| **尽快提交** | 不要在事务中做 RPC 调用或等用户输入 |
| **autocommit=1** | 防止无意中开启长事务 |
| **双 1 配置** | `flush_log=1` + `sync_binlog=1` |
| **监控 innodb_trx** | 定时扫描长事务，超阈值告警 |
| **独立 undo 表空间** | 设置 `innodb_undo_tablespaces`，便于 purge 回收 |

---

<a id="s09"></a>

## 09 · 知识地图

| 本文主题 | 关联知识点 | 关联笔记 | 关系说明 |
|---------|----------|---------|---------|
| ACID 原子性 | undo log 回滚机制 | [MySQL 索引与 B+ 树](Day01-索引与B+树.md) | 回滚需通过索引定位原始记录 |
| ACID 隔离性 | 行锁、Gap Lock、Next-Key Lock | [MySQL 锁与并发控制](Day03-锁机制.md) | MVCC 解决快照读，锁解决当前读 |
| ACID 持久性 | redo log、WAL、fsync | [MySQL 慢查询与执行计划](Day05-慢查询优化.md) | flush 策略影响写入性能 |
| Read View 可见性 | 版本链、undo log purge | [MySQL 索引与 B+ 树](Day01-索引与B+树.md) | 聚簇索引行含隐藏列 DB_TRX_ID |
| binlog 两阶段提交 | 主从复制、数据一致性 | [MySQL 高可用与分库分表](Day04-高可用与分库分表.md) | binlog 是主从复制的基础 |
| 长事务检测 | 连接池管理、锁等待超时 | [MySQL 慢查询与执行计划](Day05-慢查询优化.md) | 长事务是慢查询和锁超时的常见根因 |
| 事务正确使用 | 分布式环境的事务边界 | [分布式锁](../分布式系统/分布式锁.md) | 跨服务事务需分布式锁协调 |
| 幂等与事务 | 重试安全、唯一约束 | [幂等性](../分布式系统/幂等性.md) | 事务回滚后重试需保证幂等性 |

---

[← 上一篇 · MySQL 索引与 B+ 树](Day01-索引与B+树.md) · [本单元目录](../../CATALOG.md#unit-13) · [下一篇 · MySQL 锁与并发控制 →](Day03-锁机制.md)
