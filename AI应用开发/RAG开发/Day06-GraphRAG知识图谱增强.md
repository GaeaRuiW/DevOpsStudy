# GraphRAG 与多跳检索

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [23 RAG 检索与评估](../../CATALOG.md#unit-23) · 第 06 课

> **学习目标**　哪些问题需要沿实体关系查找多份证据？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 为什么需要 GraphRAG —— 向量检索的局限性](#s01)
- [02 · Microsoft GraphRAG 架构 (2024)](#s02)
- [03 · Local Search vs Global Search](#s03)
- [04 · LazyGraphRAG (2025)](#s04)
- [05 · 知识图谱构建实战](#s05)
- [06 · Graph + Vector 混合检索](#s06)
- [07 · 完整 GraphRAG Pipeline 示例](#s07)
- [08 · 2025-2026 前沿趋势](#s08)
- [09 · 知识地图总结](#s09)

</details>

<a id="s01"></a>

## 01 · 为什么需要 GraphRAG —— 向量检索的局限性

标准向量 RAG 在两类问题上表现很差：

### 多跳推理 (Multi-hop Reasoning)

```
问题: "张三所在组织的负责人毕业于哪所大学？"

需要的推理链:
  张三 ──工作于──→ 团队甲 ──负责人是──→ 李四 ──毕业于──→ 示例大学

向量检索的困境:
  ┌──────────────────────────────────────────┐
  │ 查询 "张三所在组织的负责人毕业于哪所大学"     │
  │                                          │
  │ 向量检索会找到:                            │
  │  - "张三是团队甲的高级工程师..."     ← 部分信息 │
  │  - "李四毕业于示例大学..." ← 部分信息 │
  │                                          │
  │ 但向量检索不知道这两条信息之间的关系!        │
  │ 它不知道需要先找张三的组织，再找组织的负责人     │
  └──────────────────────────────────────────┘

知识图谱可以直接沿关系边遍历:
  张三 → 团队甲 → 李四 → 示例大学 ✓
```

### 全局摘要 (Global Summarization)

```
问题: "这1000篇论文的主要研究方向有哪些？"

向量检索的困境:
  - 向量检索是"局部"的: 只能找到与查询最相似的几个片段
  - 无法"鸟瞰"整个文档集合
  - 没有全局视角

GraphRAG 的解决方案:
  - 提取所有实体和关系 → 构建知识图谱
  - 社区检测 → 发现主题聚类
  - 社区摘要 → 每个主题的高层概述
  - 回答全局问题时，使用社区摘要而非原始文档
```

| 问题类型 | 向量 RAG | GraphRAG |
|---------|---------|----------|
| 单一事实查询 | 擅长 | 可以 |
| 多跳推理 | 困难 | 擅长 |
| 全局摘要 | 无法做到 | 擅长 |
| 关系查询 | 困难 | 擅长 |
| 实时更新 | 容易 | 较复杂 |
| 构建成本 | 低 | 高 |

---

<a id="s02"></a>

## 02 · Microsoft GraphRAG 架构 (2024)

Microsoft 在 2024 年提出的 GraphRAG 是目前最具影响力的方案：

```
═══════════════════════════════════════════════════════
             GraphRAG 构建阶段 (Indexing)
═══════════════════════════════════════════════════════

原始文档集合
    │
    ▼
┌───────────────────────────────────┐
│ Phase 1: 实体与关系提取 (LLM)      │
│                                   │
│  文档 → LLM提取 → (实体, 关系)列表  │
│  "张三在团队甲工作" →                 │
│     实体: [张三(人物), 团队甲(组织)]   │
│     关系: [张三 -工作于→ 团队甲]      │
└───────────────┬───────────────────┘
                │
                ▼
┌───────────────────────────────────┐
│ Phase 2: 社区检测 (Leiden算法)      │
│                                   │
│  将知识图谱划分为多个社区           │
│  同一社区内的实体关系紧密           │
│                                   │
│  社区A: {团队甲, 李四, 5G, 系统甲}   │
│  社区B: {清华, 张三, AI研究, 论文}  │
└───────────────┬───────────────────┘
                │
                ▼
┌───────────────────────────────────┐
│ Phase 3: 社区摘要生成 (LLM)        │
│                                   │
│  对每个社区生成高层次摘要           │
│  社区A摘要: "团队甲是示例技术   │
│  组织，负责人李四..."               │
└───────────────┬───────────────────┘
                │
                ▼
         构建完成，等待查询

═══════════════════════════════════════════════════════
             GraphRAG 查询阶段 (Query)
═══════════════════════════════════════════════════════

用户查询
    │
    ▼
┌───────────────────────────┐
│ 查询路由: Local or Global? │
│                           │
│ 具体实体问题 → Local       │
│ 全局主题问题 → Global      │
└─────────┬─────────────────┘
          │
    ┌─────┴─────┐
    ▼           ▼
  Local       Global
  Search      Search
```

---

<a id="s03"></a>

## 03 · Local Search vs Global Search

### Local Search (局部搜索)

```
查询: "团队甲的5G技术有哪些创新？"
         │
         ▼
  1. 从查询中提取实体: [团队甲, 5G]
  2. 在知识图谱中找到这些实体
  3. 沿关系边扩展 (1-2跳)
  4. 收集相关实体、关系、源文档片段
  5. 将图上下文 + 源文档送入 LLM

类似传统 RAG，但额外提供了图结构上下文
```

### Global Search (全局搜索)

```
查询: "这批文档涉及哪些主要技术领域？"
         │
         ▼
  1. 收集所有社区摘要
  2. 对每个社区摘要，让 LLM 评估与查询的相关性
  3. Map: 每个相关社区生成部分回答
  4. Reduce: 合并所有部分回答为最终回答

本质是 MapReduce 模式，利用社区摘要实现全局视角
```

| 对比 | Local Search | Global Search |
|------|-------------|---------------|
| 适用问题 | "X是什么？X和Y什么关系？" | "有哪些主题？整体趋势？" |
| 数据源 | 实体邻居 + 源文档 | 社区摘要 |
| 精度 | 高 (聚焦特定实体) | 中 (高层概述) |
| 成本 | 低 (只遍历局部) | 高 (遍历所有社区) |
| 等价于 | 增强版RAG | 全局MapReduce |

---

<a id="s04"></a>

## 04 · LazyGraphRAG (2025)

> **核心优化**: 不要一开始就构建完整的知识图谱，而是按需增量构建。

```
Full GraphRAG:
  索引成本: $$$$$  (所有文档都要LLM提取实体)
  查询速度: 快
  适用于: 反复查询的知识库

LazyGraphRAG:
  索引成本: $      (只做轻量级NLP提取)
  查询时:   按需用 LLM 深度提取相关部分
  适用于: 大规模文档集，查询频率低

成本对比 (1000页文档):
  Full GraphRAG:  索引费用 ~$50-100 (大量LLM调用)
  LazyGraphRAG:   索引费用 ~$1-5   (轻量NLP)
                  查询时按需花费
```

---

<a id="s05"></a>

## 05 · 知识图谱构建实战

### 用 LLM 提取实体和关系

```python
"""使用 LLM 从文本中提取实体和关系"""

from openai import OpenAI
import json

client = OpenAI()

EXTRACTION_PROMPT = """从以下文本中提取所有实体和关系。

输出JSON格式:
{
  "entities": [
    {"name": "实体名", "type": "类型(人物/组织/技术/地点/事件)", "description": "简短描述"}
  ],
  "relationships": [
    {"source": "源实体", "target": "目标实体", "relation": "关系类型", "description": "关系描述"}
  ]
}

文本:
"""

def extract_entities_relations(text: str) -> dict:
    """从文本中提取实体和关系"""
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": "你是知识图谱构建专家，擅长从文本中提取实体和关系。"},
            {"role": "user", "content": EXTRACTION_PROMPT + text}
        ],
        temperature=0.0,
        response_format={"type": "json_object"}
    )
    return json.loads(response.choices[0].message.content)


# 示例
text = """
研究组甲是一家人工智能研究组织，由示例研究员担任负责人。研究组甲开发了模型甲和助手甲。
模型甲是一个多模态大语言模型，于2023年3月发布。示例研究员曾就读于示例高校。
机构乙是研究组甲的主要投资方，投资金额超过100亿美元。
"""

result = extract_entities_relations(text)
print(json.dumps(result, ensure_ascii=False, indent=2))

# 输出示例 (entities + relationships):
# entities: 研究组甲(组织), 示例研究员(人物), 模型甲(技术), 助手甲(技术), 示例高校(组织), 机构乙(组织)
# relationships: 示例研究员-担任负责人→研究组甲, 研究组甲-开发→模型甲, 示例研究员-就读于→示例高校, 机构乙-投资→研究组甲
```

### 存储到 Neo4j

```python
"""将提取的实体和关系存入 Neo4j 图数据库"""

from neo4j import GraphDatabase

class KnowledgeGraphStore:
    def __init__(self, uri, user, password):
        self.driver = GraphDatabase.driver(uri, auth=(user, password))

    def add_entity(self, name, entity_type, description):
        """添加实体节点"""
        with self.driver.session() as s:
            s.run("MERGE (e:Entity {name: $name}) SET e.type=$type, e.description=$desc",
                  name=name, type=entity_type, desc=description)

    def add_relationship(self, source, target, relation, description=""):
        """添加关系边"""
        with self.driver.session() as s:
            s.run("""MATCH (s:Entity {name:$src}) MATCH (t:Entity {name:$tgt})
                     MERGE (s)-[r:RELATES_TO {type:$rel}]->(t) SET r.description=$desc""",
                  src=source, tgt=target, rel=relation, desc=description)

    def store_extraction(self, extraction: dict):
        """批量存储提取结果"""
        for e in extraction["entities"]:
            self.add_entity(e["name"], e["type"], e["description"])
        for r in extraction["relationships"]:
            self.add_relationship(r["source"], r["target"], r["relation"])

    def multi_hop_query(self, start_entity: str, hops: int = 2) -> list:
        """多跳查询: 从起始实体出发，沿关系边遍历"""
        with self.driver.session() as s:
            result = s.run(
                f"MATCH path=(start:Entity {{name:$name}})-[*1..{hops}]-(end:Entity) "
                f"RETURN path, length(path) as depth ORDER BY depth LIMIT 20",
                name=start_entity)
            return [record.data() for record in result]

# 使用示例
kg = KnowledgeGraphStore("bolt://localhost:7687", "neo4j", "password")
kg.store_extraction(result)
```

### Cypher 查询示例

```cypher
-- 查找某人就读的大学
MATCH (p:Entity {name: "示例研究员"})-[:RELATES_TO {type: "就读于"}]->(u:Entity)
RETURN u.name AS university;

-- 多跳: 示例研究员 所在组织开发了什么技术
MATCH (p:Entity {name: "示例研究员"})-[:RELATES_TO {type: "担任负责人"}]->(org:Entity)
      -[:RELATES_TO {type: "开发"}]->(tech:Entity)
RETURN tech.name AS technology;

-- 查找所有与 研究组甲 相关的实体 (2跳以内)
MATCH (center:Entity {name: "研究组甲"})-[*1..2]-(related:Entity)
RETURN DISTINCT related.name, related.type;

-- 社区检测 (使用 GDS 插件)
CALL gds.leiden.stream('myGraph', {maxLevels: 3})
YIELD nodeId, communityId
RETURN gds.util.asNode(nodeId).name AS name, communityId
ORDER BY communityId;
```

---

<a id="s06"></a>

## 06 · Graph + Vector 混合检索

```
用户查询: "研究组甲开发的模型甲有哪些能力？"
         │
   ┌─────┴──────┐
   ▼             ▼
 图检索         向量检索
 提取实体→     查询编码→
 图遍历→       ANN搜索→
 结构化上下文   语义相似文档
   │             │
   └──────┬──────┘
          ▼
   合并+去重+排序 → LLM 生成回答
```

```python
"""Graph + Vector 混合检索实现"""

class GraphVectorHybridRetriever:
    def __init__(self, kg_store, vector_store, embedder):
        self.kg = kg_store
        self.vector_store = vector_store
        self.embedder = embedder

    def retrieve(self, query: str, top_k: int = 5) -> dict:
        """混合检索: 图 + 向量"""
        # 1. 向量检索
        q_emb = self.embedder.encode(query)
        vector_results = self.vector_store.search(q_emb, top_k=top_k)

        # 2. 实体提取 + 图检索
        entities = self._extract_query_entities(query)
        graph_context = []
        for entity in entities:
            graph_context.extend(self.kg.multi_hop_query(entity, hops=2))

        # 3. 合并结果
        return {
            "graph_context": "\n".join([str(g) for g in graph_context]),
            "vector_docs": [r["text"] for r in vector_results],
            "entities_found": entities,
        }

    def _extract_query_entities(self, query: str) -> list[str]:
        """用 LLM 从查询中提取实体名称"""
        resp = client.chat.completions.create(model="gpt-4o-mini",
            messages=[{"role": "system", "content": "提取关键实体名称，逗号分隔。"},
                {"role": "user", "content": query}], temperature=0.0)
        return [e.strip() for e in resp.choices[0].message.content.split(",")]
```

---

<a id="s07"></a>

## 07 · 完整 GraphRAG Pipeline 示例

```python
"""简化版 GraphRAG Pipeline"""

class SimpleGraphRAG:
    def __init__(self):
        self.entities = {}        # name -> {type, description}
        self.relationships = []   # [(source, target, relation)]
        self.communities = {}     # community_id -> [entity_names]
        self.community_summaries = {}  # community_id -> summary

    def build_index(self, documents: list[str]):
        """从文档构建知识图谱"""
        print("Phase 1: 提取实体和关系...")
        for doc in documents:
            extraction = extract_entities_relations(doc)
            for e in extraction["entities"]:
                self.entities[e["name"]] = e
            for r in extraction["relationships"]:
                self.relationships.append(
                    (r["source"], r["target"], r["relation"])
                )

        print(f"  提取了 {len(self.entities)} 个实体, "
              f"{len(self.relationships)} 个关系")

        print("Phase 2: 社区检测...")
        self.communities = self._detect_communities()
        print(f"  发现 {len(self.communities)} 个社区")

        print("Phase 3: 生成社区摘要...")
        for cid, members in self.communities.items():
            self.community_summaries[cid] = self._summarize_community(members)
        print("  索引构建完成!")

    def _detect_communities(self) -> dict:
        """社区检测 (生产环境用Leiden算法)"""
        import networkx as nx
        from community import community_louvain
        G = nx.Graph()
        for src, tgt, rel in self.relationships:
            G.add_edge(src, tgt, relation=rel)
        partition = community_louvain.best_partition(G)
        communities = {}
        for node, cid in partition.items():
            communities.setdefault(cid, []).append(node)
        return communities

    def _summarize_community(self, members: list[str]) -> str:
        """用 LLM 为社区生成摘要"""
        info = [f"{m}({self.entities[m].get('type','')})" for m in members if m in self.entities]
        rels = [f"{s}-{r}→{t}" for s,t,r in self.relationships if s in members or t in members]
        resp = client.chat.completions.create(model="gpt-4o-mini",
            messages=[{"role": "system", "content": "为以下实体和关系群组生成摘要。"},
                {"role": "user", "content": f"实体: {','.join(info)}\n关系: {';'.join(rels[:20])}"}])
        return resp.choices[0].message.content

    def local_search(self, query: str) -> str:
        """局部搜索: 基于实体的邻居"""
        entities = self._extract_query_entities(query)
        context_parts = []

        for entity in entities:
            # 收集相关关系
            related = [
                f"{s} -{r}→ {t}"
                for s, t, r in self.relationships
                if s == entity or t == entity
            ]
            if related:
                context_parts.append(f"关于 {entity}: " + "; ".join(related))

        context = "\n".join(context_parts)
        return self._generate(query, context)

    def global_search(self, query: str) -> str:
        """全局搜索: Map-Reduce 模式，遍历所有社区摘要"""
        # Map: 每个社区摘要尝试回答
        partial = []
        for cid, summary in self.community_summaries.items():
            resp = client.chat.completions.create(model="gpt-4o-mini",
                messages=[{"role": "system", "content":
                    f"基于摘要回答问题，不相关则回答'无关'。\n摘要:{summary}"},
                    {"role": "user", "content": query}])
            ans = resp.choices[0].message.content
            if "无关" not in ans: partial.append(ans)
        # Reduce: 合并
        return self._generate(query, f"综合信息:\n" + "\n\n".join(partial))
```

---

<a id="s08"></a>

## 08 · 2025-2026 前沿趋势

| 方向 | 说明 | 代表工作 |
|------|------|---------|
| Graph-R1 | 用 RL 训练 LLM 在图上推理 | Graph-R1 (2025) |
| GRAG | 图结构感知的检索增强生成 | GRAG (2025) |
| HyperGraphPro | 超图结构建模更复杂关系 | HyperGraphPro (2025) |
| LightRAG | 轻量级图增强RAG | LightRAG (2024) |
| 动态图更新 | 支持实时增量更新知识图谱 | StreamGraphRAG |
| 多模态图 | 图节点包含文本+图像+表格 | MM-GraphRAG |

---

<a id="s09"></a>

## 09 · 知识地图总结

```
23.06 知识地图
│
├── 向量RAG的局限
│   ├── 多跳推理: 需要关系链式遍历
│   └── 全局摘要: 需要鸟瞰整个文档集
│
├── Microsoft GraphRAG
│   ├── 构建: 实体提取 → 社区检测 → 社区摘要
│   ├── Local Search: 实体邻居 + 源文档
│   ├── Global Search: 社区摘要 MapReduce
│   └── LazyGraphRAG: 按需构建，降低成本
│
├── 知识图谱构建
│   ├── LLM 提取实体和关系
│   ├── Neo4j 存储 + Cypher 查询
│   └── 社区检测 (Leiden/Louvain)
│
├── 混合检索
│   ├── Graph: 关系遍历 → 结构化上下文
│   ├── Vector: 语义相似 → 补充信息
│   └── 合并策略: 去重 + 排序
│
└── 实践考量
    ├── 构建成本 vs 查询质量
    ├── 实体消歧与指代消解
    └── 增量更新策略
```

---

[← 上一篇 · Self-RAG 与 CRAG 检索纠错](Day05-Self-RAG与CRAG自纠正检索.md) · [本单元目录](../../CATALOG.md#unit-23) · [下一篇 · Agentic RAG 与评估体系 →](Day07-Agentic-RAG与RAG评估体系.md)
