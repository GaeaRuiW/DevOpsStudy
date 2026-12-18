# SLI、SLO 与 PromQL 查询

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [11 可观测性与可靠性](../../CATALOG.md#unit-11) · 第 01 课

> **学习目标**　怎样从成功率指标计算错误预算的消耗速度？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · 四大黄金信号 Golden Signals](#s01)
- [02 · SLI —— Service Level Indicator](#s02)
- [03 · SLO —— Service Level Objective](#s03)
- [04 · SLA —— Service Level Agreement](#s04)
- [05 · Error Budget —— 错误预算](#s05)
- [06 · PromQL 深度实战](#s06)
- [07 · Recording Rules —— 预计算加速](#s07)
- [08 · 高基数问题 High Cardinality](#s08)
- [09 · 告警哲学](#s09)
- [10 · 知识地图](#s10)

</details>

> **思考题**　四大黄金信号是什么？SLI / SLO / SLA 三者什么关系？Error Budget 怎么算、怎么用？`rate()` 和 `irate()` 有什么区别？`histogram_quantile()` 怎么算 P99？什么是高基数问题、怎么治理？告警应该基于症状还是原因？
>
> **深度延伸**：Prometheus 架构全景与 ServiceMonitor 详见 [安全与可观测性](../kubernetes/安全与可观测性.md)；分布式追踪与日志体系详见 [分布式追踪与日志架构](../../开发/分布式系统/分布式追踪与日志架构.md)；GPU 推理场景的自定义 HPA 指标详见 [大模型推理平台](../系统设计/大模型推理平台.md)。

---

<a id="s01"></a>

## 01 · 四大黄金信号 Golden Signals

> **一句话**：四大黄金信号是所有监控的起点——不知道监控什么，就从这四个开始。

Google SRE 提出的四大黄金信号，适用于**任何在线服务**：

| 信号 | 含义 | 典型指标 |
|------|------|---------|
| **Latency（延迟）** | 请求从发出到收到响应的耗时 | P50 / P99 / P999 延迟 |
| **Traffic（流量）** | 系统承载的请求量 | QPS / RPS / 每秒活跃连接数 |
| **Errors（错误率）** | 失败请求的比例 | 5xx 比例、gRPC non-OK 比例 |
| **Saturation（饱和度）** | 资源离打满还有多远 | CPU 使用率、内存使用率、队列深度 |

### 与 RED / USE 方法的关系

| 方法论 | 关注对象 | 指标 | 适用场景 |
|--------|---------|------|---------|
| **Golden Signals** | 服务整体 | Latency + Traffic + Errors + Saturation | 通用 |
| **RED** | 请求维度 | **R**ate + **E**rrors + **D**uration | 面向用户的微服务 |
| **USE** | 资源维度 | **U**tilization + **S**aturation + **E**rrors | 基础设施（CPU/内存/磁盘/网络） |

> **WHY 这样分？** RED 从用户视角出发——"请求快不快、成不成功"；USE 从资源视角出发——"CPU 够不够用、磁盘满没满"。Golden Signals 是两者的超集。实战中 **RED 用于应用层，USE 用于基础设施层**，两者结合覆盖完整监控栈。

---

<a id="s02"></a>

## 02 · SLI —— Service Level Indicator

> **一句话**：SLI = 衡量服务质量的指标，选择原则是"用户能感知到的才是好 SLI"。

### SLI 选择原则与常见类型

**好的 SLI** = 用户能直接感知到的指标。CPU 使用率不是好 SLI（用户不关心你的 CPU），但请求成功率和延迟是。

| SLI 类型 | 公式 | 适用场景 |
|----------|------|---------|
| **可用性** | `成功请求数 / 总请求数` | API 服务、Web 页面 |
| **延迟** | `P99 延迟 < 阈值的请求占比` | 实时交互服务 |
| **吞吐量** | `实际吞吐量 / 期望吞吐量` | 数据管道、批处理 |
| **正确性** | `正确响应数 / 总响应数` | 数据计算、ML 推理 |

### 不同服务类型的 SLI 选择

| 服务类型 | 首选 SLI | 次选 SLI | 不适合的 SLI |
|---------|---------|---------|-------------|
| **API 服务** | 可用性 + P99 延迟 | 错误率 | CPU 使用率 |
| **数据管道** | 数据新鲜度 + 吞吐量 | 处理延迟 | 内存使用率 |
| **存储系统** | 持久性 + 可用性 | 读写延迟 | 磁盘 IO |
| **AI 推理服务** | P99 延迟 + 可用性 | 排队深度 | GPU 利用率 |

> **WHY GPU 利用率不是好 SLI？** 参见 [大模型推理平台](../系统设计/大模型推理平台.md)——GPU 利用率高可能是好事（充分利用资源），也可能是坏事（过载）。用户关心的是"我的请求多久返回"，不是"你的 GPU 忙不忙"。

---

<a id="s03"></a>

## 03 · SLO —— Service Level Objective

> **一句话**：SLO = SLI 的目标值。不是越高越好——100% SLO 意味着你永远不能发布新功能。

### SLO = SLI + 目标

```
SLO = "可用性 SLI ≥ 99.9%"（30 天滚动窗口）
SLO = "P99 延迟 ≤ 200ms 的请求占比 ≥ 99.5%"
```

### 几个 9 的实际意义

| SLO | 年允许停机时间 | 月允许停机时间 | 适用场景 |
|-----|-------------|-------------|---------|
| **99%（两个 9）** | 3.65 天 | 7.3 小时 | 内部工具、非核心服务 |
| **99.9%（三个 9）** | 8.76 小时 | 43.8 分钟 | 大多数 SaaS 服务 |
| **99.99%（四个 9）** | 52.6 分钟 | 4.38 分钟 | 核心支付、数据库 |
| **99.999%（五个 9）** | 5.26 分钟 | 26.3 秒 | 电信级、生命攸关系统 |

> **WHY 不追求 100%？** 100% SLO 意味着零容错——任何变更都可能导致不可用，所以**永远不能发布新功能、不能做数据库迁移、不能升级基础设施**。SLO 的本质是在**可靠性和迭代速度之间找平衡**。

### 分层 SLO

```
核心链路（支付、登录）  → 99.99% 可用性
普通业务（商品详情页）  → 99.9% 可用性
后台管理（运营后台）    → 99% 可用性
```

### Prometheus Rule 实现 SLO 监控

```yaml
# prometheus-rules.yaml
groups:
  - name: slo-monitoring
    rules:
      # Recording Rule：计算 30 天滚动可用性
      - record: slo:http_availability:ratio_30d
        expr: |
          sum(rate(http_requests_total{code!~"5.."}[30d]))
          /
          sum(rate(http_requests_total[30d]))

      # Alert：SLO 即将被打破
      - alert: SLOBudgetBurnTooFast
        expr: slo:http_availability:ratio_30d < 0.999
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "30 天可用性 {{ $value | humanizePercentage }} 低于 SLO 99.9%"
```

---

<a id="s04"></a>

## 04 · SLA —— Service Level Agreement

> **一句话**：SLA = SLO + 违约后果（退款/赔偿），是写在合同里的法律承诺。

| 层级 | 定义 | 制定方 | 违反后果 |
|------|------|-------|---------|
| **SLI** | 衡量指标（如可用性比例） | 工程团队 | 无直接后果 |
| **SLO** | 内部目标（如 99.95%） | 工程 + 产品团队 | 触发 Error Budget 策略 |
| **SLA** | 外部承诺（如 99.9%） | 商务 + 法务 | **退款 / 赔偿** |

> **铁律：SLA 一定宽于 SLO**（内部目标更严格）。如果 SLA 承诺 99.9%，内部 SLO 至少要 99.95%——给自己留缓冲。

```mermaid
graph LR
    SLI["SLI<br/>指标：成功率 = 99.97%"] --> SLO["SLO<br/>内部目标：≥ 99.95%<br/>✅ 达标"]
    SLO --> SLA["SLA<br/>客户承诺：≥ 99.9%<br/>✅ 无需赔偿"]

    SLI2["SLI<br/>指标：成功率 = 99.93%"] --> SLO2["SLO<br/>内部目标：≥ 99.95%<br/>❌ 未达标 → 消耗预算"]
    SLO2 --> SLA2["SLA<br/>客户承诺：≥ 99.9%<br/>✅ 暂未违约"]

    style SLO fill:#d5f5e3,stroke:#27ae60
    style SLO2 fill:#f9e79f,stroke:#f39c12
```

---

<a id="s05"></a>

## 05 · Error Budget —— 错误预算

> **一句话**：Error Budget = 允许你犯错的额度，花完了就冻结发布、专注稳定性。

### 计算公式

```
Error Budget = 1 - SLO

示例：SLO = 99.9%
  → Error Budget = 0.1%
  → 30 天 Error Budget = 30 × 24 × 60 × 0.001 = 43.2 分钟
  → 你有 43.2 分钟的"犯错额度"
```

### Burn Rate（消耗速率）

Burn Rate = Error Budget 的消耗倍速。Burn Rate = 1 表示恰好 30 天用完预算；= 10 表示 3 天就会用完。

**多窗口 Burn Rate 告警**（Google SRE 推荐）：

| 告警级别 | 长窗口 | 短窗口 | Burn Rate | 含义 |
|---------|-------|-------|-----------|------|
| **P1 紧急** | 1h | 5m | 14.4x | 预算 5 小时耗尽，可能是突发故障 |
| **P2 严重** | 6h | 30m | 6x | 预算 5 天耗尽，持续性劣化 |
| **P3 关注** | 3d | 6h | 1x | 按当前速率 30 天恰好耗尽 |

> **WHY 需要多窗口？** 单窗口告警要么太敏感（5 分钟抖动就报警）要么太迟钝（6 小时后才发现）。多窗口组合：短窗口确认"现在确实在出问题"，长窗口确认"不是瞬时抖动"——**两个窗口同时满足才告警**，大幅减少误报。

### 完整 Prometheus Alerting Rules（多窗口 Burn Rate）

```yaml
# prometheus-alerting-rules.yaml
groups:
  - name: error-budget-burn-rate
    rules:
      # 辅助 Recording Rules（不同窗口的错误率）
      - record: slo:error_rate:ratio_rate1h
        expr: 1 - sum(rate(http_requests_total{code!~"5.."}[1h])) / sum(rate(http_requests_total[1h]))
      - record: slo:error_rate:ratio_rate5m
        expr: 1 - sum(rate(http_requests_total{code!~"5.."}[5m])) / sum(rate(http_requests_total[5m]))
      - record: slo:error_rate:ratio_rate6h
        expr: 1 - sum(rate(http_requests_total{code!~"5.."}[6h])) / sum(rate(http_requests_total[6h]))
      - record: slo:error_rate:ratio_rate30m
        expr: 1 - sum(rate(http_requests_total{code!~"5.."}[30m])) / sum(rate(http_requests_total[30m]))

      # P1 紧急：1h burn rate > 14.4x 且 5m burn rate > 14.4x
      - alert: ErrorBudgetBurnP1
        expr: |
          slo:error_rate:ratio_rate1h > (14.4 * 0.001)
          and
          slo:error_rate:ratio_rate5m > (14.4 * 0.001)
        labels:
          severity: critical
        annotations:
          summary: "Error Budget 紧急消耗！Burn Rate 14.4x，预算约 5h 耗尽"
          runbook: "https://wiki.example.com/runbooks/error-budget-p1"

      # P2 严重：6h burn rate > 6x 且 30m burn rate > 6x
      - alert: ErrorBudgetBurnP2
        expr: |
          slo:error_rate:ratio_rate6h > (6 * 0.001)
          and
          slo:error_rate:ratio_rate30m > (6 * 0.001)
        labels:
          severity: warning
        annotations:
          summary: "Error Budget 持续消耗！Burn Rate 6x，预算约 5 天耗尽"
```

### Error Budget Policy 示例

```markdown
## Error Budget Policy

| 预算剩余 | 状态 | 行动 |
|---------|------|------|
| > 50% | 🟢 健康 | 正常迭代，允许实验性发布 |
| 20%~50% | 🟡 警告 | 停止实验性功能，优先修复已知问题 |
| 5%~20% | 🟠 危险 | 冻结非紧急发布，SRE 团队介入 |
| < 5% | 🔴 耗尽 | 全面冻结发布，100% 精力投入稳定性 |
```

> **WHY Error Budget 是 SRE 的核心？** 它把"可靠性 vs 迭代速度"的争论从主观判断变成了**数据驱动**。产品经理说"我要发新功能"，SRE 说"预算快花完了"——看数据说话，不吵架。这与 [渐进式交付](../CICD/渐进式交付.md) 中金丝雀发布的理念一致：用数据（而非直觉）决定是否推进。

### Error Budget 消耗状态机

```mermaid
stateDiagram-v2
    [*] --> Healthy: 预算 > 50%
    Healthy --> Warning: 预算降至 20%~50%
    Warning --> Critical: 预算降至 5%~20%
    Critical --> Exhausted: 预算 < 5%
    Exhausted --> Critical: 稳定性改善
    Critical --> Warning: Error Rate 下降
    Warning --> Healthy: 预算恢复

    Healthy: 🟢 正常迭代
    Warning: 🟡 停止实验性功能
    Critical: 🟠 冻结非紧急发布<br/>SRE 介入
    Exhausted: 🔴 全面冻结发布<br/>100% 稳定性
```

---

<a id="s06"></a>

## 06 · PromQL 深度实战

> **一句话**：PromQL 是 Prometheus 的灵魂——不会 PromQL 等于不会监控。

### rate() vs irate() vs increase()

| 函数 | 算法 | 适用场景 | 注意 |
|------|------|---------|------|
| `rate()` | 区间内**所有样本**的平均增长率 | **Dashboard 展示**（平滑曲线） | 区间至少 4 个采样点（≥ 4 × scrape_interval） |
| `irate()` | 区间内**最后两个样本**的瞬时增长率 | 短期波动检测（毛刺告警） | 容易波动，不适合聚合 |
| `increase()` | = `rate() × 区间秒数` | 统计总增量（如"过去 1 小时处理了多少请求"） | 本质是 rate 的语法糖 |

> **WHY `rate()` 用得最多？** `irate()` 只看最后两个点，一个偶发抖动就会导致曲线剧烈波动；`rate()` 用所有点做线性回归，曲线平滑且能正确处理 Counter 重置。**Dashboard 用 `rate()`，瞬时毛刺告警用 `irate()`**。

### histogram_quantile() 计算 P99

```promql
# 计算 P99 延迟（所有 HTTP 请求）
histogram_quantile(0.99,
  sum by (le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

> **WHY Histogram 比 Summary 好？** Summary 的分位数在客户端计算——不可跨实例聚合（10 个 Pod 的 P99 不能简单平均）。Histogram 存储 bucket 计数，分位数在 Prometheus 服务端计算，**可以跨实例、跨标签聚合**。代价是精度取决于 bucket 边界设置。

### 向量匹配

```promql
# on()：指定匹配标签（只按 instance 匹配）
http_errors / on(instance) http_requests

# ignoring()：忽略某些标签（忽略 method 标签后匹配）
http_errors / ignoring(method) http_requests

# group_left()：多对一匹配（左侧多条匹配右侧一条）
http_errors * on(instance) group_left(region)
  instance_metadata
```

### 十大生产高频 PromQL

```promql
# 1. 服务可用性（5xx 错误率）
1 - sum(rate(http_requests_total{code=~"5.."}[5m]))
    / sum(rate(http_requests_total[5m]))

# 2. P99 延迟
histogram_quantile(0.99,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m])))

# 3. QPS（每秒请求数）
sum(rate(http_requests_total[5m]))

# 4. Pod 内存使用率（接近 OOM 预警）
container_memory_working_set_bytes
  / container_spec_memory_limit_bytes > 0.85

# 5. CPU Throttling 比例（Cgroup 限流检测）
rate(container_cpu_cfs_throttled_periods_total[5m])
  / rate(container_cpu_cfs_periods_total[5m])

# 6. 磁盘 4 小时后是否会满（线性预测）
predict_linear(node_filesystem_avail_bytes[6h], 4*3600) < 0

# 7. Top 5 内存消耗 Pod
topk(5, container_memory_working_set_bytes{container!=""})

# 8. Pod 重启次数（过去 1 小时）
increase(kube_pod_container_status_restarts_total[1h]) > 3

# 9. etcd 写入延迟 P99
histogram_quantile(0.99,
  sum by (le) (rate(etcd_disk_wal_fsync_duration_seconds_bucket[5m])))

# 10. 子查询：5 分钟内 rate 的最大值（检测突发流量）
max_over_time(rate(http_requests_total[1m])[5m:1m])
```

---

<a id="s07"></a>

## 07 · Recording Rules —— 预计算加速

> **一句话**：Recording Rules = 把复杂查询预计算成新指标，Grafana 查询从几十秒变成毫秒级。

### 为什么需要

- Grafana Dashboard 每次刷新都重新算 `rate()` + `histogram_quantile()` → 查询慢
- 多个 Dashboard 重复计算相同表达式 → 浪费 Prometheus CPU
- Recording Rules 把结果预存为新的时间序列

### 命名规范

```
level:metric:operations
```

| 部分 | 含义 | 示例 |
|------|------|------|
| `level` | 聚合级别 | `namespace` / `cluster` / `job` |
| `metric` | 原始指标名 | `http_requests` |
| `operations` | 操作 | `rate5m` / `ratio` / `quantile99` |

### 完整 RecordingRule 示例

```yaml
# recording-rules.yaml
groups:
  - name: http-recording-rules
    interval: 30s              # 每 30 秒计算一次
    rules:
      - record: namespace:http_requests:rate5m
        expr: sum by (namespace) (rate(http_requests_total[5m]))

      - record: namespace:http_errors:ratio_rate5m
        expr: |
          sum by (namespace) (rate(http_requests_total{code=~"5.."}[5m]))
          / sum by (namespace) (rate(http_requests_total[5m]))

      - record: namespace:http_duration:p99_rate5m
        expr: |
          histogram_quantile(0.99,
            sum by (namespace, le) (
              rate(http_request_duration_seconds_bucket[5m])
            )
          )

      - record: cluster:node_cpu:utilization
        expr: |
          1 - avg by (instance) (
            rate(node_cpu_seconds_total{mode="idle"}[5m])
          )
```

---

<a id="s08"></a>

## 08 · 高基数问题 High Cardinality

> **一句话**：高基数 = label 值爆炸（如 user_id），Prometheus 内存会被撑爆。

### 什么是高基数

每个唯一的 label 组合 = 一条时间序列。如果某个 label 的值有百万种（如 `user_id`、`url`、`trace_id`），时间序列数量爆炸：

```
http_requests_total{method="GET", path="/api/v1/users/12345"}
http_requests_total{method="GET", path="/api/v1/users/12346"}
http_requests_total{method="GET", path="/api/v1/users/12347"}
... × 100 万用户 = 100 万条时间序列 😱
```

### Prometheus 内存与高基数的关系

每条时间序列约 **3~4KB 内存**。10 万条 ≈ 400MB（正常），100 万条 ≈ 4GB（需关注），1000 万条 ≈ 40GB（🔴 可能 OOM）。

### 排查工具

```bash
# Prometheus TSDB Status API（查看 top 10 高基数指标）
curl http://prometheus:9090/api/v1/status/tsdb | jq '.data.seriesCountByMetricName[:10]'

# 查看指定 label 的不同值数量
curl 'http://prometheus:9090/api/v1/label/path/values' | jq '.data | length'
```

### 治理手段：metric_relabel_configs

```yaml
# prometheus.yaml — 采集时丢弃高基数 label
scrape_configs:
  - job_name: myapp
    metric_relabel_configs:
      # 删除 user_id label（太高基数）
      - source_labels: [user_id]
        action: labeldrop

      # 将 path 中的动态 ID 替换为占位符
      - source_labels: [path]
        regex: '/api/v1/users/[0-9]+'
        target_label: path
        replacement: '/api/v1/users/:id'

      # 直接丢弃不需要的指标
      - source_labels: [__name__]
        regex: 'go_gc_.*'
        action: drop
```

| 手段 | 效果 | 适用场景 |
|------|------|---------|
| `labeldrop` | 删除高基数 label | `user_id`、`trace_id` |
| `replacement` 正则重写 | 合并动态路径 | `/users/123` → `/users/:id` |
| `action: drop` | 整条指标丢弃 | 不需要的内部指标（`go_gc_*`） |
| **应用侧治理** | 从源头减少 label | 最根本的方案 |

---

<a id="s09"></a>

## 09 · 告警哲学

> **一句话**：好的告警 = 可操作的告警。如果收到告警后不知道该做什么，这条告警就不该存在。

### 告警信号流转

```mermaid
graph LR
    SLI["SLI 指标采集<br/>Prometheus"] --> RULE["告警规则评估<br/>PrometheusRule"]
    RULE -->|"触发"| AM["AlertManager<br/>去重 + 分组 + 静默"]
    AM --> ROUTE{"路由分发"}
    ROUTE -->|"P0/P1"| PAGE["PagerDuty<br/>电话告警"]
    ROUTE -->|"P2"| CHAT["飞书 / Slack<br/>告警频道"]
    ROUTE -->|"P3"| TICKET["工单系统<br/>下个工作日处理"]

    style PAGE fill:#fadbd8,stroke:#e74c3c
    style CHAT fill:#f9e79f,stroke:#f39c12
    style TICKET fill:#d5f5e3,stroke:#27ae60
```

### 基于症状 vs 基于原因

| 类型 | 示例 | 优点 | 缺点 |
|------|------|------|------|
| **症状告警** | "P99 延迟 > 500ms" | 直接反映用户痛点 | 不知道根因 |
| **原因告警** | "MySQL CPU > 90%" | 定位精确 | 可能 CPU 高但用户无感 |

> **最佳实践**：**告警基于症状，排查基于原因**。P99 飙高了 → 触发告警 → Dashboard 下钻看是 MySQL 慢查询还是网络抖动。症状告警减少噪音（CPU 高不一定要告警），原因告警用于根因分析。

### 告警分级

| 级别 | 影响范围 | 响应时间 | 示例 | 通知方式 |
|------|---------|---------|------|---------|
| **P0** | 全站不可用 | 立即（< 5min） | 核心服务全挂 | 电话 + PagerDuty |
| **P1** | 核心功能受损 | 15 分钟内 | 支付成功率下降 | 飞书/Slack 紧急频道 |
| **P2** | 非核心功能受损 | 1 小时内 | 搜索推荐异常 | 飞书/Slack 普通频道 |
| **P3** | 潜在风险 | 下个工作日 | 磁盘使用率 > 80% | 邮件 / 工单 |

### 好告警的标准

```yaml
# 好告警 = 可操作 + 有 Runbook 链接
- alert: PaymentSuccessRateLow
  expr: |
    sum(rate(payment_total{status="success"}[5m]))
    / sum(rate(payment_total[5m])) < 0.995
  for: 3m
  labels:
    severity: critical
    team: payment
  annotations:
    summary: "支付成功率 {{ $value | humanizePercentage }} 低于 99.5%"
    runbook: "https://wiki.example.com/runbooks/payment-success-rate"
    dashboard: "https://grafana.example.com/d/payment/overview"
```

> 告警里带 **Runbook 链接**（操作手册）和 **Dashboard 链接**——收到告警后，值班人员直接点链接，不用自己猜该看哪里。

---

<a id="s10"></a>

## 10 · 知识地图

| 本文主题 | 关联笔记 | 连接点 |
|---------|---------|--------|
| Prometheus 架构 + ServiceMonitor | [安全与可观测性](../kubernetes/安全与可观测性.md) | 本文 PromQL 是其监控体系的查询语言 |
| SLO 驱动的发布决策 | [渐进式交付](../CICD/渐进式交付.md) | 金丝雀发布用 SLI 指标判定是否推进 |
| Error Budget 冻结发布 | [发布策略与资源管理](../kubernetes/发布策略与资源管理.md) | 预算耗尽时冻结滚动更新 |
| 自定义 HPA 指标 | [大模型推理平台](../系统设计/大模型推理平台.md) | KEDA 用 PromQL 查询排队深度触发扩缩容 |
| Recording Rules 性能 | [Kube-APIServer 与 etcd](../kubernetes/Kube-APIServer%20与%20etcd.md) | 高基数查询可能压垮 Prometheus，类似 etcd 压力 |
| 告警 Runbook | [GitOps与ArgoCD深度](../CICD/GitOps与ArgoCD深度.md) | Runbook 存 Git，版本化管理 |
| 基础设施 USE 方法 | [安全与可观测性](../kubernetes/安全与可观测性.md) | Node Exporter + DCGM Exporter 提供 USE 指标 |
| Helm 部署监控规则 | [扩展模式与配置管理](../kubernetes/扩展模式与配置管理.md) | PrometheusRule CRD 通过 Helm Chart 部署 |
| 有状态服务 SLO | [有状态与大模型部署回滚](../CICD/有状态与大模型部署回滚.md) | StatefulSet 服务的 SLO 设计更复杂 |

---

[← 上一篇 · 身份治理、合规审计与零信任](../CICD/安全治理与合规.md) · [本单元目录](../../CATALOG.md#unit-11) · [下一篇 · OpenTelemetry 与分布式追踪 →](OpenTelemetry生产实战.md)
