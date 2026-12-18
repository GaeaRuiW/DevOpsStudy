# 向量数据库与混合检索

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [23 RAG 检索与评估](../../CATALOG.md#unit-23) · 第 03 课

> **学习目标**　如何兼顾精确关键词匹配和语义相似度？

<details>
<summary>本篇目录 · 8 节</summary>

- [01 · 向量数据库 vs 传统数据库](#s01)
- [02 · 为什么需要专用向量数据库？](#s02)
- [03 · ANN 算法详解](#s03)
- [04 · 向量数据库选型对比 (2025)](#s04)
- [05 · 向量数据库选型决策树](#s05)
- [06 · 混合检索 (Hybrid Search) 深度解析](#s06)
- [07 · 完整代码示例：Qdrant 混合检索](#s07)
- [08 · 知识地图总结](#s08)

</details>

<a id="s01"></a>

## 01 · 向量数据库 vs 传统数据库

```
传统数据库 (MySQL/PostgreSQL):
  ┌──────────┬──────────┬────────┐
  │ id       │ name     │ age    │  ← 结构化数据
  ├──────────┼──────────┼────────┤
  │ 1        │ 张三     │ 28     │  查询: WHERE age > 25
  │ 2        │ 李四     │ 32     │  精确匹配 / 范围查询
  └──────────┴──────────┴────────┘

向量数据库 (Qdrant/Milvus/Pinecone):
  ┌──────────┬──────────────────────────────┬───────────┐
  │ id       │ vector                       │ metadata  │
  ├──────────┼──────────────────────────────┼───────────┤
  │ doc_1    │ [0.023, -0.014, ..., 0.031]  │ {src:...} │  ← 高维向量
  │ doc_2    │ [0.019, -0.011, ..., 0.028]  │ {src:...} │  查询: 找最相似的K个
  └──────────┴──────────────────────────────┴───────────┘

核心区别:
  传统DB: 精确查询  → WHERE x = 5       → O(log N) B-Tree
  向量DB: 相似查询  → 找最接近的 K 个向量  → ANN 近似算法
```

---

<a id="s02"></a>

## 02 · 为什么需要专用向量数据库？

> **暴力搜索 (Brute-Force)**: 计算查询向量与每一个存储向量的距离，取 Top-K
> 精确但**极慢**。当数据量大时完全不可用。

| 数据规模        | 向量维度   | 暴力搜索延迟     | HNSW 延迟     | 加速比      |
|-------------|--------|-----------|-------------|----------|
| 10,000      | 1536   | ~15 ms    | ~0.5 ms     | 30x      |
| 100,000     | 1536   | ~150 ms   | ~1 ms       | 150x     |
| 1,000,000   | 1536   | ~1.5 s    | ~2 ms       | 750x     |
| 10,000,000  | 1536   | ~15 s     | ~5 ms       | 3000x    |
| 100,000,000 | 1536   | ~2.5 min  | ~10 ms      | 15000x   |

> **代价**: ANN 算法是**近似**的，召回率约 95-99%（可能错过极少数真实最近邻）
> 但在 RAG 场景中，95%+ 的召回率完全足够

---

<a id="s03"></a>

## 03 · ANN 算法详解

### HNSW (Hierarchical Navigable Small World)

> **最主流的 ANN 算法**，几乎所有向量数据库默认使用

**核心思想**: 构建多层跳表式的图结构，高层粗粒度快速定位，底层细粒度精确搜索

```
Layer 3 (最稀疏):    A ─────────────────── F
                     │                     │
Layer 2:             A ──── C ──────────── F ──── H
                     │      │              │      │
Layer 1:             A ─ B ─ C ──── E ──── F ─ G ─ H
                     │   │   │      │      │   │   │
Layer 0 (最稠密):    A ─ B ─ C ─ D ─ E ─── F ─ G ─ H ─ I ─ J

搜索过程 (查找与 Query 最近的节点):
  1. 从 Layer 3 的入口节点 A 开始
  2. 在 Layer 3 中，A 和 F 比较，F 更近 → 跳到 F
  3. 下降到 Layer 2，从 F 出发，比较 C 和 H → H 更近
  4. 下降到 Layer 1，从 H 出发，精细搜索
  5. 下降到 Layer 0，在邻居中找到最终的 Top-K

  时间复杂度: O(log N)  ← 类似跳表
```

**HNSW 关键参数**:

| 参数               | 含义                    | 推荐值       | 影响                   |
|------------------|-----------------------|-----------|----------------------|
| M                | 每个节点的最大连接数            | 16~64     | 越大→精度越高，内存越大         |
| ef_construction  | 构建索引时的搜索宽度            | 128~512   | 越大→索引质量越高，构建越慢       |
| ef_search        | 查询时的搜索宽度              | 64~256    | 越大→召回率越高，查询越慢        |

```python
# Qdrant 中配置 HNSW
from qdrant_client.models import VectorParams, HnswConfigDiff

vector_config = VectorParams(
    size=1536,
    distance="Cosine",
    hnsw_config=HnswConfigDiff(
        m=16,                  # 连接数
        ef_construct=128,      # 构建时搜索宽度
    )
)
```

> **调参经验**:
> - 数据量 < 100K: M=16, ef_construction=128 即可
> - 数据量 100K~10M: M=32, ef_construction=256
> - 数据量 > 10M: M=48~64, ef_construction=512
> - ef_search 在查询时动态调整，精度要求高时设大

### IVF (Inverted File Index)

> **核心思想**: 先用 K-Means 将向量空间划分为多个聚类 (Voronoi cells)，
> 查询时只在最近的几个聚类中搜索

```
向量空间 (2D 简化):

  ┌─────────────────────────────────┐
  │         ·  ·                    │
  │       · C1 ·  ·                 │
  │        · ·  ·         · ·      │
  │                     · C3 ·     │
  │    · ·                · ·      │
  │  · C2 ·     ★ Query            │
  │   · · ·                        │
  │                  ·  ·          │
  │                · C4 · ·        │
  │                 ·  ·           │
  └─────────────────────────────────┘

  C1~C4: 4 个聚类中心

  搜索过程:
  1. 计算 Query 到 4 个中心的距离
  2. 选择最近的 nprobe 个聚类 (如 nprobe=2 → C3, C2)
  3. 只在 C3 和 C2 内的向量中暴力搜索

  优势: 搜索范围缩小到 nprobe/nlist 的数据量
  劣势: 如果 Query 在聚类边界，可能错过最近邻
```

**IVF 关键参数**:

| 参数       | 含义          | 推荐值              | 影响                |
|----------|-------------|------------------|-------------------|
| nlist    | 聚类数量        | √N ~ 4×√N        | 越大→搜索越快，训练越慢     |
| nprobe   | 查询时搜索的聚类数   | nlist×5%~10%     | 越大→精度越高，速度越慢     |

### DiskANN (Microsoft, 2019)

> **核心创新**: 将图索引存储在 **磁盘** 上而非全部加载到内存

```
传统 HNSW (内存型):
  10 亿 × 1536 维 × 4 bytes = ~5.7 TB 内存  ← 极其昂贵

DiskANN:
  图结构存磁盘 + 压缩向量存内存 (PQ 量化)
  10 亿 × 96 bytes (压缩后) = ~89 GB 内存   ← 可接受
  查询延迟: ~5-10 ms (vs HNSW ~2 ms)         ← 略慢但可用
```

| 优势               | 劣势                |
|------------------|-------------------|
| 内存消耗降低 10~50 倍   | 查询延迟比纯内存 HNSW 高   |
| 支持十亿级别数据        | 需要 SSD 存储          |
| 成本大幅降低           | 构建索引较慢            |

### ANN 算法对比

| 算法       | 时间复杂度        | 内存占用   | 召回率    | 适用场景           |
|----------|--------------|--------|--------|----------------|
| Brute-Force | O(N)      | 低      | 100%   | 数据量 < 1万       |
| HNSW     | O(log N)     | 高      | 95-99% | 通用首选，100万以下    |
| IVF      | O(N/nlist)   | 中      | 90-97% | 内存有限，可接受略低精度   |
| IVF-PQ   | O(N/nlist)   | 低      | 85-95% | 超大规模，对精度要求不高   |
| DiskANN  | O(log N)     | 低      | 95-99% | 十亿级别，内存有限      |

---

<a id="s04"></a>

## 04 · 向量数据库选型对比 (2025)

| 特性         | Pinecone    | Weaviate    | Qdrant      | Milvus      | pgvector    | ChromaDB    |
|------------|-------------|-------------|-------------|-------------|-------------|-------------|
| 部署方式       | 全托管 (SaaS)  | 自建/Cloud   | 自建/Cloud   | 自建/Cloud   | PG 扩展      | 嵌入式/自建    |
| 开源         | 否           | 是 (BSL)    | 是 (Apache)  | 是 (Apache)  | 是 (BSD)     | 是 (Apache)  |
| 开发语言       | 未公开         | Go          | Rust        | Go/C++      | C           | Python       |
| 最大规模       | 数十亿        | 数亿         | 数亿         | 数百亿        | 数千万        | 数百万        |
| 混合检索       | 支持          | 原生支持       | 原生支持       | 支持         | 插件支持       | 不支持        |
| Metadata 过滤 | 支持          | 支持         | 高级过滤       | 支持         | SQL 原生      | 支持         |
| 适合阶段       | 生产          | 生产         | 生产         | 超大规模生产    | 已有 PG 场景   | 原型/学习      |
| 学习曲线       | 低            | 中          | 中          | 高          | 低 (会SQL)    | 极低         |

### Pinecone — 全托管向量数据库

```
优势:
  ✓ 零运维，开箱即用
  ✓ 自动扩缩容
  ✓ Serverless 按量付费
  ✓ 企业级 SLA

劣势:
  ✗ 不开源，供应商锁定
  ✗ 数据存在第三方
  ✗ 定制化能力有限
  ✗ 大规模使用成本高

适用: 快速上线、不想运维、预算充足的团队
```

### Weaviate — 混合搜索先驱

```
优势:
  ✓ 原生混合搜索 (向量 + BM25)
  ✓ 内置多种模块 (vectorizer, reranker)
  ✓ GraphQL API，查询灵活
  ✓ 多租户支持

劣势:
  ✗ BSL 许可证 (非完全开源)
  ✗ 资源消耗较大
  ✗ Go 生态，二次开发门槛高

适用: 需要混合搜索、GraphQL 生态的团队
```

### Qdrant — Rust 高性能

```
优势:
  ✓ Rust 编写，性能卓越
  ✓ 高级过滤 (payload filtering)
  ✓ 稀疏向量支持 (混合检索)
  ✓ Apache 2.0 完全开源
  ✓ 内存效率高

劣势:
  ✗ 生态不如 Milvus 成熟
  ✗ 分布式集群相对较新

适用: 追求性能、需要复杂过滤的场景
```

### Milvus — 十亿级规模

```
优势:
  ✓ 专为十亿级向量设计
  ✓ 多种索引类型 (HNSW/IVF/DiskANN)
  ✓ GPU 加速支持
  ✓ 成熟的分布式架构
  ✓ Zilliz Cloud 托管选项

劣势:
  ✗ 部署复杂 (依赖 etcd, MinIO, Pulsar)
  ✗ 学习曲线陡峭
  ✗ 小规模场景杀鸡用牛刀

适用: 数据量过亿、需要分布式部署的场景
```

### pgvector — SQL 用户的最爱

```
优势:
  ✓ PostgreSQL 扩展，无需新增组件
  ✓ 用 SQL 查询向量！
  ✓ 事务支持 (ACID)
  ✓ 与现有 PG 数据无缝结合
  ✓ 运维团队已熟悉 PG

劣势:
  ✗ 性能不如专用向量数据库
  ✗ 超过千万级数据量有瓶颈
  ✗ 高级功能有限

适用: 已有 PostgreSQL、数据量中等、不想引入新组件
```

```sql
-- pgvector 使用示例
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE documents (
    id SERIAL PRIMARY KEY,
    content TEXT,
    embedding vector(1536),  -- 1536维向量
    metadata JSONB
);

-- 创建 HNSW 索引
CREATE INDEX ON documents USING hnsw (embedding vector_cosine_ops)
WITH (m = 16, ef_construction = 128);

-- 相似度搜索
SELECT content, 1 - (embedding <=> '[0.023, -0.014, ...]'::vector) AS similarity
FROM documents
ORDER BY embedding <=> '[0.023, -0.014, ...]'::vector
LIMIT 5;
```

### ChromaDB — 原型神器

```
优势:
  ✓ 安装一行命令: pip install chromadb
  ✓ API 极简，5分钟上手
  ✓ 内嵌模式，无需启动服务
  ✓ 适合教学和原型

劣势:
  ✗ 不支持混合检索
  ✗ 数据量上限百万级
  ✗ 不适合生产环境
  ✗ 缺少高级运维功能

适用: 学习、原型开发、快速验证想法
```

---

<a id="s05"></a>

## 05 · 向量数据库选型决策树

```
你的数据规模是多少？
│
├── < 10 万条 (学习/原型)
│   ├── 想最快上手 → ChromaDB
│   └── 已有 PostgreSQL → pgvector
│
├── 10万 ~ 1000万条 (生产)
│   ├── 不想运维 → Pinecone (全托管)
│   ├── 需要混合检索 → Qdrant 或 Weaviate
│   ├── 追求极致性能 → Qdrant (Rust)
│   └── 已有 PG + 数据量适中 → pgvector
│
└── > 1000万条 (大规模)
    ├── 需要分布式 → Milvus
    ├── 不想运维 → Pinecone / Zilliz Cloud
    └── 内存有限 → Milvus (DiskANN 支持)
```

---

<a id="s06"></a>

## 06 · 混合检索 (Hybrid Search) 深度解析

### 为什么需要混合检索？

```
场景: 用户搜索 "Python 3.12 新增的 match 语句"

纯向量检索:
  ✓ 理解语义: "Python的模式匹配功能" 也能被召回
  ✗ 可能丢失关键词: "3.12" 这个版本号可能被忽略
  ✗ 返回 Python 3.10/3.11 的 match 相关文档

纯关键词检索 (BM25):
  ✓ 精确匹配: "Python" "3.12" "match" 必须出现
  ✗ 无法理解同义词: "模式匹配" 搜不到
  ✗ 对自然语言问句效果差

混合检索:
  ✓ 向量检索捕捉语义相似性
  ✓ 关键词检索确保精确匹配
  ✓ 两者互补，召回率和精度都提升
```

```
向量检索的盲区          BM25 的盲区            混合检索
┌──────────┐          ┌──────────┐         ┌──────────┐
│          │          │          │         │ ████████ │
│    ██    │          │  ████    │         │ ████████ │
│   ████   │    +     │  ████    │    =    │ ████████ │
│    ██    │          │  ████    │         │ ████████ │
│          │          │          │         │ ████████ │
└──────────┘          └──────────┘         └──────────┘
  语义理解强               精确匹配强            全面覆盖
  精确匹配弱               语义理解弱
```

### BM25 算法核心公式

> **BM25 (Best Matching 25)**: 经典的关键词检索算法，TF-IDF 的改进版

```
                        (k₁ + 1) × tf(t,d)                    N - df(t) + 0.5
BM25(t,d) = ─────────────────────────────────────── × log ─────────────────────
             k₁ × (1 - b + b × |d|/avgdl) + tf(t,d)          df(t) + 0.5

其中:
  t     = 查询中的某个词 (term)
  d     = 文档
  tf    = 词频 (term frequency) - 该词在文档中出现的次数
  df    = 文档频率 - 包含该词的文档数量
  N     = 总文档数
  |d|   = 文档长度
  avgdl = 平均文档长度
  k₁    = 词频饱和参数 (通常 1.2~2.0)
  b     = 长度归一化参数 (通常 0.75)

直觉理解:
  ① 一个词在文档中出现越多次 (高 tf) → 分数越高
  ② 一个词在所有文档中越罕见 (低 df) → 分数越高 (IDF 部分)
  ③ 文档越长 → 适当惩罚 (避免长文档天然优势)
  ④ k₁ 控制词频的饱和速度 (出现10次 vs 100次差别不该太大)
```

### RRF (Reciprocal Rank Fusion) 融合算法

> **RRF**: 将多路检索结果按排名融合，简单高效

```
RRF 公式:
                    1
  RRF(d) = Σ ─────────────
              k + rank_i(d)

  k = 60 (常用常数，减少高排名文档的权重差异)
  rank_i(d) = 文档 d 在第 i 路检索中的排名 (从1开始)
```

**完整计算示例**:

```
向量检索结果 (按相似度排序):     BM25 检索结果 (按 BM25 分排序):
  rank 1: 文档 A                  rank 1: 文档 C
  rank 2: 文档 B                  rank 2: 文档 A
  rank 3: 文档 C                  rank 3: 文档 D
  rank 4: 文档 D                  rank 4: 文档 E
  rank 5: 文档 E                  rank 5: 文档 B

RRF 计算 (k=60):

  文档 A: 1/(60+1) + 1/(60+2) = 0.01639 + 0.01613 = 0.03252  ← 第1名
  文档 C: 1/(60+3) + 1/(60+1) = 0.01587 + 0.01639 = 0.03226  ← 第2名
  文档 B: 1/(60+2) + 1/(60+5) = 0.01613 + 0.01538 = 0.03151  ← 第3名
  文档 D: 1/(60+4) + 1/(60+3) = 0.01563 + 0.01587 = 0.03150  ← 第4名
  文档 E: 1/(60+5) + 1/(60+4) = 0.01538 + 0.01563 = 0.03101  ← 第5名

最终排序: A > C > B > D > E
  → 文档 A 在两路检索中都靠前，融合后排第一
  → 文档 C 虽然向量检索排第3，但 BM25 排第1，融合后排第二
```

### 加权融合 (Weighted Alpha) — RRF 的替代方案

```python
"""加权融合: score = alpha * dense + (1-alpha) * sparse"""

def weighted_hybrid(dense_results, sparse_results, alpha=0.7):
    """
    alpha: 向量检索权重 (0-1)
    - alpha=1.0: 纯向量检索
    - alpha=0.0: 纯 BM25
    - alpha=0.7: 偏向语义理解 (推荐默认值)
    """
    all_docs = {}
    for doc_id, score in dense_results:
        all_docs[doc_id] = alpha * normalize(score)
    for doc_id, score in sparse_results:
        all_docs.setdefault(doc_id, 0)
        all_docs[doc_id] += (1 - alpha) * normalize(score)
    return sorted(all_docs.items(), key=lambda x: -x[1])

# Weaviate 原生支持：
# collection.query.hybrid(query="...", alpha=0.7)
```

| 融合方式 | 原理 | 优点 | 缺点 | 代表 |
|---------|------|------|------|------|
| **RRF** | 基于排名位置 | 无需归一化分数 | 不考虑分数差距 | Qdrant, Elasticsearch |
| **加权 Alpha** | 基于归一化分数 | 可调权重、直观 | 需要归一化 | Weaviate |

> **选择建议**: RRF 更稳健（不依赖分数分布），加权融合更灵活（可按业务调优 alpha）。

### SPLADE: 学习型稀疏嵌入

```
传统 BM25 vs SPLADE:

BM25 (统计方法):
  查询 "机器学习性能优化"
  → 精确匹配: "机器", "学习", "性能", "优化"
  → 无法理解同义词

SPLADE (神经网络学习):
  查询 "机器学习性能优化"
  → 扩展匹配: "机器学习" + "深度学习" + "训练加速" + "GPU" + "推理优化"
  → 学会了语义扩展, 但仍是稀疏向量 (大部分维度为0)
```

> **SPLADE = BM25 的语义增强版**。它用 BERT 模型学习每个 token 的重要性权重，
> 同时自动进行查询扩展。输出仍是稀疏向量，可以用倒排索引高效检索。

```python
# SPLADE 使用示例 (naver/splade-v3)
from transformers import AutoTokenizer, AutoModelForMaskedLM
import torch

tokenizer = AutoTokenizer.from_pretrained("naver/splade-v3")
model = AutoModelForMaskedLM.from_pretrained("naver/splade-v3")

def encode_splade(text: str) -> dict:
    tokens = tokenizer(text, return_tensors="pt")
    with torch.no_grad():
        logits = model(**tokens).logits
    # SPLADE: max pooling + ReLU + log
    weights = torch.max(torch.log1p(torch.relu(logits)), dim=1).values[0]
    # 只保留非零维度 → 稀疏向量
    non_zero = weights.nonzero().squeeze()
    return {tokenizer.decode([idx]): weights[idx].item() for idx in non_zero}
```

### 2025 混合检索共识数据

> **行业实测数据表明**: 混合检索 vs 纯向量检索

| 评估指标         | 纯向量检索   | 纯 BM25   | 混合检索 (RRF) | 提升幅度       |
|--------------|---------|---------|-------------|------------|
| Recall@10    | 78.3%   | 71.2%   | 86.5%       | +8.2%      |
| MRR          | 0.62    | 0.58    | 0.71        | +14.5%     |
| NDCG@10      | 0.59    | 0.54    | 0.68        | +15.3%     |
| 端到端回答准确率     | 72.1%   | 65.4%   | 79.8%       | +7.7%      |

> **结论**: 混合检索在几乎所有基准测试中都优于单一检索方式。
> 2025 年的 RAG 最佳实践：**默认使用混合检索**。

---

<a id="s07"></a>

## 07 · 完整代码示例：Qdrant 混合检索

```python
"""
Qdrant 混合检索完整示例 (向量 + 稀疏向量 BM25)
依赖: pip install qdrant-client fastembed
"""
from qdrant_client import QdrantClient, models
import uuid

# ============ 初始化 ============
# 使用内存模式 (开发用)，生产环境使用 url="http://localhost:6333"
client = QdrantClient(":memory:")

COLLECTION_NAME = "hybrid_search_demo"

# ============ 创建集合 (支持稠密+稀疏向量) ============
client.create_collection(
    collection_name=COLLECTION_NAME,
    vectors_config={
        "dense": models.VectorParams(
            size=384,  # fastembed 默认模型的维度
            distance=models.Distance.COSINE,
        )
    },
    sparse_vectors_config={
        "sparse": models.SparseVectorParams(
            modifier=models.Modifier.IDF,  # 启用 IDF 加权
        )
    },
)

# ============ 准备文档 ============
documents = [
    "RAG（Retrieval-Augmented Generation）是一种将检索与生成相结合的AI技术。",
    "Python 3.12 引入了改进的错误消息和性能优化。",
    "向量数据库通过 HNSW 等 ANN 算法实现毫秒级相似性搜索。",
    "BM25 是经典的关键词检索算法，是 TF-IDF 的改进版本。",
    "混合检索将向量语义检索和关键词精确匹配结合，提升召回率。",
    "大语言模型存在幻觉问题，会生成看似合理但不符合事实的内容。",
    "HNSW 算法通过构建多层图结构，实现 O(log N) 的近似最近邻搜索。",
    "ChromaDB 适合原型开发，而 Qdrant 和 Milvus 更适合生产环境。",
    "Embedding 模型将文本转换为高维向量，语义相似的文本在向量空间中距离近。",
    "Reranking 使用 Cross-Encoder 模型对检索结果进行精细排序。",
]

# ============ 索引文档 (稠密+稀疏向量) ============
# fastembed 同时生成稠密和稀疏向量
from fastembed import TextEmbedding, SparseTextEmbedding

dense_model = TextEmbedding("BAAI/bge-small-en-v1.5")
sparse_model = SparseTextEmbedding("Qdrant/bm25")

# 生成稠密向量
dense_embeddings = list(dense_model.embed(documents))

# 生成稀疏向量 (BM25)
sparse_embeddings = list(sparse_model.embed(documents))

# 上传到 Qdrant
points = []
for i, (doc, dense_emb, sparse_emb) in enumerate(
    zip(documents, dense_embeddings, sparse_embeddings)
):
    points.append(
        models.PointStruct(
            id=str(uuid.uuid4()),
            vector={
                "dense": dense_emb.tolist(),
                "sparse": models.SparseVector(
                    indices=sparse_emb.indices.tolist(),
                    values=sparse_emb.values.tolist(),
                ),
            },
            payload={"text": doc, "doc_id": i},
        )
    )

client.upsert(collection_name=COLLECTION_NAME, points=points)
print(f"已索引 {len(points)} 个文档")

# ============ 混合检索函数 ============
def hybrid_search(query: str, top_k: int = 5):
    """执行混合检索 (向量 + BM25 + RRF 融合)"""
    # 生成查询的稠密和稀疏向量
    query_dense = list(dense_model.embed([query]))[0]
    query_sparse = list(sparse_model.embed([query]))[0]

    # 使用 Qdrant 的 query_points 进行混合检索
    results = client.query_points(
        collection_name=COLLECTION_NAME,
        prefetch=[
            # 稠密向量检索路
            models.Prefetch(
                query=query_dense.tolist(),
                using="dense",
                limit=top_k * 2,
            ),
            # 稀疏向量 (BM25) 检索路
            models.Prefetch(
                query=models.SparseVector(
                    indices=query_sparse.indices.tolist(),
                    values=query_sparse.values.tolist(),
                ),
                using="sparse",
                limit=top_k * 2,
            ),
        ],
        query=models.FusionQuery(fusion=models.Fusion.RRF),  # RRF 融合
        limit=top_k,
    )

    return results

# ============ 测试 ============
if __name__ == "__main__":
    queries = [
        "什么是混合检索？为什么比纯向量检索好？",
        "HNSW 算法的原理是什么？",
        "Python 3.12 有什么新特性？",
    ]

    for query in queries:
        print(f"\n{'='*60}")
        print(f"查询: {query}")
        print(f"{'='*60}")

        results = hybrid_search(query, top_k=3)

        for i, point in enumerate(results.points):
            print(f"\n  [{i+1}] 分数: {point.score:.4f}")
            print(f"      内容: {point.payload['text']}")
```

---

<a id="s08"></a>

## 08 · 知识地图总结

```
向量数据库与混合检索
├── 为什么需要向量数据库
│   ├── 暴力搜索太慢 (O(N))
│   └── ANN 算法实现 O(log N) 近似搜索
├── ANN 算法
│   ├── HNSW (多层图，首选)
│   ├── IVF (K-Means 聚类)
│   ├── DiskANN (磁盘友好)
│   └── 选择: 通用→HNSW, 超大规模→DiskANN
├── 向量数据库选型
│   ├── 原型 → ChromaDB
│   ├── 生产 → Qdrant / Weaviate
│   ├── 超大规模 → Milvus
│   ├── 全托管 → Pinecone
│   └── 已有 PG → pgvector
├── 混合检索
│   ├── 向量检索 (语义) + BM25 (关键词)
│   ├── RRF 融合算法
│   ├── 2025 共识: 混合 > 单一
│   └── 实测提升 Recall +8%, NDCG +15%
└── 生产实践
    ├── 备份与容灾
    ├── 多租户方案
    ├── 文档更新策略
    └── 监控指标体系
```

---

[← 上一篇 · 文本分块与嵌入模型选型](Day02-文本分块与Embedding模型选型.md) · [本单元目录](../../CATALOG.md#unit-23) · [下一篇 · 检索重排与查询优化 →](Day04-Reranking与高级检索策略.md)
