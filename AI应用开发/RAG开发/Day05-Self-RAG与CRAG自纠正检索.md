# Self-RAG 与 CRAG 检索纠错

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [23 RAG 检索与评估](../../CATALOG.md#unit-23) · 第 05 课

> **学习目标**　怎样判断检索结果不足并触发补充查询？

<details>
<summary>本篇目录 · 8 节</summary>

- [01 · 问题的提出 —— 当检索失败时](#s01)
- [02 · Self-RAG (ICLR 2024)](#s02)
- [03 · CRAG (Corrective RAG)](#s03)
- [04 · Adaptive RAG](#s04)
- [05 · 三种方法对比](#s05)
- [06 · LangGraph 实现 CRAG 流程](#s06)
- [07 · 2025-2026 前沿趋势](#s07)
- [08 · 知识地图总结](#s08)

</details>

<a id="s01"></a>

## 01 · 问题的提出 —— 当检索失败时

标准 RAG 的致命假设：**检索到的文档总是相关的**。然而现实中：

```
场景 1: 检索到无关文档
  用户问: "量子计算的最新进展"
  检索到: "量子力学的基本原理..."  ← 相关但不回答问题
  LLM输出: 基于过时/无关内容编造答案 ← 幻觉！

场景 2: 文档库中根本没有答案
  用户问: "2025年7月最新政策变化"
  检索到: 任何分数最高的文档      ← 都不相关
  LLM输出: 强行从无关文档中提取信息 ← 更危险的幻觉！

场景 3: 检索到部分相关文档
  用户问: "对比A方案和B方案的优劣"
  检索到: 只有A方案的资料          ← 不完整
  LLM输出: 只讨论A，忽略B          ← 片面回答
```

> **核心问题**: 标准 RAG 缺乏「自我评估」机制，无论检索质量如何，都盲目地使用检索结果生成回答。

---

<a id="s02"></a>

## 02 · Self-RAG (ICLR 2024)

### 核心思想

Self-RAG 的创新在于让 LLM 学会生成**反思标记 (Reflection Tokens)**，在生成过程中自我评估：

```
标准 RAG:      Query → 检索 → 生成(总是用检索结果)
Self-RAG:      Query → [需要检索吗?] → [检索结果相关吗?]
                     → [生成内容有依据吗?] → [回答有用吗?]
```

### 四种反思标记

| 反思标记 | 触发时机 | 判断内容 | 取值 |
|---------|---------|---------|------|
| `[Retrieve]` | 生成前/生成中 | 是否需要检索 | Yes / No / Continue |
| `[IsRelevant]` | 检索后 | 检索的文档是否与问题相关 | Relevant / Irrelevant |
| `[IsSupportive]` | 生成后 | 生成的内容是否有检索文档支撑 | Fully / Partially / No |
| `[IsUseful]` | 最终输出前 | 整体回答是否对用户有用 | 5 / 4 / 3 / 2 / 1 |

### Self-RAG 完整流程

```
用户查询: "Transformer的自注意力机制如何工作？"
│
▼
┌─────────────────────────────┐
│ 步骤1: 判断是否需要检索       │
│ LLM生成 [Retrieve] = Yes    │
│ (知识性问题，需要外部资料)    │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│ 步骤2: 执行检索              │
│ 从知识库中检索 Top-K 文档     │
│ Doc1: "自注意力通过Q,K,V..."  │
│ Doc2: "Transformer架构..."   │
│ Doc3: "CNN的卷积操作..."     │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│ 步骤3: 逐文档评估相关性       │
│ Doc1 → [IsRelevant]=Relevant │
│ Doc2 → [IsRelevant]=Relevant │
│ Doc3 → [IsRelevant]=Irrelevant ← 过滤掉 │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│ 步骤4: 基于相关文档生成回答    │
│ 使用 Doc1 + Doc2 生成答案     │
│ 同时评估 [IsSupportive]       │
│ = Fully Supported            │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│ 步骤5: 评估回答整体有用性     │
│ [IsUseful] = 5               │
│ → 输出最终答案               │
└─────────────────────────────┘
```

### 简化版 Self-RAG 实现

```python
"""简化版 Self-RAG: 用 LLM 模拟反思标记"""

from openai import OpenAI

client = OpenAI()

def self_rag_query(query: str, retriever, top_k: int = 5) -> str:
    """Self-RAG 查询流程"""

    # ---- 步骤1: 判断是否需要检索 ----
    need_retrieval = judge_need_retrieval(query)
    if not need_retrieval:
        return direct_llm_answer(query)

    # ---- 步骤2: 检索文档 ----
    docs = retriever.search(query, top_k=top_k)

    # ---- 步骤3: 评估每个文档的相关性 ----
    relevant_docs = []
    for doc in docs:
        if judge_relevance(query, doc["text"]):
            relevant_docs.append(doc)

    if not relevant_docs:
        # 所有文档都不相关，回退到无检索生成
        return direct_llm_answer(query, note="知识库中未找到相关资料")

    # ---- 步骤4: 基于相关文档生成回答 ----
    answer = generate_with_context(query, relevant_docs)

    # ---- 步骤5: 评估回答是否有依据 ----
    support_level = judge_support(answer, relevant_docs)
    if support_level == "No Support":
        # 生成的回答没有依据，重新生成
        answer = generate_with_context(query, relevant_docs, strict=True)

    return answer


def judge_need_retrieval(query: str) -> bool:
    """判断是否需要检索 — LLM判断问题是否需要外部知识"""
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "system", "content":
            "判断问题是否需要检索外部知识库。闲聊/计算不需要，事实性问题需要。只回答Yes或No。"},
            {"role": "user", "content": query}],
        temperature=0.0)
    return "yes" in response.choices[0].message.content.lower()

def judge_relevance(query: str, doc_text: str) -> bool:
    """判断文档是否与查询相关 — 只回答 Relevant/Irrelevant"""
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "system", "content":
            "判断文档是否与问题相关。只回答 Relevant 或 Irrelevant。"},
            {"role": "user", "content": f"问题: {query}\n文档: {doc_text[:500]}"}],
        temperature=0.0)
    return "relevant" in response.choices[0].message.content.lower()

def judge_support(answer: str, docs: list) -> str:
    """判断回答是否有文档支撑 — Fully/Partially/No Support"""
    context = "\n".join([d["text"][:300] for d in docs])
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "system", "content":
            "判断回答是否被参考文档支撑。回答: Fully Supported / Partially Supported / No Support"},
            {"role": "user", "content": f"参考文档:\n{context}\n\n回答:\n{answer}"}],
        temperature=0.0)
    return response.choices[0].message.content

def direct_llm_answer(query: str, note: str = "") -> str:
    """直接由 LLM 回答，不使用检索"""
    prefix = f"注意: {note}\n" if note else ""
    resp = client.chat.completions.create(model="gpt-4o-mini",
        messages=[{"role": "system", "content": f"{prefix}请回答以下问题。"},
                  {"role": "user", "content": query}])
    return resp.choices[0].message.content

def generate_with_context(query: str, docs: list, strict: bool = False) -> str:
    """基于检索文档生成回答"""
    context = "\n\n".join([d["text"] for d in docs])
    s = "严格只使用参考资料中的信息。" if strict else ""
    resp = client.chat.completions.create(model="gpt-4o-mini",
        messages=[{"role": "system", "content": f"根据参考资料回答问题。{s}\n\n{context}"},
                  {"role": "user", "content": query}])
    return resp.choices[0].message.content
```

---

<a id="s03"></a>

## 03 · CRAG (Corrective RAG)

### 核心思想

CRAG 的核心是对检索质量进行**三分类判断**，然后采取不同的纠正策略：

```
用户查询 → 向量检索 Top-K → 检索质量评估
                               │
               ┌───────────────┼───────────────┐
               ▼               ▼               ▼
           Correct         Ambiguous        Incorrect
           (相关)          (不确定)          (不相关)
               │               │               │
           知识精炼        知识精炼+Web      Web搜索回退
               └───────────────┼───────────────┘
                               ▼
                         LLM 生成回答
```

### 三种策略详解

| 判断结果 | 条件 | 处理策略 |
|---------|------|---------|
| **Correct** | 至少一个文档高度相关 (置信度>0.7) | 对文档做知识精炼，提取关键句，过滤无关信息 |
| **Incorrect** | 所有文档都不相关 (置信度<0.3) | 丢弃检索结果，转向 Web 搜索获取信息 |
| **Ambiguous** | 部分相关 (0.3≤置信度≤0.7) | 结合知识精炼的文档 + Web 搜索补充信息 |

### 知识精炼 (Knowledge Refinement)

> 对检索到的文档进行精炼：针对查询过滤无关句子，只保留与问题直接相关的关键信息。
> 例如查询"Python在机器学习中的应用"时，从一段混合了历史/Web开发/ML内容的文档中，
> 只提取"Python在ML领域应用广泛，TensorFlow和PyTorch是主要框架"。

### CRAG 完整实现

```python
"""CRAG (Corrective RAG) 完整实现"""

from openai import OpenAI
import requests
import os

client = OpenAI()

class CRAGPipeline:
    def __init__(self, retriever, reranker=None):
        self.retriever = retriever
        self.reranker = reranker
        self.confidence_high = 0.7
        self.confidence_low = 0.3

    def query(self, user_query: str) -> dict:
        """CRAG 完整查询流程"""

        # 步骤1: 初始检索
        docs = self.retriever.search(user_query, top_k=10)

        # 步骤2: 评估检索质量
        eval_result = self._evaluate_retrieval(user_query, docs)
        action = eval_result["action"]
        scores = eval_result["scores"]

        # 步骤3: 根据评估结果采取不同策略
        if action == "correct":
            refined_context = self._knowledge_refinement(user_query, docs, scores)
            context = refined_context

        elif action == "incorrect":
            web_results = self._web_search_fallback(user_query)
            context = web_results

        else:  # ambiguous
            refined_context = self._knowledge_refinement(user_query, docs, scores)
            web_results = self._web_search_fallback(user_query)
            context = refined_context + "\n\n[Web补充]\n" + web_results

        # 步骤4: 生成最终回答
        answer = self._generate(user_query, context)

        return {
            "answer": answer,
            "action": action,
            "num_docs_used": len(docs),
        }

    def _evaluate_retrieval(self, query: str, docs: list) -> dict:
        """评估检索质量，返回每个文档的相关性分数"""
        scores = []
        for doc in docs:
            score = self._relevance_score(query, doc["text"])
            scores.append(score)

        max_score = max(scores) if scores else 0

        if max_score >= self.confidence_high:
            action = "correct"
        elif max_score <= self.confidence_low:
            action = "incorrect"
        else:
            action = "ambiguous"

        return {"action": action, "scores": scores}

    def _relevance_score(self, query: str, doc_text: str) -> float:
        """用 LLM 评估文档与查询的相关性分数 (0-1)"""
        resp = client.chat.completions.create(model="gpt-4o-mini",
            messages=[{"role": "system", "content":
                "评估文档与查询的相关性，返回0到1之间的分数。只返回数字。"},
                {"role": "user", "content": f"查询: {query}\n文档: {doc_text[:500]}"}],
            temperature=0.0)
        try: return float(resp.choices[0].message.content.strip())
        except ValueError: return 0.5

    def _knowledge_refinement(self, query: str, docs: list, scores: list) -> str:
        """知识精炼：只保留相关文档中与查询匹配的关键信息"""
        relevant = [d for d, s in zip(docs, scores) if s > 0.4]
        combined = "\n".join([d["text"] for d in relevant])
        resp = client.chat.completions.create(model="gpt-4o-mini",
            messages=[{"role": "system", "content":
                "提取与查询最相关的关键信息，去掉冗余内容。"},
                {"role": "user", "content": f"查询: {query}\n\n文档:\n{combined[:2000]}"}])
        return resp.choices[0].message.content

    def _web_search_fallback(self, query: str) -> list:
        """Web 搜索兜底: 当内部知识库无法回答时，搜索互联网"""
        try:
            from tavily import TavilyClient
            tavily = TavilyClient(api_key=os.getenv("TAVILY_API_KEY"))
            results = tavily.search(query, max_results=3, search_depth="advanced")
            return [{"text": r["content"], "source": r["url"]} for r in results["results"]]
        except ImportError:
            # Tavily 未安装时的降级方案
            print("Warning: tavily-python 未安装, 使用 LLM 模拟搜索")
            resp = self.client.chat.completions.create(
                model="gpt-4o-mini",
                messages=[{"role": "user", "content": f"搜索: {query}\n请提供相关信息。"}]
            )
            return [{"text": resp.choices[0].message.content, "source": "llm_fallback"}]

    def _generate(self, query: str, context: str) -> str:
        """基于上下文生成最终回答"""
        resp = client.chat.completions.create(model="gpt-4o-mini",
            messages=[{"role": "system", "content": f"参考资料:\n{context}"},
                {"role": "user", "content": query}])
        return resp.choices[0].message.content
```

> **生产建议**: Tavily 是 LangChain/LangGraph 官方推荐的搜索 API，
> 专为 AI Agent 设计。替代方案: Bing Search API, SerpAPI, Brave Search API。
> `pip install tavily-python` 安装，免费额度足够开发测试。

---

<a id="s04"></a>

## 04 · Adaptive RAG

### 核心思想 —— 查询复杂度路由

```
用户查询 → 复杂度分类器
              │
    ┌─────────┼──────────┐
    ▼         ▼          ▼
 简单查询   中等查询    复杂查询
 直接LLM   标准RAG     迭代式RAG
 "你好"    "Transformer  "对比3种注意力
            是什么？"     机制复杂度"
```

### 实现代码

```python
"""Adaptive RAG: 根据查询复杂度自适应选择策略"""

class AdaptiveRAG:
    def __init__(self, retriever, reranker=None):
        self.retriever = retriever
        self.reranker = reranker

    def classify_complexity(self, query: str) -> str:
        """分类查询复杂度: simple / medium / complex"""
        resp = client.chat.completions.create(model="gpt-4o-mini",
            messages=[{"role": "system", "content":
                "将查询分类为: simple(闲聊/常识) / medium(单一事实) / complex(多步推理)。只返回分类。"},
                {"role": "user", "content": query}],
            temperature=0.0)
        return resp.choices[0].message.content.strip().lower()

    def query(self, user_query: str) -> dict:
        complexity = self.classify_complexity(user_query)

        if complexity == "simple":
            answer = direct_llm_answer(user_query)
            strategy = "direct_llm"

        elif complexity == "medium":
            docs = self.retriever.search(user_query, top_k=5)
            answer = generate_with_context(user_query, docs)
            strategy = "standard_rag"

        else:  # complex
            answer = self._iterative_rag(user_query)
            strategy = "iterative_rag"

        return {"answer": answer, "complexity": complexity, "strategy": strategy}

    def _iterative_rag(self, query: str, max_rounds: int = 3) -> str:
        """迭代式 RAG: 多轮检索+推理"""
        accumulated_context = []
        current_query = query

        for round_num in range(max_rounds):
            # 检索
            docs = self.retriever.search(current_query, top_k=5)
            accumulated_context.extend(docs)

            # 判断信息是否充分
            partial_answer = generate_with_context(query, accumulated_context)
            is_sufficient = self._check_sufficiency(query, partial_answer)

            if is_sufficient:
                return partial_answer

            # 信息不足，生成后续查询
            current_query = self._generate_followup(query, partial_answer)

        return partial_answer  # 达到最大轮次，返回当前结果
```

---

<a id="s05"></a>

## 05 · 三种方法对比

| 维度 | Self-RAG | CRAG | Adaptive RAG |
|------|---------|------|-------------|
| 核心机制 | 反思标记自评估 | 三分类纠正策略 | 查询复杂度路由 |
| 检索决策 | 动态决定是否检索 | 总是先检索再评估 | 按复杂度路由 |
| 回退策略 | 无检索直接生成 | Web搜索回退 | 不同RAG策略 |
| 训练需求 | 需要专门训练模型 | 无需训练(用LLM判断) | 无需训练 |
| 实现难度 | 高 (需微调LLM) | 中等 | 低 |
| 延迟开销 | 中等 | 较高 (多次LLM判断) | 视复杂度而定 |
| 论文 | ICLR 2024 | arXiv 2024 | arXiv 2024 |

---

<a id="s06"></a>

## 06 · LangGraph 实现 CRAG 流程

```python
"""使用 LangGraph 实现 CRAG 状态机 (核心结构)"""
from langgraph.graph import StateGraph, END
from typing import TypedDict, Literal

class CRAGState(TypedDict):
    query: str; documents: list; action: str
    refined_context: str; web_context: str; final_answer: str

def retrieve(state):
    return {"documents": retriever.search(state["query"], top_k=10)}

def evaluate(state):
    scores = [relevance_score(state["query"], d["text"]) for d in state["documents"]]
    max_s = max(scores) if scores else 0
    action = "correct" if max_s >= 0.7 else ("incorrect" if max_s <= 0.3 else "ambiguous")
    return {"action": action}

def route_by_action(state) -> Literal["refine", "web_search", "both"]:
    return {"correct": "refine", "incorrect": "web_search", "ambiguous": "both"}[state["action"]]

# ---- 构建状态图 ----
workflow = StateGraph(CRAGState)
workflow.add_node("retrieve", retrieve)
workflow.add_node("evaluate", evaluate)
workflow.add_node("refine", knowledge_refine)     # 知识精炼节点
workflow.add_node("web_search", web_search_node)   # Web搜索节点
workflow.add_node("both", lambda s: {**knowledge_refine(s), **web_search_node(s)})
workflow.add_node("generate", generate_answer)

workflow.set_entry_point("retrieve")
workflow.add_edge("retrieve", "evaluate")
workflow.add_conditional_edges("evaluate", route_by_action)
for node in ["refine", "web_search", "both"]:
    workflow.add_edge(node, "generate")
workflow.add_edge("generate", END)

app = workflow.compile()
result = app.invoke({"query": "什么是量子纠缠？"})
```

---

<a id="s07"></a>

## 07 · 2025-2026 前沿趋势

| 方向 | 说明 | 代表工作 |
|------|------|---------|
| RL 优化检索 | 用强化学习训练何时检索、检索什么 | Search-R1, ReSearch |
| ReflectiveRAG | 多轮自反思，逐步精炼答案 | Reflexion, FLARE |
| 检索-推理联合训练 | 端到端训练检索器和推理器 | Self-RAG v2, ReST |
| 置信度校准 | 更准确地估计模型自身的不确定性 | Conformal RAG |

---

<a id="s08"></a>

## 08 · 知识地图总结

```
23.05 知识地图
│
├── 问题: 检索失败 → 幻觉
│   └── 需要自评估和纠正机制
│
├── Self-RAG
│   ├── 四种反思标记: Retrieve/IsRelevant/IsSupportive/IsUseful
│   ├── 需要微调 LLM
│   └── 适合: 有训练资源的场景
│
├── CRAG (Corrective RAG)
│   ├── 三分类: Correct → 精炼 / Incorrect → Web搜索 / Ambiguous → 两者结合
│   ├── 知识精炼: 过滤无关信息
│   └── 适合: 快速部署，灵活回退
│
├── Adaptive RAG
│   ├── 查询复杂度路由: 简单→LLM / 中等→RAG / 复杂→迭代RAG
│   └── 适合: 混合查询类型的场景
│
└── 实现工具
    ├── LangGraph: 状态机实现 CRAG 流程
    └── LLM-as-Judge: 低成本模拟反思标记
```

---

[← 上一篇 · 检索重排与查询优化](Day04-Reranking与高级检索策略.md) · [本单元目录](../../CATALOG.md#unit-23) · [下一篇 · GraphRAG 与多跳检索 →](Day06-GraphRAG知识图谱增强.md)
