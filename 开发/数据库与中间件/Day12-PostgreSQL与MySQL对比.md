# PostgreSQL 与 MySQL 选型

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [13 数据库与中间件](../../CATALOG.md#unit-13) · 第 12 课

> **学习目标**　从事务、索引和查询模式出发比较两种数据库。

<details>
<summary>本篇目录 · 11 节</summary>

- [01 · 全景：MySQL vs PostgreSQL 一图速览](#s01)
- [02 · 架构差异](#s02)
- [03 · MVCC 实现差异](#s03)
- [04 · 索引差异](#s04)
- [05 · 数据类型差异](#s05)
- [06 · 扩展性（Extension）](#s06)
- [07 · WAL 与复制](#s07)
- [08 · SQL 标准兼容性](#s08)
- [09 · 性能对比](#s09)
- [10 · 选型决策树](#s10)
- [11 · 知识地图](#s11)

</details>

> **延伸阅读**　本文是数据库系列的收官之作，串联前 11 天所有知识。MVCC 差异对比 [MySQL 事务与 MVCC](Day02-事务与MVCC.md)。索引类型扩展 [MySQL 索引与 B+ 树](Day01-索引与B+树.md)。锁模型差异关联 [MySQL 锁与并发控制](Day03-锁机制.md)。复制架构关联 [MySQL 高可用与分库分表](Day04-高可用与分库分表.md)。查询优化关联 [MySQL 慢查询与执行计划](Day05-慢查询优化.md)。JSONB 对标 [MongoDB 文档建模与存储引擎](Day11-MongoDB文档模型与引擎.md)。

---

<a id="s01"></a>

## 01 · 全景：MySQL vs PostgreSQL 一图速览

```mermaid
graph TB
    ROOT["MySQL vs PostgreSQL<br/>10 维全面对比"]
    ROOT --> ARCH["架构模型"]
    ROOT --> MVCC["MVCC 实现"]
    ROOT --> IDX["索引体系"]
    ROOT --> TYPE["数据类型"]
    ROOT --> EXT["扩展性"]
    ROOT --> WAL_REP["WAL 与复制"]
    ROOT --> SQL_STD["SQL 标准"]
    ROOT --> PERF["性能特征"]
    ROOT --> ECO["生态与工具"]
    ROOT --> SELECT["选型决策"]

    ARCH --> ARCH_M["MySQL: 插件式存储引擎<br/>线程模型"]
    ARCH --> ARCH_P["PG: 单一引擎 + Extension<br/>进程模型"]

    MVCC --> MVCC_M["MySQL: undo log 重构旧版本<br/>堆表不膨胀"]
    MVCC --> MVCC_P["PG: 多版本存堆表<br/>VACUUM 清理死元组"]

    IDX --> IDX_M["MySQL: B-Tree / Hash"]
    IDX --> IDX_P["PG: B-Tree / GiST / GIN<br/>BRIN / SP-GiST / Hash"]

    EXT --> EXT_M["MySQL: 无扩展机制"]
    EXT --> EXT_P["PG: CREATE EXTENSION<br/>PostGIS / pgvector / Citus"]

    style ROOT fill:#d6eaf8,stroke:#2980b9,stroke-width:2px
    style ARCH fill:#d5f5e3,stroke:#27ae60
    style MVCC fill:#fadbd8,stroke:#e74c3c
    style IDX fill:#fdebd0,stroke:#e67e22
    style TYPE fill:#d5f5e3,stroke:#27ae60
    style EXT fill:#d6eaf8,stroke:#2980b9
    style WAL_REP fill:#fadbd8,stroke:#e74c3c
    style SQL_STD fill:#fdebd0,stroke:#e67e22
    style PERF fill:#d5f5e3,stroke:#27ae60
    style ECO fill:#fdebd0,stroke:#e67e22
    style SELECT fill:#d6eaf8,stroke:#2980b9
    style ARCH_M fill:#fdebd0,stroke:#e67e22
    style ARCH_P fill:#d5f5e3,stroke:#27ae60
    style MVCC_M fill:#fdebd0,stroke:#e67e22
    style MVCC_P fill:#d5f5e3,stroke:#27ae60
    style IDX_M fill:#fdebd0,stroke:#e67e22
    style IDX_P fill:#d5f5e3,stroke:#27ae60
    style EXT_M fill:#fadbd8,stroke:#e74c3c
    style EXT_P fill:#d5f5e3,stroke:#27ae60
```

### 10 维对比速查表

| 对比维度 | **MySQL (InnoDB)** | **PostgreSQL** | 重要度 |
|---------|-------------------|---------------|-----------|
| 架构模型 | **插件式存储引擎 + 线程模型** | **单一引擎 + 进程模型** | ⭐⭐⭐ |
| MVCC | **undo log 重构旧版本** | **多版本存堆表 + VACUUM** | ⭐⭐⭐⭐⭐ |
| 索引类型 | **B-Tree / Hash / Full-Text** | **B-Tree / GiST / GIN / BRIN / SP-GiST** | ⭐⭐⭐⭐ |
| 数据类型 | **基础类型 + JSON (5.7+)** | **JSONB / Array / Range / hstore / Network** | ⭐⭐⭐⭐ |
| 扩展机制 | **❌ 无原生扩展** | **✅ CREATE EXTENSION (PostGIS/pgvector)** | ⭐⭐⭐⭐ |
| 复制机制 | **redo log + binlog 两阶段提交** | **单一 WAL 做复制 + 恢复** | ⭐⭐⭐ |
| SQL 标准 | **早期非标准行为多，8.0 大幅改善** | **✅ 高度兼容 SQL 标准** | ⭐⭐⭐ |
| OLTP 简单查询 | **✅ 略快（线程模型轻量）** | **稍慢（进程模型开销）** | ⭐⭐⭐ |
| 复杂分析查询 | **优化器较简单** | **✅ 优化器更智能，JOIN 算法更丰富** | ⭐⭐⭐⭐ |
| 社区趋势 | **存量大，互联网主流** | **✅ 增速最快，Stack Overflow 最受欢迎** | ⭐⭐⭐ |

---

<a id="s02"></a>

## 02 · 架构差异

### MySQL：插件式存储引擎 + 线程模型

MySQL 采用**分层架构**：Server 层（连接、解析、优化）+ 存储引擎层。引擎可插拔替换：

```sql
-- 查看支持的存储引擎
SHOW ENGINES;

-- InnoDB：默认，支持事务、行锁、MVCC
-- MyISAM：不支持事务，表锁，适合只读
-- Memory：内存表，重启丢失
-- 跨引擎事务受限！一个 JOIN 如果涉及 InnoDB 和 MyISAM，无法保证 ACID
```

**线程模型**：每个客户端连接对应一个线程，通过线程池复用。线程创建/销毁开销小，上下文切换轻量。

**优点**：灵活，引擎可替换；线程模型对简单查询高效。

**缺点**：跨引擎事务受限；引擎间接口抽象层有性能损失；MyISAM 等旧引擎拖累生态印象。

### PostgreSQL：单一引擎 + 进程模型

PostgreSQL 不区分存储引擎层，所有功能（MVCC、WAL、索引）**深度内建于单一引擎**：

```bash
# PG 进程模型：每个连接 fork 一个后端进程
$ ps aux | grep postgres
postgres  postmaster        # 主进程
postgres  checkpointer      # 检查点进程
postgres  background writer # 后台写进程
postgres  walwriter         # WAL 写进程
postgres  autovacuum launcher # 自动清理启动器
postgres  backend (user=app) # 每个连接一个进程
```

**进程模型**：每个客户端连接 fork 一个独立进程。进程间通过共享内存通信。进程隔离性好（一个进程崩溃不影响其他），但内存开销大。

**优点**：单一引擎深度集成，无跨引擎问题；进程隔离稳定性好；可扩展性极强（Extension 机制）。

**缺点**：进程创建开销大（需要连接池如 PgBouncer）；内存占用高于线程模型。

### 架构对比表

| 对比维度 | **MySQL (InnoDB)** | **PostgreSQL** |
|---------|-------------------|---------------|
| 存储引擎 | **插件式**，可替换 | **单一引擎**，深度集成 |
| 并发模型 | **线程**，轻量高效 | **进程**，隔离稳定 |
| 连接管理 | 自带线程池 (Enterprise) | **需外部连接池** (PgBouncer) |
| 内存模型 | 线程共享进程内存 | 共享内存 + 进程独立内存 |
| 崩溃隔离 | ⚠️ 一个线程崩溃可能影响全局 | ✅ 进程崩溃独立 |
| 扩展方式 | 存储引擎插件 | **Extension 机制** |
| 典型部署 | 直连 / ProxySQL | PgBouncer + PG |

---

<a id="s03"></a>

## 03 · MVCC 实现差异

### MySQL InnoDB 的 MVCC：undo log 重构旧版本

```mermaid
graph LR
    subgraph MySQL_MVCC ["MySQL InnoDB MVCC"]
        direction TB
        HEAP["堆表（Heap）<br/>只存最新版本"]
        UNDO["undo log<br/>回滚段 Rollback Segment"]
        HEAP -->|"DB_ROLL_PTR 指向"| UNDO
        UNDO -->|"旧版本链"| UNDO2["更旧版本"]
        UNDO2 -->|"继续回溯"| UNDO3["..."]
        READ["快照读 SELECT"] -->|"通过 Read View<br/>判断可见性"| HEAP
        READ -->|"不可见？沿 undo 链<br/>重构旧版本"| UNDO
        PURGE["purge 线程"] -->|"清理无活跃事务<br/>引用的旧版本"| UNDO
    end

    style HEAP fill:#d6eaf8,stroke:#2980b9
    style UNDO fill:#fdebd0,stroke:#e67e22
    style UNDO2 fill:#fdebd0,stroke:#e67e22
    style UNDO3 fill:#fdebd0,stroke:#e67e22
    style READ fill:#d5f5e3,stroke:#27ae60
    style PURGE fill:#fadbd8,stroke:#e74c3c
```

**工作原理**：

- 堆表中**只保留最新版本**，旧版本存放在 undo log 中
- 每行包含隐藏列：`DB_TRX_ID`（最后修改的事务 ID）、`DB_ROLL_PTR`（指向 undo log 旧版本）
- 快照读时，通过 Read View 的可见性算法判断当前版本是否可见
- 不可见时，沿 `DB_ROLL_PTR` 链回溯 undo log，重构旧版本
- **purge 线程**异步清理不再被任何活跃事务引用的 undo log

```sql
-- MySQL 查看 undo log 状态
SHOW ENGINE INNODB STATUS\G
-- 关注 TRANSACTIONS 部分的 History list length
-- 该值持续增长 → 说明有长事务阻止 purge
```

**优点**：✅ 堆表不膨胀（旧版本在 undo log 中，purge 后空间回收）

**缺点**：❌ 长事务导致 undo log 膨胀（History list length 暴涨）；回滚速度取决于 undo log 长度

### PostgreSQL 的 MVCC：多版本直接存堆表

```mermaid
graph LR
    subgraph PG_MVCC ["PostgreSQL MVCC"]
        direction TB
        HEAP_PG["堆表（Heap）<br/>多版本共存！"]
        V1["Version 1<br/>xmin=100, xmax=200<br/>（死元组 Dead Tuple）"]
        V2["Version 2<br/>xmin=200, xmax=300<br/>（死元组）"]
        V3["Version 3 (最新)<br/>xmin=300, xmax=0<br/>（活元组）"]
        HEAP_PG --> V1
        HEAP_PG --> V2
        HEAP_PG --> V3
        VACUUM["VACUUM 进程"] -->|"清理死元组<br/>更新 VM"| V1
        VACUUM -->|"清理死元组"| V2
        VM["Visibility Map<br/>标记全可见页"] -.->|"加速 Index-Only Scan"| HEAP_PG
    end

    style HEAP_PG fill:#d6eaf8,stroke:#2980b9
    style V1 fill:#fadbd8,stroke:#e74c3c
    style V2 fill:#fadbd8,stroke:#e74c3c
    style V3 fill:#d5f5e3,stroke:#27ae60
    style VACUUM fill:#fdebd0,stroke:#e67e22
    style VM fill:#d5f5e3,stroke:#27ae60
```

**工作原理**：

- 每次 UPDATE 不修改原行，而是**插入一个新版本**，旧版本标记为"死元组"（Dead Tuple）
- 每行包含：`xmin`（创建该版本的事务 ID）、`xmax`（删除/更新该版本的事务 ID，0 表示活跃）
- 可见性判断：当前事务的快照能看到 `xmin 已提交 && (xmax=0 || xmax 未提交)` 的版本
- **VACUUM 进程**负责清理死元组，回收空间，更新 Visibility Map

```sql
-- PostgreSQL 查看表膨胀情况
SELECT schemaname, relname,
       n_live_tup,       -- 活元组数
       n_dead_tup,       -- 死元组数
       round(n_dead_tup * 100.0 / NULLIF(n_live_tup + n_dead_tup, 0), 2) AS dead_ratio
FROM pg_stat_user_tables
WHERE n_dead_tup > 10000
ORDER BY n_dead_tup DESC;

-- 手动执行 VACUUM
VACUUM VERBOSE my_table;       -- 普通 VACUUM：回收空间但不归还 OS
VACUUM FULL my_table;          -- VACUUM FULL：重写整表，归还 OS（⚠️ 锁表！）

-- 查看 autovacuum 配置
SHOW autovacuum_vacuum_threshold;        -- 默认 50
SHOW autovacuum_vacuum_scale_factor;     -- 默认 0.2
-- 触发条件：dead_tuples > threshold + scale_factor * n_live_tup
```

**VACUUM 类型详解**：

| VACUUM 类型 | 行为 | 锁级别 | 空间归还 OS | 适用场景 |
|------------|------|-------|-----------|---------|
| **VACUUM** | 标记死元组空间可复用 | ⚠️ 不阻塞读写 | ❌ 不归还 | 日常自动清理 |
| **VACUUM FULL** | 重写整表，紧凑存储 | ❌ **ACCESS EXCLUSIVE 锁** | ✅ 归还 | 严重膨胀时手动执行 |
| **autovacuum** | 后台自动触发 VACUUM | ⚠️ 不阻塞读写 | ❌ 不归还 | 默认开启，生产必须保持 |

**优点**：✅ 回滚极快（旧版本已在堆中，只需标记 xmax）；UPDATE 不需要维护 undo log

**缺点**：❌ 表膨胀（死元组占据磁盘空间）；VACUUM 消耗 CPU 和 I/O；VACUUM FULL 需要锁表

### MVCC 详细对比表

| 对比维度 | **MySQL InnoDB** | **PostgreSQL** |
|---------|-----------------|---------------|
| 旧版本存储 | **undo log**（独立空间） | **堆表内**（与新版本共存） |
| 版本标识 | `DB_TRX_ID` + `DB_ROLL_PTR` | `xmin` + `xmax` |
| 读旧版本 | 沿 undo 链**重构** | **直接读取**堆表中的旧版本 |
| 空间回收 | purge 线程清理 undo log | **VACUUM** 清理死元组 |
| 堆表膨胀 | ✅ **不膨胀** | ❌ **会膨胀**（需 VACUUM） |
| 回滚速度 | ⚠️ 慢（需逆向应用 undo） | ✅ **极快**（标记 xmax 即可） |
| 长事务影响 | undo log 膨胀 | 死元组无法清理 → 表膨胀 |
| 清理机制 | purge 线程（自动） | autovacuum（自动）+ 手动 VACUUM |
| Index-Only Scan | ✅ 覆盖索引即可 | 需 **Visibility Map** 全可见页才能跳过堆表 |
| UPDATE 开销 | 修改原行 + 写 undo log | **插入新行** + 标记旧行 → 写放大 |

---

<a id="s04"></a>

## 04 · 索引差异

### 共同支持：B-Tree 索引

MySQL 和 PostgreSQL 都以 **B-Tree** 作为默认索引结构，支持等值查询和范围查询。

```sql
-- 两者语法基本一致
CREATE INDEX idx_name ON users (name);
CREATE UNIQUE INDEX idx_email ON users (email);
```

### PostgreSQL 独有索引类型

```mermaid
graph TB
    PG_IDX["PostgreSQL 索引体系"]
    PG_IDX --> BTREE["B-Tree<br/>默认，等值/范围"]
    PG_IDX --> GIST["GiST<br/>地理/全文/范围"]
    PG_IDX --> GIN["GIN<br/>全文搜索/JSONB/数组"]
    PG_IDX --> BRIN["BRIN<br/>大表 + 自然排序列"]
    PG_IDX --> SPGIST["SP-GiST<br/>不平衡数据结构"]
    PG_IDX --> HASH_IDX["Hash<br/>纯等值查询"]

    GIST --> GIST_USE["PostGIS 地理查询<br/>范围类型 overlap<br/>全文搜索 tsvector"]
    GIN --> GIN_USE["JSONB 字段索引<br/>数组 @> 包含查询<br/>全文搜索 to_tsvector"]
    BRIN --> BRIN_USE["时序数据表<br/>日志表按时间排序<br/>极小索引体积"]
    SPGIST --> SPGIST_USE["四叉树/k-d 树<br/>IP 地址范围<br/>电话号码前缀"]

    style PG_IDX fill:#d6eaf8,stroke:#2980b9,stroke-width:2px
    style BTREE fill:#d5f5e3,stroke:#27ae60
    style GIST fill:#fdebd0,stroke:#e67e22
    style GIN fill:#fadbd8,stroke:#e74c3c
    style BRIN fill:#d5f5e3,stroke:#27ae60
    style SPGIST fill:#fdebd0,stroke:#e67e22
    style HASH_IDX fill:#d6eaf8,stroke:#2980b9
    style GIST_USE fill:#fdebd0,stroke:#e67e22
    style GIN_USE fill:#fadbd8,stroke:#e74c3c
    style BRIN_USE fill:#d5f5e3,stroke:#27ae60
    style SPGIST_USE fill:#fdebd0,stroke:#e67e22
```

**各索引类型详解**：

```sql
-- GiST (Generalized Search Tree)：地理/范围/全文
-- 适用：PostGIS 空间查询、范围类型重叠判断
CREATE INDEX idx_location ON places USING gist (geom);
SELECT * FROM places WHERE ST_DWithin(geom, ST_MakePoint(116.4, 39.9)::geography, 1000);

-- GIN (Generalized Inverted Index)：倒排索引
-- 适用：JSONB 字段、数组包含查询、全文搜索
CREATE INDEX idx_tags ON articles USING gin (tags);   -- tags 是数组类型
SELECT * FROM articles WHERE tags @> ARRAY['postgresql', 'database'];

CREATE INDEX idx_data ON events USING gin (metadata jsonb_path_ops);
SELECT * FROM events WHERE metadata @> '{"level": "error"}';

-- BRIN (Block Range Index)：块范围索引
-- 适用：数据与物理存储顺序一致的大表（时序数据、日志）
-- 索引体积极小：10 亿行表，BRIN 索引可能只有几 MB（B-Tree 可能数 GB）
CREATE INDEX idx_created ON logs USING brin (created_at);

-- SP-GiST：不平衡数据结构（四叉树、k-d 树、前缀树）
CREATE INDEX idx_ip ON access_log USING spgist (client_ip inet_ops);

-- Hash：纯等值查询（PG 10+ 支持 WAL，生产可用）
CREATE INDEX idx_session ON sessions USING hash (session_id);
```

### PostgreSQL 高级索引特性

```sql
-- 部分索引 (Partial Index)：只索引满足条件的行
-- 场景：只有 5% 的订单是 pending 状态，只索引这部分
CREATE INDEX idx_pending_orders ON orders (created_at)
WHERE status = 'pending';
-- 索引体积减少 95%，查询 pending 订单飞快

-- 表达式索引：对表达式创建索引
CREATE INDEX idx_lower_email ON users (lower(email));
SELECT * FROM users WHERE lower(email) = 'zhangsan@example.com';

-- 覆盖索引 INCLUDE (PG 11+)
CREATE INDEX idx_order_user ON orders (user_id) INCLUDE (total_amount, status);
-- 查询 user_id + total_amount + status 时无需回表
```

### 索引对比表

| 索引类型 | **MySQL** | **PostgreSQL** | 典型场景 |
|---------|----------|---------------|---------|
| B-Tree | ✅ 默认 | ✅ 默认 | 等值/范围查询 |
| Hash | ⚠️ Memory 引擎 | ✅ PG 10+ WAL 支持 | 纯等值查询 |
| Full-Text | ✅ 支持 | ✅ tsvector + GIN | 全文搜索 |
| GiST | ❌ | ✅ | 地理、范围、全文 |
| GIN | ❌ | ✅ | JSONB、数组、全文 |
| BRIN | ❌ | ✅ | 时序/日志大表 |
| SP-GiST | ❌ | ✅ | IP、电话前缀 |
| 部分索引 | ❌ | ✅ | 高选择性子集 |
| 表达式索引 | ⚠️ 5.7+ 虚拟列间接实现 | ✅ 原生支持 | `lower()` / `extract()` |
| INCLUDE 覆盖 | ❌ | ✅ PG 11+ | 避免回表 |

---

<a id="s05"></a>

## 05 · 数据类型差异

### PostgreSQL 强大的原生类型

```sql
-- JSONB：二进制 JSON，支持 GIN 索引，替代部分 MongoDB 场景
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    attrs JSONB DEFAULT '{}'
);
INSERT INTO products (name, attrs) VALUES
    ('iPhone 15', '{"color": "black", "storage": 256, "tags": ["5G", "USB-C"]}');

-- JSONB + GIN 索引 → 高效查询
CREATE INDEX idx_attrs ON products USING gin (attrs jsonb_path_ops);
SELECT * FROM products WHERE attrs @> '{"color": "black"}';
SELECT * FROM products WHERE attrs -> 'storage' > '128';
SELECT * FROM products WHERE attrs -> 'tags' ? '5G';  -- 包含 tag

-- Array：原生数组类型
CREATE TABLE articles (
    id SERIAL PRIMARY KEY,
    title TEXT,
    tags TEXT[]  -- 数组类型
);
INSERT INTO articles (title, tags) VALUES ('PG 入门', ARRAY['postgresql', 'database', 'tutorial']);
SELECT * FROM articles WHERE tags @> ARRAY['postgresql'];  -- 包含查询
SELECT * FROM articles WHERE 'database' = ANY(tags);       -- ANY 查询

-- Range：范围类型
CREATE TABLE reservations (
    id SERIAL PRIMARY KEY,
    room_id INT,
    period TSRANGE  -- 时间范围
);
INSERT INTO reservations (room_id, period) VALUES (101, '[2024-01-01, 2024-01-05)');
-- 重叠检测：防止同一房间时间冲突
ALTER TABLE reservations ADD CONSTRAINT no_overlap
    EXCLUDE USING gist (room_id WITH =, period WITH &&);

-- Network 类型：inet, cidr, macaddr
CREATE TABLE firewall_rules (
    id SERIAL PRIMARY KEY,
    source_ip INET,
    target_cidr CIDR
);
SELECT * FROM firewall_rules WHERE source_ip << '192.168.1.0/24';  -- 子网包含

-- UUID：原生支持
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE TABLE sessions (
    id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
    user_id INT,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Composite Type：自定义复合类型
CREATE TYPE address AS (
    street TEXT,
    city TEXT,
    zip TEXT
);
CREATE TABLE customers (
    id SERIAL PRIMARY KEY,
    name TEXT,
    home_address address
);
```

### 数据类型对比表

| 数据类型 | **MySQL** | **PostgreSQL** | 差异说明 |
|---------|----------|---------------|---------|
| JSON | ✅ JSON (5.7+) | ✅ **JSONB** (二进制) | PG 的 JSONB 支持 GIN 索引，查询性能远超 MySQL JSON |
| 数组 | ❌ 不支持 | ✅ **Array** 原生 | PG 支持数组索引、包含查询 |
| 范围 | ❌ 不支持 | ✅ **Range** 类型 | 时间/数值范围 + 排他约束 |
| 键值对 | ❌ 不支持 | ✅ **hstore** | 轻量 KV，被 JSONB 逐步替代 |
| 网络地址 | VARCHAR 模拟 | ✅ **inet/cidr/macaddr** | 原生子网计算、包含判断 |
| UUID | VARCHAR(36) | ✅ **UUID** 原生 | PG 128-bit 存储，MySQL 字符串存储 |
| 枚举 | ✅ ENUM | ✅ ENUM（更灵活） | PG 可 ALTER TYPE 添加值 |
| 复合类型 | ❌ 不支持 | ✅ **Composite Type** | 自定义结构体类型 |
| 地理信息 | ⚠️ 有限空间函数 | ✅ **PostGIS 扩展** | PostGIS 是 GIS 行业标准 |

---

<a id="s06"></a>

## 06 · 扩展性（Extension）

### PostgreSQL 的杀手锏：CREATE EXTENSION

PostgreSQL 的 Extension 机制允许**在不修改核心代码的前提下**添加数据类型、索引方法、函数、操作符，甚至全新的存储引擎。

```sql
-- 安装和使用扩展
CREATE EXTENSION postgis;           -- 地理信息系统
CREATE EXTENSION pg_trgm;           -- 模糊搜索（三字母组相似度）
CREATE EXTENSION pg_stat_statements; -- SQL 执行统计
CREATE EXTENSION pgcrypto;          -- 加密函数
CREATE EXTENSION "uuid-ossp";       -- UUID 生成

-- 查看已安装扩展
SELECT * FROM pg_extension;
-- 查看可用扩展
SELECT * FROM pg_available_extensions WHERE name LIKE 'pg%';
```

### 常用扩展详解

| 扩展 | 功能 | 场景 | 价值 |
|-----|------|------|---------|
| **PostGIS** | 地理信息系统 | 地图、打车、外卖配送范围 | ⭐⭐⭐⭐⭐ |
| **pgvector** | 向量数据库 | AI Embedding 搜索、RAG | ⭐⭐⭐⭐⭐ |
| **TimescaleDB** | 时序数据库 | IoT、监控指标 | ⭐⭐⭐⭐ |
| **Citus** | 分布式/分片 | 大规模 OLTP 水平扩展 | ⭐⭐⭐⭐ |
| **pg_trgm** | 三字母组相似度 | LIKE '%keyword%' 模糊搜索加速 | ⭐⭐⭐ |
| **pg_stat_statements** | SQL 统计 | 慢查询分析 TOP SQL | ⭐⭐⭐⭐ |
| **FDW** | 外部数据包装器 | 查询 MySQL、MongoDB、CSV、S3 | ⭐⭐⭐ |
| **pg_partman** | 自动分区管理 | 按时间自动创建/删除分区 | ⭐⭐⭐ |

```sql
-- pgvector 实战：AI 向量搜索
CREATE EXTENSION vector;
CREATE TABLE documents (
    id SERIAL PRIMARY KEY,
    content TEXT,
    embedding vector(1536)  -- OpenAI text-embedding-ada-002 的维度
);

-- 创建 IVFFlat 索引加速向量搜索
CREATE INDEX idx_embedding ON documents
    USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);

-- 语义相似度搜索：找最相近的 5 个文档
SELECT id, content, embedding <=> '[0.1, 0.2, ...]'::vector AS distance
FROM documents
ORDER BY embedding <=> '[0.1, 0.2, ...]'::vector
LIMIT 5;

-- FDW：从 PG 直接查询 MySQL
CREATE EXTENSION mysql_fdw;
CREATE SERVER mysql_server FOREIGN DATA WRAPPER mysql_fdw
    OPTIONS (host 'mysql-host', port '3306');
CREATE USER MAPPING FOR postgres SERVER mysql_server
    OPTIONS (username 'reader', password 'xxx');
CREATE FOREIGN TABLE mysql_users (
    id INT, name TEXT, email TEXT
) SERVER mysql_server OPTIONS (dbname 'mydb', table_name 'users');
-- 现在可以直接 SELECT * FROM mysql_users JOIN pg_orders ON ...
```

### MySQL 为什么没有类似机制

MySQL 的扩展方式是**存储引擎插件**和 **UDF（用户自定义函数）**，但：

- 无法添加新的**数据类型**和**索引方法**
- 不能修改查询优化器行为
- UDF 需要 C/C++ 编写，安全性和易用性远不如 PG Extension
- 本质上是"插件"而非"扩展"——改变的是存储层，不是 SQL 层

---

<a id="s07"></a>

## 07 · WAL 与复制

### 日志架构对比

```mermaid
graph TB
    subgraph MySQL_LOG ["MySQL 日志架构"]
        direction TB
        M_TXN["事务提交"] --> M_REDO["① redo log (InnoDB 层)<br/>物理日志，循环写"]
        M_TXN --> M_BINLOG["② binlog (Server 层)<br/>逻辑日志，追加写"]
        M_REDO -->|"2PC 保一致"| M_BINLOG
        M_BINLOG -->|"主从复制"| M_SLAVE["从库"]
        M_REDO -->|"崩溃恢复"| M_RECOVERY["Recovery"]
    end

    subgraph PG_LOG ["PostgreSQL 日志架构"]
        direction TB
        P_TXN["事务提交"] --> P_WAL["WAL (Write-Ahead Log)<br/>唯一日志，统一处理"]
        P_WAL -->|"流复制"| P_STANDBY["Standby 从库"]
        P_WAL -->|"崩溃恢复"| P_RECOVERY["Recovery"]
        P_WAL -->|"逻辑解码"| P_CDC["CDC (Debezium)"]
    end

    style M_TXN fill:#fdebd0,stroke:#e67e22
    style M_REDO fill:#fadbd8,stroke:#e74c3c
    style M_BINLOG fill:#fadbd8,stroke:#e74c3c
    style M_SLAVE fill:#d5f5e3,stroke:#27ae60
    style M_RECOVERY fill:#d6eaf8,stroke:#2980b9
    style P_TXN fill:#fdebd0,stroke:#e67e22
    style P_WAL fill:#d5f5e3,stroke:#27ae60
    style P_STANDBY fill:#d5f5e3,stroke:#27ae60
    style P_RECOVERY fill:#d6eaf8,stroke:#2980b9
    style P_CDC fill:#d6eaf8,stroke:#2980b9
```

**关键差异**：

| 对比维度 | **MySQL** | **PostgreSQL** |
|---------|----------|---------------|
| 日志数量 | **两套**：redo log + binlog | **一套**：WAL |
| 一致性保证 | 需要 **2PC 两阶段提交** | WAL 天然一致 |
| 复制基础 | binlog（逻辑日志） | WAL（物理/逻辑） |
| 崩溃恢复 | redo log | WAL |
| 架构复杂度 | ⚠️ 两套日志协调复杂 | ✅ 单一日志简洁 |

### PostgreSQL 复制类型

```sql
-- 流复制 (Streaming Replication)：物理复制，字节级
-- 主库 postgresql.conf
-- wal_level = replica
-- max_wal_senders = 10

-- 从库恢复配置 (PG 12+)
-- primary_conninfo = 'host=master port=5432 user=replicator'
-- standby_mode = on  (PG 12 之前)

-- 逻辑复制 (Logical Replication, PG 10+)：行级，可选择性复制
-- 主库创建发布
CREATE PUBLICATION my_pub FOR TABLE orders, users;

-- 从库创建订阅
CREATE SUBSCRIPTION my_sub
    CONNECTION 'host=master dbname=mydb'
    PUBLICATION my_pub;

-- 逻辑复制优势：
-- 1. 可以只复制部分表
-- 2. 可以跨大版本复制（用于滚动升级！）
-- 3. 订阅端可以有自己的索引和表结构差异
-- 4. 支持双向复制（BDR 扩展）
```

### 逻辑解码：CDC 场景

```yaml
# Debezium + PostgreSQL 逻辑解码 → Kafka CDC
# docker-compose.yml 片段
services:
  debezium:
    image: debezium/connect:2.4
    environment:
      BOOTSTRAP_SERVERS: kafka:9092
      GROUP_ID: debezium-pg
      CONFIG_STORAGE_TOPIC: debezium-configs
    # Debezium 通过 PG 的逻辑解码插槽读取 WAL 变更
    # 实时同步到 Kafka，下游消费者可做 ES 索引、数据仓库同步等

# PostgreSQL 配置
# wal_level = logical
# max_replication_slots = 4
```

---

<a id="s08"></a>

## 08 · SQL 标准兼容性

### PostgreSQL：高度兼容 SQL 标准

```sql
-- CTE 递归查询：组织架构树（MySQL 8.0+ 也支持）
WITH RECURSIVE org_tree AS (
    SELECT id, name, manager_id, 1 AS depth
    FROM employees WHERE manager_id IS NULL
    UNION ALL
    SELECT e.id, e.name, e.manager_id, t.depth + 1
    FROM employees e JOIN org_tree t ON e.manager_id = t.id
)
SELECT * FROM org_tree ORDER BY depth, name;

-- UPSERT：INSERT ... ON CONFLICT（PG 9.5+）
INSERT INTO user_stats (user_id, login_count, last_login)
VALUES (1001, 1, now())
ON CONFLICT (user_id) DO UPDATE SET
    login_count = user_stats.login_count + 1,
    last_login = EXCLUDED.last_login;
-- MySQL 用 INSERT ... ON DUPLICATE KEY UPDATE（非标准）

-- RETURNING：INSERT/UPDATE/DELETE 返回受影响行
INSERT INTO orders (user_id, amount) VALUES (1001, 99.9)
RETURNING id, created_at;
-- MySQL 没有 RETURNING，需要 LAST_INSERT_ID() 或额外 SELECT

-- LATERAL JOIN：子查询引用外层表
SELECT u.name, recent.title, recent.created_at
FROM users u
CROSS JOIN LATERAL (
    SELECT title, created_at FROM articles
    WHERE articles.user_id = u.id
    ORDER BY created_at DESC LIMIT 3
) recent;
-- 等价于"对每个用户取最新 3 篇文章"

-- 窗口函数高级用法
SELECT department, name, salary,
    salary - LAG(salary) OVER (PARTITION BY department ORDER BY salary) AS diff_from_prev,
    PERCENT_RANK() OVER (PARTITION BY department ORDER BY salary) AS percentile
FROM employees;
```

### SQL 兼容性对比

| SQL 特性 | **MySQL** | **PostgreSQL** | 说明 |
|---------|----------|---------------|------|
| CTE (WITH) | ✅ 8.0+ | ✅ 一直支持 | PG 支持更早更成熟 |
| 窗口函数 | ✅ 8.0+ | ✅ 一直支持 | PG 支持更多窗口函数 |
| RETURNING | ❌ | ✅ | PG 独有，减少一次 SELECT |
| LATERAL JOIN | ✅ 8.0+ (有限) | ✅ 完整支持 | PG 更灵活 |
| UPSERT | ON DUPLICATE KEY | **ON CONFLICT** | PG 语法更标准 |
| GENERATED COLUMN | ✅ 5.7+ | ✅ PG 12+ | 两者都支持 |
| GROUP BY 宽松模式 | ⚠️ 默认宽松（非标准） | ✅ 严格模式 | MySQL 的 `ONLY_FULL_GROUP_BY` |
| 隐式类型转换 | ⚠️ 非常宽松 | ✅ 严格 | MySQL `'1' + 1 = 2`，PG 报错 |
| CHECK 约束 | ⚠️ 8.0.16+ 才生效 | ✅ 一直有效 | MySQL 长期忽略 CHECK |
| 存储过程 | ✅ | ✅ PL/pgSQL 更强 | PG 支持多种过程语言 |

---

<a id="s09"></a>

## 09 · 性能对比

### 不同场景的性能特征

| 场景 | **MySQL 表现** | **PostgreSQL 表现** | 原因分析 |
|------|--------------|-------------------|---------|
| 简单 OLTP 读写 | ✅ **略快** | 稍慢 | MySQL 线程模型轻量，连接开销小 |
| 高并发短事务 | ✅ **优势** | 需 PgBouncer | PG 进程模型连接开销大 |
| 复杂 JOIN 查询 | 一般 | ✅ **优势** | PG 支持 Hash Join / Merge Join |
| 大表分析查询 | 一般 | ✅ **优势** | PG 优化器更智能，并行查询更好 |
| JSONB 查询 | ⚠️ JSON 性能差 | ✅ **优势大** | JSONB + GIN 索引 vs 虚拟列 |
| 全文搜索 | ⚠️ 基础 | ✅ **优势** | tsvector + GIN + 词典 |
| 地理查询 | ⚠️ 有限 | ✅ **PostGIS** | PostGIS 是行业标准 |
| 写入吞吐 | ✅ 高 | ⚠️ 死元组开销 | PG 的 UPDATE 产生新行 |

### JOIN 算法对比

```sql
-- MySQL (InnoDB) 的 JOIN 算法
-- 8.0 之前：只有 Nested Loop Join（嵌套循环）
-- 8.0.18+：引入 Hash Join，但仅用于等值 JOIN 且无索引时

-- PostgreSQL 的 JOIN 算法：
-- Nested Loop Join：小表驱动
-- Hash Join：等值 JOIN，构建哈希表
-- Merge Join：两表都已排序
-- 优化器自动选择最优算法！

EXPLAIN ANALYZE
SELECT o.id, u.name, p.title
FROM orders o
JOIN users u ON o.user_id = u.id        -- 可能用 Hash Join
JOIN products p ON o.product_id = p.id   -- 可能用 Merge Join
WHERE o.created_at > '2024-01-01'
ORDER BY o.created_at DESC;
```

### 并行查询

```sql
-- PostgreSQL 并行查询 (PG 9.6+)
-- 自动对大表扫描、聚合、JOIN 使用多 worker
SET max_parallel_workers_per_gather = 4;

EXPLAIN ANALYZE
SELECT department, COUNT(*), AVG(salary)
FROM employees
GROUP BY department;
-- Gather Merge → Partial GroupAggregate → Parallel Seq Scan
-- 4 个 worker 并行扫描，最后汇总

-- MySQL 8.0 也有并行查询，但仅限 InnoDB 表的 COUNT(*)、CHECK TABLE 等
-- PG 的并行查询覆盖场景更广
```

---

<a id="s10"></a>

## 10 · 选型决策树

```mermaid
graph TD
    START["新项目数据库选型"] --> Q1{"需要地理/全文<br/>向量搜索？"}
    Q1 -->|"是"| PG1["✅ PostgreSQL<br/>PostGIS / pgvector"]
    Q1 -->|"否"| Q2{"需要 JSONB +<br/>关系型混合？"}
    Q2 -->|"是"| PG2["✅ PostgreSQL<br/>JSONB + GIN"]
    Q2 -->|"否"| Q3{"业务以复杂查询<br/>分析为主？"}
    Q3 -->|"是"| PG3["✅ PostgreSQL<br/>优化器 + 并行查询"]
    Q3 -->|"否"| Q4{"团队熟悉 MySQL<br/>且有存量系统？"}
    Q4 -->|"是"| MY1["✅ MySQL<br/>降低迁移风险"]
    Q4 -->|"否"| Q5{"简单 OLTP<br/>高并发读写？"}
    Q5 -->|"是"| MY2["✅ MySQL<br/>线程模型高效"]
    Q5 -->|"否"| PG4["✅ PostgreSQL<br/>新项目首选"]

    style START fill:#d6eaf8,stroke:#2980b9,stroke-width:2px
    style PG1 fill:#d5f5e3,stroke:#27ae60
    style PG2 fill:#d5f5e3,stroke:#27ae60
    style PG3 fill:#d5f5e3,stroke:#27ae60
    style PG4 fill:#d5f5e3,stroke:#27ae60
    style MY1 fill:#fdebd0,stroke:#e67e22
    style MY2 fill:#fdebd0,stroke:#e67e22
    style Q1 fill:#fadbd8,stroke:#e74c3c
    style Q2 fill:#fadbd8,stroke:#e74c3c
    style Q3 fill:#fdebd0,stroke:#e67e22
    style Q4 fill:#fdebd0,stroke:#e67e22
    style Q5 fill:#d6eaf8,stroke:#2980b9
```

### 场景推荐表

| 业务场景 | 推荐 | 理由 |
|---------|------|------|
| 互联网 OLTP、简单读写 | **MySQL** | 线程模型高效，生态成熟，DBA 人才多 |
| 复杂查询 + 数据分析 | **PostgreSQL** | 优化器智能，JOIN 算法丰富，并行查询 |
| 地理信息 / 全文搜索 | **PostgreSQL** | PostGIS 行业标准，tsvector + GIN |
| JSONB + 关系型混合 | **PostgreSQL** | JSONB + GIN 索引，替代部分 MongoDB 场景 |
| AI / 向量搜索 (RAG) | **PostgreSQL** | pgvector 扩展，一个数据库搞定结构化 + 向量 |
| 时序数据 | **PostgreSQL** | TimescaleDB 扩展 |
| 已有 MySQL 生态/团队 | **MySQL** | 迁移成本高，除非有明确的 PG 独有需求 |
| 新项目、无历史包袱 | **PostgreSQL** | 功能更全面，SQL 标准更好，趋势向好 |
| 超大规模分布式 | 看场景 | MySQL: Vitess/ShardingSphere; PG: Citus |

---

<a id="s11"></a>

## 11 · 知识地图

| 本文主题 | 关联知识点 | 关联笔记 | 关系说明 |
|---------|----------|---------|---------|
| MVCC 对比 | undo log 版本链 vs 死元组 | [MySQL 事务与 MVCC](Day02-事务与MVCC.md) | MySQL MVCC 的 Read View 可见性算法在事务篇详解 |
| 索引类型 | B-Tree / GIN / GiST / BRIN | [MySQL 索引与 B+ 树](Day01-索引与B+树.md) | B-Tree 原理通用，PG 额外支持多种索引类型 |
| 锁模型差异 | 行锁、Gap Lock、Advisory Lock | [MySQL 锁与并发控制](Day03-锁机制.md) | PG 有 Advisory Lock（应用级锁），MySQL 有 Next-Key Lock |
| 复制架构 | WAL 流复制 vs binlog 主从 | [MySQL 高可用与分库分表](Day04-高可用与分库分表.md) | 复制是高可用的基础，PG 单一 WAL 架构更简洁 |
| 查询优化 | 优化器、JOIN 算法、并行查询 | [MySQL 慢查询与执行计划](Day05-慢查询优化.md) | PG 优化器更智能，EXPLAIN 输出信息更丰富 |
| JSONB 对比 | 文档模型、嵌套查询 | [MongoDB 文档建模与存储引擎](Day11-MongoDB文档模型与引擎.md) | PG JSONB 可部分替代 MongoDB，但定位不同 |
| 分布式扩展 | Citus / Vitess / ShardingSphere | [MySQL 高可用与分库分表](Day04-高可用与分库分表.md) | 两者都有分布式方案，路径不同 |
| VACUUM 机制 | 死元组、表膨胀、xid wraparound | [MySQL 事务与 MVCC](Day02-事务与MVCC.md) | VACUUM 是 PG MVCC 的必要配套机制 |
| Extension 生态 | PostGIS / pgvector / TimescaleDB | [MySQL 索引与 B+ 树](Day01-索引与B+树.md) | 扩展通常自带新索引类型 |
| WAL 与 CDC | 逻辑解码、Debezium | [MySQL 高可用与分库分表](Day04-高可用与分库分表.md) | 逻辑解码是 PG 做 CDC 的核心能力 |

---

[← 上一篇 · MongoDB 文档建模与存储引擎](Day11-MongoDB文档模型与引擎.md) · [本单元目录](../../CATALOG.md#unit-13) · [下一篇 · CAP 与 BASE 一致性模型 →](../分布式系统/CAP与BASE.md)
