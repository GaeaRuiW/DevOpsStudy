# MySQL 索引与 B+ 树

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [13 数据库与中间件](../../CATALOG.md#unit-13) · 第 01 课

> **学习目标**　为什么 B+ 树既适合等值查询，也适合范围扫描？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 全景图](#s01)
- [02 · 为什么需要索引](#s02)
- [03 · B+ 树核心原理](#s03)
- [04 · InnoDB 索引体系](#s04)
- [05 · 联合索引与最左前缀](#s05)
- [06 · 索引下推 ICP（Index Condition Pushdown）](#s06)
- [07 · 索引失效场景](#s07)
- [08 · 索引设计原则](#s08)
- [09 · 知识地图](#s09)

</details>

> **延伸阅读**　[MySQL 事务与 MVCC](Day02-事务与MVCC.md)、[MySQL 锁与并发控制](Day03-锁机制.md)、[MySQL 慢查询与执行计划](Day05-慢查询优化.md)、[IO模型](../../DevOps/操作系统/IO模型.md)、[百万并发秒杀系统](../../DevOps/系统设计/百万并发秒杀系统.md)

---

<a id="s01"></a>

## 01 · 全景图

```mermaid
graph TB
    ROOT["MySQL 索引体系"]
    ROOT --> DS["数据结构维度"]
    ROOT --> LOGIC["逻辑维度"]
    ROOT --> ENGINE["存储引擎维度"]

    DS --> BTREE["B+ Tree 索引<br/>（默认、最常用）"]
    DS --> HASH["Hash 索引<br/>（Memory 引擎）"]
    DS --> FULLTEXT["Full-Text 索引<br/>（全文检索）"]
    DS --> RTREE["R-Tree 索引<br/>（空间数据）"]

    LOGIC --> PK["主键索引 PRIMARY KEY"]
    LOGIC --> UNIQUE["唯一索引 UNIQUE"]
    LOGIC --> NORMAL["普通索引 INDEX"]
    LOGIC --> COMPOSITE["联合索引 Composite"]
    LOGIC --> PREFIX["前缀索引 Prefix"]
    LOGIC --> COVERING["覆盖索引 Covering"]

    ENGINE --> CLUSTERED["聚簇索引 Clustered"]
    ENGINE --> SECONDARY["二级索引 Secondary"]

    style ROOT fill:#d6eaf8,stroke:#2980b9,stroke-width:2px
    style DS fill:#d5f5e3,stroke:#27ae60
    style LOGIC fill:#fdebd0,stroke:#e67e22
    style ENGINE fill:#fadbd8,stroke:#e74c3c
    style BTREE fill:#d5f5e3,stroke:#27ae60
    style HASH fill:#d5f5e3,stroke:#27ae60
    style FULLTEXT fill:#d5f5e3,stroke:#27ae60
    style RTREE fill:#d5f5e3,stroke:#27ae60
    style PK fill:#fdebd0,stroke:#e67e22
    style UNIQUE fill:#fdebd0,stroke:#e67e22
    style NORMAL fill:#fdebd0,stroke:#e67e22
    style COMPOSITE fill:#fdebd0,stroke:#e67e22
    style PREFIX fill:#fdebd0,stroke:#e67e22
    style COVERING fill:#fdebd0,stroke:#e67e22
    style CLUSTERED fill:#fadbd8,stroke:#e74c3c
    style SECONDARY fill:#fadbd8,stroke:#e74c3c
```

---

<a id="s02"></a>

## 02 · 为什么需要索引

### 全表扫描的代价

`users` 表 **1000 万行**，每行 ~1KB，总量 ~**10GB**：

```sql
-- 无索引：Full Table Scan
SELECT * FROM users WHERE email = 'zhangsan@example.com';
```

- 总页数 ≈ 10GB / 16KB = **65 万页**
- 每次随机 I/O ~10ms → 最坏 **6500 秒**，时间复杂度 **O(N)**

### 索引：空间换时间

| 对比维度 | 无索引（全表扫描） | 有索引 |
|---------|-----------------|--------|
| 类比 | 逐页翻书找某个词 | 先查目录，直接翻到对应页码 |
| 时间复杂度 | **O(N)** | **O(log N)** |
| 1000 万行查找次数 | 最多 1000 万次 | **≈24 次**（log₂1000万） |
| 磁盘 I/O | 数十万次 | **3~4 次**（B+ 树高度） |

```sql
ALTER TABLE users ADD INDEX idx_email (email);
SELECT * FROM users WHERE email = 'zhangsan@example.com';
-- 仅需 3~4 次磁盘 I/O 即可定位目标行
```

> 💡 索引核心价值：**将随机 I/O 转化为极少次数的顺序 I/O**，根本性降低磁盘访问次数。

---

<a id="s03"></a>

## 03 · B+ 树核心原理

### B 树 vs B+ 树

```mermaid
graph TB
    subgraph BTREE["B 树：非叶也存 data"]
        BN1["30|data₃₀"]
        BN2["10|data₁₀ 20|data₂₀"]
        BN3["40|data₄₀ 50|data₅₀"]
        BN1 --> BN2
        BN1 --> BN3
    end
    subgraph BPTREE["B+ 树：data 只在叶子 + 双向链表"]
        BP1["30"]
        BP2["10 20"]
        BP3["40 50"]
        BP4["10|d 20|d"]
        BP5["30|d 40|d"]
        BP6["50|d 60|d"]
        BP1 --> BP2
        BP1 --> BP3
        BP2 --> BP4
        BP3 --> BP5
        BP4 -. "双向链表" .-> BP5
        BP5 -. "双向链表" .-> BP6
    end

    style BTREE fill:#fadbd8,stroke:#e74c3c
    style BPTREE fill:#d5f5e3,stroke:#27ae60
    style BP1 fill:#d6eaf8,stroke:#2980b9
    style BP2 fill:#d6eaf8,stroke:#2980b9
    style BP3 fill:#d6eaf8,stroke:#2980b9
    style BP4 fill:#d5f5e3,stroke:#27ae60
    style BP5 fill:#d5f5e3,stroke:#27ae60
    style BP6 fill:#d5f5e3,stroke:#27ae60
```

| 对比维度 | B 树 | B+ 树 | 优势说明 |
|---------|------|-------|---------|
| 数据位置 | 所有节点存数据 | **仅叶子**存数据 | 非叶节点装更多 key → 树更矮 |
| 非叶容量 | key + data，容量小 | **key + 指针**，容量大 | 16KB 页存更多索引项 |
| 范围查询 | 中序遍历整棵树 | **叶子双向链表** | 遍历链表即可，极快 |
| 查询稳定性 | 路径长度不同 | **全部到叶子节点** | I/O 次数恒等于树高 |

### 树高计算：3 层存 2000 万行

InnoDB 默认页 **16KB**（`innodb_page_size`）。

```
非叶节点：Key(BIGINT 8B) + 指针(6B) = 14B → 每页 ≈ 1170 个索引项
叶子节点：每行 ~1KB → 每页 ≈ 16 行
```

| 树高 | 计算公式 | 可存储行数 | I/O 次数 |
|-----|---------|-----------|---------|
| 2 层 | 1170 × 16 | **≈ 1.8 万** | 2 次 |
| **3 层** | **1170 × 1170 × 16** | **≈ 2190 万** | **3 次** |
| 4 层 | 1170³ × 16 | **≈ 256 亿** | 4 次 |

> 💡 **高频结论**：3 层 B+ 树存 ~**2000 万行**，根节点常驻内存 → 实际仅 **2 次 I/O**。

```sql
-- 查看索引信息
SELECT b.name AS table_name, a.name AS index_name, index_id, a.PAGE_NO
FROM information_schema.INNODB_INDEXES a
JOIN information_schema.INNODB_TABLES b ON a.TABLE_ID = b.TABLE_ID
WHERE b.name = 'your_db/your_table';
```

### 与其他数据结构对比

| 数据结构 | 等值查询 | 范围查询 | 磁盘友好 | 不选择的原因 |
|---------|---------|---------|---------|------------|
| **Hash 表** | ⭐ O(1) | ❌ 不支持 | ❌ | 不支持范围、排序、最左前缀 |
| **红黑树** | ⭐ O(log N) | ✅ | ❌ | 二叉树太高，千万行 ~24 层 I/O |
| **B 树** | ⭐ O(log N) | ⚠️ 慢 | ✅ | 扇出小、树高大；范围需中序遍历 |
| **跳表** | ⭐ O(log N) | ✅ | ❌ | 空间不连续，适合内存（Redis） |
| **B+ 树** | ⭐ O(log N) | ✅ **极快** | ✅ **极好** | ✅ **最适合磁盘型数据库** |

---

<a id="s04"></a>

## 04 · InnoDB 索引体系

### 聚簇索引（Clustered Index）

叶子节点直接存**完整行数据**，每张表**有且仅有一个**聚簇索引。

```mermaid
graph LR
    A{"有 PRIMARY KEY？"} -- "是" --> B["用主键作聚簇索引"]
    A -- "否" --> C{"有 UNIQUE NOT NULL？"}
    C -- "是" --> D["用第一个 UNIQUE NOT NULL"]
    C -- "否" --> E["自动生成隐藏 _rowid（6B 自增）"]

    style A fill:#d6eaf8,stroke:#2980b9
    style B fill:#d5f5e3,stroke:#27ae60
    style C fill:#fdebd0,stroke:#e67e22
    style D fill:#d5f5e3,stroke:#27ae60
    style E fill:#fadbd8,stroke:#e74c3c
```

```sql
CREATE TABLE users (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,  -- 聚簇索引
    name VARCHAR(50), email VARCHAR(100), age INT
) ENGINE=InnoDB;
-- 叶子节点：id 值 + (id, name, email, age) 完整行 ↔ 双向链表
```

### 二级索引（Secondary Index）

叶子节点存的是**主键值（PK）**，不是行数据。

```sql
ALTER TABLE users ADD INDEX idx_name (name);
-- 叶子节点：name 值 + 主键 id ↔ 双向链表
```

### 回表（Table Lookup）

二级索引查到 PK → 再去聚簇索引取完整行 = **两次 B+ 树查找**。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as Server
    participant SI as 二级索引 idx_name
    participant CI as 聚簇索引 PRIMARY

    C->>S: SELECT * FROM users WHERE name='Alice'
    S->>SI: ① 查 name='Alice'
    SI-->>S: ② 返回 PK id=42
    S->>CI: ③ 回表：id=42 查聚簇索引
    CI-->>S: ④ 返回完整行 (42,'Alice','alice@example.com',25)
    S-->>C: ⑤ 返回结果
    Note over SI,CI: 回表 = 两次 B+ 树查找
```

### 覆盖索引（Covering Index）

查询所需**全部列都在索引中** → 无需回表，直接从索引返回。

```sql
-- idx_name 隐含包含 id（主键），所以：
EXPLAIN SELECT id, name FROM users WHERE name = 'Alice';
-- Extra: Using index  ← 覆盖索引标志！

-- 需要更多列覆盖时，建联合索引
ALTER TABLE users ADD INDEX idx_name_email (name, email);
EXPLAIN SELECT name, email FROM users WHERE name = 'Alice';
-- Extra: Using index  ← 覆盖索引，零回表
```

| 场景 | 索引 | 查询 | 回表？ | Extra |
|------|------|------|-------|-------|
| 回表 | idx_name(name) | `SELECT *` WHERE name='Alice' | ✅ **要回表** | NULL |
| 覆盖 | idx_name(name) | `SELECT id,name` WHERE name='Alice' | ❌ **不回表** | Using index |
| 覆盖 | idx_name_email(name,email) | `SELECT name,email` WHERE name='Alice' | ❌ **不回表** | Using index |

---

<a id="s05"></a>

## 05 · 联合索引与最左前缀

### 内部结构

联合索引 `(a, b, c)` 排序规则：**先 a → 再 b → 最后 c**。

```
叶子节点逻辑顺序：(1,1,1) (1,1,3) (1,2,1) (1,2,5) (2,1,1) ...
→ a 全局有序 / b 在 a 确定后有序 / c 在 a,b 确定后有序
```

### 最左前缀规则详解

```sql
CREATE TABLE demo (
    id BIGINT PRIMARY KEY, a INT, b INT, c INT, d VARCHAR(100),
    INDEX idx_abc (a, b, c)
);
```

| 查询条件 | 使用索引？ | 用到的列 | 原因 |
|---------|----------|---------|------|
| `WHERE a=1 AND b=2 AND c=3` | ✅ **完全使用** | a, b, c | 完整匹配 |
| `WHERE a=1 AND b=2` | ✅ **部分** | a, b | 最左前缀 |
| `WHERE a=1` | ✅ **部分** | a | 最左前缀 |
| `WHERE b=2 AND a=1` | ✅ **完全使用** | a, b | 优化器重排序 |
| `WHERE a=1 AND c=3` | ⚠️ **仅 a** | a | b 缺失，前缀断裂 |
| `WHERE b=2` | ❌ **不使用** | 无 | 缺最左列 a |
| `WHERE b=2 AND c=3` | ❌ **不使用** | 无 | 缺最左列 a |
| `WHERE a>1 AND b=2` | ⚠️ **仅 a** | a | a 范围后 b 无法用 |
| `WHERE a=1 AND b>2 AND c=3` | ⚠️ **a, b** | a, b | b 范围后 c 无法用 |

```sql
EXPLAIN SELECT * FROM demo WHERE a = 1 AND c = 3;
-- key_len 仅含 a 列长度（4B），c 未走索引

EXPLAIN SELECT * FROM demo WHERE b = 2;
-- type: ALL（全表扫描），key: NULL
```

> 💡 **核心规则**：遇到**范围查询（>、<、BETWEEN、LIKE）**后，右边的列无法再用索引。等值顺序无所谓（优化器自动调整）。

### Index Skip Scan（MySQL 8.0+）

```sql
-- 联合索引 idx_gender_age(gender, age)，gender 基数极低（仅 M/F）
SELECT * FROM users WHERE age = 25;
-- 8.0+ 自动拆分为 WHERE gender='M' AND age=25 UNION WHERE gender='F' AND age=25
-- 从而利用索引！生效条件：最左列 Cardinality 很低
```

---

<a id="s06"></a>

## 06 · 索引下推 ICP（Index Condition Pushdown）

MySQL 5.6+ 优化：将部分 WHERE 过滤**下推到存储引擎层**，减少回表。

以联合索引 `idx_name_age(name, age)` 为例：

```sql
SELECT * FROM users WHERE name LIKE '张%' AND age = 20;
```

```mermaid
sequenceDiagram
    participant S as Server 层
    participant E as InnoDB 引擎

    Note over S,E: ❌ 无 ICP
    S->>E: 请求 name LIKE '张%'
    E-->>S: 返回所有姓张的行（张三18、张四20、张五30...）
    Note over S: Server 逐行过滤 age=20（大量无效回表）

    Note over S,E: ━━━━━━━━━━━━━━━
    Note over S,E: ✅ 有 ICP（5.6+）
    S->>E: 请求 name LIKE '张%' AND age=20
    Note over E: 引擎在索引页直接判断 age=20
    E-->>E: 跳过 age≠20（无需回表）
    E-->>S: 仅返回满足条件的行
```

- `name LIKE '张%'` 是范围 → age 无法用索引排序，但 **age 值仍在索引页中**
- **无 ICP**：引擎返回所有 `name LIKE '张%'`，Server 过滤 → 多余回表
- **有 ICP**：引擎直接判断 age=20，不满足则跳过 → 回表大幅减少

```sql
EXPLAIN SELECT * FROM users WHERE name LIKE '张%' AND age = 20;
-- Extra: Using index condition  ← ICP 标志
```

---

<a id="s07"></a>

## 07 · 索引失效场景

### 对索引列使用函数

```sql
-- ❌ YEAR(create_time) 破坏 B+ 树有序性
SELECT * FROM orders WHERE YEAR(create_time) = 2024;
-- ✅ 改为范围查询
SELECT * FROM orders WHERE create_time >= '2024-01-01' AND create_time < '2025-01-01';
```

### 隐式类型转换

```sql
-- ❌ phone 是 VARCHAR，传入数字 → MySQL 内部 CAST(phone AS SIGNED)
SELECT * FROM users WHERE phone = 10000000000;
-- ✅ 保持类型一致
SELECT * FROM users WHERE phone = '10000000000';
```

### 左模糊（前导通配符）

```sql
-- ❌ 前导 % 无法确定搜索起点
SELECT * FROM users WHERE name LIKE '%三';
-- ✅ 右模糊可走索引
SELECT * FROM users WHERE name LIKE '张%';
-- ✅ 左模糊需全文索引/搜索引擎
ALTER TABLE users ADD FULLTEXT INDEX ft_name (name);
```

### OR 混合索引列与非索引列

```sql
-- ❌ age 无索引 → 必须全表扫描
SELECT * FROM users WHERE name = 'Alice' OR age = 25;
-- ✅ 方案一：均加索引（Index Merge）
ALTER TABLE users ADD INDEX idx_age (age);
-- ✅ 方案二：UNION 拆分
SELECT * FROM users WHERE name = 'Alice'
UNION
SELECT * FROM users WHERE age = 25;
```

### NOT IN / != / <>

```sql
-- ⚠️ 可能失效（取决于数据分布和优化器判断）
SELECT * FROM users WHERE status != 1;
-- ✅ 改为正向条件
SELECT * FROM users WHERE status IN (0, 2, 3);
```

### 列运算

```sql
-- ❌ 对 age 做运算
SELECT * FROM users WHERE age + 1 = 20;
-- ✅ 运算移到右侧
SELECT * FROM users WHERE age = 19;
```

**索引失效速查表**：

| 失效场景 | 示例 | 状态 | 修复方案 |
|---------|------|------|---------|
| 函数操作列 | `YEAR(col)=2024` | ❌ 失效 | 范围查询替代 |
| 隐式类型转换 | `varchar_col=123` | ❌ 失效 | 类型一致 |
| 左模糊 | `LIKE '%abc'` | ❌ 失效 | 右模糊/全文索引 |
| OR 混合 | `idx_col OR no_idx` | ❌ 失效 | 均加索引/UNION |
| 否定条件 | `!=`, `NOT IN` | ⚠️ 可能 | 正向条件 |
| 列运算 | `col+1=10` | ❌ 失效 | 运算移右侧 |

---

<a id="s08"></a>

## 08 · 索引设计原则

### 高选择性列优先

**选择性** = 不同值数量 / 总行数，越接近 1 越好。

```sql
SELECT
    COUNT(DISTINCT email) / COUNT(*) AS email_sel,    -- ~1.0 ✅
    COUNT(DISTINCT gender) / COUNT(*) AS gender_sel,  -- ~0.0 ❌
    COUNT(DISTINCT status) / COUNT(*) AS status_sel   -- 很低 ❌
FROM users;
```

> 选择性高的列适合建索引、放联合索引前面。`gender` 单独建索引几乎无意义。

### 覆盖索引减少回表

```sql
-- 高频查询只需 name + email → 建覆盖索引
ALTER TABLE users ADD INDEX idx_name_email (name, email);
SELECT name, email FROM users WHERE name LIKE '张%';
-- Extra: Using index（零回表）
```

### 避免过度索引

| 代价 | 说明 |
|------|------|
| **写放大** | INSERT/UPDATE/DELETE 需维护所有索引的 B+ 树 |
| **空间开销** | 每个索引独立 B+ 树，占磁盘 + Buffer Pool |
| **优化器负担** | 索引多 → 执行计划评估慢，可能选错索引 |

> 💡 经验：单表索引 **≤ 5~6 个**，联合索引字段 **≤ 5 个**。定期用 `sys.schema_unused_indexes` 清理。

### 前缀索引（长字符串）

```sql
-- 确定合适前缀长度
SELECT
    COUNT(DISTINCT LEFT(email,7))/COUNT(*) AS sel_7,
    COUNT(DISTINCT LEFT(email,10))/COUNT(*) AS sel_10,
    COUNT(DISTINCT email)/COUNT(*) AS sel_full
FROM users;

ALTER TABLE users ADD INDEX idx_email_pre (email(10));
-- ⚠️ 前缀索引无法用于覆盖索引和 ORDER BY
```

### 降序索引（MySQL 8.0+）

```sql
CREATE INDEX idx_mixed ON orders (user_id ASC, create_time DESC);
-- 完美支持：ORDER BY user_id ASC, create_time DESC
```

---

<a id="s09"></a>

## 09 · 知识地图

| 天数 | 主题 | 笔记链接 | 与本文关联 |
|-----|------|---------|-----------|
| 13.01 | **索引与 B+ 树** | 📍 当前文档 | — |
| 13.02 | 事务与 MVCC | [MySQL 事务与 MVCC](Day02-事务与MVCC.md) | 索引加锁依赖 B+ 树结构 |
| 13.03 | 锁机制 | [MySQL 锁与并发控制](Day03-锁机制.md) | Record Lock / Gap Lock 作用在索引上 |
| 13.05 | 慢查询优化 | [MySQL 慢查询与执行计划](Day05-慢查询优化.md) | EXPLAIN 分析索引使用情况 |
| 13.04 | 分库分表 | [分库分表](Day04-高可用与分库分表.md) | 分片键的索引设计 |
| 13.06 | Redis 核心 | [Redis核心](Day06-数据结构底层实现.md) | 跳表 vs B+ 树 |
| 13.07 | Redis 高可用 | [Redis高可用](Day07-持久化与高可用.md) | 缓存与数据库索引配合 |
| 13.09 | 消息队列 Kafka | [消息队列Kafka](Day09-架构与核心机制.md) | 消息表索引设计 |
| 13.09 | 消息队列 RabbitMQ | 消息队列RabbitMQ | 延迟消息与数据库轮询 |
| 03.02 | IO 模型 | [IO模型](../../DevOps/操作系统/IO模型.md) | 磁盘 I/O 是索引的底层基础 |
| 17.04 | 连接池与中间件 | [连接池与中间件](../Go后端/Day11-Go数据库操作.md) | 中间件路由依赖索引优化 |
| 15.03 | 综合实战 | [百万并发秒杀系统](../../DevOps/系统设计/百万并发秒杀系统.md) | 秒杀的索引与热点行优化 |

---

> 📝 **13.01 学习检查清单**：
> - [ ] 能画出 B+ 树结构，说明与 B 树的区别
> - [ ] 能计算 3 层 B+ 树可存储的数据量
> - [ ] 能区分聚簇索引和二级索引，说明回表和覆盖索引
> - [ ] 能列举联合索引最左前缀的 6 种以上场景
> - [ ] 能说出至少 5 种索引失效场景及修复方法

---

[← 学习路线](../../README.md) · [本单元目录](../../CATALOG.md#unit-13) · [下一篇 · MySQL 事务与 MVCC →](Day02-事务与MVCC.md)
