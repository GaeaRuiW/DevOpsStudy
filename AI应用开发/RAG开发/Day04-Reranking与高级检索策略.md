# 检索重排与查询优化

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [23 RAG 检索与评估](../../CATALOG.md#unit-23) · 第 04 课

> **学习目标**　候选集已有正确文档时，如何改善它的最终排名？

<details>
<summary>本篇目录 · 8 节</summary>

- [01 · 为什么需要 Reranking —— 两阶段检索架构](#s01)
- [02 · Bi-encoder vs Cross-encoder](#s02)
- [03 · Cross-encoder Reranking 实战](#s03)
- [04 · ColBERT —— 延迟交互模型](#s04)
- [05 · Query 变换技术](#s05)
- [06 · 完整两阶段 Pipeline 代码](#s06)
- [07 · 2025-2026 前沿趋势](#s07)
- [08 · 知识地图总结](#s08)

</details>

<a id="s01"></a>

## 01 · 为什么需要 Reranking —— 两阶段检索架构

两阶段检索架构是工业界的标准做法：

```
用户查询
   │
   ▼
┌──────────────────────────────────────────────┐
│  第一阶段: Retrieval (召回)                    │
│  ┌─────────────┐  ┌─────────────┐            │
│  │  BM25 稀疏   │  │ Dense 稠密   │            │
│  │  检索 (快)   │  │ 检索 (快)    │            │
│  └──────┬──────┘  └──────┬──────┘            │
│         └────────┬───────┘                    │
│                  ▼                            │
│         Top-K 候选文档 (K=50~200)             │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│  第二阶段: Reranking (重排序)                  │
│  Cross-encoder / ColBERT 精排                 │
│  对每个候选文档精细打分                         │
│         Top-N 最终文档 (N=3~10)               │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│  第三阶段: Generation (生成)                   │
│  LLM 基于精排后的文档生成回答                   │
└──────────────────────────────────────────────┘
```

### 为什么要分两个阶段？—— 召回率 vs 精确率的权衡

| 维度 | 第一阶段 (Retrieval) | 第二阶段 (Reranking) |
|------|---------------------|---------------------|
| 目标 | 高召回率，不漏掉相关文档 | 高精确率，排出最佳顺序 |
| 候选量 | 全库 → Top-K (50~200) | Top-K → Top-N (3~10) |
| 速度 | 毫秒级 (ANN索引) | 较慢但可接受 (仅处理K个) |
| 模型 | Bi-encoder (独立编码) | Cross-encoder (交叉编码) |
| 精度 | 中等 | 高 |

---

<a id="s02"></a>

## 02 · Bi-encoder vs Cross-encoder

这是理解 Reranking 的核心概念：

```
=== Bi-encoder (双塔模型) ===

  Query              Document
    │                   │
    ▼                   ▼
┌────────┐        ┌────────┐
│ Encoder│        │ Encoder│     ← 各自独立编码
│  (共享) │        │  (共享) │
└───┬────┘        └───┬────┘
    │                  │
    ▼                  ▼
  q_vec              d_vec       ← 独立向量
    │                  │
    └──────┬───────────┘
           │
     cosine_sim(q, d)            ← 简单相似度计算
           │
         Score

优点: 文档向量可预计算，检索速度快 (毫秒级)
缺点: query 和 document 没有交互，语义理解粗糙


=== Cross-encoder (交叉编码器) ===

  Query ⊕ Document               ← 拼接成一个输入
        │
        ▼
  ┌───────────┐
  │ [CLS] Q   │
  │ [SEP] Doc │                  ← Transformer 内部全注意力交互
  │ [SEP]     │
  └─────┬─────┘
        │
        ▼
  Relevance Score (0~1)          ← 直接输出相关性分数

优点: query 和 document 深度交互，精度高
缺点: 每个 (q,d) 对都要过一遍模型，无法预计算，慢
```

> **核心区别**: Bi-encoder 把 query 和 doc 独立编码再比较；Cross-encoder 把两者拼在一起让 Transformer 全注意力交互。

---

<a id="s03"></a>

## 03 · Cross-encoder Reranking 实战

### 使用 sentence-transformers 实现

```python
from sentence_transformers import CrossEncoder
import numpy as np

# ---- 1. 加载 Cross-encoder 重排序模型 ----
reranker = CrossEncoder(
    "BAAI/bge-reranker-v2-m3",   # 支持中英文的优秀模型
    max_length=512,
    device="cuda"  # GPU加速
)

# ---- 2. 模拟第一阶段召回结果 ----
query = "如何优化 RAG 系统的检索质量？"

# 假设第一阶段返回了这些候选文档
candidates = [
    "RAG系统可以通过混合检索策略提升召回率，结合BM25和向量检索...",
    "深度学习在图像分类领域取得了巨大突破...",
    "重排序模型通过Cross-encoder对候选文档精细打分，显著提升检索精度...",
    "Python是一种流行的编程语言，广泛用于数据科学...",
    "查询变换技术如HyDE可以将用户模糊查询转化为更精确的检索请求...",
    "Kubernetes集群管理需要关注Pod调度和资源分配...",
    "向量数据库的选择对RAG系统性能有直接影响...",
]

# ---- 3. Cross-encoder 打分 ----
# 构建 (query, document) 对
pairs = [[query, doc] for doc in candidates]
scores = reranker.predict(pairs)

# ---- 4. 按分数排序 ----
ranked_results = sorted(
    zip(candidates, scores),
    key=lambda x: x[1],
    reverse=True
)

print("=== Reranking 结果 ===")
for i, (doc, score) in enumerate(ranked_results):
    print(f"[{i+1}] Score: {score:.4f}")
    print(f"    {doc[:60]}...")
    print()

# ---- 5. 取 Top-N 送入 LLM ----
top_n = 3
final_docs = [doc for doc, _ in ranked_results[:top_n]]
```

### 主流 Reranker 模型对比

| 模型 | 来源 | 多语言 | 参数量 | MTEB排名 | 特点 |
|------|------|--------|--------|---------|------|
| BGE-reranker-v2-m3 | BAAI (智源) | 支持100+语言 | 568M | Top-3 | 中文最强开源 |
| Cohere Rerank v3 | Cohere | 100+语言 | 未公开 | Top-1 | API调用，效果最好 |
| Jina Reranker v2 | Jina AI | 100+语言 | 278M | Top-5 | 支持8K长文档 |
| mxbai-rerank-v2 | Mixedbread | 主要英文 | 435M | Top-3 | 性价比高 |
| ms-marco-MiniLM | Microsoft | 英文 | 22M | 中等 | 轻量级，速度快 |

> **2025 推荐**: 中文场景首选 BGE-reranker-v2-m3；预算充足选 Cohere API；长文档用 Jina。

### 使用 Cohere Reranker API

```python
import cohere

co = cohere.ClientV2(api_key="your-api-key")

response = co.rerank(
    model="rerank-v3.5",
    query="如何优化 RAG 系统的检索质量？",
    documents=candidates,
    top_n=3,
    return_documents=True
)

for result in response.results:
    print(f"Index: {result.index}, Score: {result.relevance_score:.4f}")
    print(f"  {result.document.text[:80]}...")
```

---

<a id="s04"></a>

## 04 · ColBERT —— 延迟交互模型

ColBERT 是 Bi-encoder 和 Cross-encoder 之间的折中方案：

```
=== ColBERT 延迟交互 (Late Interaction) ===

  Query: "优化 RAG 检索"        Document: "重排序提升检索精度..."
    │                              │
    ▼                              ▼
┌────────┐                   ┌────────┐
│ Encoder│                   │ Encoder│     ← 各自独立编码 (可预计算)
└───┬────┘                   └───┬────┘
    │                             │
    ▼                             ▼
 [q1, q2, q3, q4]          [d1, d2, d3, d4, d5]   ← Token级别向量
    │                             │
    └──────────┬──────────────────┘
               │
      MaxSim 交互计算:
      对每个 qi，找到最相似的 dj
      Score = Σ max_j(sim(qi, dj))

优点: 文档向量可离线预计算 → 比Cross-encoder快10-100倍
      保留Token级别交互 → 比Bi-encoder精度高
缺点: 存储开销大 (每个token一个向量)
```

```python
# ColBERT 使用示例 (使用 RAGatouille 库)
from ragatouille import RAGPretrainedModel

# 加载预训练 ColBERT 模型
colbert = RAGPretrainedModel.from_pretrained("colbert-ir/colbertv2.0")

# 索引文档
colbert.index(
    collection=documents,
    index_name="my_index",
    max_document_length=256,
    split_documents=True
)

# 检索 + 重排一步到位
results = colbert.search(query="如何优化RAG检索", k=5)
for r in results:
    print(f"Score: {r['score']:.4f} | {r['content'][:60]}...")
```

| 对比 | Bi-encoder | ColBERT | Cross-encoder |
|------|-----------|---------|---------------|
| 交互时机 | 无交互 | 延迟交互 | 全交互 |
| 预计算 | 文档向量可预计算 | Token向量可预计算 | 不可预计算 |
| 速度 | 最快 | 中等 | 最慢 |
| 精度 | 中等 | 较高 | 最高 |
| 存储 | 1个向量/文档 | N个向量/文档 | 无需存储 |

---

<a id="s05"></a>

## 05 · Query 变换技术

用户的原始查询往往不适合直接检索，Query 变换可以大幅提升检索效果。

### Query Rewriting (查询重写)

```python
from openai import OpenAI
client = OpenAI()

def rewrite_query(original_query: str) -> str:
    """让 LLM 重写用户查询，使其更适合检索"""
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": (
                "你是一个查询优化专家。请将用户的口语化查询重写为"
                "更精确、更适合文档检索的查询。只返回重写后的查询，不要解释。"
            )},
            {"role": "user", "content": f"原始查询: {original_query}"}
        ],
        temperature=0.0
    )
    return response.choices[0].message.content

# 示例
original = "RAG效果不好怎么办"
rewritten = rewrite_query(original)
# 输出: "RAG系统检索质量优化方法与策略"
print(f"原始: {original}")
print(f"重写: {rewritten}")
```

### Multi-Query (多查询检索)

```python
def generate_multi_queries(query: str, n: int = 3) -> list[str]:
    """生成多个查询变体，从不同角度检索"""
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": (
                f"你是一个查询扩展专家。请为以下查询生成{n}个不同角度的变体查询，"
                "每行一个，不要编号。"
            )},
            {"role": "user", "content": query}
        ],
        temperature=0.7
    )
    variants = response.choices[0].message.content.strip().split("\n")
    return [query] + variants  # 包含原始查询

def multi_query_retrieve(query: str, retriever, top_k: int = 5):
    """多查询检索并合并去重"""
    queries = generate_multi_queries(query, n=3)
    all_docs = {}

    for q in queries:
        docs = retriever.search(q, top_k=top_k)
        for doc in docs:
            doc_id = doc["id"]
            if doc_id not in all_docs or doc["score"] > all_docs[doc_id]["score"]:
                all_docs[doc_id] = doc

    # 按最高分排序
    merged = sorted(all_docs.values(), key=lambda x: x["score"], reverse=True)
    return merged[:top_k]
```

```
Multi-Query 工作流:

原始查询: "微服务架构的优缺点"
         │
         ▼ LLM 生成变体
   ┌─────┼──────────────────────────┐
   │     │                          │
   ▼     ▼                          ▼
 Q1: "微服务   Q2: "微服务与      Q3: "微服务架构
  架构优势      单体架构对比"       面临的挑战"
  和劣势"       │                    │
   │            │                    │
   ▼            ▼                    ▼
 检索结果1    检索结果2            检索结果3
   │            │                    │
   └────────────┼────────────────────┘
                │
          合并 + 去重 + 排序
                │
                ▼
          最终 Top-K 文档
```

### HyDE (Hypothetical Document Embeddings)

> **核心思想**: 让 LLM 先生成一个"假设性回答"，用这个回答的向量去检索，比用原始查询检索效果更好。

```python
def hyde_retrieve(query: str, retriever, embedder, top_k: int = 5):
    """HyDE: 用假设性文档进行检索"""

    # 步骤1: LLM 生成假设性回答
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": (
                "请直接回答以下问题，写一段详细的、"
                "百科全书风格的段落。即使不确定也请尝试回答。"
            )},
            {"role": "user", "content": query}
        ],
        temperature=0.7
    )
    hypothetical_doc = response.choices[0].message.content

    # 步骤2: 将假设性回答编码为向量
    hyde_embedding = embedder.encode(hypothetical_doc)

    # 步骤3: 用该向量检索真实文档
    results = retriever.search_by_vector(hyde_embedding, top_k=top_k)
    return results

# 直觉理解:
# 用户查询: "什么是 RLHF" (短，信息少)
# HyDE生成: "RLHF (Reinforcement Learning from Human Feedback) 是一种
#            用人类反馈来微调大语言模型的技术..." (长，信息丰富)
# 用 HyDE 向量去匹配文档库中的真实文档 → 语义更接近
```

### Step-back Prompting (回退提问)

```python
def step_back_query(query: str) -> str:
    """将具体问题抽象为更宽泛的问题"""
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": (
                "给定一个具体问题，请生成一个更宽泛的上位问题，"
                "回答这个上位问题有助于回答原始问题。只输出上位问题。"
            )},
            {"role": "user", "content": query}
        ]
    )
    return response.choices[0].message.content

# 示例
# 原始: "Python 3.12 的 f-string 有什么新特性？"
# 回退: "Python f-string 的完整语法和演进历史是什么？"
```

| 技术 | 适用场景 | LLM调用 | 检索次数 | 效果提升 |
|------|---------|---------|---------|---------|
| Query Rewriting | 口语化/模糊查询 | 1次 | 1次 | 中等 |
| Multi-Query | 多角度问题 | 1次 | N次 | 较大 |
| HyDE | 短查询/专业领域 | 1次 | 1次 | 大 |
| Step-back | 过于具体的问题 | 1次 | 2次 | 中等 |

---

<a id="s06"></a>

## 06 · 完整两阶段 Pipeline 代码

```python
"""完整的两阶段检索 + Reranking + 查询变换 Pipeline"""

from sentence_transformers import SentenceTransformer, CrossEncoder
from openai import OpenAI
import numpy as np

class AdvancedRAGPipeline:
    def __init__(self):
        self.embedder = SentenceTransformer("BAAI/bge-m3")
        self.reranker = CrossEncoder("BAAI/bge-reranker-v2-m3")
        self.llm_client = OpenAI()
        self.doc_store = []        # 文档存储
        self.doc_embeddings = None # 预计算向量

    def index(self, documents: list[str]):
        """索引文档"""
        self.doc_store = documents
        self.doc_embeddings = self.embedder.encode(documents, normalize_embeddings=True)

    def _first_stage_retrieve(self, query: str, top_k: int = 20) -> list[dict]:
        """第一阶段: 向量召回"""
        q_emb = self.embedder.encode(query, normalize_embeddings=True)
        scores = np.dot(self.doc_embeddings, q_emb)
        top_indices = np.argsort(scores)[::-1][:top_k]
        return [
            {"id": int(i), "text": self.doc_store[i], "score": float(scores[i])}
            for i in top_indices
        ]

    def _rerank(self, query: str, candidates: list[dict], top_n: int = 5) -> list[dict]:
        """第二阶段: Cross-encoder 重排序"""
        pairs = [[query, c["text"]] for c in candidates]
        rerank_scores = self.reranker.predict(pairs)

        for c, s in zip(candidates, rerank_scores):
            c["rerank_score"] = float(s)

        ranked = sorted(candidates, key=lambda x: x["rerank_score"], reverse=True)
        return ranked[:top_n]

    def _generate_answer(self, query: str, context_docs: list[dict]) -> str:
        """第三阶段: LLM 生成"""
        context = "\n\n".join([d["text"] for d in context_docs])
        response = self.llm_client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[
                {"role": "system", "content": f"根据以下参考资料回答问题:\n\n{context}"},
                {"role": "user", "content": query}
            ]
        )
        return response.choices[0].message.content

    def query(self, user_query: str, use_hyde: bool = False) -> str:
        """完整查询流程"""
        search_query = user_query
        if use_hyde:
            search_query = self._hyde_transform(user_query)

        # 两阶段检索
        candidates = self._first_stage_retrieve(search_query, top_k=20)
        top_docs = self._rerank(user_query, candidates, top_n=5)

        # 生成回答
        answer = self._generate_answer(user_query, top_docs)
        return answer
```

---

<a id="s07"></a>

## 07 · 2025-2026 前沿趋势

| 方向 | 说明 | 代表工作 |
|------|------|---------|
| Listwise Reranking | LLM直接对文档列表排序 | RankGPT, ListT5 |
| Learned Sparse Retrieval | 学习稀疏表示，结合BM25和Dense优点 | SPLADE v3 |
| 端到端可训练 | 检索器和生成器联合训练 | REPLUG, Atlas |

---

<a id="s08"></a>

## 08 · 知识地图总结

```
23.04 知识地图
│
├── 两阶段检索架构
│   ├── 第一阶段: 召回 (Bi-encoder, BM25)
│   ├── 第二阶段: 重排序 (Cross-encoder, ColBERT)
│   └── 为什么分阶段: 效率 vs 精度
│
├── Reranking 模型
│   ├── Cross-encoder: 最精确，适合小候选集
│   ├── ColBERT: 延迟交互，平衡速度和精度
│   └── 模型选择: BGE / Cohere / Jina
│
├── Query 变换技术
│   ├── Query Rewriting: 口语→书面
│   ├── Multi-Query: 多角度检索
│   ├── HyDE: 假设性文档嵌入
│   └── Step-back: 抽象化提问
│
└── 生产实践
    ├── 延迟预算分配
    ├── 模型选型与量化
    └── 前沿: Listwise Reranking, Learned Sparse
```

---

[← 上一篇 · 向量数据库与混合检索](Day03-向量数据库选型与混合检索.md) · [本单元目录](../../CATALOG.md#unit-23) · [下一篇 · Self-RAG 与 CRAG 检索纠错 →](Day05-Self-RAG与CRAG自纠正检索.md)
