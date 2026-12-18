# DCGM 与 GPU 监控

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [11 可观测性与可靠性](../../CATALOG.md#unit-11) · 第 04 课

> **学习目标**　利用率、显存和硬件错误指标分别能排查什么？

<details>
<summary>本篇目录 · 10 节</summary>

- [01 · 为什么 GPU 需要专属可观测？](#s01)
- [02 · DCGM Exporter 架构](#s02)
- [03 · 核心 GPU 指标详解](#s03)
- [04 · XID 错误码深度解析](#s04)
- [05 · 故障自愈流程](#s05)
- [06 · 训练任务可观测](#s06)
- [07 · 推理服务可观测](#s07)
- [08 · 四层钻取 Dashboard 设计](#s08)
- [09 · 与长期存储及告警的协同](#s09)
- [10 · 知识地图](#s10)

</details>

> **思考题**　为什么 CPU 监控指标完全不适用于 GPU？DCGM Exporter 的部署架构是什么？XID 错误码 48 和 79 分别意味着什么？GPU 掉卡后如何自动隔离节点？训练任务的 MFU 怎么算？
>
> **延伸阅读**　GPU 可观测性是 [Prometheus 监控体系](../kubernetes/安全与可观测性.md) 的 AI 专属扩展。GPU 设备注册依赖 [Device Plugin](../kubernetes/Device%20Plugin.md)，调度策略依赖 [Scheduler打分机制](../kubernetes/Scheduler打分机制.md)。推理服务指标（TTFT/TPOT/KV Cache）回顾 [大模型推理平台](../系统设计/大模型推理平台.md)。训练集群故障恢复（Checkpoint/Gang Scheduling）详见 [千卡AI训练集群调度](../系统设计/千卡AI训练集群调度.md)。

---

<a id="s01"></a>

## 01 · 为什么 GPU 需要专属可观测？

### CPU 监控工具对 GPU 完全失效

传统运维的三板斧 `top` / `htop` / `node_exporter` 只能看到 CPU、内存、磁盘——对 GPU 一无所知。GPU 有完全独立的计算核心（SM）、独立显存（VRAM）、独立温控系统、独立的错误检测机制（ECC/XID）。

| 维度 | CPU 监控 | GPU 监控 | 为什么不通用 |
|------|---------|---------|------------|
| **计算利用率** | `top` / `node_cpu_seconds_total` | `DCGM_FI_DEV_GPU_UTIL` | GPU SM 利用率 ≠ CPU 利用率 |
| **内存使用** | `/proc/meminfo` | `DCGM_FI_DEV_FB_USED` | 显存是独立的物理内存，OS 看不到 |
| **温度** | `node_hwmon_temp` | `DCGM_FI_DEV_GPU_TEMP` | GPU 芯片有独立温控，热节流机制不同 |
| **错误检测** | `dmesg` / MCE | `XID Error` / `ECC Count` | GPU 有自己的错误分类体系 |
| **互联带宽** | N/A | `DCGM_FI_DEV_NVLINK_BANDWIDTH_TOTAL` | NVLink 是 GPU 专属互联 |

### `nvidia-smi` 只是人肉查看，不是自动化监控

`nvidia-smi` 是 NVIDIA 提供的命令行工具，SRE 可以 SSH 到节点手动查看 GPU 状态。但它的问题：

- **不是 Prometheus 指标格式**——无法被 Prometheus 抓取，无法触发告警
- **不是持续监控**——只能看到当前瞬时值，看不到历史趋势
- **不可扩展**——100 个 GPU 节点需要一台台 SSH 上去看
- **没有告警**——GPU 已经过热降频了，SRE 还不知道

> **一句话**：GPU 是 AI 集群最贵的资源（$30K/卡），却最缺乏自动化监控——DCGM Exporter 就是把 GPU 状态接入 Prometheus 生态的桥梁。

---

<a id="s02"></a>

## 02 · DCGM Exporter 架构

### DCGM 底层原理

NVIDIA DCGM（Data Center GPU Manager）是一个底层库，封装了 NVML（NVIDIA Management Library）。比 `nvidia-smi` 更高效——`nvidia-smi` 每次调用都要初始化 NVML 上下文，而 DCGM 是常驻进程，持续采集。

DCGM Exporter 是 DCGM 的 Prometheus 封装，以 HTTP `/metrics` 端点暴露 GPU 指标。

```mermaid
graph TB
    subgraph GPU_NODE ["GPU Node (每个节点)"]
        GPU["NVIDIA GPU<br/>A100/H100"]
        NVML["NVML (底层驱动 API)"]
        DCGM["DCGM 库<br/>(常驻进程采集)"]
        EXPORTER["DCGM Exporter Pod<br/>(DaemonSet)<br/>:9400/metrics"]
        GPU --> NVML --> DCGM --> EXPORTER
    end

    subgraph PROM_STACK ["Prometheus 栈"]
        SM["ServiceMonitor<br/>(自动发现)"]
        PROM["Prometheus Server<br/>(scrape + store)"]
        ALERT["AlertManager<br/>(告警路由)"]
        GRAFANA["Grafana<br/>(GPU Dashboard)"]
    end

    EXPORTER -->|"Pull /metrics"| PROM
    SM -.->|"声明式配置"| PROM
    PROM --> ALERT
    PROM --> GRAFANA
    ALERT -->|"飞书/PagerDuty"| SRE["SRE On-Call"]

    style GPU_NODE fill:#fadbd8,stroke:#e74c3c
    style PROM_STACK fill:#d6eaf8,stroke:#2980b9
```

### DaemonSet 部署 YAML

```yaml
# DCGM Exporter DaemonSet — 每个 GPU 节点一个 Pod
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: dcgm-exporter
  namespace: monitoring
  labels:
    app: dcgm-exporter
spec:
  selector:
    matchLabels:
      app: dcgm-exporter
  template:
    metadata:
      labels:
        app: dcgm-exporter
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "9400"
    spec:
      # 只调度到 GPU 节点
      nodeSelector:
        nvidia.com/gpu.present: "true"
      tolerations:
        - key: "nvidia.com/gpu"
          operator: "Exists"
          effect: "NoSchedule"
      containers:
        - name: dcgm-exporter
          image: nvcr.io/nvidia/k8s/dcgm-exporter:3.3.5-3.4.1-ubuntu22.04
          ports:
            - name: metrics
              containerPort: 9400
          env:
            - name: DCGM_EXPORTER_LISTEN
              value: ":9400"
            - name: DCGM_EXPORTER_KUBERNETES
              value: "true"
            - name: DCGM_EXPORTER_COLLECTORS
              value: "/etc/dcgm-exporter/dcp-metrics-included.csv"
          volumeMounts:
            - name: dcgm-csv
              mountPath: /etc/dcgm-exporter
          securityContext:
            privileged: true       # 需要访问 GPU 设备
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "200m"
              memory: "256Mi"
      volumes:
        - name: dcgm-csv
          configMap:
            name: dcgm-metrics-config
```

### ServiceMonitor YAML

```yaml
# ServiceMonitor — Prometheus Operator 自动发现 DCGM Exporter
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: dcgm-exporter
  namespace: monitoring
  labels:
    release: kube-prometheus-stack   # 匹配 Prometheus Operator 选择器
spec:
  selector:
    matchLabels:
      app: dcgm-exporter
  endpoints:
    - port: metrics
      interval: 15s                  # 每 15 秒抓取一次 GPU 指标
      path: /metrics
  namespaceSelector:
    matchNames:
      - monitoring
```

> **一句话**：DCGM Exporter 以 DaemonSet 部署到每个 GPU 节点 → 暴露 `/metrics` → [ServiceMonitor](../kubernetes/安全与可观测性.md) 自动发现 → Prometheus 抓取 → Grafana 可视化 + AlertManager 告警。

---

<a id="s03"></a>

## 03 · 核心 GPU 指标详解

| 指标名称 | DCGM Metric | 含义 | 正常范围 | 告警阈值 | 备注 |
|---------|-------------|------|---------|---------|------|
| **GPU 温度** | `DCGM_FI_DEV_GPU_TEMP` | 芯片结温 | 30~75°C | > 85°C Critical | 超温触发热节流降频 |
| **功耗** | `DCGM_FI_DEV_POWER_USAGE` | 实时功耗（瓦） | 50~300W | > 350W（A100 TDP=400W） | 功耗与计算负载正相关 |
| **显存已用** | `DCGM_FI_DEV_FB_USED` | 已使用显存（MB） | 视模型而定 | > 90% 容量 | KV Cache 动态增长 |
| **显存空闲** | `DCGM_FI_DEV_FB_FREE` | 空闲显存（MB） | — | < 10% 容量 | 接近 OOM 风险 |
| **SM 利用率** | `DCGM_FI_DEV_GPU_UTIL` | SM（流处理器）占用率 | 60~95% | < 10% 持续 30min | **注意：不等于"GPU 使用率"** |
| **NVLink 带宽** | `DCGM_FI_DEV_NVLINK_BANDWIDTH_TOTAL` | NVLink 总吞吐 | 视通信模式 | 突降 50% | AllReduce 通信瓶颈 |
| **PCIe TX** | `DCGM_FI_DEV_PCIE_TX_THROUGHPUT` | PCIe 发送吞吐 | — | — | 数据加载瓶颈排查 |
| **PCIe RX** | `DCGM_FI_DEV_PCIE_RX_THROUGHPUT` | PCIe 接收吞吐 | — | — | 数据加载瓶颈排查 |
| **ECC 单比特错误** | `DCGM_FI_DEV_ECC_SBE_VOL_TOTAL` | 可纠正内存错误（累计） | 0 | > 100/小时 | 密集增长预示硬件退化 |
| **ECC 双比特错误** | `DCGM_FI_DEV_ECC_DBE_VOL_TOTAL` | **不可纠正**内存错误 | 0 | > 0 立即告警 | 该卡计算不可信！ |
| **SM 时钟频率** | `DCGM_FI_DEV_SM_CLOCK` | 当前 SM 时钟（MHz） | 1410MHz (A100) | 降频 > 20% | 降频 = 温度过高或功耗墙 |

> **一句话**：SM 利用率（`GPU_UTIL`）不等于"GPU 被用了多少"——SM 利用率低但显存打满是推理的典型特征（Decode 阶段是显存带宽瓶颈，不是计算瓶颈）。

---

<a id="s04"></a>

## 04 · XID 错误码深度解析

XID 是 NVIDIA 定义的 GPU 错误事件 ID，通过 `dmesg | grep NVRM` 或 DCGM 采集到。不同 XID 代表不同严重程度的故障，处理策略截然不同：

| XID | 名称 | 严重性 | 含义 | 处理方式 |
|-----|------|--------|------|---------|
| **13** | Graphics Engine Exception | High | GPU 计算引擎异常 | 通常因过热或驱动 bug，重启 Pod 观察是否复现 |
| **31** | GPU Memory Page Fault | Medium | 显存页面错误 | 应用 bug（越界访问）或显存不足，排查应用代码 |
| **43** | GPU stopped processing | High | GPU 停止响应 | 可能需要 reset GPU 或重启节点 |
| **48** | **Double Bit ECC Error** | **Critical** | 不可纠正的显存错误 | **该卡已不可信，必须立即下线！** |
| **63** | ECC Page Retirement | Warning | ECC 页面被永久退役 | 显存寿命接近终点，计划更换 |
| **79** | **GPU has fallen off the bus** | **Critical** | GPU 与 PCIe 总线断开 | **GPU 掉卡！节点必须立即隔离** |
| **94** | Contained ECC Error | Medium | ECC 错误已被隔离 | 暂时安全，但需监控频率 |

> **一句话**：XID 48（双比特 ECC）和 XID 79（掉卡）是**必须立即自动化响应**的两个致命错误——前者意味着显存数据不可信，后者意味着 GPU 物理消失。

### Prometheus 告警规则（检测 XID 48/79）

```yaml
groups:
  - name: gpu-critical-alerts
    rules:
      # XID 48: Double Bit ECC — 卡不可信
      - alert: GPUDoublebitECCError
        expr: DCGM_FI_DEV_ECC_DBE_VOL_TOTAL > 0
        for: 0m                    # 立即告警，不等待
        labels:
          severity: critical
          team: ai-infra
        annotations:
          summary: "GPU {{ $labels.gpu }} on {{ $labels.node }} 发生不可纠正 ECC 错误（XID 48）"
          action: "立即 cordon 节点，驱逐 GPU 负载，联系硬件维修"

      # XID 79: GPU 掉卡 — 节点必须隔离
      - alert: GPUFallenOffBus
        expr: DCGM_FI_DEV_GPU_TEMP == 0 and DCGM_FI_DEV_POWER_USAGE == 0
        for: 1m
        labels:
          severity: critical
          team: ai-infra
        annotations:
          summary: "GPU {{ $labels.gpu }} on {{ $labels.node }} 疑似掉卡（温度和功耗均为 0）"
          action: "立即 cordon 节点，检查 dmesg 确认 XID 79"

      # GPU 温度过高
      - alert: GPUTemperatureHigh
        expr: DCGM_FI_DEV_GPU_TEMP > 85
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "GPU {{ $labels.gpu }} 温度 {{ $value }}°C，超过 85°C 安全阈值"

      # SM 利用率过低（资源浪费）
      - alert: GPUUtilizationLow
        expr: DCGM_FI_DEV_GPU_UTIL < 10
        for: 30m
        labels:
          severity: warning
        annotations:
          summary: "GPU {{ $labels.gpu }} SM 利用率低于 10% 超过 30 分钟，疑似资源浪费"
```

---

<a id="s05"></a>

## 05 · 故障自愈流程

GPU 故障自愈是 AI 集群 SRE 的核心能力。完整链路如下：

```mermaid
sequenceDiagram
    participant GPU as GPU 硬件
    participant DCGM as DCGM Exporter
    participant PROM as Prometheus
    participant AM as AlertManager
    participant WH as Webhook Handler
    participant K8S as Kubernetes API
    participant SRE as SRE On-Call

    GPU ->> DCGM: XID 48 (Double Bit ECC)
    DCGM ->> PROM: ECC_DBE_VOL_TOTAL > 0
    PROM ->> PROM: 评估告警规则
    PROM ->> AM: 触发 GPUDoublebitECCError

    AM ->> WH: POST /webhook/gpu-fault
    AM ->> SRE: 飞书/PagerDuty 通知

    WH ->> K8S: kubectl cordon gpu-node-05
    Note over K8S: 节点标记为不可调度
    WH ->> K8S: kubectl drain gpu-node-05<br/>--ignore-daemonsets<br/>--delete-emptydir-data
    Note over K8S: 驱逐所有 GPU Pod<br/>训练任务触发 Checkpoint 恢复

    SRE ->> SRE: 确认硬件故障<br/>联系 NVIDIA 换卡
    SRE ->> K8S: kubectl uncordon gpu-node-05
    Note over K8S: 节点恢复调度
```

### 自动化故障响应脚本

```python
#!/usr/bin/env python3
"""AlertManager Webhook Handler — GPU 故障自动隔离"""
from flask import Flask, request
import subprocess
import json

app = Flask(__name__)

CRITICAL_ALERTS = ["GPUDoublebitECCError", "GPUFallenOffBus"]

@app.route("/webhook/gpu-fault", methods=["POST"])
def handle_gpu_fault():
    data = request.json
    for alert in data.get("alerts", []):
        alert_name = alert["labels"].get("alertname", "")
        node = alert["labels"].get("node", "")

        if alert_name in CRITICAL_ALERTS and alert["status"] == "firing":
            print(f"[CRITICAL] {alert_name} on {node}, auto-isolating...")

            # 1. Cordon 节点（禁止新 Pod 调度）
            subprocess.run(["kubectl", "cordon", node], check=True)

            # 2. 给节点打故障标签（供 Dashboard 展示）
            subprocess.run([
                "kubectl", "label", "node", node,
                f"gpu-fault={alert_name}", "--overwrite"
            ], check=True)

            # 3. Drain 驱逐所有 Pod
            subprocess.run([
                "kubectl", "drain", node,
                "--ignore-daemonsets",
                "--delete-emptydir-data",
                "--timeout=300s"
            ], check=True)

            print(f"[DONE] Node {node} isolated successfully")

    return json.dumps({"status": "ok"}), 200

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=9095)
```

> **进阶方案**：也可以使用 **Node Problem Detector + Remediation Controller** 实现全自动化——NPD 检测 GPU 硬件故障 → 上报 NodeCondition → Remediation Controller 自动执行 cordon + drain，全程无需人工干预。

---

<a id="s06"></a>

## 06 · 训练任务可观测

### 核心训练指标

| 指标 | 含义 | 计算方式 | 正常范围 | 告警条件 |
|------|------|---------|---------|---------|
| **Throughput（tokens/s/gpu）** | 每 GPU 每秒处理的 token 数 | 框架上报 | 视模型和硬件 | 突降 > 30% |
| **MFU（Model FLOPS Utilization）** | 模型 FLOPS 利用率 | 实际计算量 / 理论峰值 | > 50% 为良好 | < 30% 需排查 |
| **NCCL AllReduce 耗时** | 梯度同步通信时间 | 框架 profiler | 通信占比 < 30% | > 50% 通信瓶颈 |
| **Loss Curve** | 训练损失曲线 | 训练框架上报 | 持续下降 | 长时间不降 = 训练异常 |
| **学习率** | 当前 LR 值 | scheduler 上报 | 按 warmup schedule | 异常突变 |

### MFU 计算

```
MFU = 实际 FLOPS / 理论峰值 FLOPS

理论峰值（A100 BF16）= 312 TFLOPS
实际 FLOPS = 6 × 模型参数量 × tokens/s / GPU数量

例：70B 模型 / 128 GPU / 1000 tokens/s/gpu
实际 FLOPS = 6 × 70e9 × 1000 / 1 = 420 TFLOPS
MFU = 420 / 312 ≈ 不可能超过 100%，需修正...

实际生产 MFU 通常在 40%~60%，受通信开销和显存带宽限制
```

> **一句话**：MFU 是衡量 AI 训练集群效率的**终极指标**——它告诉你昂贵的 GPU 有多少算力真正用在了有意义的计算上。

### NCCL 通信监控

```mermaid
graph LR
    subgraph COMPUTE ["计算阶段"]
        FWD["Forward Pass<br/>GPU 密集计算"]
        BWD["Backward Pass<br/>GPU 密集计算"]
    end

    subgraph COMM ["通信阶段"]
        AR["AllReduce<br/>梯度同步<br/>NCCL over NVLink/RDMA"]
    end

    FWD --> BWD --> AR --> FWD

    style COMPUTE fill:#d5f5e3,stroke:#27ae60
    style COMM fill:#fdebd0,stroke:#e67e22
```

> 当通信阶段（AllReduce）占比超过总 step 时间的 50%，说明网络是瓶颈——检查 NVLink 带宽、[RDMA 网络拓扑](../系统设计/千卡AI训练集群调度.md)、是否存在跨 Spine 通信。

---

<a id="s07"></a>

## 07 · 推理服务可观测

回顾 [大模型推理平台](../系统设计/大模型推理平台.md) 中的推理指标，扩展完整的可观测维度：

| 指标 | 全称 | 含义 | 告警阈值 | 数据来源 |
|------|------|------|---------|---------|
| **TTFT** | Time To First Token | 首字延迟 | > 2s | vLLM `/metrics` |
| **TPOT** | Time Per Output Token | 逐字耗时 | > 100ms | vLLM `/metrics` |
| **KV Cache 命中率** | — | Cache 复用比例 | < 50% | vLLM 内部指标 |
| **显存碎片率** | — | 显存利用效率 | > 30% 碎片 | DCGM + vLLM |
| **排队长度** | Pending Requests | 等待 GPU 的请求数 | > 10 触发 KEDA 扩容 | `vllm_num_requests_waiting` |
| **吞吐量** | Tokens/s | 推理集群总吞吐 | 低于基线 50% | vLLM `/metrics` |

### 推理 Grafana Dashboard 设计

```
┌─────────────────────────────────────────────────┐
│ Row 1: 核心 SLI                                   │
│ [TTFT P50/P99] [TPOT P50/P99] [Error Rate] [QPS] │
├─────────────────────────────────────────────────┤
│ Row 2: GPU 资源                                    │
│ [显存使用率 heatmap] [SM 利用率 timeseries] [温度]  │
├─────────────────────────────────────────────────┤
│ Row 3: 排队与扩缩容                                │
│ [排队长度] [Pod 数量] [KEDA 扩缩容事件]             │
├─────────────────────────────────────────────────┤
│ Row 4: KV Cache                                    │
│ [Cache 命中率] [显存碎片率] [Block 使用量]          │
└─────────────────────────────────────────────────┘
```

---

<a id="s08"></a>

## 08 · 四层钻取 Dashboard 设计

分层 Dashboard 让 SRE 从宏观到微观逐层定位问题：

```mermaid
graph TB
    L1["L1 集群总览<br/>GPU 总数 / 故障卡数 / 平均利用率 / 总显存"]
    L2["L2 节点级<br/>每个 Node 的 GPU 卡状态矩阵（热力图）"]
    L3["L3 GPU 卡级<br/>单卡温度/功耗/显存/SM 利用率时间线"]
    L4["L4 任务级<br/>每个训练/推理 Job 的 GPU 使用情况"]

    L1 -->|"点击异常节点"| L2
    L2 -->|"点击异常 GPU"| L3
    L3 -->|"点击关联 Pod"| L4

    style L1 fill:#d6eaf8,stroke:#2980b9
    style L2 fill:#d5f5e3,stroke:#27ae60
    style L3 fill:#fdebd0,stroke:#e67e22
    style L4 fill:#fadbd8,stroke:#e74c3c
```

| 层级 | 核心面板 | 典型 PromQL | 用途 |
|------|---------|------------|------|
| **L1 集群** | GPU 总数、故障卡数、平均利用率 | `count(DCGM_FI_DEV_GPU_TEMP)` | CTO/总监看全局 |
| **L2 节点** | GPU 状态热力图（颜色=温度） | `DCGM_FI_DEV_GPU_TEMP{node=~"$node"}` | SRE 定位异常节点 |
| **L3 单卡** | 温度/功耗/显存/频率时间线 | `DCGM_FI_DEV_SM_CLOCK{gpu="$gpu"}` | 硬件工程师排查 |
| **L4 任务** | Job 的 GPU 使用量、训练吞吐 | `sum by(job)(DCGM_FI_DEV_GPU_UTIL)` | 算法工程师优化 |

> **Grafana 变量联动**：Cluster → Node → GPU → Pod 四级变量联动，每级 dropdown 自动过滤下级选项。配合 Grafana 的 `$__all` 和 `label_values()` 实现。

---

<a id="s09"></a>

## 09 · 与长期存储及告警的协同

GPU 指标数据量大（每卡 10+ 指标 × 15s 间隔），千卡集群的 Prometheus 压力不可忽视：

| 集群规模 | 每秒时序样本数 | 存储方案 | 告警链路 |
|---------|-------------|---------|---------|
| < 100 GPU | ~1K samples/s | 单 Prometheus 足够 | AlertManager → 飞书 |
| 100~1000 GPU | ~10K samples/s | [Thanos](Thanos与VictoriaMetrics.md) / VictoriaMetrics | AM → Webhook 自动隔离 |
| > 1000 GPU | ~100K samples/s | VictoriaMetrics 集群 + S3 | AM → Webhook + NPD 全自动 |

> 长期 GPU 指标存储（历史温度趋势、ECC 增长曲线）对于**预测性维护**至关重要。结合 [SLO与PromQL深度](SLO与PromQL深度.md) 中的 PromQL 能力，可以计算 GPU 卡的退化趋势：ECC 单比特错误增长率，提前预判哪张卡即将需要更换。

---

<a id="s10"></a>

## 10 · 知识地图

| 本文主题 | 关联知识点 | 关联笔记 | 关系说明 |
|---------|----------|---------|---------|
| DCGM Exporter 部署 | DaemonSet、ServiceMonitor | [安全与可观测性](../kubernetes/安全与可观测性.md) | Prometheus 采集 GPU 指标的桥梁 |
| GPU 指标体系 | PromQL 查询、告警规则 | [SLO与PromQL深度](SLO与PromQL深度.md) | GPU 指标的 PromQL 告警和 SLO 定义 |
| XID 错误处理 | Node 隔离、Pod 驱逐 | [千卡AI训练集群调度](../系统设计/千卡AI训练集群调度.md) | 故障节点隔离后的 Gang 重调度 |
| 推理服务指标 | TTFT/TPOT/KV Cache | [大模型推理平台](../系统设计/大模型推理平台.md) | vLLM 推理指标扩展到可观测性维度 |
| 训练任务监控 | MFU、NCCL、Checkpoint | [千卡AI训练集群调度](../系统设计/千卡AI训练集群调度.md) | 训练效率和容错的可观测基础 |
| Device Plugin | GPU 设备注册与分配 | [Device Plugin](../kubernetes/Device%20Plugin.md) | DCGM 采集的前提是 GPU 被正确注册 |
| 调度感知 | 拓扑感知、NUMA 亲和 | [Scheduler打分机制](../kubernetes/Scheduler打分机制.md) | NVLink 带宽指标验证拓扑调度效果 |
| 长期存储 | Thanos/VictoriaMetrics | [Thanos与VictoriaMetrics](Thanos与VictoriaMetrics.md) | 千卡集群 GPU 指标的长期存储方案 |
| 告警路由 | AlertManager 分组/抑制 | [告警工程与应急响应](告警工程与应急响应.md) | GPU 告警的路由策略和自愈流程 |
| 三大信号联动 | Metrics→Traces→Logs | [分布式追踪与日志架构](../../开发/分布式系统/分布式追踪与日志架构.md) | GPU 故障定位需要 Trace + Log 辅助 |
| 日志分析 | dmesg XID 日志采集 | [分布式日志平台](../系统设计/分布式日志平台.md) | XID 错误日志的采集和索引 |
| OTel 集成 | GPU Span 注入 | [OpenTelemetry生产实战](OpenTelemetry生产实战.md) | 推理请求 Trace 中携带 GPU 设备信息 |

---

[← 上一篇 · Thanos 与 VictoriaMetrics 选型](Thanos与VictoriaMetrics.md) · [本单元目录](../../CATALOG.md#unit-11) · [下一篇 · 告警规则与应急响应 →](告警工程与应急响应.md)
