# 文本分块与嵌入模型选型

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [23 RAG 检索与评估](../../CATALOG.md#unit-23) · 第 02 课

> **学习目标**　块大小和重叠长度如何影响召回结果？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · 为什么需要分块 (Chunking)？](#s01)
- [02 · 八种分块策略详解](#s02)
- [03 · 分块关键参数](#s03)
- [04 · Embedding 模型基础](#s04)
- [05 · API Embedding 模型对比 (2025)](#s05)
- [06 · 开源 Embedding 模型对比 (2025)](#s06)
- [07 · Embedding 模型选型决策树](#s07)
- [08 · LangChain 分块策略对比代码](#s08)
- [09 · Matryoshka Representation Learning (套娃表示学习)](#s09)
- [10 · 知识地图总结](#s10)

</details>

<a id="s01"></a>

## 01 · 为什么需要分块 (Chunking)？

### 两个核心原因

```
原因 1: 上下文窗口限制
┌────────────────────────────────────────────────────┐
│  即使 GPT-4o 有 128K 上下文窗口                     │
│  一本 300 页的书 ≈ 150K tokens → 塞不进去            │
│  10 份合同文档 ≈ 500K tokens → 远超上限              │
│  而且: 上下文越长 → 延迟越大 → 成本越高               │
└────────────────────────────────────────────────────┘

原因 2: 检索精度
┌────────────────────────────────────────────────────┐
│  用户问: "产品退货政策是什么？"                       │
│                                                     │
│  整篇文档的向量 → 太泛化，语义模糊                    │
│  精准段落的向量 → 与查询高度匹配，检索命中率高          │
│                                                     │
│  结论: 块越小越精准，但太小又丢失上下文                 │
└────────────────────────────────────────────────────┘
```

### 分块的核心矛盾

> **Goldilocks Zone（金发姑娘区间）**: 块既不能太大也不能太小

```
块太大 (>1000 tokens):
  ✗ 向量语义被稀释（一个块包含多个主题）
  ✗ 检索不精准（召回了整页但只需要一句话）
  ✗ 浪费上下文窗口配额

块太小 (<100 tokens):
  ✗ 丢失上下文（一句话无法独立理解）
  ✗ 检索到碎片信息，LLM 无法组织有效回答
  ✗ 向量数量暴增，存储和检索成本上升

最佳实践区间: 256 ~ 512 tokens
  ✓ 足够包含一个完整的语义单元
  ✓ 足够小以保持检索精度
  ✓ 实验反复验证的经验值
```

---

<a id="s02"></a>

## 02 · 八种分块策略详解

### 策略一：固定大小分块 (Fixed-Size Chunking)

> **最简单、最常用的基线方法**

```python
def fixed_size_chunking(text: str, chunk_size: int = 500,
                         overlap: int = 50) -> list[str]:
    """固定字符数分块，带重叠"""
    chunks = []
    start = 0
    while start < len(text):
        end = start + chunk_size
        chunk = text[start:end]
        chunks.append(chunk)
        start = end - overlap  # 重叠部分保持上下文连贯
    return chunks

# 示例
text = "A" * 1200
chunks = fixed_size_chunking(text, chunk_size=500, overlap=50)
print(f"原文长度: {len(text)}, 分块数: {len(chunks)}")
# 原文长度: 1200, 分块数: 3
```

```
文本: [==========|==========|==========|====]
块1:  [==========]
块2:        [==========]    ← 有 overlap 重叠
块3:              [==========]
块4:                    [====]
```

| 优点               | 缺点                     |
|------------------|------------------------|
| 实现简单，速度快         | 可能在句子/段落中间截断          |
| 可预测的块大小           | 不考虑语义边界               |
| 适合结构化程度低的文本      | 重叠部分浪费存储和计算           |

### 策略二：句子级分块 (Sentence-Level Chunking)

```python
import re

def sentence_chunking(text: str, max_sentences: int = 5) -> list[str]:
    """按句子分块，每块包含若干完整句子"""
    # 中文句子分割
    sentences = re.split(r'(?<=[。！？\n])', text)
    sentences = [s.strip() for s in sentences if s.strip()]

    chunks = []
    for i in range(0, len(sentences), max_sentences):
        chunk = "".join(sentences[i:i + max_sentences])
        chunks.append(chunk)
    return chunks

# 更推荐使用 NLTK 或 spaCy 进行句子分割
# import nltk
# nltk.download('punkt')
# from nltk.tokenize import sent_tokenize
# sentences = sent_tokenize(text)  # 英文效果好
```

| 优点                | 缺点                    |
|-------------------|-----------------------|
| 保持句子完整性           | 句子长度差异大，块大小不均匀       |
| 语义比固定分块更连贯        | 需要可靠的句子分割器（中文较难）     |
| 适合 FAQ / 法规条款类文档  | 跨段落语义可能被割裂           |

### 策略三：语义分块 (Semantic Chunking)

> **核心思想**: 计算相邻句子的 Embedding 相似度，相似度骤降处作为分块边界

```python
import numpy as np
from openai import OpenAI

client = OpenAI()

def get_embedding(text: str) -> list[float]:
    resp = client.embeddings.create(input=text, model="text-embedding-3-small")
    return resp.data[0].embedding

def semantic_chunking(text: str, threshold: float = 0.75) -> list[str]:
    """基于语义相似度的分块"""
    sentences = re.split(r'(?<=[。！？])', text)
    sentences = [s.strip() for s in sentences if s.strip()]

    if len(sentences) <= 1:
        return [text]

    # 计算每个句子的 Embedding
    embeddings = [get_embedding(s) for s in sentences]

    # 计算相邻句子的余弦相似度
    chunks = []
    current_chunk = [sentences[0]]

    for i in range(1, len(sentences)):
        sim = np.dot(embeddings[i-1], embeddings[i]) / (
            np.linalg.norm(embeddings[i-1]) * np.linalg.norm(embeddings[i])
        )
        if sim < threshold:  # 相似度低于阈值 → 语义断裂 → 分块
            chunks.append("".join(current_chunk))
            current_chunk = [sentences[i]]
        else:
            current_chunk.append(sentences[i])

    if current_chunk:
        chunks.append("".join(current_chunk))
    return chunks
```

```
语义相似度变化:
  1.0 ─ ██
       ██ ██
  0.8 ─ ██ ██ ██
       ██ ██ ██            ██ ██
  0.6 ─ ██ ██ ██            ██ ██ ██
       ██ ██ ██    ▼       ██ ██ ██
  0.4 ─ ██ ██ ██  ████     ██ ██ ██
       ──────────────────────────────
       S1 S2 S3 S4 S5 S6 S7 S8 S9
                   ↑
              语义断裂点 → 此处分块
```

> **NAACL 2025 重要发现**: 语义分块并 **不总是** 优于固定分块！
> 论文测试发现，在多个数据集上语义分块仅在特定场景下有优势，
> 而在多数通用场景中，调优过的固定分块效果相当甚至更好。
> **结论**: 不要盲目选择语义分块，先用固定分块做基线对比。

### 策略四：Late Chunking (Jina AI, 2024)

> **核心突破**: 先对整个文档做 Embedding（保留全局上下文），再分块

```
传统方式:
  文档 → 分块 → 分别 Embedding → 每个块独立，丢失全局上下文
                chunk1 → embed(chunk1)  ← 不知道 chunk2 的内容
                chunk2 → embed(chunk2)  ← 不知道 chunk1 的内容

Late Chunking:
  文档 → 整体 Embedding → 得到每个 token 的上下文向量 → 再按边界分块
                全文 → embed(全文) → [tok1_vec, tok2_vec, ..., tokN_vec]
                                      ↓ 按块边界池化
                                    chunk1_vec, chunk2_vec
                每个块的向量包含了全局上下文信息！
```

| 传统分块 Embedding          | Late Chunking              |
|--------------------------|----------------------------|
| 每个块独立编码               | 先全局编码再分块               |
| 块内语义完整但缺全局上下文       | 保留了跨块的上下文关系           |
| 速度快                     | 需要长上下文 Embedding 模型     |
| 任何 Embedding 模型可用      | 需要 Jina 8K+ 上下文模型       |

### 策略五：Contextual Retrieval (Anthropic, 2024)

> **Anthropic 提出**: 用 LLM 为每个 chunk 生成上下文描述前缀

```python
def contextual_chunking(document: str, chunks: list[str]) -> list[str]:
    """为每个 chunk 添加文档级别的上下文前缀"""
    enhanced_chunks = []
    for chunk in chunks:
        # 用 LLM 生成上下文描述
        prompt = f"""请用1-2句话简要描述以下文本片段在整个文档中的位置和上下文。

完整文档摘要: {document[:500]}...

当前片段:
{chunk}

上下文描述:"""

        context_desc = call_llm(prompt)  # 调用 LLM
        enhanced_chunk = f"[上下文: {context_desc}]\n{chunk}"
        enhanced_chunks.append(enhanced_chunk)

    return enhanced_chunks

# 效果示例:
# 原始 chunk: "退货需在7天内完成"
# 增强 chunk: "[上下文: 以下是XX电商平台售后服务政策中关于退货时限的规定] 退货需在7天内完成"
```

> **Anthropic 测试结果**: Contextual Retrieval 使检索失败率降低了 49%。
> 但缺点是需要对每个 chunk 调用 LLM，预处理成本较高。

### 策略六：父子文档切分（Parent-Child / Small-to-Big Chunking）

> **核心思想**: 用小块做精确检索，返回大块给 LLM 保留完整上下文

```
痛点: chunk_size 的两难困境
┌────────────────────────────────────────────────────────┐
│  chunk 太小 → 向量精准，但上下文不完整，LLM 无法理解全貌    │
│  chunk 太大 → 上下文完整，但向量匹配噪声大，检索不精准        │
│                                                        │
│  父子切分的解法: 鱼和熊掌兼得！                            │
│    索引用小块 (Child) → 保证检索精准                       │
│    返回用大块 (Parent) → 保证上下文完整                     │
└────────────────────────────────────────────────────────┘
```

```
索引阶段:
  文档
   │
   ▼
  ┌─────────────────────────────────────────────┐
  │           Parent Chunk (~2000 tokens)        │
  │  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐    │
  │  │Child1│  │Child2│  │Child3│  │Child4│    │
  │  │~200t │  │~200t │  │~200t │  │~200t │    │
  │  └──┬───┘  └──┬───┘  └──┬───┘  └──┬───┘    │
  └─────┼─────────┼─────────┼─────────┼────────┘
        │         │         │         │
        ▼         ▼         ▼         ▼
   ┌─────────────────────────────────────────┐
   │         向量索引 (只索引 Child)            │
   │  vec1      vec2      vec3      vec4     │
   └─────────────────────────────────────────┘
   + 存储 child → parent 映射关系

检索阶段:
  Query → 匹配到 Child3 (最相关的小块)
       → 通过映射找到 Parent Chunk
       → 返回完整 Parent 给 LLM ✓
```

**LangChain 内置实现**:

```python
from langchain.retrievers import ParentDocumentRetriever
from langchain.storage import InMemoryStore
from langchain.text_splitter import RecursiveCharacterTextSplitter

# 父块: 大块，保留完整上下文
parent_splitter = RecursiveCharacterTextSplitter(chunk_size=2000, chunk_overlap=200)
# 子块: 小块，用于精确检索
child_splitter = RecursiveCharacterTextSplitter(chunk_size=400, chunk_overlap=50)

retriever = ParentDocumentRetriever(
    vectorstore=vectorstore,       # 向量数据库，存 child 向量
    docstore=InMemoryStore(),      # 文档存储，存 parent 原文
    child_splitter=child_splitter,
    parent_splitter=parent_splitter,
)

# 索引: 自动切分父子块并建立映射
retriever.add_documents(documents)

# 检索: 匹配 child，返回 parent
results = retriever.invoke("查询内容")
```

**手动实现（理解底层原理）**:

```python
import uuid
import numpy as np

class ParentChildChunker:
    """父子文档切分器 — 不依赖 LangChain 的手动实现"""

    def __init__(self, parent_size=2000, child_size=400,
                 parent_overlap=200, child_overlap=50):
        self.parent_size = parent_size
        self.child_size = child_size
        self.parent_overlap = parent_overlap
        self.child_overlap = child_overlap
        self.parent_store = {}        # parent_id → parent_text
        self.child_to_parent = {}     # child_id  → parent_id
        self.child_texts = {}         # child_id  → child_text
        self.child_vectors = {}       # child_id  → embedding vector

    # ---------- 切分 ----------
    def _split(self, text, size, overlap):
        chunks, start = [], 0
        while start < len(text):
            chunks.append(text[start:start + size])
            start += size - overlap
        return chunks

    def chunk(self, document: str):
        """将文档切分为 Parent → Child 层级结构"""
        parents = self._split(document, self.parent_size, self.parent_overlap)
        for parent_text in parents:
            pid = str(uuid.uuid4())
            self.parent_store[pid] = parent_text
            children = self._split(parent_text, self.child_size, self.child_overlap)
            for child_text in children:
                cid = str(uuid.uuid4())
                self.child_to_parent[cid] = pid
                self.child_texts[cid] = child_text
                self.child_vectors[cid] = get_embedding(child_text)  # 你的 embed 函数

    # ---------- 检索 ----------
    def retrieve(self, query: str, top_k: int = 5) -> list[str]:
        """检索最相关的 child，返回去重后的 parent"""
        q_vec = np.array(get_embedding(query))
        scores = {}
        for cid, cvec in self.child_vectors.items():
            sim = np.dot(q_vec, np.array(cvec)) / (
                np.linalg.norm(q_vec) * np.linalg.norm(np.array(cvec)))
            scores[cid] = sim
        top_children = sorted(scores, key=scores.get, reverse=True)[:top_k]
        seen, results = set(), []
        for cid in top_children:
            pid = self.child_to_parent[cid]
            if pid not in seen:
                seen.add(pid)
                results.append(self.parent_store[pid])
        return results
```

> **关键点**: 父块大小通常是子块的 4~10 倍。子块越小检索越精准，父块越大上下文越完整。
> 生产环境中 `parent_store` 应替换为持久化存储（如 Redis / MongoDB）。

> **对比 Contextual Retrieval**: 父子切分是"检索小块，返回大块"；Contextual Retrieval 是"给小块补充上下文描述"。两者可以组合使用 —— 对 Child 块添加上下文前缀，再用父子检索策略返回 Parent。

### 策略七：PIC 方法 (Propositions, Indexing, Context)

```
Step 1: 将文档拆分为命题 (Propositions)
  原文: "示例商店成立于2020年，总部在示例市。2024年营收100万元。"
  命题1: "示例商店成立于2020年"
  命题2: "示例商店总部在示例市"
  命题3: "示例商店2024年营收100万元"

Step 2: 对每个命题建立索引

Step 3: 检索到命题后，返回命题所在的完整上下文
```

> **优势**: 极细粒度检索 + 完整上下文返回，两全其美
> **劣势**: LLM 拆分命题的成本高，命题数量爆炸

### 策略八：RAPTOR（递归抽象树状检索）

> **论文**: RAPTOR: Recursive Abstractive Processing for Tree-Organized Retrieval (ICLR 2024)
> **核心思想**: 不仅索引原文 chunk，还递归聚类→摘要，构建多层抽象树。
> 检索时可以在不同抽象层级匹配，解决需要跨段落综合理解的问题。

```
RAPTOR 索引构建过程:

原始文档
  │
  ├── Chunk 1, Chunk 2, Chunk 3, Chunk 4, Chunk 5  ← Level 0 (原文)
  │         \     /              \      /
  │       聚类+摘要              聚类+摘要
  │          │                      │
  ├────── Summary A ────────── Summary B  ← Level 1 (摘要)
  │              \              /
  │               聚类+摘要
  │                  │
  └────────── Summary Root              ← Level 2 (全局摘要)

检索时: 查询可以匹配到任意层级
  - 细节问题 → 命中 Level 0 原文 chunk
  - 跨段落问题 → 命中 Level 1 摘要
  - 全局理解问题 → 命中 Level 2 全局摘要
```

```python
"""RAPTOR 简化实现"""
from sklearn.cluster import KMeans
import numpy as np

class RaptorIndexer:
    def __init__(self, embed_fn, summarize_fn, max_levels=3):
        self.embed_fn = embed_fn
        self.summarize_fn = summarize_fn
        self.max_levels = max_levels
        self.all_nodes = []  # 所有层级的节点

    def build_tree(self, chunks: list[str]):
        """递归构建摘要树"""
        current_level = chunks
        self.all_nodes.extend(current_level)

        for level in range(1, self.max_levels):
            if len(current_level) <= 1:
                break
            # 1. 对当前层级的 chunk 做嵌入
            embeddings = [self.embed_fn(c) for c in current_level]
            # 2. 聚类
            n_clusters = max(1, len(current_level) // 3)
            labels = KMeans(n_clusters=n_clusters).fit_predict(embeddings)
            # 3. 对每个簇生成摘要
            summaries = []
            for cluster_id in range(n_clusters):
                cluster_texts = [current_level[i] for i, l in enumerate(labels) if l == cluster_id]
                summary = self.summarize_fn("\n\n".join(cluster_texts))
                summaries.append(summary)
            self.all_nodes.extend(summaries)
            current_level = summaries

    def retrieve(self, query: str, top_k=5):
        """在所有层级中检索 (collapsed tree retrieval)"""
        q_emb = self.embed_fn(query)
        scores = [(node, cosine_sim(q_emb, self.embed_fn(node))) for node in self.all_nodes]
        return sorted(scores, key=lambda x: -x[1])[:top_k]
```

> **RAPTOR vs Parent-Child 对比**:
> - Parent-Child: 两层固定结构（大块→小块），检索小块返回大块
> - RAPTOR: 多层动态结构（原文→聚类摘要→更高层摘要），检索任意层级
> - RAPTOR 更适合需要"全局理解"的问题（如"这篇论文的主要贡献是什么？"）

---

<a id="s03"></a>

## 03 · 分块关键参数

### chunk_size 对检索效果的影响

```
检索准确率 (Recall@5)

  90% ─                    ██ ██
                        ██ ██ ██ ██
  80% ─              ██ ██ ██ ██ ██
                  ██ ██ ██ ██ ██ ██ ██
  70% ─        ██ ██ ██ ██ ██ ██ ██ ██
            ██ ██ ██ ██ ██ ██ ██ ██ ██ ██
  60% ─  ██ ██ ██ ██ ██ ██ ██ ██ ██ ██ ██ ██
       ──────────────────────────────────────
       64  128 200 256 300 384 512 600 768 1024 1500 2000
                        chunk_size (tokens)
                    ↑最佳区间↑
                   256 ~ 512
```

### overlap 参数

> **2025 最新研究发现**: overlap 对检索效果的提升 **几乎可以忽略不计**！

```
传统观点: overlap = 10%~20% 的 chunk_size，保持上下文连贯
最新发现: 在大多数基准测试中，overlap vs 无 overlap 的差异 < 1%

原因分析:
  1. Embedding 模型已经足够强大，能从部分文本中理解语义
  2. overlap 增加了冗余存储和检索噪音
  3. 只有在信息恰好在边界处被截断时 overlap 才有价值

建议:
  - 使用句子级/段落级分块时: overlap = 0 (句子不会被截断)
  - 使用固定大小分块时: overlap = 50~100 字符 (保险起见)
  - 永远做 A/B 测试验证效果
```

### Context Cliff 效应

```
当 chunk 超过某个长度后，Embedding 质量会断崖式下降:

Embedding 质量
  高 ── ████████████████
                        ████
                            ████
                                ██
  低 ──                           ██████████████
       ─────────────────────────────────────────
       0    256   512   768   1024  1536  2048
                              ↑
                         Context Cliff
                   超过此点 Embedding 质量骤降
                   (与模型训练时的最大长度相关)
```

> **建议**: chunk_size 不要超过 Embedding 模型最大输入长度的 80%

---

<a id="s04"></a>

## 04 · Embedding 模型基础

### 什么是 Embedding？

```
文本                  →    高维向量
"机器学习是AI的子领域"  →    [0.023, -0.014, 0.087, ..., 0.031]  (1536维)
"深度学习属于AI范畴"    →    [0.019, -0.011, 0.092, ..., 0.028]  (1536维)
                            ↑ 这两个向量很接近 (语义相似)

"今天天气不错"         →    [0.156, 0.203, -0.045, ..., -0.112] (1536维)
                            ↑ 这个向量与上面两个距离远 (语义不同)
```

```
向量空间可视化 (降维到2D):

  y轴
   ↑    ★ "深度学习属于AI范畴"
   │  ★ "机器学习是AI的子领域"
   │
   │                    ★ "明天会下雨吗"
   │              ★ "今天天气不错"
   │
   └──────────────────────→ x轴

   语义相似的文本在向量空间中聚集在一起
```

### Embedding 模型评估指标

| 指标           | 含义                       | 重要性   |
|--------------|--------------------------|-------|
| MTEB 总分      | 大规模文本嵌入基准平均分             | ★★★★★ |
| 检索任务分数       | 专门针对检索场景的评分              | ★★★★★ |
| 推理速度         | 每秒处理的文本数量                | ★★★★  |
| 向量维度         | 输出向量的维度数                 | ★★★   |
| 最大输入长度       | 能处理的最大 token 数            | ★★★   |
| 多语言支持        | 跨语言检索能力                  | ★★★   |

---

<a id="s05"></a>

## 05 · API Embedding 模型对比 (2025)

| 模型                       | 维度      | 最大输入     | 中文支持 | 价格 (每M tokens)   | 特点                  |
|--------------------------|---------|----------|------|------------------|---------------------|
| OpenAI text-embedding-3-large | 3072    | 8191     | 良好   | $0.13            | 支持维度裁剪 (Matryoshka) |
| OpenAI text-embedding-3-small | 1536    | 8191     | 良好   | $0.02            | 性价比之王              |
| Google Gemini Embedding 2  | 768     | 2048     | 优秀   | 免费 (有限额)         | 免费额度慷慨             |
| Cohere Embed v4           | 1024    | 512      | 良好   | $0.10            | 原生支持多语言            |
| Voyage-3-large            | 1024    | 32000    | 良好   | $0.18            | 超长上下文 32K           |

> **推荐**:
> - 快速原型: `text-embedding-3-small` (便宜、效果够用)
> - 生产环境: `text-embedding-3-large` (效果最佳，支持维度裁剪)
> - 免费试用: `Gemini Embedding 2` (Google 提供免费额度)

---

<a id="s06"></a>

## 06 · 开源 Embedding 模型对比 (2025)

| 模型                   | 维度    | 最大输入    | 中文支持 | MTEB 分数 | 特点                      |
|----------------------|-------|---------|------|---------|-------------------------|
| BGE-M3 (BAAI)        | 1024  | 8192    | 优秀   | 68.2    | 多语言多粒度，支持稀疏+稠密         |
| Jina Embeddings v5   | 1024  | 8192    | 良好   | 70.1    | Late Chunking 原生支持      |
| Qwen3-Embedding      | ---   | 32768   | 优秀   | 70.5+   | 阿里最新，中文顶级              |
| all-MiniLM-L6-v2     | 384   | 256     | 一般   | 56.3    | 超轻量，适合原型              |
| GTE-Qwen2-7B         | 3584  | 131072  | 优秀   | 72.1    | 7B 参数级，效果顶级但推理慢       |
| mxbai-embed-large    | 1024  | 512     | 良好   | 64.6    | Mixedbread 出品，平衡之选     |

> **开源模型使用示例**:

```python
from sentence_transformers import SentenceTransformer

# 加载模型 (首次下载约 500MB)
model = SentenceTransformer("BAAI/bge-m3")

# 编码文本
texts = [
    "机器学习是人工智能的重要分支",
    "深度学习推动了AI的发展",
    "今天股市大跌",
]
embeddings = model.encode(texts, normalize_embeddings=True)

# 计算相似度
import numpy as np
sim_matrix = np.inner(embeddings, embeddings)
print("相似度矩阵:")
print(sim_matrix.round(3))
# [[1.000, 0.847, 0.123],
#  [0.847, 1.000, 0.156],
#  [0.123, 0.156, 1.000]]
```

---

<a id="s07"></a>

## 07 · Embedding 模型选型决策树

```
你的场景是什么？
│
├── MVP / 原型开发
│   ├── 有预算 → OpenAI text-embedding-3-small ($0.02/M tokens)
│   ├── 零预算 → all-MiniLM-L6-v2 (本地运行) 或 Gemini Embedding 2 (免费)
│   └── 中文为主 → BGE-M3 (开源，中文效果好)
│
├── 生产环境
│   ├── 追求效果 → text-embedding-3-large + 维度裁剪
│   ├── 中文优先 → Qwen3-Embedding 或 BGE-M3
│   ├── 数据隐私 → 自建部署 BGE-M3 / GTE-Qwen2
│   └── 超长文档 → Voyage-3-large (32K) 或 Jina v5 (8K)
│
└── 自建部署 (数据不出内网)
    ├── GPU 充足 → GTE-Qwen2-7B (效果顶级)
    ├── GPU 有限 → BGE-M3 (1024维，平衡之选)
    └── 纯 CPU → all-MiniLM-L6-v2 (384维，速度快)
```

---

<a id="s08"></a>

## 08 · LangChain 分块策略对比代码

```python
"""
使用 LangChain 对比不同分块策略的效果
依赖: pip install langchain langchain-openai chromadb
"""
from langchain.text_splitter import (
    CharacterTextSplitter,
    RecursiveCharacterTextSplitter,
    TokenTextSplitter,
)
from langchain_experimental.text_splitter import SemanticChunker
from langchain_openai import OpenAIEmbeddings

# 示例文档
document = """
人工智能（AI）是计算机科学的一个分支，它企图了解智能的实质，
并生产出一种新的能以人类智能相似的方式做出反应的智能机器。
机器学习是人工智能的核心方法之一。它通过让计算机从数据中学习规律，
而不是通过显式编程来完成任务。深度学习是机器学习的一个子领域，
它使用深层神经网络来学习数据的分层表示。

自然语言处理（NLP）是AI的重要应用方向。它让计算机能够理解、
解释和生成人类语言。GPT、BERT等大语言模型的出现，
极大推动了NLP技术的发展。RAG技术将检索与生成相结合，
有效解决了大语言模型的幻觉问题和知识截断问题。

计算机视觉是另一个重要的AI领域。它使计算机能够从图像和视频中
获取有意义的信息。卷积神经网络（CNN）和Vision Transformer（ViT）
是计算机视觉中最常用的深度学习架构。
"""

# 策略1: 固定字符分块
splitter1 = CharacterTextSplitter(
    chunk_size=200, chunk_overlap=20, separator="\n"
)
chunks1 = splitter1.split_text(document)

# 策略2: 递归字符分块 (推荐默认选择)
splitter2 = RecursiveCharacterTextSplitter(
    chunk_size=200, chunk_overlap=20,
    separators=["\n\n", "\n", "。", "，", " ", ""]
)
chunks2 = splitter2.split_text(document)

# 策略3: Token 级别分块
splitter3 = TokenTextSplitter(
    chunk_size=100, chunk_overlap=10
)
chunks3 = splitter3.split_text(document)

# 策略4: 语义分块
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
splitter4 = SemanticChunker(
    embeddings,
    breakpoint_threshold_type="percentile",
    breakpoint_threshold_amount=75
)
chunks4 = splitter4.split_text(document)

# 对比结果
for name, chunks in [
    ("固定字符", chunks1), ("递归字符", chunks2),
    ("Token级别", chunks3), ("语义分块", chunks4)
]:
    print(f"\n{'='*50}")
    print(f"策略: {name} | 块数: {len(chunks)}")
    for i, chunk in enumerate(chunks):
        print(f"  块{i+1} ({len(chunk)}字符): {chunk[:50]}...")
```

---

<a id="s09"></a>

## 09 · Matryoshka Representation Learning (套娃表示学习)

> **核心思想**: 训练 Embedding 模型时，让向量的前 N 维也能有效表示语义

```
传统 Embedding:
  "机器学习" → [v1, v2, v3, ..., v1536]  (必须用全部1536维)
  截断前 256 维 → 效果大幅下降

Matryoshka Embedding:
  "机器学习" → [v1, v2, v3, ..., v1536]
  用全部 1536 维 → 最佳效果
  用前 768 维  → 效果略降 (约 -1~2%)
  用前 256 维  → 效果可接受 (约 -3~5%)
  用前 64 维   → 仍有基本效果

套娃结构:
  ┌─────────────────────────────────────┐
  │  1536 维 (完整精度)                   │
  │  ┌───────────────────────┐          │
  │  │  768 维 (高精度)        │          │
  │  │  ┌──────────────┐     │          │
  │  │  │  256 维 (中等) │     │          │
  │  │  │  ┌──────┐    │     │          │
  │  │  │  │64维   │    │     │          │
  │  │  │  └──────┘    │     │          │
  │  │  └──────────────┘     │          │
  │  └───────────────────────┘          │
  └─────────────────────────────────────┘
```

**OpenAI text-embedding-3 系列原生支持 Matryoshka**:

```python
from openai import OpenAI
client = OpenAI()

# 指定输出维度为 256 (原始 1536 → 裁剪为 256)
response = client.embeddings.create(
    input="机器学习是AI的子领域",
    model="text-embedding-3-small",
    dimensions=256  # 支持: 256, 512, 768, 1024, 1536
)

vec = response.data[0].embedding
print(f"向量维度: {len(vec)}")  # 256
# 存储减少 6倍，检索速度提升，效果损失约 2-3%
```

> **应用场景**:
> - 第一阶段粗召回: 使用 256 维快速检索 Top-100
> - 第二阶段精排: 使用 1536 维对 Top-100 重新排序

---

<a id="s10"></a>

## 10 · 知识地图总结

```
文本分块与 Embedding 选型
├── 为什么分块
│   ├── 上下文窗口限制
│   └── 检索精度需要
├── 8 种分块策略
│   ├── 固定大小 (简单基线)
│   ├── 句子级 (保持完整性)
│   ├── 语义分块 (NAACL 2025: 不总是更好!)
│   ├── Late Chunking (全局上下文保留)
│   ├── Contextual Retrieval (LLM 增强上下文)
│   ├── 父子文档切分 (小块检索，大块返回)
│   ├── PIC (命题级分块)
│   └── RAPTOR (递归抽象树状检索, ICLR 2024)
├── 关键参数
│   ├── chunk_size: 256~512 tokens 最佳
│   ├── overlap: 2025 研究显示收益极小
│   └── Context Cliff: 不超过模型上限 80%
├── Embedding 模型
│   ├── API: OpenAI / Gemini / Cohere / Voyage
│   ├── 开源: BGE-M3 / Jina v5 / Qwen3-Embedding
│   └── Matryoshka: 灵活维度裁剪
└── 选型决策
    ├── MVP → text-embedding-3-small
    ├── 生产 → text-embedding-3-large / BGE-M3
    └── 自建 → BGE-M3 / GTE-Qwen2
```

---

[← 上一篇 · RAG 检索增强生成流程](Day01-RAG核心架构与演进路线.md) · [本单元目录](../../CATALOG.md#unit-23) · [下一篇 · 向量数据库与混合检索 →](Day03-向量数据库选型与混合检索.md)
