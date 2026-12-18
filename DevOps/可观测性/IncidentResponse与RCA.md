# 事件处置与根因分析

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [11 可观测性与可靠性](../../CATALOG.md#unit-11) · 第 06 课

> **学习目标**　从故障时间线中区分止损措施和长期改进。

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 全景图](#s01)
- [02 · Incident Response 目标与标准流程](#s02)
- [03 · Triage 与 Mitigation](#s03)
- [04 · RCA 与 Postmortem](#s04)
- [05 · 告警工程](#s05)
- [06 · On-Call 与事故指挥系统](#s06)
- [07 · 事故自动化与 SLO/Error Budget](#s07)
- [08 · 事故数据分析与完整案例](#s08)
- [09 · 知识地图](#s09)

</details>

> **延伸阅读**　[Kubernetes生产排障Runbook](../kubernetes/Kubernetes生产排障Runbook.md) · [Linux网络与系统排障](../操作系统/Linux网络与系统排障.md) · [混沌工程与故障注入](混沌工程与故障注入.md) · [可观测性](OpenTelemetry生产实战.md) · [系统设计](../系统设计/百万并发秒杀系统.md)

---

<a id="s01"></a>

## 01 · 全景图

### 事故生命周期

```mermaid
flowchart LR
    D["🚨 Detection<br/>告警 / 用户反馈"] --> T["🔍 Triage<br/>分级 / 指派"]
    T --> M["🩹 Mitigation<br/>止血恢复"]
    M --> R["🔧 Resolution<br/>根因修复"]
    R --> P["📝 Postmortem<br/>复盘改进"]
    P --> PR["🛡️ Prevention<br/>混沌 / SLO"]
    PR -.->|"反馈闭环"| D

    style D fill:#e74c3c,stroke:#c0392b,color:#fff
    style T fill:#f39c12,stroke:#e67e22,color:#fff
    style M fill:#3498db,stroke:#2980b9,color:#fff
    style R fill:#9b59b6,stroke:#8e44ad,color:#fff
    style P fill:#2ecc71,stroke:#27ae60,color:#fff
    style PR fill:#2ecc71,stroke:#27ae60,color:#fff
```

### 故障分级速查表

| 级别 | 影响范围 | 响应时间 | 升级链 | 沟通要求 |
|------|---------|---------|--------|---------|
| 💀 **P0** | 全站不可用 / 数据丢失 / 安全事故 | **立即** | IC → VP Eng → CTO | 每 15min 全员同步，Status Page 更新 |
| 🚨 **P1** | 核心功能大面积不可用 | **15min** | IC → Eng Manager | 每 30min 同步，Slack 频道更新 |
| ⚠️ **P2** | 部分功能异常，有 workaround | **1h** | On-Call → Team Lead | 工单跟踪，日内更新 |
| 🔔 **P3** | 小范围 / 非核心功能 | **工作时间** | On-Call 自行处理 | 工单跟踪 |

分级考虑维度：**影响用户数** · **是否核心路径** · **是否有数据损坏风险** · **是否有 workaround** · **影响是否还在扩大**

---

<a id="s02"></a>

## 02 · Incident Response 目标与标准流程

线上故障处理不是为了证明谁对谁错，核心目标是 **MTTR 最小化**——按优先级完成三件事：

```text
1. 降低用户影响（Mitigate）
2. 恢复服务（Resolve）
3. 找到并消除根因（Prevent）
```

🔑 **顺序不能反**：先止血 → 再定位 → 再修复 → 再复盘。

❌ **错误做法**：服务还在 500，工程师还在研究源码为什么这样写。

✅ **正确做法**：先 rollback / scale out / disable feature / traffic shift，恢复后再做深度 RCA。

### 标准处理流程

```text
Detection → Triage → Mitigation → Resolution → Postmortem → Prevention
```

| 阶段 | 要做什么 | 输出产物 | 时间目标 |
|------|---------|---------|---------|
| 🚨 **Detection** | 发现问题 | 告警、用户反馈、Dashboard 异常 | MTTD < 5min |
| 🔍 **Triage** | 判断影响面和优先级 | Severity、Owner、Incident Channel | < 10min |
| 🩹 **Mitigation** | 先恢复服务 | 回滚、扩容、切流、降级 | < 30min（P0） |
| 🔧 **Resolution** | 修复根因 | Patch、配置修复、资源调整 | 当日内 |
| 📝 **Postmortem** | 复盘总结 | Timeline、RCA、Action Items | 48h 内完成 |
| 🛡️ **Prevention** | 防复发 | Runbook、告警、测试、混沌实验 | Sprint 内跟踪 |

---

<a id="s03"></a>

## 03 · Triage 与 Mitigation

收到告警后，**不要立即开始排查代码**，先用 **Triage 六问法** 建立全局认知：

| # | 问题 | 目的 |
|---|------|------|
| 1 | 影响范围多大？一个用户、一个 AZ、一个服务还是全站？ | 确定 blast radius |
| 2 | 从什么时候开始？是否和发布 / 配置变更重合？ | 判断变更相关性 |
| 3 | 错误率、延迟、饱和度变化如何？ | 量化影响程度 |
| 4 | 有没有简单止血手段？回滚 / 扩容 / 切流 / 降级？ | 快速止血决策 |
| 5 | 谁是 Incident Commander？谁负责沟通？谁负责排查？ | 明确角色分工 |
| 6 | 是否需要升级到 P0/P1？ | 触发升级流程 |

### 止血手段决策表

| 场景 | 止血方式 | 典型命令 / 操作 | 风险提醒 |
|------|---------|----------------|---------|
| 新版本导致错误率升高 | **回滚** | `kubectl rollout undo deploy/xxx` / ArgoCD rollback | ⚠️ 确认数据库 schema 兼容 |
| 流量突增 | **扩容 + 限流** | `kubectl scale deploy/xxx --replicas=20` + Nginx rate limit | ⚠️ 数据库连接池是否够 |
| 下游依赖慢 | **降级 / 熔断** | Feature Flag 关闭依赖 / Circuit Breaker open | ⚠️ 降级后功能缺失的用户感知 |
| 单 AZ 故障 | **DNS 切流** | Route53 权重调整 / GLB failover | ⚠️ 另一 AZ 容量是否足够 |
| 数据库压力高 | **降级非核心查询** | 只读模式 / 关闭后台批量任务 | ⚠️ 写入队列堆积 |
| K8s 节点异常 | **隔离 + 替换** | `kubectl cordon` + `kubectl drain` | ⚠️ PDB 限制可能阻止驱逐 |
| 配置错误导致异常 | **Feature Flag** | LaunchDarkly / ConfigMap 回滚 | ⚠️ 缓存可能延迟生效 |
| 证书过期 | **紧急续签** | cert-manager 手动触发 / 手动替换证书 | ⚠️ 多个 endpoint 都要更新 |

### 止血原则

> "止血动作要 **低风险、可回滚、可验证**。宁可选择效果稍差但安全的手段，也不要冒险做大范围变更。"

**止血完成标准**：
- ✅ 错误率回到基线
- ✅ 延迟恢复正常
- ✅ 用户反馈停止
- ✅ Dashboard 指标确认

---

<a id="s04"></a>

## 04 · RCA 与 Postmortem

### 5 Whys 方法

RCA 不是写"因为代码 bug"。**要追到系统层根因**——为什么系统允许这个错误进入生产？

```text
问题：API 5xx 飙升
Why1：后端 Pod 大量重启
Why2：Pod OOMKilled
Why3：新版本读取大文件导致 page cache 增长
Why4：memory limit 没考虑 page cache
Why5：压测环境没有覆盖大文件加载场景
```

❌ **差的 Action Item**：

```text
修复代码 bug
```

✅ **好的 Action Items**：

```text
1. 调整 memory limit 和 request（Owner: SRE, Due: 3 days）
2. 增加大文件加载压测场景（Owner: QA, Due: 1 week）
3. 增加 OOMKilled 告警规则（Owner: SRE, Due: 3 days）
4. Runbook 加入 page cache 排查步骤（Owner: SRE, Due: 1 week）
5. 发布前增加 canary 观察窗口至 30min（Owner: DevOps, Due: 1 week）
```

### 根因分类体系

| 分类 | 占比（行业参考） | 典型案例 |
|------|----------------|---------|
| 🧑‍💻 **代码缺陷** | ~35% | 内存泄漏、并发竞争、未处理异常 |
| ⚙️ **配置变更** | ~25% | 错误的环境变量、资源 limit 不足、Feature Flag 误开 |
| 🏗️ **基础设施** | ~20% | 云厂商故障、磁盘满、证书过期、网络分区 |
| 👤 **人为操作** | ~10% | 误删资源、跳过发布流程、手动修改生产数据 |
| 🌐 **第三方依赖** | ~10% | 外部 API 不可用、CDN 故障、DNS 提供商异常 |

### 增强版 Postmortem 模板

```markdown
# Postmortem: [YYYY-MM-DD] [服务名] [简要描述]

## 概要
- **严重级别**：P0 / P1 / P2
- **持续时间**：XX minutes（发现到恢复）
- **影响范围**：X% 用户受影响，Y 个请求失败
- **Incident Commander**：@name
- **Postmortem Owner**：@name

## Timeline（UTC）
| 时间 | 事件 |
|------|------|
| 10:00 | 部署 v2.3.1 到生产环境 |
| 10:02 | Alertmanager 触发 5xx burn rate > 14x |
| 10:05 | On-Call 确认，开设 #inc-20260115-api-5xx 频道 |
| 10:08 | Triage：识别到 10:00 部署高度相关 |
| 10:12 | 决策：rollback 到 v2.3.0 |
| 10:20 | 错误率恢复正常 |
| 10:45 | 根因确认：新版本解析大 payload 时未限制内存 |

## Root Cause
[详细技术描述根因，不是一句话]

## 5 Whys
1. Why: ...
2. Why: ...
3. Why: ...
4. Why: ...
5. Why: ...

## What Went Well ✅
- 告警在 2 分钟内触发
- Rollback 在 8 分钟内完成
- IC 明确，沟通顺畅

## What Went Wrong ❌
- Canary 观察窗口太短（5min → 应该 30min）
- 没有内存回归测试
- Runbook 中缺少 OOM 排查步骤

## Where We Got Lucky 🍀
- 故障发生在低流量时段

## Action Items
| # | 内容 | Owner | Due Date | Status |
|---|------|-------|----------|--------|
| 1 | 增加内存回归测试 | @dev | 2026-01-22 | TODO |
| 2 | 延长 Canary 观察窗口到 30min | @sre | 2026-01-20 | TODO |
| 3 | 增加 OOMKilled 告警规则 | @sre | 2026-01-20 | TODO |
| 4 | 更新 Runbook | @sre | 2026-01-25 | TODO |
```

### Blameless 文化

> **核心理念**：不追责"谁写错了"，而是追问"**为什么系统允许这个错误进入生产**"。

**Blameless 三原则**：
1. **假设善意**：每个人在当时的信息条件下做出了合理决策
2. **关注系统**：改进流程和工具，而不是惩罚个人
3. **鼓励透明**：只有不追责，才能获得真实的信息

**反面教材**：❌"这个 bug 是小王写的，要小王注意" → ✅"Code Review 流程需要增加 memory-safety checklist"

---

<a id="s05"></a>

## 05 · 告警工程

### 告警金字塔

```mermaid
graph TD
    A["🎯 SLO-based Alert<br/>Error Budget Burn Rate<br/>最高价值 · 最少数量"] --> B["🩺 Symptom Alert<br/>5xx Rate · Latency P99<br/>用户可感知的症状"]
    B --> C["🔩 Cause Alert<br/>CPU > 90% · Disk > 85%<br/>底层原因指标"]

    style A fill:#e74c3c,stroke:#c0392b,color:#fff
    style B fill:#f39c12,stroke:#e67e22,color:#fff
    style C fill:#3498db,stroke:#2980b9,color:#fff
```

> 🔑 **原则**：**SLO 告警 > 症状告警 > 原因告警**。优先告警用户可感知的问题，而非底层指标。

### 告警分级与动作

| 告警级别 | 触发条件 | 通知方式 | 响应动作 |
|---------|---------|---------|---------|
| 🔴 **Critical** | SLO burn rate > 14x（2h 耗尽月 budget） | PagerDuty 电话 + Slack | 立即响应，开设 Incident Channel |
| 🟠 **Warning** | SLO burn rate > 6x（8h 耗尽月 budget） | Slack + 邮件 | 15min 内确认，评估是否需要止血 |
| 🟡 **Info** | CPU > 80% / Disk > 70% | Slack 频道 | 工作时间处理，创建工单 |
| ⚪ **Low** | 非核心服务降级 | Dashboard 可见 | 下次 Sprint 规划 |

### Alertmanager 配置示例

```yaml
# alertmanager.yml
global:
  resolve_timeout: 5m
  pagerduty_url: 'https://events.pagerduty.com/v2/enqueue'

route:
  receiver: 'default-slack'
  group_by: ['alertname', 'cluster', 'namespace']
  group_wait: 30s        # 等待聚合同组告警
  group_interval: 5m     # 同组告警发送间隔
  repeat_interval: 4h    # 未解决告警重复通知间隔
  routes:
    # P0/P1: 电话 + Slack
    - match:
        severity: critical
      receiver: 'pagerduty-critical'
      group_wait: 10s
      repeat_interval: 5m
    # P2: Slack
    - match:
        severity: warning
      receiver: 'slack-warning'
      repeat_interval: 1h
    # 静默非核心告警（夜间）
    - match_re:
        alertname: '(NonCoreServiceDown|BatchJobSlow)'
      receiver: 'slack-low'
      repeat_interval: 12h

# 告警抑制：避免级联告警风暴
inhibit_rules:
  # 节点宕机时，抑制该节点上所有 Pod 告警
  - source_match:
      alertname: 'NodeDown'
    target_match_re:
      alertname: '(PodCrashLooping|PodNotReady|ContainerOOM)'
    equal: ['node']
  # 集群不可用时，抑制所有服务告警
  - source_match:
      alertname: 'ClusterUnreachable'
    target_match_re:
      alertname: '.+'
    equal: ['cluster']

receivers:
  - name: 'pagerduty-critical'
    pagerduty_configs:
      - service_key: '<PD_SERVICE_KEY>'
        severity: critical
        details:
          runbook: '{{ .CommonAnnotations.runbook_url }}'
  - name: 'slack-warning'
    slack_configs:
      - api_url: '<SLACK_WEBHOOK>'
        channel: '#alerts-warning'
  - name: 'slack-low'
    slack_configs:
      - api_url: '<SLACK_WEBHOOK>'
        channel: '#alerts-low'
  - name: 'default-slack'
    slack_configs:
      - api_url: '<SLACK_WEBHOOK>'
        channel: '#alerts-default'
```

### 告警治理指标

| 指标 | 健康值 | 说明 |
|------|--------|------|
| **Alert:Incident Ratio** | < 5:1 | 每 5 条告警应产生至少 1 个真实事故 |
| **噪音告警占比** | < 10% | 无需人工处理的告警比例 |
| **告警覆盖率** | > 90% | P0/P1 事故中有告警先于用户反馈 |
| **MTTA**（Mean Time to Acknowledge） | < 5min | On-Call 确认告警的平均时间 |
| **告警 Runbook 覆盖率** | 100% | 每条 Critical/Warning 告警必须有 Runbook |

### PromQL: SLO Burn Rate 告警规则

```yaml
# prometheus-rules.yml
groups:
  - name: slo-burn-rate
    rules:
      # 快速燃烧告警：2h 内耗尽月 Error Budget → Critical
      - alert: SLOBurnRateCritical
        expr: |
          (
            sum(rate(http_requests_total{code=~"5.."}[5m]))
            /
            sum(rate(http_requests_total[5m]))
          ) > (14 * 0.001)
          and
          (
            sum(rate(http_requests_total{code=~"5.."}[1h]))
            /
            sum(rate(http_requests_total[1h]))
          ) > (14 * 0.001)
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "SLO burn rate 14x - Error Budget 将在 2h 内耗尽"
          runbook_url: "https://wiki.example.com/runbook/slo-burn-rate"
          dashboard: "https://grafana.example.com/d/slo-overview"

      # 慢速燃烧告警：3d 内耗尽月 Error Budget → Warning
      - alert: SLOBurnRateWarning
        expr: |
          (
            sum(rate(http_requests_total{code=~"5.."}[30m]))
            / sum(rate(http_requests_total[30m]))
          ) > (3 * 0.001)
          and
          (
            sum(rate(http_requests_total{code=~"5.."}[6h]))
            / sum(rate(http_requests_total[6h]))
          ) > (3 * 0.001)
        for: 15m
        labels:
          severity: warning
```

---

<a id="s06"></a>

## 06 · On-Call 与事故指挥系统

### 值班制度设计

| 模式 | 适用场景 | 优点 | 缺点 |
|------|---------|------|------|
| **Primary + Secondary** | 中小团队（5-10 人） | 简单、有 backup | 主力压力大 |
| **Follow-the-Sun** | 跨时区全球团队 | 无人值夜班 | 交接成本高 |
| **按服务轮值** | 大型微服务团队 | 每人只关注熟悉的服务 | 全局视野不足 |

### 升级策略

```text
0min   → On-Call Primary 收到 PagerDuty 通知
5min   → 未确认 → 自动升级到 Secondary
15min  → 未确认 → 自动升级到 Team Lead
30min  → 未确认 → 自动升级到 Engineering Manager
60min  → 未解决 → IC 必须同步 VP Engineering
```

### On-Call 交接 Checklist

**上任检查**：PagerDuty 调度生效 · VPN/手机通知开启 · 查看近 24h 告警趋势 · 了解进行中变更 · 阅读上一位交接笔记

**交接传递**：过去一周活跃告警总结 · 待处理工单 · 近期已知风险（大促/迁移/证书到期）· 临时 workaround

**On-Call 补偿**：每轮值班 = 1 天调休 · 夜间（22:00-08:00）响应额外半天 · PagerDuty analytics 追踪公平性

### 事故指挥系统（ICS）角色架构

```mermaid
graph TD
    IC["🎖️ Incident Commander<br/>总指挥"] --> OPS["⚙️ Operations Lead<br/>技术排查"]
    IC --> COMMS["📢 Comms Lead<br/>对外沟通"]
    IC --> SCRIBE["📝 Scribe<br/>记录 Timeline"]
    OPS --> SME1["👩‍💻 SME: Backend"]
    OPS --> SME2["👨‍💻 SME: Infra"]
    OPS --> SME3["🧑‍💻 SME: Database"]

    style IC fill:#e74c3c,stroke:#c0392b,color:#fff
    style OPS fill:#3498db,stroke:#2980b9,color:#fff
    style COMMS fill:#f39c12,stroke:#e67e22,color:#fff
    style SCRIBE fill:#9b59b6,stroke:#8e44ad,color:#fff
    style SME1 fill:#2ecc71,stroke:#27ae60,color:#fff
    style SME2 fill:#2ecc71,stroke:#27ae60,color:#fff
    style SME3 fill:#2ecc71,stroke:#27ae60,color:#fff
```

### 角色职责表

| 角色 | 职责 | 不应该做 |
|------|------|---------|
| 🎖️ **IC** | 控节奏、做决策、分配任务、判断升级 | ❌ 亲自写代码修 bug |
| ⚙️ **Ops Lead** | 技术判断、根因分析、执行止血操作 | ❌ 管沟通和通知 |
| 📢 **Comms Lead** | 更新 Status Page / Slack / 邮件，通知 stakeholder | ❌ 参与技术排查 |
| 📝 **Scribe** | 记录 timeline、关键决策、操作命令 | ❌ 做技术判断 |

> 🔑 小团队可以一人多职，但 **IC 职责必须明确指派**，避免多人混乱排查。

### ICS 沟通协议

| 项目 | 标准 |
|------|------|
| **Slack 频道命名** | `#inc-YYYYMMDD-简要描述`（如 `#inc-20260115-api-5xx`） |
| **Bridge Call** | P0/P1 立即开 Zoom/Meet，链接置顶在频道 |
| **Status Page** | 每 15min 更新（P0）/ 30min（P1） |
| **Stakeholder 通知** | IC 决定通知范围：PM、CS、Legal（安全事故） |
| **结束宣言** | IC 在频道宣布 "Incident resolved at HH:MM UTC"，链接 Postmortem |

---

<a id="s07"></a>

## 07 · 事故自动化与 SLO/Error Budget

### 自动止血脚本示例

```bash
#!/usr/bin/env bash
# emergency-scale.sh — HPA 紧急扩容脚本
set -euo pipefail
NAMESPACE="${1:?Usage: $0 <namespace> <deployment> <replicas>}"
DEPLOYMENT="${2:?}" ; TARGET="${3:?}"

echo "🚨 Emergency scale: ${NAMESPACE}/${DEPLOYMENT} → ${TARGET} replicas"

# Step 1: 暂停 HPA 防止缩容
CURRENT_MIN=$(kubectl get hpa "${DEPLOYMENT}" -n "${NAMESPACE}" -o jsonpath='{.spec.minReplicas}')
kubectl patch hpa "${DEPLOYMENT}" -n "${NAMESPACE}" \
  --type merge -p "{\"spec\":{\"minReplicas\":${TARGET}}}"

# Step 2: 扩容 + 等待 Ready
kubectl scale deploy "${DEPLOYMENT}" -n "${NAMESPACE}" --replicas="${TARGET}"
kubectl rollout status deploy/"${DEPLOYMENT}" -n "${NAMESPACE}" --timeout=300s

# Step 3: 验证
READY=$(kubectl get deploy "${DEPLOYMENT}" -n "${NAMESPACE}" -o jsonpath='{.status.readyReplicas}')
echo "✅ Ready: ${READY}/${TARGET}"
echo "⚠️  事后恢复: kubectl patch hpa ${DEPLOYMENT} -n ${NAMESPACE} --type merge -p '{\"spec\":{\"minReplicas\":${CURRENT_MIN}}}'"
```

### 自动化决策树

| 场景 | 是否自动化 | 理由 |
|------|----------|------|
| Pod CrashLoopBackOff 自动重启 | ✅ **K8s 内置** | restartPolicy: Always 默认处理 |
| HPA 基于 CPU/QPS 自动扩容 | ✅ **自动** | 常规流量波动 |
| 超过阈值自动回滚 | ⚠️ **半自动** | Argo Rollouts AnalysisRun 可自动 abort |
| 数据库 failover | ⚠️ **半自动** | RDS Multi-AZ 自动，但需验证应用重连 |
| 跨区域流量切换 | ❌ **人工决策** | 影响面大，需 IC 确认 |
| 删除 PVC / 有状态资源 | ❌ **人工决策** | 数据丢失风险不可逆 |

### Kubernetes 自愈机制

| 机制 | 作用 | 配置关键点 |
|------|------|----------|
| **Liveness Probe** | 检测死锁 / 僵死，自动重启 | `initialDelaySeconds` 足够大，避免启动慢的应用被杀 |
| **Readiness Probe** | 流量摘除，不杀 Pod | 与 Liveness 分开配置，避免级联重启 |
| **PDB** | 保证最小可用数 | `minAvailable` 或 `maxUnavailable`，防止 drain 杀太多 |
| **Pod Disruption Budget** | 保护自愿中断 | 至少保留 1 个 ready Pod |
| **Resource Limits** | 防止单 Pod 耗尽节点资源 | 设置合理的 request/limit ratio |

### SLI / SLO / SLA 与 Error Budget

| 概念 | 定义 | 示例 |
|------|------|------|
| **SLI**（Service Level Indicator） | 量化指标，衡量服务质量 | 请求成功率、P99 延迟 |
| **SLO**（Service Level Objective） | 内部目标，SLI 的期望范围 | 成功率 ≥ 99.9%、P99 < 200ms |
| **SLA**（Service Level Agreement） | 对外合同承诺，违反有赔偿 | 成功率 ≥ 99.5%，否则赔信用额度 |

> 🔑 **SLO 一定严于 SLA**——SLO 是内部警戒线，SLA 是对外底线。

### Error Budget 速算表

| SLO | 月度 Error Budget | 季度 | 年度 |
|-----|-------------------|------|------|
| **99%** | 7h 12min | 21h 36min | 3d 15h 36min |
| **99.9%** | 43.8min | 2h 11min | 8h 46min |
| **99.95%** | 21.9min | 1h 5min | 4h 23min |
| **99.99%** | 4.38min | 13.1min | 52.6min |

```text
Error Budget = (1 - SLO) × 时间窗口
例：99.9% SLO，月度 = (1 - 0.999) × 30天 × 24h × 60min = 43.2min
```

### Error Budget 消耗与冻结发布

```mermaid
graph LR
    A["📊 Error Budget 100%"] -->|"正常消耗"| B["⚠️ Budget < 50%"]
    B -->|"减速发布"| C["🚨 Budget < 25%"]
    C -->|"冻结变更"| D["💀 Budget = 0%"]
    D -->|"仅允许可靠性改进"| E["🔧 Reliability Sprint"]
    E -->|"Budget 恢复"| A

    style A fill:#2ecc71,stroke:#27ae60,color:#fff
    style B fill:#f39c12,stroke:#e67e22,color:#fff
    style C fill:#e74c3c,stroke:#c0392b,color:#fff
    style D fill:#9b59b6,stroke:#8e44ad,color:#fff
    style E fill:#3498db,stroke:#2980b9,color:#fff
```

**Error Budget 政策**：
- **Budget > 50%**：正常发布节奏，鼓励创新
- **Budget 25%-50%**：减速发布，增加 canary 观察时间
- **Budget < 25%**：冻结非关键变更，优先修复可靠性
- **Budget 耗尽**：完全冻结功能发布，进入 Reliability Sprint

---

<a id="s08"></a>

## 08 · 事故数据分析与完整案例

### 核心指标定义

| 指标 | 全称 | 定义 | 计算 |
|------|------|------|------|
| **MTTD** | Mean Time to Detect | 从故障发生到被发现的平均时间 | 告警时间 - 故障开始时间 |
| **MTTA** | Mean Time to Acknowledge | 从告警到 On-Call 确认的平均时间 | 确认时间 - 告警时间 |
| **MTTR** | Mean Time to Recover | 从故障发生到服务恢复的平均时间 | 恢复时间 - 故障开始时间 |
| **MTTF** | Mean Time to Failure | 两次故障之间的正常运行时间 | 总正常运行时间 / 故障次数 |
| **MTBF** | Mean Time Between Failures | 两次故障之间的总时间（含修复） | MTTF + MTTR |

```text
MTTR = MTTD + MTTA + MTTMitigate
                ↑        ↑          ↑
            检测时间   确认时间    止血时间

优化 MTTR 的三个杠杆：
1. 缩短 MTTD → 更好的告警覆盖、SLO-based alerting
2. 缩短 MTTA → PagerDuty 自动升级、On-Call 制度
3. 缩短 MTTMitigate → Runbook、自动止血、快速回滚
```

### 事故趋势分析 Dashboard 指标

| Dashboard 面板 | 数据源 | 用途 |
|---------------|--------|------|
| 月度事故数量趋势 | 事故管理系统 | 整体可靠性趋势 |
| P0/P1 按根因分类 | Postmortem 数据 | 发现系统性问题 |
| MTTD / MTTR 趋势 | 告警 + 事故系统 | 评估响应能力改善 |
| 告警噪音比 | Alertmanager | 告警工程健康度 |
| Error Budget 消耗 | Prometheus SLO | 发布节奏决策 |
| 重复事故率 | Postmortem AI 分类 | Action Item 执行效果 |

### 完整 Postmortem 案例：数据库连接池耗尽

以下是一个完整的 P0 事故 Postmortem 示例：

```markdown
# Postmortem: 2026-01-15 全站 502 — 数据库连接池耗尽

## 概要
- **严重级别**：P0
- **持续时间**：38 minutes（10:02 UTC - 10:40 UTC）
- **影响范围**：100% API 请求返回 502，约 12,000 用户受影响
- **Incident Commander**：@alice
- **Postmortem Owner**：@bob

## Timeline（UTC）
| 时间 | 事件 |
|------|------|
| 09:45 | 营销团队启动促销邮件推送，预计 50 万用户 |
| 10:02 | Alert: `SLOBurnRateCritical` 触发，QPS 从 500 飙升到 3,000 |
| 10:05 | On-Call @bob 确认，开设 `#inc-20260115-502-全站`，角色分配完成 |
| 10:10 | Ops 发现: API Pod 日志 `ERROR: too many connections` |
| 10:12 | 确认 RDS 活跃连接达到 max_connections=200 上限 |
| 10:14 | 止血 1: 扩容 Pod 无效（更多 Pod = 更多连接）|
| 10:16 | 止血 2: 关闭后台任务释放 30 连接，5xx 降到 40% |
| 10:22 | 止血 3: 提升 RDS max_connections 到 400 |
| 10:32 | 参数生效，5xx 率降到 0.1% |
| 10:40 | IC 宣布 Incident Resolved |

## Root Cause
API 服务使用 PgBouncer 作为连接池，但 PgBouncer 的 `default_pool_size=20`
配置是按单 Pod 设计的。当 HPA 将 API Pod 从 5 个扩到 15 个时，
总连接需求 = 15 × 20 = 300，超过了 RDS `max_connections=200` 的限制。
正常流量下 5 个 Pod × 20 = 100 连接在安全范围内，但促销流量触发
HPA 扩容后，连接池总需求超出数据库上限，导致新连接全部被拒绝。

## 5 Whys
1. **Why 全站 502？** → API Pod 无法获取数据库连接，所有请求返回 500
2. **Why 无法获取连接？** → RDS 活跃连接达到 max_connections 上限
3. **Why 连接耗尽？** → HPA 扩容后，Pod 数 × pool_size > max_connections
4. **Why 没有限制总连接数？** → PgBouncer 部署在每个 Pod 内（sidecar），无全局连接池
5. **Why 没有发现这个问题？** → 压测时未模拟 HPA 扩容场景下的连接池行为

## What Went Well ✅
- SLO burn rate 告警在 2 分钟内触发
- IC 在 3 分钟内完成角色分配
- Comms Lead 每 10 分钟更新 Status Page

## What Went Wrong ❌
- 营销邮件推送未通知 SRE 团队
- PgBouncer sidecar 模式无法全局限制连接数
- max_connections 无告警
- 第一次止血尝试（扩容）反而加重了问题

## Where We Got Lucky 🍀
- RDS Multi-AZ failover 只用了 6 分钟（SLA 是 15 分钟）
- 故障发生在工作时间，IC 快速就位

## Action Items
| # | 内容 | Owner | Due Date | Status |
|---|------|-------|----------|--------|
| 1 | 部署独立 PgBouncer 集群替代 sidecar 模式 | @bob | 2026-01-30 | IN PROGRESS |
| 2 | 添加 `pg_stat_activity` 连接数告警（>80% 触发 Warning） | @sre | 2026-01-18 | DONE |
| 3 | 建立营销活动与 SRE 联动流程（提前 48h 通知） | @pm | 2026-01-25 | TODO |
| 4 | 压测增加 HPA 扩容场景下的连接池测试 | @qa | 2026-02-01 | TODO |
| 5 | Runbook 增加"扩容前检查数据库连接上限"步骤 | @sre | 2026-01-20 | TODO |
| 6 | HPA maxReplicas 设置需考虑下游连接池上限 | @sre | 2026-01-22 | TODO |

## Lessons Learned
> 扩容不是万能药。当瓶颈在下游有状态资源（数据库/消息队列）时，
> 盲目扩容无状态服务反而会加重下游压力。止血决策需要先判断瓶颈在哪一层。
```

---

<a id="s09"></a>

## 09 · 知识地图

```text
Incident Response 与 RCA
├── 故障分级 → P0-P3 定义 · 升级策略 · Kubernetes生产排障Runbook
├── 标准流程 → Detection · Triage · Mitigation · Resolution · Postmortem
│   ├── Triage 六问法 → 影响面 · 变更相关 · 止血方向
│   └── 止血手段 → 回滚 · 扩容 · 降级 · 限流 · DNS切流 · Feature Flag
├── RCA → 5 Whys · 根因分类 · 可观测性
├── Postmortem → Blameless 文化 · 模板 · Action Items 跟踪
├── 告警工程 → 告警金字塔 · Alertmanager · PagerDuty · Prometheus与监控体系
│   ├── 告警分级 → Critical/Warning/Info/Low
│   ├── 聚合与抑制 → group_by · inhibit_rules · silences
│   └── 治理指标 → alert:incident ratio · MTTA · Runbook 覆盖率
├── On-Call → Primary+Secondary · Follow-the-Sun · 升级策略 · 交接 Checklist
├── 事故指挥 → IC · Ops Lead · Comms Lead · Scribe · 系统设计
├── 事故自动化 → 自动扩容 · 自动回滚 · K8s 自愈 · Kubernetes生产排障Runbook
├── SLO/SLA → SLI/SLO/SLA 区别 · Error Budget · Burn Rate Alert
│   └── Error Budget 政策 → 冻结发布 · Reliability Sprint
├── 事故数据 → MTTD/MTTA/MTTR/MTTF/MTBF · 趋势分析
└── 混沌工程 → 故障注入 · Game Day · 混沌工程与故障注入
```

---

[← 上一篇 · 告警规则与应急响应](告警工程与应急响应.md) · [本单元目录](../../CATALOG.md#unit-11) · [下一篇 · 混沌工程与故障注入 →](混沌工程与故障注入.md)
