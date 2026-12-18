# Thanos 与 VictoriaMetrics 选型

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [11 可观测性与可靠性](../../CATALOG.md#unit-11) · 第 03 课

> **学习目标**　按写入规模、长期存储和查询需求选择指标架构。

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · 单 Prometheus 的天花板](#s01)
- [02 · Thanos 架构六大组件](#s02)
- [03 · 对象存储集成](#s03)
- [04 · 降采样 Downsampling](#s04)
- [05 · VictoriaMetrics 架构](#s05)
- [06 · Thanos vs VictoriaMetrics 十维对比](#s06)
- [07 · 跨集群联邦查询](#s07)
- [08 · 生产部署最佳实践](#s08)
- [09 · 生产规模参考](#s09)
- [10 · 知识地图](#s10)

</details>

> **思考题**　Prometheus 扛不住了怎么办？一年前的监控数据还能秒级查询吗？多集群监控怎么统一看？Thanos 和 VictoriaMetrics 怎么选？降采样是什么原理？
>
> **前置知识**：[安全与可观测性](../kubernetes/安全与可观测性.md)（09.08 Prometheus 基础）、[SLO与PromQL深度](SLO与PromQL深度.md)（11.01 PromQL 高级用法）、[分布式追踪与日志架构](../../开发/分布式系统/分布式追踪与日志架构.md)（可观测性三大信号总览）

---

<a id="s01"></a>

## 01 · 单 Prometheus 的天花板

### 五大瓶颈一次看清

Prometheus 是监控领域的事实标准，但它本质上是一个**单机时序数据库**——当规模超过一定阈值，五大瓶颈同时爆发：

| 瓶颈 | 现象 | 根因 | 典型阈值 |
|------|------|------|---------|
| **内存** | Prometheus Pod OOMKilled | 所有活跃时间序列常驻内存（Head Block） | 100 万时间序列 ≈ 4 GB RAM |
| **磁盘** | 节点磁盘报警 / Pod 被驱逐 | TSDB 本地存储，保留 15 天数据 → 磁盘爆满 | 500 万序列 × 15 天 ≈ 500 GB |
| **查询延迟** | Grafana Dashboard 加载超时 | 跨时间范围查询需扫描大量 Block，线性增长 | 查询 7 天数据 > 30s |
| **无跨集群** | 每个集群独立 Prometheus，无全局视图 | 架构天生隔离，无法聚合多集群数据 | 2+ 集群 |
| **无高可用** | 单 Prometheus 挂了 = 监控全盲 | 单点故障，无内置 HA 方案 | 任何生产环境 |

> **一句话**：单 Prometheus 是"单机英雄"，扛得住中小规模，但面对千万级时间序列、跨集群、长期存储需求时，它需要一个"联邦军团"来增援。

### 痛点全景图

```mermaid
graph TB
    subgraph PAIN ["单 Prometheus 五大痛点"]
        MEM["💥 内存瓶颈<br/>100 万序列 ≈ 4 GB RAM<br/>500 万序列 → OOM"]
        DISK["💥 磁盘瓶颈<br/>保留 15 天 → 磁盘爆满<br/>历史数据无处存放"]
        QUERY["💥 查询延迟<br/>跨 7 天查询 > 30s<br/>Dashboard 超时"]
        CROSS["💥 无跨集群<br/>每个集群独立实例<br/>全局视图？不存在的"]
        HA["💥 无高可用<br/>单点挂了 = 监控全盲<br/>告警也跟着消失"]
    end

    PROM["单 Prometheus<br/>（单机英雄）"] --> MEM
    PROM --> DISK
    PROM --> QUERY
    PROM --> CROSS
    PROM --> HA

    MEM -->|"解法"| THANOS["Thanos / VictoriaMetrics<br/>分布式 Metrics 存储"]
    DISK -->|"解法"| THANOS
    QUERY -->|"解法"| THANOS
    CROSS -->|"解法"| THANOS
    HA -->|"解法"| THANOS

    style PAIN fill:#fadbd8,stroke:#e74c3c
    style THANOS fill:#d5f5e3,stroke:#27ae60
```

---

<a id="s02"></a>

## 02 · Thanos 架构六大组件

### 为什么是 Thanos？

Thanos 不是替换 Prometheus，而是**增强 Prometheus**。它在 Prometheus 外围包了一层分布式架构，把本地 TSDB Block 上传到对象存储，实现**无限期保留 + 跨集群查询 + 高可用**。

> **一句话**：Thanos = Prometheus 的"外挂存储 + 全局查询层"，让 Prometheus 从单机英雄变成分布式联邦军团。

### 六大组件详解

| 组件 | 部署方式 | 核心职责 | 关键特点 |
|------|---------|---------|---------|
| **Sidecar** | 与 Prometheus 同 Pod | 上传 Block 到对象存储 + 暴露 StoreAPI | 零侵入，不改 Prometheus 配置 |
| **Receive** | 独立 StatefulSet | 接收 remote_write，替代 Sidecar | 适合无法改造已有 Prometheus 的场景 |
| **Store Gateway** | StatefulSet | 从对象存储读取历史 Block，暴露 StoreAPI | 懒加载 + 缓存 Index，内存可控 |
| **Compactor** | 单副本 Deployment | 合并 Block + 降采样 + 删除过期数据 | 后台异步，不影响查询链路 |
| **Query** | Deployment（多副本） | 全局查询入口，扇出到所有 StoreAPI，合并去重 | 兼容 PromQL，对 Grafana 透明 |
| **Query Frontend** | Deployment | 查询拆分（按时间分片）+ 结果缓存 | Redis/Memcached 缓存热查询 |

### 完整架构图

```mermaid
graph TB
    subgraph CLUSTER_A ["集群 A"]
        PA["Prometheus A<br/>本地 TSDB"] --- SA["Thanos Sidecar<br/>上传 Block + StoreAPI"]
    end

    subgraph CLUSTER_B ["集群 B"]
        PB["Prometheus B<br/>本地 TSDB"] --- SB["Thanos Sidecar<br/>上传 Block + StoreAPI"]
    end

    subgraph OBJSTORE ["对象存储（S3 / MinIO）"]
        S3["📦 TSDB Blocks<br/>chunks + index + meta.json<br/>无限容量、低成本"]
    end

    subgraph THANOS_LAYER ["Thanos 全局层"]
        SG["Store Gateway<br/>读取历史 Block<br/>暴露 StoreAPI"]
        COMP["Compactor<br/>合并 Block<br/>降采样 5min/1h<br/>清理过期数据"]
        QF["Query Frontend<br/>查询拆分 + 缓存<br/>Redis / Memcached"]
        Q["Thanos Query<br/>全局查询入口<br/>扇出 + 合并 + 去重"]
    end

    subgraph VIZ ["可视化 + 告警"]
        GF["Grafana<br/>Dashboard"]
        AM["AlertManager"]
    end

    SA -->|"上传 Block"| S3
    SB -->|"上传 Block"| S3
    S3 --> SG
    S3 --> COMP
    COMP -->|"写回合并后的 Block"| S3

    SA -->|"StoreAPI (近期数据)"| Q
    SB -->|"StoreAPI (近期数据)"| Q
    SG -->|"StoreAPI (历史数据)"| Q
    QF -->|"拆分查询"| Q
    GF --> QF
    Q -->|"告警规则评估"| AM

    style OBJSTORE fill:#d5f5e3,stroke:#27ae60
    style THANOS_LAYER fill:#d6eaf8,stroke:#2980b9
    style CLUSTER_A fill:#fdebd0,stroke:#e67e22
    style CLUSTER_B fill:#fdebd0,stroke:#e67e22
```

### 数据流全链路

```
Prometheus 采集 → 写入本地 TSDB → Sidecar 上传 Block 到 S3
→ Store Gateway 同步元数据 + 缓存 Index
→ Query 扇出到 Sidecar (近期) + Store Gateway (历史) → 合并去重 → Grafana
```

> **关键理解**：Sidecar 提供**近期数据**（Prometheus 本地还没过期的 Block），Store Gateway 提供**历史数据**（已上传到 S3 的 Block）。Thanos Query 把两者合并，对 Grafana 来说就像在查一个"无限容量的 Prometheus"。

---

<a id="s03"></a>

## 03 · 对象存储集成

### TSDB Block 格式

Prometheus TSDB 每 2 小时生成一个 Block，结构如下：

```
block-ulid/
├── chunks/          # 实际的时间序列数据（压缩后的样本点）
│   └── 000001
├── index            # 倒排索引（标签 → 时间序列的映射）
├── meta.json        # Block 元数据（时间范围、序列数、来源）
└── tombstones       # 删除标记
```

### 对象存储配置示例

```yaml
# thanos-objstore-config.yaml
type: S3
config:
  bucket: "thanos-metrics-prod"
  endpoint: "s3.ap-southeast-1.amazonaws.com"
  region: "ap-southeast-1"
  access_key: "${AWS_ACCESS_KEY_ID}"
  secret_key: "${AWS_SECRET_ACCESS_KEY}"
  # 生产建议：使用 IRSA 替代 AK/SK，不要硬编码密钥！
```

| 对象存储 | 适用场景 | 成本参考 |
|---------|---------|---------|
| **AWS S3** | 公有云首选 | $0.023/GB/月 |
| **GCS** | GCP 用户 | $0.020/GB/月 |
| **Azure Blob** | Azure 用户 | $0.018/GB/月 |
| **MinIO** | 私有化部署 | 硬件成本 |

---

<a id="s04"></a>

## 04 · 降采样 Downsampling

### 为什么需要降采样？

查询一年前的数据，你真的需要 5 秒精度吗？不需要。人眼在 Grafana 上看一年趋势图时，5 秒和 1 小时精度在视觉上毫无差别——但查询量相差 **720 倍**。

### 三级精度

```mermaid
graph LR
    subgraph RAW ["Raw 原始精度"]
        R["采集间隔 15s/30s<br/>保留 30 天<br/>查询最近数据用"]
    end

    subgraph M5 ["5min 聚合"]
        M["每 5min 一个聚合点<br/>保留 180 天<br/>查询近半年趋势"]
    end

    subgraph H1 ["1h 聚合"]
        H["每 1h 一个聚合点<br/>保留 2 年+<br/>查询年度趋势"]
    end

    RAW -->|"Compactor 自动执行<br/>生成 5min 聚合 Block"| M5
    M5 -->|"Compactor 自动执行<br/>生成 1h 聚合 Block"| H1

    style RAW fill:#fadbd8,stroke:#e74c3c
    style M5 fill:#fdebd0,stroke:#e67e22
    style H1 fill:#d5f5e3,stroke:#27ae60
```

| 精度级别 | 聚合粒度 | 保留时长建议 | 数据量对比 | 适用查询场景 |
|---------|---------|------------|----------|------------|
| **Raw** | 原始（15s/30s） | 30 天 | 基准 | 最近故障排查、精确分析 |
| **5min** | 每 5 分钟 min/max/sum/count | 180 天 | Raw 的 1/20 | 近半年趋势、周报月报 |
| **1h** | 每 1 小时 min/max/sum/count | 2 年+ | Raw 的 1/240 | 年度容量规划、长期趋势 |

### Compactor 保留策略配置

```yaml
# Thanos Compactor 启动参数
args:
  - compact
  - --data-dir=/data
  - --objstore.config-file=/etc/thanos/objstore.yaml
  - --retention.resolution-raw=30d      # Raw 数据保留 30 天
  - --retention.resolution-5m=180d      # 5min 聚合保留 180 天
  - --retention.resolution-1h=720d      # 1h 聚合保留 2 年
  - --compact.concurrency=2             # 并发合并数
  - --downsample.concurrency=2          # 并发降采样数
  - --wait                              # 持续运行模式
```

> **一句话**：一年前的数据也能查，只是精度从秒级降到小时级。对于容量规划和趋势分析，这完全够用——而且存储成本降到原始数据的 1/240。

---

<a id="s05"></a>

## 05 · VictoriaMetrics 架构

### 为什么要看 VictoriaMetrics？

Thanos 强大但组件多（六件套），运维复杂度高。VictoriaMetrics（简称 VM）走的是另一条路——**极简架构 + 极致性能**。

> **一句话**：VictoriaMetrics = "一个二进制就能替代 Prometheus + Thanos"的暴力美学。

### 单机版 vs 集群版

| 版本 | 部署方式 | 适用规模 | 组件数 |
|------|---------|---------|-------|
| **单机版** | 单个二进制 / 单 Pod | < 1000 万活跃时间序列 | 1 个 |
| **集群版** | vminsert + vmstorage + vmselect | 千万~亿级时间序列 | 3 类 |

### 集群版三组件架构

```mermaid
graph TB
    subgraph SOURCES ["数据源"]
        P1["Prometheus A<br/>remote_write"]
        P2["Prometheus B<br/>remote_write"]
        AGENT["VMAgent<br/>（替代 Prometheus）<br/>remote_write"]
    end

    subgraph VMCLUSTER ["VictoriaMetrics 集群"]
        subgraph INSERT ["vminsert (Deployment)"]
            I1["vminsert-1"]
            I2["vminsert-2"]
        end

        subgraph STORAGE ["vmstorage (StatefulSet)"]
            S1["vmstorage-1<br/>分片 Shard 0"]
            S2["vmstorage-2<br/>分片 Shard 1"]
            S3["vmstorage-3<br/>分片 Shard 2"]
        end

        subgraph SELECT ["vmselect (Deployment)"]
            SE1["vmselect-1"]
            SE2["vmselect-2"]
        end
    end

    subgraph VIZ ["可视化"]
        GF2["Grafana<br/>PromQL / MetricsQL"]
    end

    P1 -->|"remote_write"| I1
    P2 -->|"remote_write"| I2
    AGENT -->|"remote_write"| I1

    I1 -->|"一致性哈希<br/>分片写入"| S1
    I1 --> S2
    I2 --> S2
    I2 --> S3

    SE1 -->|"扇出查询<br/>所有分片"| S1
    SE1 --> S2
    SE1 --> S3
    SE2 --> S1
    SE2 --> S2
    SE2 --> S3

    GF2 --> SE1

    style INSERT fill:#d6eaf8,stroke:#2980b9
    style STORAGE fill:#fdebd0,stroke:#e67e22
    style SELECT fill:#d5f5e3,stroke:#27ae60
```

| 组件 | 职责 | 扩缩方式 | 关键特点 |
|------|------|---------|---------|
| **vminsert** | 接收 remote_write，按时间序列哈希分片写入 vmstorage | 水平扩展 Deployment | 无状态，可随意扩缩 |
| **vmstorage** | 持久化存储时间序列数据 | StatefulSet + PVC | 有状态，扩容需 rebalance |
| **vmselect** | 接收查询请求，扇出到所有 vmstorage，合并结果 | 水平扩展 Deployment | 无状态，兼容 PromQL |

### 核心优势

| 特性 | 说明 |
|------|------|
| **压缩率** | 比 Prometheus TSDB 高 2~7 倍（自研压缩算法） |
| **MetricsQL** | PromQL 超集，支持 `keep_metric_names`、`label_set` 等高级函数 |
| **写入性能** | 单节点 100 万+样本/秒写入 |
| **运维友好** | 无外部依赖（不需要对象存储） |
| **多租户** | vmstorage 原生 `accountID` 租户隔离 |

### 集群版部署核心配置

```yaml
# vmstorage StatefulSet 核心参数
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: vmstorage
  namespace: monitoring
spec:
  replicas: 3
  serviceName: vmstorage
  template:
    spec:
      containers:
        - name: vmstorage
          image: victoriametrics/vmstorage:v1.101.0-cluster
          args:
            - "-retentionPeriod=12"           # 数据保留 12 个月
            - "-storageDataPath=/data"
            - "-dedup.minScrapeInterval=30s"  # 去重最小采集间隔
          resources:
            requests:
              cpu: "2"
              memory: "8Gi"
            limits:
              cpu: "4"
              memory: "16Gi"
          volumeMounts:
            - name: data
              mountPath: /data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: gp3              # 高 IOPS SSD
        resources:
          requests:
            storage: 500Gi
```

---

<a id="s06"></a>

## 06 · Thanos vs VictoriaMetrics 十维对比

不要只说"看场景"——要能列出具体维度的差异：

| 维度 | Thanos | VictoriaMetrics | 选谁 |
|------|--------|----------------|------|
| **架构复杂度** | 六大组件，部署配置多 | 集群版三组件 / 单机版一个二进制 | ✅ VM 更简单 |
| **运维成本** | 需维护对象存储 + 多组件 | 自包含，无外部依赖 | ✅ VM 更低 |
| **存储成本** | 对象存储（S3 $0.023/GB） | 本地磁盘（高压缩率节省空间） | ⚖️ 各有优势 |
| **查询性能** | Store Gateway 冷查询较慢 | 本地存储热查询极快 | ✅ VM 略优 |
| **数据压缩率** | Prometheus 原生压缩 | 自研算法，高 2~7 倍 | ✅ VM 优势明显 |
| **高可用方案** | 多 Prometheus + 去重 | 多副本 vmstorage + 去重 | ⚖️ 都可以 |
| **社区活跃度** | CNCF 孵化项目，贡献者多 | 商业组织主导，迭代快 | ⚖️ 各有千秋 |
| **学习曲线** | 组件多，概念复杂 | 上手快，配置少 | ✅ VM 更平缓 |
| **生态集成** | Prometheus 原生，Grafana 无缝 | 兼容 Prometheus 协议 | ⚖️ 都兼容 |
| **适用场景** | 已有 Prometheus 集群 + 需长期归档 | 全新建设 / 追求极致性能 | 看现状选择 |

> **选型决策一句话**：**已有 Prometheus 生态、需要廉价长期归档 → Thanos；全新建设、追求极简运维和极致性能 → VictoriaMetrics。**

---

<a id="s07"></a>

## 07 · 跨集群联邦查询

### Thanos 方案：Query 聚合多集群

**核心机制**：每个集群的 Prometheus 打上 `replica` 和 `cluster` 外部标签 → Thanos Query 聚合所有集群数据 → 按 `replica` 标签去重。

```yaml
# Prometheus A 的 external_labels
global:
  external_labels:
    cluster: "production-us-east"
    replica: "prom-a-0"

# Prometheus B 的 external_labels
global:
  external_labels:
    cluster: "production-ap-southeast"
    replica: "prom-b-0"
```

**去重原理**：两个 Prometheus 副本采集相同目标（HA），Thanos Query 根据 `replica` 去重：

```
--query.replica-label=replica    # 告诉 Query 这个标签用于去重
--query.auto-downsampling        # 自动选择合适的降采样精度
```

**部分响应**：某集群 Sidecar 不可达时，开启 `--query.partial-response` 返回可用集群数据并标记 `warnings`。

### VictoriaMetrics 方案：vmauth + 多租户

```yaml
# vmauth 路由配置
unauthorized_user:
  url_map:
    - src_paths:
        - "/api/v1/query.*"
      url_prefix:
        - "http://vmselect-cluster-a:8481/select/1/prometheus/"
        - "http://vmselect-cluster-b:8481/select/2/prometheus/"
      # vmauth 自动合并两个集群的查询结果
```

### Grafana 数据源配置

```yaml
# Grafana 数据源配置（Provisioning）
apiVersion: 1
datasources:
  - name: Thanos-Global
    type: prometheus
    url: http://thanos-query-frontend:9090
    access: proxy
    jsonData:
      # 开启 Exemplar 支持，实现 Metrics → Traces 联动
      exemplarTraceIdDestinations:
        - name: traceID
          datasourceUid: tempo
```

> **Grafana 变量模板**：通过 `$cluster`、`$namespace`、`$pod` 三级变量，用户在 Dashboard 顶部下拉框切换集群和命名空间，一套 Dashboard 看遍所有集群——这就是跨集群统一视图的最终体验。

---

<a id="s08"></a>

## 08 · 生产部署最佳实践

### Thanos：Sidecar vs Receive 模式选择

| 维度 | Sidecar 模式 | Receive 模式 |
|------|-------------|-------------|
| **部署方式** | 与 Prometheus 同 Pod | 独立 StatefulSet |
| **数据流** | 本地存储 → Sidecar 上传 S3 | remote_write → Receive → S3 |
| **侵入性** | 需修改 Prometheus Pod 定义 | 只需配置 remote_write |
| **适用场景** | 新建集群、可控制部署 | 已有 Prometheus 不方便改动 |
| **近期查询** | Sidecar 代理本地数据 | Receive 存储近期数据 |

> **生产建议**：优先 Sidecar 模式（架构更简单、组件更少）。只有在无法修改现有 Prometheus 部署时才用 Receive。

### 对象存储桶策略

```yaml
# S3 Bucket Lifecycle 配置
Rules:
  - ID: "transition-to-glacier"
    Status: Enabled
    Transitions:
      # 已被 Compactor 合并的原始 Block 可以转冷存储
      - Days: 90
        StorageClass: GLACIER
    # 注意：不要用 S3 Lifecycle 删除数据！
    # 让 Compactor 的 --retention 参数来控制删除
```

| 实践 | 说明 |
|------|------|
| **桶权限** | Thanos 组件只给最小 S3 权限（Sidecar: PutObject，Store Gateway: GetObject，Compactor: 全部） |
| **加密** | 开启 SSE-S3 或 SSE-KMS 服务端加密 |
| **版本控制** | 建议关闭（Thanos 自己管理 Block 生命周期） |
| **跨区域复制** | 不建议（成本高），靠多集群 Prometheus 副本容灾 |

### Compactor 注意事项

```yaml
# Compactor 关键参数
args:
  - compact
  - --wait                           # 持续运行，不是一次性任务
  - --consistency-delay=30m          # 等待 30 分钟确保 Block 完全上传
  - --compact.cleanup-interval=5m    # 清理失败的临时文件
  - --compact.concurrency=1          # 生产建议单并发，防止 S3 API 限流
```

> **关键原则**：Compactor 全局只能跑**一个副本**（它直接操作 S3 上的 Block，多副本会导致数据损坏）。用 Deployment 而非 StatefulSet，设置 `replicas: 1` + `strategy: Recreate`。

---

<a id="s09"></a>

## 09 · 生产规模参考

| 规模 | 活跃时间序列 | 推荐方案 | 核心配置 |
|------|------------|---------|---------|
| **小型** | < 100 万 | 单 Prometheus | 8 GB RAM + 200 GB SSD |
| **中型** | 100 万~500 万 | Prometheus + Thanos Sidecar | 16 GB RAM + S3 + Store Gateway |
| **大型** | 500 万~5000 万 | Thanos 全套 / VM 集群版 | 3×vmstorage（32GB RAM + 1TB SSD） |
| **超大型** | > 5000 万 | VM 集群版 + VMAgent | 多分片 vmstorage + 高 IOPS 存储 |

> 参考 [安全与可观测性](../kubernetes/安全与可观测性.md) 中 Prometheus 联邦架构部分，了解从单实例到多实例的演进路径。

---

<a id="s10"></a>

## 10 · 知识地图

| 本文概念 | 关联主题 | 关联方式 |
|---------|---------|---------|
| Prometheus 单机瓶颈 | [安全与可观测性](../kubernetes/安全与可观测性.md) | Prometheus 基础架构与 ServiceMonitor |
| PromQL / Recording Rules | [SLO与PromQL深度](SLO与PromQL深度.md) | 优化查询性能的第一步 |
| Thanos Query 扇出查询 | [分布式追踪与日志架构](../../开发/分布式系统/分布式追踪与日志架构.md) | 类似 Trace 的扇出聚合模式 |
| 降采样精度 vs 存储成本 | [分布式日志平台](../系统设计/分布式日志平台.md) | ES 热温冷架构的同类思想 |
| 对象存储 S3 | [大模型推理平台](../系统设计/大模型推理平台.md) | 模型权重存储同样依赖对象存储 |
| 跨集群统一视图 | [千卡AI训练集群调度](../系统设计/千卡AI训练集群调度.md) | 多集群 GPU 监控需要全局 Metrics |
| Grafana Exemplar 联动 | [分布式追踪与日志架构](../../开发/分布式系统/分布式追踪与日志架构.md) | Metrics → Traces → Logs 三信号闭环 |
| Compactor 数据合并 | [Kube-APIServer 与 etcd](../kubernetes/Kube-APIServer%20与%20etcd.md) | etcd compaction 同理：合并历史版本 |
| VictoriaMetrics 多租户 | [安全与可观测性](../kubernetes/安全与可观测性.md) | RBAC + Namespace 隔离的监控维度延伸 |
| 远程写入 remote_write | [安全与可观测性](../kubernetes/安全与可观测性.md) | Prometheus 采集链路的下一步 |

---

[← 上一篇 · OpenTelemetry 与分布式追踪](OpenTelemetry生产实战.md) · [本单元目录](../../CATALOG.md#unit-11) · [下一篇 · DCGM 与 GPU 监控 →](DCGM与GPU可观测.md)
