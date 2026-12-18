# RAG 检索增强生成流程

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [23 RAG 检索与评估](../../CATALOG.md#unit-23) · 第 01 课

> **学习目标**　把一次问答拆成索引、检索和生成三个阶段。

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 为什么需要 RAG？—— LLM 的两大致命问题](#s01)
- [02 · RAG 核心思想：先搜索，再生成](#s02)
- [03 · RAG 三阶段 Pipeline：索引 → 检索 → 生成](#s03)
- [04 · RAG 演进路线：Naive → Advanced → Modular](#s04)
- [05 · RAG vs Fine-tuning 对比](#s05)
- [06 · RAG 核心挑战](#s06)
- [07 · 2025-2026 RAG 技术全景](#s07)
- [08 · 完整代码示例：OpenAI + ChromaDB 最小 RAG](#s08)
- [09 · 知识地图总结](#s09)

</details>

<a id="s01"></a>

## 01 · 为什么需要 RAG？—— LLM 的两大致命问题

### 幻觉 (Hallucination)

LLM 会**一本正经地胡说八道**，生成看似合理但完全错误的内容：

```
用户: "请介绍张三教授在2024年发表的论文"
LLM:  "张三教授在2024年发表了《深度学习在量子计算中的应用》..."
       ↑ 完全捏造，论文不存在，但读起来很像真的
```

> **根本原因**: LLM 是概率模型，它学到的是"什么词大概率跟在什么词后面"，
> 而不是"什么是事实"。它没有知识验证机制。

### 知识截断 (Knowledge Cutoff)

```
GPT-4o 训练数据截止: 2024年初
用户问: "2025年6月最新的AI政策是什么？"
LLM:    "抱歉，我的训练数据截止到..."  ← 无法回答
```

| 问题         | 表现                     | 影响                       |
|------------|------------------------|--------------------------|
| 幻觉         | 生成虚假但流畅的内容             | 法律/医疗场景致命               |
| 知识截断       | 无法回答训练数据之后的问题          | 企业私有知识完全无法覆盖            |
| 缺乏私有数据     | 不了解特定产品的文档        | 企业级应用受限                  |

---

<a id="s02"></a>

## 02 · RAG 核心思想：先搜索，再生成

> **RAG = 开卷考试**
> 闭卷考试 → 纯 LLM，靠记忆回答（容易记错）
> 开卷考试 → RAG，先翻书找答案，再组织语言回答（有据可依）

```
传统 LLM:
  用户问题 ──→ [ LLM 大脑 ] ──→ 回答（可能幻觉）

RAG:
  用户问题 ──→ [ 检索知识库 ] ──→ 找到相关文档片段
                                      │
                                      ▼
              [ LLM + 检索到的上下文 ] ──→ 有据可依的回答
```

### RAG 论文起源

> **RAG 概念首次提出**: Meta (Facebook AI Research), 2020
> 论文: "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"
> 作者: Patrick Lewis et al.
> 核心贡献: 将检索模块与生成模块端到端结合训练

原始论文中，RAG 有两种变体：
- **RAG-Sequence**: 对整个序列使用同一组检索文档
- **RAG-Token**: 对每个 token 生成时都可以参考不同的检索文档

现代 RAG 工程实践中，我们通常使用更灵活的 pipeline 架构，而非端到端训练。

---

<a id="s03"></a>

## 03 · RAG 三阶段 Pipeline：索引 → 检索 → 生成

```
┌─────────────────────────────────────────────────────────────────┐
│                    RAG 三阶段 Pipeline                          │
│                                                                 │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐        │
│  │  Phase 1     │   │  Phase 2     │   │  Phase 3     │        │
│  │  Indexing    │──→│  Retrieval   │──→│  Generation  │        │
│  │  离线索引     │   │  在线检索     │   │  增强生成     │        │
│  └──────────────┘   └──────────────┘   └──────────────┘        │
│                                                                 │
│  文档 → 分块 →       查询 → 向量化 →    Prompt + 上下文 →       │
│  Embedding →         相似度搜索 →       LLM 生成回答            │
│  存入向量库           Top-K 召回                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Phase 1: Indexing（离线索引阶段）

这是 **离线预处理** 阶段，把文档转换为可被检索的格式。

```
原始文档                    处理流程
┌──────────┐
│ PDF      │    ┌────────┐    ┌────────┐    ┌────────────┐    ┌──────────┐
│ Word     │──→ │ 文档   │──→ │ 文本   │──→ │ Embedding  │──→ │ 向量     │
│ HTML     │    │ 加载   │    │ 分块   │    │ 向量化     │    │ 数据库   │
│ Markdown │    └────────┘    └────────┘    └────────────┘    └──────────┘
│ TXT      │    Loader        Chunking      text→vector       Store
└──────────┘
```

**Step 1 - 文档加载 (Document Loading)**

```python
# 不同格式文档的加载方式
from langchain_community.document_loaders import (
    PyPDFLoader,          # PDF
    TextLoader,           # 纯文本
    UnstructuredWordDocumentLoader,  # Word
    CSVLoader,            # CSV
)

# 加载 PDF
loader = PyPDFLoader("company_report.pdf")
documents = loader.load()
# 每个 document 包含: page_content(文本) + metadata(页码/来源等)
```

**Step 2 - 文本分块 (Text Chunking)**

> 为什么要分块？
> - LLM 上下文窗口有限（即使 128K，也不能把整本书扔进去）
> - 检索精度：小块更容易精确匹配用户问题
> - 经验值：每块 256~512 tokens 效果最佳

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,       # 每块最大字符数
    chunk_overlap=50,     # 相邻块重叠字符数（保持上下文连贯）
    separators=["\n\n", "\n", "。", "！", "？", " "]
)
chunks = splitter.split_documents(documents)
```

**Step 3 - Embedding 向量化**

```python
from openai import OpenAI
client = OpenAI()

# 将文本转换为高维向量
response = client.embeddings.create(
    input="RAG 是检索增强生成技术",
    model="text-embedding-3-small"   # 1536 维向量
)
vector = response.data[0].embedding  # [0.0023, -0.0142, ..., 0.0071]
# 语义相近的文本 → 向量空间中距离相近
```

**Step 4 - 向量存储 (Vector Store)**

```python
import chromadb

client = chromadb.PersistentClient(path="./chroma_db")
collection = client.create_collection("my_docs")

# 批量存入
collection.add(
    documents=[chunk.page_content for chunk in chunks],
    ids=[f"chunk_{i}" for i in range(len(chunks))],
    metadatas=[chunk.metadata for chunk in chunks]
)
```

### Phase 2: Retrieval（在线检索阶段）

用户提问时，实时从向量库中找到最相关的文档片段。

```
用户查询: "示例项目2024年营收是多少？"
    │
    ▼
┌─────────────┐     ┌──────────────────┐     ┌─────────────┐
│ Query       │     │ 向量数据库        │     │ Top-K       │
│ Embedding   │────→│ 相似度搜索       │────→│ 最相关的     │
│ 查询向量化   │     │ Cosine Sim       │     │ K 个文档块   │
└─────────────┘     └──────────────────┘     └─────────────┘
```

**余弦相似度公式 (Cosine Similarity)**

```
                    A · B           Σ(Ai × Bi)
cos(θ) = ─────────────────── = ─────────────────────
              ||A|| × ||B||     √Σ(Ai²) × √Σ(Bi²)

取值范围: [-1, 1]
  1  → 语义完全相同
  0  → 语义无关
 -1  → 语义完全相反
```

```python
# 检索示例
results = collection.query(
    query_texts=["示例项目2024年营收是多少？"],
    n_results=5  # 返回最相关的 5 个片段
)

for doc, score in zip(results["documents"][0], results["distances"][0]):
    print(f"相似度: {1 - score:.4f}")
    print(f"内容: {doc[:100]}...")
    print("---")
```

### Phase 3: Generation（增强生成阶段）

将检索到的文档片段注入 Prompt，让 LLM 基于事实回答。

```python
# Prompt 模板构建
def build_rag_prompt(query: str, retrieved_docs: list[str]) -> str:
    context = "\n\n---\n\n".join(retrieved_docs)
    return f"""你是一个专业助手。请根据以下参考资料回答用户问题。
如果参考资料中没有相关信息，请明确说明"根据现有资料无法回答"。

## 参考资料
{context}

## 用户问题
{query}

## 回答要求
- 只基于参考资料回答，不要编造信息
- 引用具体数据时标注来源
- 如果信息不足，诚实说明
"""

prompt = build_rag_prompt(
    query="示例项目2024年营收是多少？",
    retrieved_docs=results["documents"][0]
)

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": prompt}]
)
print(response.choices[0].message.content)
```

---

<a id="s04"></a>

## 04 · RAG 演进路线：Naive → Advanced → Modular

> **时间线 (2020-2026)**
> 2020: Meta 提出 RAG 概念
> 2023: Naive RAG 广泛应用，暴露诸多问题
> 2024: Advanced RAG 成为主流，Pre/Post-Retrieval 优化
> 2025: Modular RAG 兴起，Agent 化趋势明显
> 2026: Agentic RAG + GraphRAG 成为前沿方向

### Naive RAG（朴素 RAG）

最简单的"索引→检索→生成"流水线，也是大多数教程的起点。

```
Query → Embedding → Vector Search → Top-K docs → LLM → Answer
```

**Naive RAG 的典型问题**:

| 问题类别     | 具体表现                             | 示例                             |
|----------|----------------------------------|--------------------------------|
| 检索质量低    | 语义相近但答案无关的文档被召回                  | 搜"苹果品牌营收"返回"苹果种植技术"           |
| 粒度不匹配    | 分块太大或太小，关键信息被截断或淹没               | 答案刚好在两个 chunk 的交界处             |
| 信息散落     | 回答需要的信息分布在多个文档中                  | 多份季度报表中的数据需要汇总                 |
| 冗余/矛盾    | 检索到的多个文档互相矛盾                     | 不同版本的规则文档                      |
| Prompt 粗糙 | 简单拼接上下文，没有指引 LLM 如何使用            | LLM 忽略检索内容，自由发挥               |

### Advanced RAG（进阶 RAG）

在 Naive RAG 基础上，在检索 **前** 和 **后** 增加优化环节。

```
┌─────────────────────────────────────────────────────────────┐
│                   Advanced RAG Pipeline                      │
│                                                              │
│  ┌──────────────┐                                            │
│  │ Pre-Retrieval │  查询改写 / 查询扩展 / HyDE               │
│  │ 检索前优化     │  意图识别 / 查询路由                       │
│  └──────┬───────┘                                            │
│         ▼                                                    │
│  ┌──────────────┐                                            │
│  │  Retrieval   │  混合检索 (向量 + 关键词)                   │
│  │  检索         │  多路召回 / 元数据过滤                      │
│  └──────┬───────┘                                            │
│         ▼                                                    │
│  ┌───────────────┐                                           │
│  │ Post-Retrieval │  Reranking 重排序                        │
│  │ 检索后优化      │  上下文压缩 / 去重 / 过滤                │
│  └──────┬────────┘                                           │
│         ▼                                                    │
│  ┌──────────────┐                                            │
│  │  Generation  │  优化 Prompt / 引用溯源                     │
│  │  生成         │  Faithfulness 检查                         │
│  └──────────────┘                                            │
└─────────────────────────────────────────────────────────────┘
```

**关键优化技术一览**:

| 阶段           | 技术               | 作用                                  |
|--------------|------------------|-------------------------------------|
| Pre-Retrieval  | Query Rewriting  | 改写模糊查询，提高检索命中率                      |
| Pre-Retrieval  | HyDE             | 先让 LLM 生成假设文档，用假设文档去检索              |
| Pre-Retrieval  | Query Routing    | 根据问题类型路由到不同检索源                      |
| Retrieval      | Hybrid Search    | 向量检索 + BM25 关键词检索互补                  |
| Post-Retrieval | Reranking        | 用 Cross-Encoder 对检索结果精排               |
| Post-Retrieval | Compression      | 压缩上下文，去除冗余信息                        |
| Generation     | Citation         | 生成时标注信息来源                           |

### Modular RAG（模块化 RAG）

2025 年的趋势：将 RAG 视为由可编排模块组成的系统。

```
┌─────────────────────────────────────────────────────┐
│              Modular RAG Architecture                │
│                                                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐           │
│  │  Router  │  │  Judger  │  │ Planner  │  控制层    │
│  │  路由器   │  │  判断器   │  │ 规划器   │           │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘           │
│       │              │              │                 │
│       ▼              ▼              ▼                 │
│  ┌─────────────────────────────────────────┐         │
│  │          编排层 (Orchestration)           │         │
│  │  决定模块调用顺序、是否需要重试/迭代         │         │
│  └─────────────────────────────────────────┘         │
│       │         │         │          │               │
│       ▼         ▼         ▼          ▼               │
│  ┌───────┐ ┌───────┐ ┌────────┐ ┌────────┐          │
│  │Retriev│ │Rerank │ │Summariz│ │ Verify │ 功能模块  │
│  │检索    │ │重排序  │ │摘要     │ │ 验证   │          │
│  └───────┘ └───────┘ └────────┘ └────────┘          │
└─────────────────────────────────────────────────────┘
```

**关键角色**:
- **Router（路由器）**: 判断问题是否需要检索、应检索哪个知识库
- **Judger（判断器）**: 评估检索结果质量，决定是否需要重新检索
- **Planner（规划器）**: 复杂问题拆解为子问题，规划执行步骤

---

<a id="s05"></a>

## 05 · RAG vs Fine-tuning 对比

| 维度             | RAG                      | Fine-tuning              |
|----------------|--------------------------|--------------------------|
| 知识更新         | 实时更新（修改知识库即可）   | 需要重新训练（耗时耗钱）     |
| 数据需求         | 无需训练数据，直接使用原始文档 | 需要高质量标注数据           |
| 可追溯性         | 可引用原始来源              | 知识融入参数，无法溯源       |
| 幻觉控制         | 有效降低（有事实依据）       | 可能引入新的幻觉             |
| 成本             | 检索基础设施 + API 调用     | GPU 训练 + 持续维护         |
| 适用场景         | 知识密集型 QA、企业知识库    | 风格/格式定制、特定领域语言   |
| 实施周期         | 数天到数周                  | 数周到数月                  |

**决策树**:

```
需要最新/私有知识？ ──── Yes ──→ RAG
        │
       No
        │
需要定制输出风格？ ──── Yes ──→ Fine-tuning
        │
       No
        │
两者都需要？ ──────── Yes ──→ RAG + Fine-tuning (最佳实践)
        │
       No ──→ 直接用基础模型 + Prompt Engineering
```

---

<a id="s06"></a>

## 06 · RAG 核心挑战

### 语义鸿沟 (Semantic Gap)

```
用户查询: "这个系统怎么用？"        (口语化、模糊)
文档内容: "本系统操作流程如下..."    (正式、专业)

向量相似度可能不高 → 检索失败
解决: 查询改写、HyDE、同义词扩展
```

### 粒度不匹配 (Granularity Mismatch)

```
用户需要: 一个精确的数字 (比如 "2024年Q3营收")
检索返回: 包含该数字的 500 字段落
LLM 可能忽略关键数字，回答不精准

解决: 细粒度分块 + Metadata 标注 + 多级索引
```

### 信息散落 (Information Scattering)

```
用户问: "总结示例项目2024年的战略方向"
答案分布在: 年报第3章 + CEO 演讲稿 + 董事会会议纪要 + ...

单次 Top-K 检索无法覆盖所有相关信息
解决: 多轮检索、Graph RAG、Map-Reduce 策略
```

### 上下文窗口限制与 "Lost in the Middle" 效果

> **Lost in the Middle** (Liu et al., 2023):
> LLM 更关注上下文的 **开头** 和 **结尾**，中间部分的信息容易被忽略。

```
┌─────────────────────────────────────────────────┐
│              LLM 注意力分布                      │
│                                                  │
│  注意力                                          │
│  高 ██                                     ██   │
│     ██                                     ██   │
│     ██ ▓▓                               ▓▓ ██  │
│     ██ ▓▓ ░░                         ░░ ▓▓ ██  │
│  低 ██ ▓▓ ░░ ░░ ░░ ░░ ░░ ░░ ░░ ░░ ░░ ▓▓ ██  │
│     ──────────────────────────────────────────   │
│     开头    ←──── 中间（容易丢失） ────→   结尾  │
└─────────────────────────────────────────────────┘
```

**应对策略**: 将最相关的文档放在上下文的开头和结尾，或使用上下文压缩减少总长度。

---

<a id="s07"></a>

## 07 · 2025-2026 RAG 技术全景

| 技术方向           | 核心思想                                | 代表工作/工具             |
|----------------|-------------------------------------|---------------------|
| Hybrid RAG     | 向量检索 + 关键词检索 + 知识图谱融合              | Weaviate, Qdrant     |
| GraphRAG       | 构建知识图谱，利用实体关系增强检索                   | Microsoft GraphRAG   |
| Agentic RAG    | LLM Agent 自主决定何时检索、检索什么              | LangGraph, CrewAI    |
| Self-RAG       | LLM 自我评估是否需要检索、检索结果是否有用             | Self-RAG 论文 (2023)  |
| CRAG           | 检索结果质量评估 + 网络搜索兜底                    | Corrective RAG       |
| Multimodal RAG | 支持图片/表格/音频等多模态文档的检索与生成              | GPT-4o + 多模态嵌入     |
| Long-Context   | 超长上下文窗口 (1M+ tokens) 与 RAG 结合        | Gemini 2.5 Pro       |

---

<a id="s08"></a>

## 08 · 完整代码示例：OpenAI + ChromaDB 最小 RAG

```python
"""
最小可运行的 RAG 系统
依赖: pip install openai chromadb
"""
import chromadb
from openai import OpenAI

# ============ 配置 ============
OPENAI_API_KEY = "sk-..."
EMBEDDING_MODEL = "text-embedding-3-small"
CHAT_MODEL = "gpt-4o-mini"

client = OpenAI(api_key=OPENAI_API_KEY)
chroma = chromadb.PersistentClient(path="./rag_demo_db")

# ============ Phase 1: 索引 ============
documents = [
    "RAG（检索增强生成）由 Meta 在 2020 年提出，将检索与生成结合。",
    "向量数据库通过 ANN 算法实现高效的相似性搜索，常用的有 HNSW。",
    "文本分块策略包括固定大小分块、语义分块和递归分块等方法。",
    "Embedding 模型将文本映射到高维向量空间，语义相近的文本距离近。",
    "混合检索结合了向量检索和关键词检索（如 BM25）的优势。",
    "Reranking 使用 Cross-Encoder 对初步检索结果进行精排序。",
    "LangChain 和 LlamaIndex 是两个流行的 RAG 开发框架。",
]

def get_embeddings(texts: list[str]) -> list[list[float]]:
    """批量获取文本向量"""
    response = client.embeddings.create(input=texts, model=EMBEDDING_MODEL)
    return [item.embedding for item in response.data]

# 创建集合并索引文档
collection = chroma.get_or_create_collection(
    name="rag_knowledge_base",
    metadata={"hnsw:space": "cosine"}
)

embeddings = get_embeddings(documents)
collection.upsert(
    ids=[f"doc_{i}" for i in range(len(documents))],
    documents=documents,
    embeddings=embeddings,
)
print(f"已索引 {len(documents)} 个文档片段")

# ============ Phase 2: 检索 ============
def retrieve(query: str, top_k: int = 3) -> list[str]:
    """检索最相关的文档片段"""
    query_embedding = get_embeddings([query])[0]
    results = collection.query(
        query_embeddings=[query_embedding],
        n_results=top_k,
    )
    return results["documents"][0]

# ============ Phase 3: 生成 ============
def generate(query: str, context_docs: list[str]) -> str:
    """基于检索到的上下文生成回答"""
    context = "\n".join(f"[{i+1}] {doc}" for i, doc in enumerate(context_docs))
    prompt = f"""根据以下参考资料回答问题。如果资料不足请说明。

参考资料:
{context}

问题: {query}
"""
    response = client.chat.completions.create(
        model=CHAT_MODEL,
        messages=[{"role": "user", "content": prompt}],
        temperature=0.3,
    )
    return response.choices[0].message.content

# ============ 运行 RAG ============
def rag_query(question: str) -> str:
    """完整的 RAG 查询流程"""
    print(f"\n问题: {question}")
    docs = retrieve(question, top_k=3)
    print(f"检索到 {len(docs)} 个相关文档:")
    for i, doc in enumerate(docs):
        print(f"  [{i+1}] {doc[:60]}...")
    answer = generate(question, docs)
    print(f"\n回答: {answer}")
    return answer

# 测试
if __name__ == "__main__":
    rag_query("RAG 是什么？它的核心原理是什么？")
    rag_query("什么是混合检索？有什么优势？")
    rag_query("有哪些常用的 RAG 开发框架？")
```

---

<a id="s09"></a>

## 09 · 知识地图总结

```
RAG 核心架构
├── 为什么需要 RAG
│   ├── 幻觉问题
│   ├── 知识截断
│   └── 私有数据不可及
├── 三阶段 Pipeline
│   ├── Indexing: 加载 → 分块 → Embedding → 存储
│   ├── Retrieval: 查询向量化 → 相似度搜索 → Top-K
│   └── Generation: Prompt 构建 → LLM 生成 → 回答
├── 演进路线
│   ├── Naive RAG (基础流水线)
│   ├── Advanced RAG (Pre/Post-Retrieval 优化)
│   └── Modular RAG (Router/Judger/Planner 编排)
├── RAG vs Fine-tuning
│   ├── 知识更新 → RAG 胜
│   ├── 风格定制 → Fine-tuning 胜
│   └── 最佳实践 → 两者结合
├── 核心挑战
│   ├── 语义鸿沟
│   ├── 粒度不匹配
│   ├── 信息散落
│   └── Lost in the Middle
└── 2025-2026 前沿
    ├── Hybrid RAG / GraphRAG
    ├── Agentic RAG / Self-RAG
    └── Multimodal RAG
```

---

[← 学习路线](../../README.md) · [本单元目录](../../CATALOG.md#unit-23) · [下一篇 · 文本分块与嵌入模型选型 →](Day02-文本分块与Embedding模型选型.md)
