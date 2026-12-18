# MongoDB 文档建模与存储引擎

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [13 数据库与中间件](../../CATALOG.md#unit-13) · 第 11 课

> **学习目标**　什么时候应该把数据嵌入同一文档，什么时候使用引用？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · 全景：MongoDB 知识地图](#s01)
- [02 · 文档模型](#s02)
- [03 · WiredTiger 存储引擎](#s03)
- [04 · 索引](#s04)
- [05 · 聚合管道（Aggregation Pipeline）](#s05)
- [06 · 副本集（Replica Set）](#s06)
- [07 · 分片（Sharding）](#s07)
- [08 · 事务支持](#s08)
- [09 · MongoDB vs MySQL 选型](#s09)
- [10 · 知识地图](#s10)

</details>

> **延伸阅读**　MongoDB 的索引底层也是 B+ 树，对比见 [MySQL 索引与 B+ 树](Day01-索引与B+树.md)。事务支持对比 MySQL 的 MVCC，见 [MySQL 事务与 MVCC](Day02-事务与MVCC.md)。副本集高可用类似 MySQL 主从，见 [MySQL 高可用与分库分表](Day04-高可用与分库分表.md)。分片策略关联 [CAP与BASE](../分布式系统/CAP与BASE.md) 中的分布式理论。MongoDB vs PostgreSQL JSONB 能力见 [PostgreSQL 与 MySQL 选型](Day12-PostgreSQL与MySQL对比.md)。

---

<a id="s01"></a>

## 01 · 全景：MongoDB 知识地图

```mermaid
graph TB
    ROOT["MongoDB 核心知识体系"]
    ROOT --> MODEL["文档模型<br/>BSON / Schema 设计"]
    ROOT --> ENGINE["WiredTiger 引擎<br/>B+ 树 / 压缩 / WAL"]
    ROOT --> IDX["索引体系<br/>单字段 / 复合 / 多键 / 文本"]
    ROOT --> AGG["聚合管道<br/>$match / $group / $lookup"]
    ROOT --> REPL["副本集<br/>选举 / Oplog / 读写关注"]
    ROOT --> SHARD["分片集群<br/>mongos / 分片键 / Chunk"]
    ROOT --> TX["事务支持<br/>4.0 副本集 / 4.2 分布式"]
    ROOT --> VS["选型对比<br/>MongoDB vs MySQL"]

    style ROOT fill:#d6eaf8,stroke:#2980b9,stroke-width:2px
    style MODEL fill:#d5f5e3,stroke:#27ae60
    style ENGINE fill:#fdebd0,stroke:#e67e22
    style IDX fill:#fadbd8,stroke:#e74c3c
    style AGG fill:#d6eaf8,stroke:#2980b9
    style REPL fill:#d5f5e3,stroke:#27ae60
    style SHARD fill:#fadbd8,stroke:#e74c3c
    style TX fill:#fdebd0,stroke:#e67e22
    style VS fill:#d6eaf8,stroke:#2980b9
```

### MongoDB vs RDBMS 概念映射表

| RDBMS 概念 | MongoDB 概念 | 说明 |
|-----------|-------------|------|
| **Database** | **Database** | 完全对应 |
| **Table** | **Collection** | 无固定 Schema，文档可异构 |
| **Row** | **Document** | BSON 格式，最大 16MB |
| **Column** | **Field** | 可嵌套、可数组 |
| **PRIMARY KEY** | **_id（ObjectId）** | 自动生成，全局唯一 |
| **JOIN** | **$lookup / 嵌套文档** | 推荐嵌套减少关联 |
| **INDEX** | **Index** | 底层也是 B+ 树 |
| **Transaction** | **Multi-Doc Transaction** | 4.0+ 支持 |
| **Schema** | **Schema Validation（可选）** | 默认无强制 Schema |

### MongoDB 适用场景图

```mermaid
graph LR
    subgraph BEST ["✅ 最佳场景"]
        CMS["内容管理系统<br/>文章/评论嵌套"]
        IOT["物联网时序数据<br/>海量写入"]
        GAME["游戏数据<br/>玩家属性灵活变化"]
        CATALOG["商品目录<br/>不同品类不同属性"]
        LOG["日志 & 事件存储<br/>写多读少"]
    end

    subgraph AVOID ["❌ 不适用场景"]
        FINANCE["金融交易<br/>强事务 ACID"]
        COMPLEX_JOIN["复杂多表 JOIN<br/>报表系统"]
        STRICT["严格 Schema<br/>ERP/CRM"]
    end

    style BEST fill:#d5f5e3,stroke:#27ae60
    style AVOID fill:#fadbd8,stroke:#e74c3c
```

---

<a id="s02"></a>

## 02 · 文档模型

### BSON（Binary JSON）

BSON 是 MongoDB 的底层数据格式，基于 JSON 扩展，支持更丰富的数据类型：

| 数据类型 | JSON 支持 | BSON 支持 | 说明 |
|---------|----------|----------|------|
| String | ✅ | ✅ | UTF-8 编码 |
| Number | ✅ 仅 double | ✅ **int32/int64/double/Decimal128** | 精确数值计算 |
| Boolean | ✅ | ✅ | true/false |
| Array | ✅ | ✅ | 可嵌套任意类型 |
| Object | ✅ | ✅ | 嵌套文档 |
| null | ✅ | ✅ | 空值 |
| **Date** | ❌ | ✅ | 毫秒级时间戳 |
| **ObjectId** | ❌ | ✅ | 12 字节全局唯一 ID |
| **Binary** | ❌ | ✅ | 二进制数据 |
| **Decimal128** | ❌ | ✅ | 128 位高精度小数 |
| **Regex** | ❌ | ✅ | 正则表达式 |

```javascript
// 一个典型的 BSON 文档
{
    _id: ObjectId("507f1f77bcf86cd799439011"),  // 自动生成
    name: "张三",
    age: NumberInt(28),                          // 32 位整数
    balance: NumberDecimal("99999.99"),           // 高精度小数
    tags: ["golang", "mongodb", "docker"],       // 数组
    address: {                                   // 嵌套文档
        city: "北京",
        district: "海淀区"
    },
    createdAt: ISODate("2024-01-15T08:30:00Z"),  // 日期类型
    avatar: BinData(0, "base64data...")           // 二进制
}
```

### ObjectId 结构

ObjectId 是 12 字节的唯一标识符，设计上保证分布式环境下无需中心协调即可全局唯一：

```
|<-- 4 字节 -->|<-- 5 字节 -->|<-- 3 字节 -->|
   时间戳           随机值          计数器
  (秒级)      (进程级唯一)    (同秒自增)
```

| 组成部分 | 字节数 | 说明 |
|---------|-------|------|
| **时间戳** | 4 字节 | Unix 时间戳（秒），可从 `_id` 提取创建时间 |
| **随机值** | 5 字节 | 进程启动时生成，保证机器+进程唯一 |
| **计数器** | 3 字节 | 同一秒内自增，支持每秒 1677 万个唯一 ID |

```javascript
// 从 ObjectId 提取时间戳
var id = ObjectId("507f1f77bcf86cd799439011");
id.getTimestamp();  // → ISODate("2012-10-17T20:46:31Z")
```

### Schema 灵活性

同一 Collection 中，不同文档可以有完全不同的字段：

```javascript
// 同一个 products 集合中的两个文档
db.products.insertMany([
    {
        name: "iPhone 15",
        type: "electronics",
        specs: { cpu: "A17", ram: "8GB", storage: "256GB" }
    },
    {
        name: "《Go 语言设计与实现》",
        type: "book",
        author: "左书祺",
        isbn: "978-7-115-56781-2",
        pages: 480
    }
]);
// ✅ 没有任何 Schema 冲突！
```

可选的 Schema Validation（MongoDB 3.6+）：

```javascript
db.createCollection("users", {
    validator: {
        $jsonSchema: {
            bsonType: "object",
            required: ["name", "email"],
            properties: {
                name:  { bsonType: "string", description: "必须是字符串" },
                email: { bsonType: "string", pattern: "^.+@.+$" },
                age:   { bsonType: "int", minimum: 0, maximum: 150 }
            }
        }
    }
});
```

### 嵌套文档 vs 引用

这是 MongoDB Schema 设计的**核心决策点**：

```mermaid
graph TD
    Q1{"关系类型？"} -->|"一对一"| EMBED1["✅ 嵌套"]
    Q1 -->|"一对少量多<br/>（≤ 几十个）"| EMBED2["✅ 嵌套"]
    Q1 -->|"一对大量多<br/>（≥ 数百个）"| Q2{"子文档还会独立查询？"}
    Q1 -->|"多对多"| REF1["✅ 引用"]
    Q2 -->|"否"| EMBED3["⚠️ 嵌套（注意 16MB）"]
    Q2 -->|"是"| REF2["✅ 引用"]

    style EMBED1 fill:#d5f5e3,stroke:#27ae60
    style EMBED2 fill:#d5f5e3,stroke:#27ae60
    style EMBED3 fill:#fdebd0,stroke:#e67e22
    style REF1 fill:#d6eaf8,stroke:#2980b9
    style REF2 fill:#d6eaf8,stroke:#2980b9
```

**嵌套（Embedded）示例**——用户与地址（一对少量多）：

```javascript
// ✅ 嵌套：一次读取获得完整数据，原子更新
{
    _id: ObjectId("..."),
    name: "张三",
    addresses: [
        { type: "home", city: "北京", street: "中关村大街1号" },
        { type: "work", city: "北京", street: "望京SOHO" }
    ]
}
```

**引用（Reference）示例**——订单与用户（一对多，子文档独立查询）：

```javascript
// users 集合
{ _id: ObjectId("user001"), name: "张三", email: "zhangsan@example.com" }

// orders 集合 —— 引用 user_id
{
    _id: ObjectId("order001"),
    user_id: ObjectId("user001"),  // 手动引用（Manual Reference）
    items: [
        { product: "iPhone 15", price: 7999, qty: 1 }
    ],
    total: 7999,
    createdAt: ISODate("2024-06-01")
}

// 查询时用 $lookup 关联
db.orders.aggregate([
    { $lookup: {
        from: "users",
        localField: "user_id",
        foreignField: "_id",
        as: "user_info"
    }}
]);
```

**嵌套 vs 引用决策表**：

| 维度 | 嵌套（Embedded） | 引用（Reference） |
|------|-----------------|------------------|
| **读性能** | ✅ 一次查询，零 "JOIN" | ⚠️ 需要 $lookup 或多次查询 |
| **写性能** | ✅ 原子更新 | ⚠️ 需要多次写操作 |
| **数据一致性** | ✅ 单文档原子性 | ⚠️ 需要事务或应用层保证 |
| **数据冗余** | ⚠️ 可能冗余 | ✅ 无冗余 |
| **文档大小** | ❌ 受 16MB 限制 | ✅ 不受限 |
| **独立查询** | ❌ 子文档不可单独查 | ✅ 各集合独立查询 |
| **适用关系** | 一对一、一对少量多 | 一对大量多、多对多 |

> 💡 **文档大小限制**：单个 BSON 文档最大 **16MB**。超过需要拆分为引用，或使用 GridFS 存储大文件。

---

<a id="s03"></a>

## 03 · WiredTiger 存储引擎

WiredTiger 从 MongoDB 3.2 起成为默认引擎，取代了早期的 MMAPv1。

### 核心架构

```mermaid
graph TB
    APP["应用层查询"] --> CACHE["WiredTiger Cache<br/>默认: max(256MB, 50% RAM - 1GB)"]
    CACHE --> BTREE["B+ 树索引结构"]
    CACHE --> DATA["文档数据（压缩存储）"]
    CACHE --> JOURNAL["Journal (WAL)<br/>预写日志"]

    JOURNAL --> DISK_J["磁盘: journal 文件"]
    DATA --> CHECKPOINT["Checkpoint<br/>每 60s 或 2GB journal"]
    CHECKPOINT --> DISK_D["磁盘: 数据文件"]

    style APP fill:#d6eaf8,stroke:#2980b9
    style CACHE fill:#d5f5e3,stroke:#27ae60
    style BTREE fill:#fdebd0,stroke:#e67e22
    style JOURNAL fill:#fadbd8,stroke:#e74c3c
    style CHECKPOINT fill:#fdebd0,stroke:#e67e22
```

### 文档级并发控制（Document-Level Concurrency）

| 引擎 | 锁粒度 | 并发能力 |
|------|-------|---------|
| **MMAPv1**（已废弃） | ❌ Collection 级锁 | 低 |
| **WiredTiger** | ✅ **文档级乐观并发** | 高 |

WiredTiger 使用**乐观并发控制**：多个写操作并发执行，提交时检测冲突，冲突则重试。不同文档的写操作完全不互相阻塞。

### 数据压缩

| 压缩算法 | 默认使用 | 压缩率 | CPU 开销 | 适用场景 |
|---------|---------|-------|---------|---------|
| **snappy** | ✅ 数据默认 | ⭐⭐ 中等 | ⭐ 低 | 通用场景（默认选择） |
| **zlib** | ❌ | ⭐⭐⭐ 高 | ⭐⭐⭐ 高 | 冷数据、归档存储 |
| **zstd** | ❌ | ⭐⭐⭐ 高 | ⭐⭐ 中 | MongoDB 4.2+，推荐替代 zlib |
| **前缀压缩** | ✅ 索引默认 | — | ⭐ 低 | 索引专用 |

```javascript
// 创建集合时指定压缩算法
db.createCollection("logs", {
    storageEngine: {
        wiredTiger: {
            configString: "block_compressor=zstd"
        }
    }
});
```

### Checkpoint 与 Journal（WAL）

**Checkpoint 机制**：
- 每 **60 秒**或 Journal 累积达 **2GB** 时触发
- 将内存脏数据持久化到磁盘数据文件
- 创建一致性快照点，崩溃恢复从最近 Checkpoint 开始

**Journal（WAL）**：
- 类似 MySQL 的 redo log，保证崩溃恢复
- 默认每 **100ms** 或每次 `w:majority` 写入时 fsync
- 崩溃恢复流程：最近 Checkpoint + 重放 Journal

```mermaid
sequenceDiagram
    participant W as 写操作
    participant C as WiredTiger Cache
    participant J as Journal (WAL)
    participant D as 磁盘数据文件

    W->>C: ① 修改内存数据
    W->>J: ② 写 Journal（顺序写）
    J->>J: ③ 每 100ms fsync 到磁盘
    Note over C,D: ④ 每 60s Checkpoint：刷脏页到数据文件
    C->>D: ⑤ Checkpoint 完成
    Note over J: ⑥ 旧 Journal 可清理

    rect rgb(250,219,216)
        Note over C,D: 💥 崩溃恢复
        D->>C: 加载最近 Checkpoint
        J->>C: 重放 Journal 到一致状态
    end
```

### Cache 配置

```bash
# 默认: max(256MB, (总内存 - 1GB) * 50%)
# 例如 16GB 内存 → (16 - 1) * 0.5 = 7.5GB

# 手动配置
mongod --wiredTigerCacheSizeGB 8

# 查看缓存状态
db.serverStatus().wiredTiger.cache
```

> 💡 **生产建议**：WiredTiger Cache 不宜超过物理内存 60%，需预留内存给连接、聚合管道、OS 页缓存。

### WiredTiger vs MMAPv1 对比

| 维度 | **WiredTiger** | **MMAPv1**（已废弃） |
|------|---------------|-------------------|
| 锁粒度 | ✅ **文档级** | ❌ Collection 级 |
| 压缩 | ✅ snappy/zlib/zstd | ❌ 不支持 |
| 并发控制 | ✅ 乐观并发（MVCC） | ❌ 读写互斥 |
| Journal | ✅ 独立 WAL | ⚠️ 共享 mmap |
| 内存管理 | ✅ 自管理 Cache | ❌ 依赖 OS mmap |
| 事务支持 | ✅ 多文档事务 | ❌ 不支持 |
| **状态** | ✅ **3.2+ 默认** | ❌ **4.2+ 已移除** |

---

<a id="s04"></a>

## 04 · 索引

### 索引类型全景

```mermaid
graph TB
    IDX["MongoDB 索引体系"]
    IDX --> SINGLE["单字段索引"]
    IDX --> COMPOUND["复合索引"]
    IDX --> MULTI["多键索引 Multikey"]
    IDX --> TEXT["文本索引 $text"]
    IDX --> GEO["地理空间索引 2dsphere"]
    IDX --> HASH["哈希索引"]
    IDX --> TTL["TTL 索引"]
    IDX --> SPECIAL["特殊索引<br/>唯一 / 稀疏 / 部分"]

    style IDX fill:#d6eaf8,stroke:#2980b9,stroke-width:2px
    style SINGLE fill:#d5f5e3,stroke:#27ae60
    style COMPOUND fill:#d5f5e3,stroke:#27ae60
    style MULTI fill:#fdebd0,stroke:#e67e22
    style TEXT fill:#fdebd0,stroke:#e67e22
    style GEO fill:#fadbd8,stroke:#e74c3c
    style HASH fill:#fadbd8,stroke:#e74c3c
    style TTL fill:#d6eaf8,stroke:#2980b9
    style SPECIAL fill:#d6eaf8,stroke:#2980b9
```

### 各索引类型详解

```javascript
// 单字段索引
db.users.createIndex({ email: 1 });          // 1 升序, -1 降序

// 复合索引 —— 遵循最左前缀规则（同 MySQL）
db.orders.createIndex({ user_id: 1, createdAt: -1 });

// 多键索引 (Multikey) —— 自动为数组每个元素建索引
db.articles.createIndex({ tags: 1 });
// 查询 tags 包含 "golang" 的文章
db.articles.find({ tags: "golang" });        // 走多键索引

// 文本索引 —— 支持 $text 全文搜索
db.articles.createIndex({ title: "text", content: "text" });
db.articles.find({ $text: { $search: "MongoDB 性能优化" } });

// 地理空间索引
db.stores.createIndex({ location: "2dsphere" });
db.stores.find({
    location: {
        $near: {
            $geometry: { type: "Point", coordinates: [116.4, 39.9] },
            $maxDistance: 5000  // 5公里内
        }
    }
});

// 哈希索引 —— 分片用，仅等值查询
db.users.createIndex({ user_id: "hashed" });

// TTL 索引 —— 自动过期删除
db.sessions.createIndex(
    { lastAccess: 1 },
    { expireAfterSeconds: 3600 }             // 1 小时后自动删除
);

// 唯一索引
db.users.createIndex({ email: 1 }, { unique: true });

// 稀疏索引 —— 仅索引存在该字段的文档
db.users.createIndex({ phone: 1 }, { sparse: true });

// 部分索引 (Partial) —— 仅索引满足条件的文档
db.orders.createIndex(
    { createdAt: 1 },
    { partialFilterExpression: { status: "active" } }
);
```

### explain() 分析查询计划

```javascript
db.orders.find({ user_id: "u001", status: "paid" }).explain("executionStats");
```

```json
{
    "executionStats": {
        "executionSuccess": true,
        "nReturned": 15,
        "executionTimeMillis": 2,
        "totalKeysExamined": 15,
        "totalDocsExamined": 15,
        "executionStages": {
            "stage": "FETCH",
            "inputStage": {
                "stage": "IXSCAN",
                "indexName": "user_id_1_status_1",
                "keysExamined": 15
            }
        }
    }
}
```

| 关键指标 | 含义 | 理想值 |
|---------|------|-------|
| **stage** | 执行阶段 | IXSCAN（走索引） > COLLSCAN（全表扫描） |
| **nReturned** | 返回文档数 | 越接近 keysExamined 越好 |
| **totalKeysExamined** | 扫描索引条目数 | ≈ nReturned |
| **totalDocsExamined** | 扫描文档数 | 覆盖索引时为 0 |
| **executionTimeMillis** | 执行时间 | 越小越好 |

### MongoDB 索引 vs MySQL B+ 树索引

| 维度 | MongoDB 索引 | MySQL InnoDB 索引 |
|------|-------------|-----------------|
| 底层结构 | ✅ **B+ 树**（WiredTiger） | ✅ **B+ 树** |
| 聚簇索引 | ❌ 无聚簇概念，`_id` 索引独立 | ✅ 主键即聚簇索引，叶子存行数据 |
| 回表 | ⚠️ 索引存指向文档的指针 | ⚠️ 二级索引存主键值再查聚簇 |
| 多键索引 | ✅ 原生支持数组自动展开 | ❌ 不支持（5.7+ JSON 索引有限） |
| 全文索引 | ✅ 内置 $text | ⚠️ InnoDB 5.6+ 支持但功能弱 |
| 地理空间 | ✅ 2dsphere 原生支持 | ⚠️ 仅 MyISAM R-Tree |
| TTL 索引 | ✅ 自动过期删除 | ❌ 需要定时任务清理 |
| 覆盖索引 | ✅ 支持 | ✅ 支持 |

---

<a id="s05"></a>

## 05 · 聚合管道（Aggregation Pipeline）

### 管道概念

聚合管道将多个处理阶段（Stage）串联起来，文档像流水线一样依次通过每个阶段：

```mermaid
graph LR
    INPUT["输入集合"] --> MATCH["$match<br/>过滤"]
    MATCH --> GROUP["$group<br/>分组聚合"]
    GROUP --> SORT["$sort<br/>排序"]
    SORT --> PROJECT["$project<br/>字段映射"]
    PROJECT --> LIMIT["$limit<br/>限制"]
    LIMIT --> OUTPUT["输出结果"]

    style INPUT fill:#d6eaf8,stroke:#2980b9
    style MATCH fill:#d5f5e3,stroke:#27ae60
    style GROUP fill:#fdebd0,stroke:#e67e22
    style SORT fill:#fadbd8,stroke:#e74c3c
    style PROJECT fill:#d6eaf8,stroke:#2980b9
    style LIMIT fill:#d5f5e3,stroke:#27ae60
    style OUTPUT fill:#d5f5e3,stroke:#27ae60
```

### 常用 Stage 速查

| Stage | 功能 | 类比 SQL |
|-------|------|---------|
| **$match** | 过滤文档 | `WHERE` |
| **$group** | 分组聚合 | `GROUP BY` |
| **$sort** | 排序 | `ORDER BY` |
| **$project** | 字段选择/重命名/计算 | `SELECT` |
| **$limit / $skip** | 分页 | `LIMIT / OFFSET` |
| **$lookup** | 左外连接 | `LEFT JOIN` |
| **$unwind** | 展开数组为多条文档 | `LATERAL JOIN` |
| **$facet** | 多管道并行 | 多个子查询 |
| **$addFields** | 添加计算字段 | `SELECT ... AS` |
| **$count** | 计数 | `COUNT(*)` |

### 实战示例：统计每个分类的订单数和总金额

```javascript
// orders 集合结构:
// { user_id, category, amount, status, createdAt }

db.orders.aggregate([
    // Stage 1: 过滤已支付订单（⚡ $match 前置利用索引）
    { $match: {
        status: "paid",
        createdAt: { $gte: ISODate("2024-01-01") }
    }},

    // Stage 2: 按分类分组，统计订单数和总金额
    { $group: {
        _id: "$category",
        orderCount: { $sum: 1 },
        totalAmount: { $sum: "$amount" },
        avgAmount: { $avg: "$amount" },
        maxAmount: { $max: "$amount" }
    }},

    // Stage 3: 按总金额降序排列
    { $sort: { totalAmount: -1 } },

    // Stage 4: 字段重命名
    { $project: {
        category: "$_id",
        orderCount: 1,
        totalAmount: { $round: ["$totalAmount", 2] },
        avgAmount: { $round: ["$avgAmount", 2] },
        _id: 0
    }},

    // Stage 5: 取 Top 10
    { $limit: 10 }
]);
```

等价 SQL：

```sql
SELECT category,
       COUNT(*)        AS orderCount,
       SUM(amount)     AS totalAmount,
       AVG(amount)     AS avgAmount,
       MAX(amount)     AS maxAmount
FROM orders
WHERE status = 'paid' AND createdAt >= '2024-01-01'
GROUP BY category
ORDER BY totalAmount DESC
LIMIT 10;
```

### $lookup 示例（左外连接）

```javascript
db.orders.aggregate([
    { $lookup: {
        from: "users",                // 关联集合
        localField: "user_id",        // 本集合字段
        foreignField: "_id",          // 关联集合字段
        as: "user_info"               // 输出数组字段名
    }},
    { $unwind: "$user_info" },        // 展开为单个对象
    { $project: {
        orderId: "$_id",
        amount: 1,
        userName: "$user_info.name",
        userEmail: "$user_info.email"
    }}
]);
```

### 聚合管道 vs MapReduce

| 维度 | **聚合管道** | **MapReduce** |
|------|------------|--------------|
| 性能 | ✅ C++ 原生实现，快 | ❌ JavaScript 引擎执行，慢 |
| 易用性 | ✅ 声明式管道 | ❌ 需写 JS map/reduce 函数 |
| 灵活性 | ⚠️ 内置操作符覆盖多数场景 | ✅ 任意 JS 逻辑 |
| 状态 | ✅ **推荐使用** | ❌ **MongoDB 5.0 已废弃** |

### 聚合管道性能优化

| 优化策略 | 说明 |
|---------|------|
| **$match 前置** | 尽早过滤，减少后续 Stage 处理的文档数 |
| **索引利用** | $match 和 $sort 在管道开头时可以利用索引 |
| **$project 精简** | 尽早去掉不需要的字段，减少内存占用 |
| **allowDiskUse** | 超过 100MB 内存限制时开启磁盘临时存储 |
| **避免 $unwind 膨胀** | 展开大数组会产生海量中间文档 |

---

<a id="s06"></a>

## 06 · 副本集（Replica Set）

### 架构

```mermaid
graph TB
    CLIENT["应用客户端"] --> PRIMARY["Primary<br/>（主节点）<br/>读 + 写"]
    CLIENT -.->|"读偏好"| SEC1["Secondary 1<br/>（从节点）<br/>只读"]
    CLIENT -.->|"读偏好"| SEC2["Secondary 2<br/>（从节点）<br/>只读"]
    PRIMARY -->|"Oplog 同步"| SEC1
    PRIMARY -->|"Oplog 同步"| SEC2

    subgraph RS ["副本集（3 节点）"]
        PRIMARY
        SEC1
        SEC2
    end

    style PRIMARY fill:#d5f5e3,stroke:#27ae60,stroke-width:2px
    style SEC1 fill:#d6eaf8,stroke:#2980b9
    style SEC2 fill:#d6eaf8,stroke:#2980b9
    style RS fill:#fdebd0,stroke:#e67e22
```

| 角色 | 职责 | 是否投票 |
|------|------|---------|
| **Primary** | 接收所有写操作，可接受读 | ✅ |
| **Secondary** | 从 Primary 同步数据，可接受读（按读偏好） | ✅ |
| **Arbiter** | 仅参与投票，不存数据（节省资源） | ✅ |
| **Hidden** | 隐藏节点，不接受读请求（备份/报表用） | ✅ |
| **Delayed** | 延迟同步（防误操作，保留数据快照） | ✅ |

### 选举机制（Raft-like）

- 选举条件：Primary 不可达（心跳超时 10 秒）
- 协议：基于 Raft 的改进版，**多数票（majority）**当选
- 最少节点：**3 个投票成员**（2 个无法达成多数）
- 选举耗时：通常 **10~12 秒**完成故障转移

### Oplog（操作日志）

```javascript
// 查看 oplog 状态
db.getReplicationInfo();
// {
//   "logSizeMB": 990,
//   "timeDiff": 172800,          // 可保存 48 小时操作
//   "tFirst": "2024-06-01...",
//   "tLast": "2024-06-03..."
// }

// 查看 oplog 内容
use local;
db.oplog.rs.find().sort({ $natural: -1 }).limit(3);
```

> 💡 Oplog 类似 MySQL 的 binlog，是**幂等的**操作日志（使用 $set 而非相对增量），从节点重放 Oplog 实现数据同步。

### 读偏好（Read Preference）

| 模式 | 说明 | 适用场景 |
|------|------|---------|
| **primary** | 仅从 Primary 读 | 强一致性要求（默认） |
| **primaryPreferred** | 优先 Primary，不可用时 Secondary | 一般业务 |
| **secondary** | 仅从 Secondary 读 | 报表、分析查询 |
| **secondaryPreferred** | 优先 Secondary | 读多写少 |
| **nearest** | 网络延迟最低的节点 | 地理分布式部署 |

### Write Concern（写关注）

| 配置 | 含义 | 安全性 | 性能 |
|------|------|-------|------|
| `w: 1` | Primary 确认即返回 | ⚠️ 可能丢数据 | 🚀 最快 |
| `w: "majority"` | 多数节点确认 | ✅ **推荐** | 🏃 适中 |
| `w: all` | 所有节点确认 | ✅ 最安全 | 🐌 最慢 |
| `j: true` | 写入 Journal 后确认 | ✅ 崩溃安全 | 稍慢 |

### Read Concern（读关注）

| 级别 | 含义 | 说明 |
|------|------|------|
| **local** | 返回本节点最新数据 | 默认，可能读到未复制到多数节点的数据 |
| **majority** | 返回已复制到多数节点的数据 | ✅ 避免读到回滚数据 |
| **linearizable** | 线性一致读 | 最强一致性，性能最低 |
| **snapshot** | 事务快照读 | 4.0+ 事务中使用 |

### 故障转移流程

```mermaid
sequenceDiagram
    participant P as Primary
    participant S1 as Secondary 1
    participant S2 as Secondary 2
    participant C as 客户端

    P->>P: 💥 Primary 宕机
    S1->>S2: ① 心跳检测 Primary 不可达（10s）
    S1->>S1: ② 发起选举（Term+1）
    S1->>S2: ③ 请求投票
    S2->>S1: ④ 投票（比较 Oplog 时间戳）
    Note over S1: ⑤ 获得 majority 票数
    S1->>S1: ⑥ 晋升为新 Primary
    S1->>C: ⑦ 通知客户端切换连接
    Note over S1,S2: 故障转移完成（~10-12s）
```

---

<a id="s07"></a>

## 07 · 分片（Sharding）

### 分片架构

```mermaid
graph TB
    APP["应用客户端"] --> MONGOS1["mongos 路由 1"]
    APP --> MONGOS2["mongos 路由 2"]

    MONGOS1 --> CONFIG["Config Server<br/>（3 节点副本集）<br/>存储分片元数据"]
    MONGOS2 --> CONFIG

    MONGOS1 --> SHARD1["Shard 1<br/>（副本集）"]
    MONGOS1 --> SHARD2["Shard 2<br/>（副本集）"]
    MONGOS1 --> SHARD3["Shard 3<br/>（副本集）"]
    MONGOS2 --> SHARD1
    MONGOS2 --> SHARD2
    MONGOS2 --> SHARD3

    style APP fill:#d6eaf8,stroke:#2980b9
    style MONGOS1 fill:#fdebd0,stroke:#e67e22
    style MONGOS2 fill:#fdebd0,stroke:#e67e22
    style CONFIG fill:#fadbd8,stroke:#e74c3c
    style SHARD1 fill:#d5f5e3,stroke:#27ae60
    style SHARD2 fill:#d5f5e3,stroke:#27ae60
    style SHARD3 fill:#d5f5e3,stroke:#27ae60
```

| 组件 | 职责 |
|------|------|
| **mongos** | 路由层，解析查询 → 定位分片 → 合并结果 |
| **Config Server** | 存储分片元数据（chunk 范围、分片键映射） |
| **Shard** | 实际数据存储，每个 Shard 是一个副本集 |

### 分片键选择

分片键一旦设定**不可更改**（MongoDB 5.0 前），选择至关重要：

| 原则 | 说明 | 反例 |
|------|------|------|
| **高基数** | 分片键取值种类多 | ❌ `status`（仅 3-5 种值） |
| **均匀分布** | 写入分散到所有分片 | ❌ `createdAt`（单调递增，热点写入） |
| **查询友好** | 常用查询包含分片键 | ❌ 查询从不带分片键 → scatter-gather |

```javascript
// ✅ 好的分片键：user_id（高基数 + 查询友好）
sh.shardCollection("mydb.orders", { user_id: "hashed" });

// ❌ 坏的分片键：createdAt（单调递增 → 所有写入到最后一个 chunk）
sh.shardCollection("mydb.logs", { createdAt: 1 }); // 反模式！
```

### 分片策略：Hash vs Range

| 维度 | **Hash 分片** | **Range 分片** |
|------|-------------|---------------|
| 数据分布 | ✅ 均匀 | ⚠️ 可能不均匀 |
| 范围查询 | ❌ scatter-gather（全分片扫） | ✅ 定向查询（目标分片） |
| 写入热点 | ✅ 无热点 | ❌ 单调键导致热点 |
| 适用场景 | 写多、等值查询 | 范围查询、按时间分区 |

### Chunk 分裂与均衡

- **Chunk**：数据的逻辑分区，默认大小 **128MB**（可配置 1-1024MB）
- **分裂**：Chunk 增长超过阈值时自动分裂为两个
- **均衡器（Balancer）**：后台进程，在分片间迁移 Chunk 保持均衡
- 迁移期间对应用**透明**，但会消耗 I/O 和网络带宽

### Zone Sharding（地理分区）

```javascript
// 将亚洲数据放在亚洲分片
sh.addShardTag("shard-asia", "ASIA");
sh.addShardTag("shard-us", "US");

sh.addTagRange("mydb.users",
    { region: "asia" },
    { region: "asiaz" },
    "ASIA"
);

sh.addTagRange("mydb.users",
    { region: "us" },
    { region: "usz" },
    "US"
);
```

---

<a id="s08"></a>

## 08 · 事务支持

### 事务演进

| 版本 | 事务能力 | 说明 |
|------|---------|------|
| **< 4.0** | ❌ 仅单文档原子性 | 通过文档模型设计规避 |
| **4.0** | ✅ 副本集多文档事务 | 同一副本集内多 Collection |
| **4.2** | ✅ **分布式事务**（跨分片） | 完整 ACID |
| **5.0+** | ✅ 增强事务 + 可重试写 | 更成熟稳定 |

### 事务示例

```javascript
const session = db.getMongo().startSession();
session.startTransaction({
    readConcern: { level: "snapshot" },
    writeConcern: { w: "majority" },
    readPreference: { mode: "primary" }
});

try {
    const orders = session.getDatabase("mydb").orders;
    const inventory = session.getDatabase("mydb").inventory;

    // 扣减库存
    inventory.updateOne(
        { sku: "SKU001", stock: { $gte: 1 } },
        { $inc: { stock: -1 } },
        { session }
    );

    // 创建订单
    orders.insertOne(
        { sku: "SKU001", qty: 1, status: "created" },
        { session }
    );

    session.commitTransaction();
} catch (error) {
    session.abortTransaction();
    throw error;
} finally {
    session.endSession();
}
```

### 事务限制

| 限制 | 说明 |
|------|------|
| **超时** | 默认 **60 秒**（`transactionLifetimeLimitSeconds`） |
| **Oplog 大小** | 单事务 Oplog 不超过 **16MB** |
| **锁获取** | 事务等待锁最长 **5ms**，超时则中止 |
| **集合操作** | 事务内不能创建/删除集合或索引 |
| **分片限制** | 跨分片事务涉及两阶段提交，性能开销大 |

### MongoDB 事务 vs MySQL 事务

| 维度 | **MongoDB** | **MySQL InnoDB** |
|------|-----------|----------------|
| 默认保证 | 单文档原子性 | 单行原子性 |
| 多文档/行事务 | 4.0+ 支持 | ✅ 一直支持 |
| 分布式事务 | 4.2+ 支持 | ❌ 需 XA 或中间件 |
| 隔离级别 | snapshot（类似 RR） | RU/RC/**RR**/Serializable |
| MVCC | ✅ WiredTiger 实现 | ✅ undo log 版本链 |
| 性能影响 | ⚠️ 事务开销较大 | ✅ 事务高度优化 |
| **最佳实践** | **尽量通过文档模型避免事务** | **事务是核心编程模型** |

### 最佳实践

> 💡 **MongoDB 的哲学**：好的文档模型设计可以将绝大多数需要事务的场景转化为单文档操作。只有在确实需要跨集合原子性时才使用多文档事务。

| 实践 | 说明 |
|------|------|
| 优先嵌套文档 | 单文档操作天然原子性，无需事务 |
| 事务要短 | 避免长事务占用资源 |
| 重试逻辑 | 事务冲突时实现自动重试 |
| 写关注 majority | 事务提交用 `w: "majority"` 保证持久性 |
| 监控事务指标 | 关注 `serverStatus().transactions` |

---

<a id="s09"></a>

## 09 · MongoDB vs MySQL 选型

### 完整对比表

| 维度 | **MongoDB** | **MySQL** |
|------|-----------|----------|
| 数据模型 | ✅ 文档模型，灵活 Schema | ✅ 关系模型，强 Schema |
| 查询语言 | MQL（MongoDB Query Language） | SQL |
| JOIN | ⚠️ $lookup（性能有限） | ✅ **多表 JOIN 强大** |
| 事务 | ⚠️ 4.0+ 支持，开销大 | ✅ **成熟 ACID** |
| Schema 演进 | ✅ 无需 DDL 迁移 | ⚠️ ALTER TABLE 锁表/耗时 |
| 水平扩展 | ✅ **原生分片** | ⚠️ 需中间件（ShardingSphere） |
| 嵌套数据 | ✅ 原生支持 | ⚠️ JSON 列（5.7+）功能有限 |
| 全文搜索 | ✅ 内置 $text / Atlas Search | ⚠️ 弱，需 ES |
| 地理查询 | ✅ **原生 2dsphere** | ⚠️ 有限支持 |
| 聚合分析 | ✅ 聚合管道 | ✅ SQL GROUP BY |
| 存储压缩 | ✅ snappy/zstd 压缩 | ⚠️ 默认不压缩 |
| 运维复杂度 | ⚠️ 副本集+分片 | ⚠️ 主从+分库分表 |
| 社区生态 | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 人才储备 | ⚠️ 相对少 | ✅ 最广泛 |

### 选型决策流程图

```mermaid
graph TD
    START["新项目选型"] --> Q1{"需要复杂多表 JOIN？"}
    Q1 -->|"是"| MYSQL1["✅ MySQL"]
    Q1 -->|"否"| Q2{"需要强事务 ACID？"}
    Q2 -->|"是（核心业务）"| MYSQL2["✅ MySQL"]
    Q2 -->|"否 / 偶尔"| Q3{"数据 Schema 频繁变化？"}
    Q3 -->|"是"| MONGO1["✅ MongoDB"]
    Q3 -->|"否"| Q4{"需要原生水平扩展？"}
    Q4 -->|"是"| MONGO2["✅ MongoDB"]
    Q4 -->|"否"| Q5{"嵌套数据 / 地理查询？"}
    Q5 -->|"是"| MONGO3["✅ MongoDB"]
    Q5 -->|"否"| MYSQL3["✅ MySQL（默认选择）"]

    style MYSQL1 fill:#d6eaf8,stroke:#2980b9
    style MYSQL2 fill:#d6eaf8,stroke:#2980b9
    style MYSQL3 fill:#d6eaf8,stroke:#2980b9
    style MONGO1 fill:#d5f5e3,stroke:#27ae60
    style MONGO2 fill:#d5f5e3,stroke:#27ae60
    style MONGO3 fill:#d5f5e3,stroke:#27ae60
```

### 典型场景推荐

| 场景 | 推荐 | 原因 |
|------|------|------|
| **内容管理系统（CMS）** | ✅ MongoDB | 文章结构灵活，嵌套评论/标签 |
| **物联网（IoT）** | ✅ MongoDB | 海量时序写入，Schema 多变 |
| **游戏后端** | ✅ MongoDB | 玩家属性灵活，水平扩展 |
| **实时分析** | ✅ MongoDB | 聚合管道强大，分片并行 |
| **商品目录** | ✅ MongoDB | 不同品类不同属性 |
| **金融交易** | ✅ MySQL | 强事务 ACID，数据一致性 |
| **ERP / CRM** | ✅ MySQL | 复杂关联查询，严格 Schema |
| **电商订单** | ✅ MySQL | 多表 JOIN，事务保证 |
| **社交关系** | ⚠️ 混合使用 | 用户表 MySQL + 动态/消息 MongoDB |

---

<a id="s10"></a>

## 10 · 知识地图

| 天数 | 主题 | 笔记链接 | 与本文关联 |
|-----|------|---------|-----------|
| 13.01 | 索引与 B+ 树 | [MySQL 索引与 B+ 树](Day01-索引与B+树.md) | MongoDB 索引底层也是 B+ 树，对比异同 |
| 13.02 | 事务与 MVCC | [MySQL 事务与 MVCC](Day02-事务与MVCC.md) | WiredTiger MVCC vs InnoDB undo log |
| 13.03 | 锁机制 | [MySQL 锁与并发控制](Day03-锁机制.md) | MongoDB 文档级乐观锁 vs MySQL 行锁 |
| 13.04 | 高可用与分库分表 | [MySQL 高可用与分库分表](Day04-高可用与分库分表.md) | 副本集 vs 主从复制，分片 vs 分库分表 |
| 13.05 | 慢查询优化 | [MySQL 慢查询与执行计划](Day05-慢查询优化.md) | explain() 分析 vs MySQL EXPLAIN |
| 13.06 | 数据结构底层实现 | [Redis 数据结构与底层编码](Day06-数据结构底层实现.md) | Redis 数据模型 vs MongoDB 文档模型 |
| 13.07 | 持久化与高可用 | [Redis 持久化与高可用](Day07-持久化与高可用.md) | Redis 哨兵 vs MongoDB 副本集选举 |
| 13.08 | 实战与性能优化 | [Redis 性能调优与故障排查](Day08-实战与性能优化.md) | 缓存层 Redis + 持久层 MongoDB 配合 |
| 13.09 | 架构与核心机制 | [Kafka 分区、副本与消费组](Day09-架构与核心机制.md) | Kafka 分区 vs MongoDB 分片 |
| 13.10 | 生产实战 | [Kafka 可靠投递与积压处理](Day10-生产实战.md) | 消息持久化 vs 文档持久化 |
| 13.11 | **MongoDB 文档模型与引擎** | 📍 当前文档 | — |
| 13.12 | PostgreSQL 与 MySQL 对比 | [PostgreSQL 与 MySQL 选型](Day12-PostgreSQL与MySQL对比.md) | PG JSONB vs MongoDB BSON |

---

> 📝 **13.11 学习检查清单**：
> - [ ] 能画出 MongoDB 与 RDBMS 的概念映射表
> - [ ] 能说清 BSON 相对 JSON 多了哪些数据类型
> - [ ] 能说出 ObjectId 的三段结构及其设计意图
> - [ ] 能用三个判断标准决定嵌套还是引用
> - [ ] 能说出 WiredTiger 的核心特性（文档级并发、压缩、Checkpoint + Journal）
> - [ ] 能列举 MongoDB 的 7 种索引类型及适用场景
> - [ ] 能写出聚合管道的典型 5 阶段示例
> - [ ] 能画出副本集架构和故障转移流程
> - [ ] 能说出分片键选择的三原则和一个典型反模式
> - [ ] 能从三个维度对比 MongoDB 和 MySQL 并给出选型建议
> - [ ] 能回答"MongoDB 的事务和 MySQL 的事务有什么区别？"

---

[← 上一篇 · Kafka 可靠投递与积压处理](Day10-生产实战.md) · [本单元目录](../../CATALOG.md#unit-13) · [下一篇 · PostgreSQL 与 MySQL 选型 →](Day12-PostgreSQL与MySQL对比.md)
