## 慢查询优化 —— 从发现到根治的 MySQL 性能调优全链路

>
> **关联主题**：慢查询优化依赖 [[Day01-索引与B+树]] 的索引设计能力，排查锁等待需要 [[Day03-锁机制]] 知识，长事务引发的慢查询见 [[Day02-事务与MVCC]]，分库分表后的跨库查询优化见 [[Day04-高可用与分库分表]]。生产排查可复用到 [[百万并发秒杀系统]] 的性能压测。

---

### 零、全景：慢查询优化方法论

```mermaid
graph LR
    STEP1["🔍 慢查询发现<br/>slow_query_log<br/>pt-query-digest"]
    STEP2["📊 Explain 分析<br/>12 列逐列解读"]
    STEP3["🔧 索引优化<br/>添加/调整索引"]
    STEP4["✏️ SQL 改写<br/>子查询→JOIN<br/>深分页优化"]
    STEP5["🏗️ 架构优化<br/>读写分离/分库分表"]
    STEP1 --> STEP2 --> STEP3 --> STEP4 --> STEP5
    style STEP1 fill:#fadbd8,stroke:#e74c3c,stroke-width:2px
    style STEP2 fill:#fdebd0,stroke:#e67e22,stroke-width:2px
    style STEP3 fill:#d5f5e3,stroke:#27ae60,stroke-width:2px
    style STEP4 fill:#d6eaf8,stroke:#2980b9,stroke-width:2px
    style STEP5 fill:#d5f5e3,stroke:#27ae60,stroke-width:2px
```

> **核心理念**：先定位（发现 + 分析），再解决（索引 + SQL + 架构）。**90% 的慢查询通过索引优化和 SQL 改写即可解决**。

---

### 一、慢查询日志

#### 1. 开启与配置

```sql
-- 动态开启（不需重启）
SET GLOBAL slow_query_log = ON;
SET GLOBAL long_query_time = 1;                   -- 超过 1 秒记录
SET GLOBAL log_queries_not_using_indexes = ON;     -- 没用索引也记录
SET GLOBAL min_examined_row_limit = 100;           -- 扫描 < 100 行不记录（减噪）
SET GLOBAL log_throttle_queries_not_using_indexes = 60; -- 每分钟最多 60 条（防暴涨）
```

| 参数 | 默认值 | 建议值 | 说明 |
|------|--------|--------|------|
| `slow_query_log` | OFF | **ON** | 是否开启慢查询日志 |
| `long_query_time` | 10s | **1s**（生产 0.5~2s） | 超过该阈值记录 |
| `log_queries_not_using_indexes` | OFF | **ON** | 未使用索引的查询也记录 |
| `slow_query_log_file` | hostname-slow.log | 自定义路径 | 日志文件位置 |

#### 2. mysqldumpslow 内置分析

```bash
mysqldumpslow -s t -t 10 /var/log/mysql/slow.log   # 按总时间 Top 10
mysqldumpslow -s c -t 10 /var/log/mysql/slow.log   # 按次数 Top 10
mysqldumpslow -s at -t 10 /var/log/mysql/slow.log  # 按平均时间 Top 10
mysqldumpslow -s t -t 10 -g "JOIN" /var/log/mysql/slow.log  # 过滤含 JOIN
```

#### 3. pt-query-digest 高级分析

```bash
# 安装
yum install percona-toolkit       # CentOS/RHEL
apt-get install percona-toolkit   # Debian/Ubuntu

# 基本分析
pt-query-digest /var/log/mysql/slow.log

# 指定时间范围
pt-query-digest --since="2024-01-01 00:00:00" --until="2024-01-02 00:00:00" \
  /var/log/mysql/slow.log

# 结果存入数据库（历史趋势对比）
pt-query-digest --review h=127.0.0.1,D=slow_query,t=query_review \
  /var/log/mysql/slow.log
```

| 核心字段 | 含义 | 关注重点 |
|---------|------|---------|
| **Response time** | 总响应时间/占比 | 占比越高优先优化 |
| **Calls** | 执行次数 | 高频慢查询危害最大 |
| **Rows examine / sent** | 扫描行 / 返回行 | 差距大 → 索引问题 |

---

### 二、Explain 详解（12 列逐列解读）

```sql
EXPLAIN SELECT u.name, o.order_no
FROM users u JOIN orders o ON u.id = o.user_id
WHERE u.age > 25 AND o.status = 1
ORDER BY o.create_time DESC LIMIT 10;
```

#### 1. id & select_type

| id 规则 | 说明 | select_type 常见值 |
|---------|------|-------------------|
| id 相同 | 从上往下顺序执行 | **SIMPLE**：简单查询 |
| id 不同 | 值越大优先级越高 | **PRIMARY**：最外层 / **SUBQUERY**：子查询 |
| id 为 NULL | UNION 临时表 | **DERIVED**：FROM 子查询 / **UNION** |

#### 2. type —— 访问类型（最重要）

```mermaid
graph LR
    BEST["system / const"] --> GOOD["eq_ref / ref"]
    GOOD --> OK["range"]
    OK --> BAD["index / ALL"]
    style BEST fill:#d5f5e3,stroke:#27ae60,stroke-width:2px
    style GOOD fill:#d5f5e3,stroke:#27ae60
    style OK fill:#fdebd0,stroke:#e67e22
    style BAD fill:#fadbd8,stroke:#e74c3c,stroke-width:2px
```

| type | 性能 | 含义 | 示例 |
|------|------|------|------|
| **system/const** | ⭐⭐⭐⭐⭐ | 主键/唯一索引等值命中一行 | `WHERE id = 1`（PK） |
| **eq_ref** | ⭐⭐⭐⭐ | JOIN 被驱动表用 PK/UNIQUE 匹配 | `JOIN t2 ON t1.id = t2.id` |
| **ref** | ⭐⭐⭐⭐ | 非唯一索引等值匹配 | `WHERE name = 'Alice'`（普通索引） |
| **range** | ⭐⭐⭐ | 索引范围扫描 | `WHERE age > 25`、`IN (1,2,3)` |
| **index** | ⚠️ | 全索引扫描（遍历整棵索引树） | 无 WHERE 的 `COUNT(*)` |
| **ALL** | ❌ | **全表扫描** | 无索引列条件查询 |


#### 3. table & partitions

- **table**：实际表名、别名或 `<derivedN>`（第 N 个派生表）、`<unionM,N>`（UNION 临时表）。
- **partitions**：分区表命中的分区名，非分区表为 NULL。

#### 4. possible_keys & key

- **possible_keys**：优化器认为可能用到的索引。**key**：实际选择的索引，NULL = 没用索引。
- possible_keys 有值但 key=NULL？优化器认为全表扫描更快，可用 `FORCE INDEX` 强制。

#### 5. key_len —— 判断联合索引用了几列

```
key_len = 字段存储长度 + nullable(1B) + varchar前缀(2B)
```

| 字段类型 | 字符集 | NOT NULL | key_len | NULL → key_len |
|---------|--------|----------|---------|----------------|
| `INT` | — | 4 | **4** | **5** |
| `BIGINT` | — | 8 | **8** | **9** |
| `VARCHAR(50)` | utf8mb4 | 50×4+2 | **202** | **203** |
| `CHAR(10)` | utf8mb4 | 10×4 | **40** | **41** |
| `DATETIME` | — | 5 | **5** | **6** |

```sql
-- 联合索引 idx_abc (a INT NOT NULL, b VARCHAR(20) NOT NULL, c INT NOT NULL) utf8mb4
-- key_len=4           → 仅用 a
-- key_len=4+82=86     → 用了 a,b（82=20×4+2）
-- key_len=4+82+4=90   → 用了 a,b,c 全部 ✅

EXPLAIN SELECT * FROM demo WHERE a = 1 AND c = 3;
-- key_len: 4 → 仅 a（b 缺失，前缀断裂）⚠️
```

#### 6. ref —— 关联条件引用

显示与索引列比较的值来源：常量（`const`）、某表的列（`db.table.column`）、函数（`func`）。

#### 7. rows & filtered

- **rows**：优化器估算扫描行数（非精确值），越大性能越差。
- **filtered**：WHERE 过滤后剩余百分比。`rows × filtered%` ≈ 实际匹配行数。

#### 8. Extra —— 额外信息（重要！）

| Extra 值 | 状态 | 含义 |
|----------|------|------|
| **Using index** | ✅ 好 | 覆盖索引，无需回表 |
| **Using index condition** | ✅ 好 | ICP 索引下推（5.6+） |
| **Using where** | ⚠️ 中性 | Server 层二次过滤 |
| **Using temporary** | ⚠️ 优化 | 用了临时表（GROUP BY/DISTINCT） |
| **Using filesort** | ⚠️ 优化 | ORDER BY 未利用索引排序 |
| **Using join buffer (BNL)** | ⚠️ 优化 | 被驱动表无索引 |
| **Select tables optimized away** | ✅ 极好 | MIN/MAX 直接从索引获取 |

```mermaid
graph TB
    EXTRA["Explain Extra"] --> GOOD["✅ 好信号"]
    EXTRA --> WARN["⚠️ 需优化"]
    GOOD --> UI["Using index"] & UIC["Using index condition"]
    WARN --> UT["Using temporary"] & UF["Using filesort"] & BNL["Using join buffer"]
    style GOOD fill:#d5f5e3,stroke:#27ae60
    style WARN fill:#fadbd8,stroke:#e74c3c
```

---

### 三、索引优化实战

#### 1. WHERE 函数导致索引失效

```sql
-- ❌ 原 SQL（type: ALL, rows: 500000）
SELECT * FROM orders WHERE DATE(create_time) = '2024-01-15';

-- ✅ 优化后（type: range, rows: 320）
SELECT * FROM orders
WHERE create_time >= '2024-01-15 00:00:00'
  AND create_time <  '2024-01-16 00:00:00';
```

#### 2. ORDER BY 产生 filesort

```sql
-- ❌ 现有 idx_status_amount(status, amount)，ORDER BY create_time → filesort
SELECT * FROM orders WHERE status = 1 ORDER BY create_time DESC LIMIT 20;

-- ✅ 新建 idx_status_ctime(status, create_time)，消除 filesort
ALTER TABLE orders ADD INDEX idx_status_ctime (status, create_time);
```

> **原则**：联合索引 = **WHERE 等值列 + ORDER BY 列**。

#### 3. GROUP BY 产生 Using temporary

```sql
-- ❌ 无合适索引（Using temporary + Using filesort）
SELECT user_id, COUNT(*) FROM orders WHERE create_time >= '2024-01-01' GROUP BY user_id;

-- ✅ 添加 idx_ctime_uid(create_time, user_id)
ALTER TABLE orders ADD INDEX idx_ctime_uid (create_time, user_id);
-- 利用索引有序性减少临时表开销
```

#### 4. 深分页 LIMIT 100000, 10

**问题**：`LIMIT 100000, 10` 扫描 100010 行丢弃 100000 行，偏移量越大越慢。

```sql
-- ✅ 方案一：延迟关联（Deferred Join）
SELECT o.* FROM orders o
INNER JOIN (SELECT id FROM orders ORDER BY id LIMIT 100000, 10) tmp
ON o.id = tmp.id;
-- 子查询走覆盖索引只取 id，外层仅回表 10 次

-- ✅ 方案二：游标分页（记住上次位置）
SELECT * FROM orders WHERE id > 100010 ORDER BY id LIMIT 10;
-- 每次只扫 10 行，性能恒定！
```

| 方案 | 优点 | 缺点 |
|------|------|------|
| **延迟关联** | 兼容传统分页 API | 子查询仍扫偏移量 |
| **游标分页** | 性能 O(1) ✅ | 不支持跳页 |
| `LIMIT offset` | 简单 | **深分页崩塌** ❌ |

#### 5. IN vs EXISTS vs JOIN

```sql
-- users 10 万行，orders 500 万行，查有订单的用户
-- IN：子查询结果集小时高效（5.6+ 自动 semi-join）
SELECT * FROM users WHERE id IN (SELECT user_id FROM orders);
-- EXISTS：外表小时高效（遍历 users，每行查 orders 索引）
SELECT * FROM users u WHERE EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);
-- JOIN：两表都有索引时最灵活
SELECT DISTINCT u.* FROM users u INNER JOIN orders o ON u.id = o.user_id;
```

> **口诀**：**小表驱动大表**。外表小用 EXISTS，子查询结果集小用 IN。

---

### 四、SQL 改写技巧

#### 1. COUNT(\*) vs COUNT(1) vs COUNT(column)

| 写法 | 含义 | 计算 NULL | 性能 |
|------|------|----------|------|
| `COUNT(*)` | 所有行数 | ✅ 包含 | **InnoDB 选最小索引遍历** |
| `COUNT(1)` | 所有行数 | ✅ 包含 | **与 COUNT(\*) 完全一样** |
| `COUNT(col)` | 非 NULL 行数 | ❌ 跳过 | 需判断 NULL |

> **结论**：`COUNT(*)` = `COUNT(1)`，别纠结。`COUNT(column)` 语义不同。

#### 2. JOIN 优化：NLJ vs BNL vs Hash Join

| 算法 | 条件 | 复杂度 | 版本 |
|------|------|--------|------|
| **NLJ** | 被驱动表有索引 | O(N×logM) ✅ | 所有版本 |
| **BNL** | 被驱动表无索引 | O(N×M/chunk) ⚠️ | 8.0 前 |
| **Hash Join** | 被驱动表无索引 | O(N+M) ✅ | **8.0.18+** |

> JOIN 关联字段**必须加索引**，确保走 NLJ。

#### 3. 其他改写要点

```sql
-- UNION ALL 替代 UNION（省去去重排序）
SELECT name FROM t1 UNION ALL SELECT name FROM t2;

-- 避免 SELECT *（无法覆盖索引 + 浪费带宽）
SELECT id, name, email FROM users WHERE name = 'Alice';

-- 批量 INSERT（单次网络 + 单次事务）
INSERT INTO users (name, age) VALUES ('Alice',25),('Bob',30),('Carol',28);

-- 大批量用 LOAD DATA（比 INSERT 快 20 倍）
LOAD DATA INFILE '/tmp/users.csv' INTO TABLE users
FIELDS TERMINATED BY ',' LINES TERMINATED BY '\n';
```

---

### 五、大表 DDL

#### 1. 直接 ALTER TABLE 的风险

```mermaid
graph LR
    DDL["ALTER TABLE<br/>MDL 写锁"] --> B1["阻塞所有 DML"] & B2["阻塞所有 SELECT"]
    B1 & B2 --> CONN["连接池耗尽"] --> DOWN["服务不可用 💀"]
    style DDL fill:#fadbd8,stroke:#e74c3c,stroke-width:2px
    style DOWN fill:#fadbd8,stroke:#e74c3c,stroke-width:2px
```

> MDL 锁细节见 [[Day03-锁机制]]。千万行大表直接 ALTER 可能阻塞数十分钟到数小时。

#### 2. pt-online-schema-change

**原理**：创建影子表 → 3 个触发器同步增量 → 分批拷贝 → rename。

```mermaid
graph TB
    S1["① 创建影子表 _t_new"] --> S2["② ALTER 影子表"]
    S2 --> S3["③ 建 3 个触发器<br/>INSERT/UPDATE/DELETE"]
    S3 --> S4["④ 分批拷贝存量数据"]
    S4 --> S5["⑤ RENAME 原子切换"]
    S5 --> S6["⑥ 删旧表+触发器"]
    style S3 fill:#fdebd0,stroke:#e67e22
    style S5 fill:#fadbd8,stroke:#e74c3c
```

```bash
pt-online-schema-change \
  --alter "ADD COLUMN remark VARCHAR(500) DEFAULT ''" \
  --chunk-size=1000 --max-lag=1 --critical-load="Threads_running=100" \
  D=mydb,t=orders --execute
# --max-lag     主从延迟超此秒数暂停
# --chunk-size  每批拷贝行数
```

**局限**：需要触发器 → 已有触发器的表不能用；表须有 PK 或 UNIQUE KEY。

#### 3. gh-ost（无触发器，更安全）

**原理**：模拟从库读 binlog 增量同步 + 分批拷贝 + 原子 rename。

```bash
gh-ost --host=127.0.0.1 --port=3306 --user=root --password=xxx \
  --database=mydb --table=orders \
  --alter="ADD COLUMN remark VARCHAR(500) DEFAULT ''" \
  --allow-on-master --chunk-size=1000 --max-lag-millis=1500 --execute
```

| 工具 | 增量同步 | 触发器 | 暂停/恢复 | 推荐 |
|------|---------|--------|----------|------|
| **pt-osc** | 触发器 | ✅ 需要 | 不支持 | 传统方案 |
| **gh-ost** | binlog | ❌ 无需 | ✅ 支持 | **生产首选** |

#### 4. MySQL 8.0 Instant DDL

```sql
ALTER TABLE orders ADD COLUMN remark VARCHAR(500), ALGORITHM=INSTANT;
-- 毫秒完成！仅改元数据，无需拷贝数据
```

| 操作 | INSTANT | 说明 |
|------|---------|------|
| ADD COLUMN 末尾 | ✅ 8.0.12+ | 瞬间完成 |
| ADD COLUMN 任意位置 | ✅ 8.0.29+ | 新版支持 |
| DROP COLUMN | ✅ 8.0.29+ | 标记删除 |
| ADD INDEX | ❌ | 需 Online DDL |

**选型决策**：

```mermaid
graph TB
    Q1{"MySQL 版本？"}
    Q1 -->|"8.0.12+"| Q2{"操作类型？"}
    Q1 -->|"5.7 以下"| TOOL["pt-osc / gh-ost"]
    Q2 -->|"ADD COLUMN"| INSTANT["Instant DDL ✅"]
    Q2 -->|"ADD INDEX"| ONLINE["ALGORITHM=INPLACE"]
    Q2 -->|"不支持 Online"| TOOL
    style INSTANT fill:#d5f5e3,stroke:#27ae60,stroke-width:2px
    style ONLINE fill:#fdebd0,stroke:#e67e22
    style TOOL fill:#d6eaf8,stroke:#2980b9
```

---

### 六、生产排查 SOP

#### 1. 排查流程

```mermaid
graph TB
    ALERT["🚨 RT 飙升/超时"] --> PROC["① SHOW PROCESSLIST"]
    PROC --> Q1{"Locked/Waiting？"}
    Q1 -->|"是"| LOCK["锁问题 → [[Day03-锁机制]]"]
    Q1 -->|"否"| Q2{"Sending data/Sorting？"}
    Q2 -->|"是"| SLOW["慢 SQL → EXPLAIN"]
    Q2 -->|"否"| SYS["系统层 → CPU/IO"]
    SLOW --> FIX["③ 索引+SQL 优化"] --> VERIFY["④ EXPLAIN 验证"]
    style ALERT fill:#fadbd8,stroke:#e74c3c,stroke-width:2px
    style FIX fill:#d5f5e3,stroke:#27ae60
```

#### 2. 常用诊断命令

```sql
SHOW FULL PROCESSLIST;                              -- 当前连接状态
SHOW GLOBAL STATUS LIKE 'Slow_queries';             -- 累计慢查询数
SHOW GLOBAL STATUS LIKE 'Threads_running';           -- 活跃线程数
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool%';       -- Buffer Pool 状态

-- performance_schema 慢查询 Top 10
SELECT DIGEST_TEXT, COUNT_STAR, AVG_TIMER_WAIT/1e9 AS avg_ms,
       SUM_ROWS_EXAMINED, SUM_ROWS_SENT
FROM performance_schema.events_statements_summary_by_digest
ORDER BY AVG_TIMER_WAIT DESC LIMIT 10;
```

#### 3. 关键指标

| 指标 | 正常 | 异常信号 | 排查方向 |
|------|------|---------|---------|
| **Threads_running** | < 20 | > 50 | 慢查询堆积/锁等待 |
| **Slow_queries 增速** | 稳定 | 突增 | 新 SQL/数据量暴涨 |
| **Buffer Pool hit rate** | > 99% | < 95% | 内存不足/全表扫描 |
| **Created_tmp_disk_tables** | 很低 | 快速增长 | GROUP BY/ORDER BY |
| **Innodb_row_lock_waits** | 很低 | 快速增长 | 锁竞争 → [[Day03-锁机制]] |

---

### 知识地图

| Day | 主题 | 笔记链接 | 与慢查询优化的关联 |
|-----|------|---------|------------------|
| Day 1 | 索引与 B+ 树 | [[Day01-索引与B+树]] | 索引是优化第一手段，理解 B+ 树才能设计高效索引 |
| Day 2 | 事务与 MVCC | [[Day02-事务与MVCC]] | 长事务致 undo log 膨胀、版本链过长拖慢查询 |
| Day 3 | 锁机制 | [[Day03-锁机制]] | 锁等待是慢查询常见原因，MDL 锁是大表 DDL 风险 |
| Day 4 | 高可用与分库分表 | [[Day04-高可用与分库分表]] | 读写分离分散压力，分库分表解决单表瓶颈 |
| **Day 5** | **慢查询优化** | **📍 当前文档** | — |
| Day 6 | Redis 数据结构 | [[Day06-数据结构底层实现]] | 热点缓存减轻 MySQL 查询压力 |
| Day 7 | Redis 高可用 | [[Day07-持久化与高可用]] | 缓存层保障防穿透致 DB 慢查询 |
| Day 8 | Redis 实战 | [[Day08-实战与性能优化]] | 缓存预热、热 Key 本地缓存减少 DB 访问 |
| Day 9 | Kafka 架构 | [[Day09-架构与核心机制]] | 异步削峰减少数据库瞬时压力 |
| Day 10 | Kafka 实战 | [[Day10-生产实战]] | 消费端批量写入优化 DB 写性能 |
| Day 11 | MongoDB | [[Day11-MongoDB文档模型与引擎]] | 文档慢查询排查思路与 MySQL 类似 |
| Day 12 | PostgreSQL | [[Day12-PostgreSQL与MySQL对比]] | PG EXPLAIN ANALYZE 与 MySQL EXPLAIN 对比 |

---

> 📝 **Day 5 学习检查清单**：
> - [ ] 能开启慢查询日志并用 pt-query-digest 分析 Top N
> - [ ] 能逐列解读 Explain，重点掌握 type、key_len、Extra
> - [ ] 能计算 key_len 判断联合索引用了几列
> - [ ] 能写出深分页两种优化方案（延迟关联 + 游标分页）
> - [ ] 能区分 IN / EXISTS / JOIN 的适用场景
> - [ ] 能说出大表 DDL 三种方案及原理
> - [ ] 能面对一条慢 SQL 给出结构化优化思路
