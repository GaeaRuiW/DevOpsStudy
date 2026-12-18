# 调度器打分与节点选择

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [07 Kubernetes 调度与资源管理](../../CATALOG.md#unit-07) · 第 06 课

> **学习目标**　多个节点都满足要求时，如何比较各项打分及权重？

<details>
<summary>本篇目录 · 8 节</summary>

- [01 · Scheduling Framework 架构](#s01)
- [02 · Filter 阶段（预选）—— 源码级](#s02)
- [03 · Score 阶段（优选）—— 源码级打分算法](#s03)
- [04 · NormalizeScore —— 归一化与加权汇总](#s04)
- [05 · Scheduling Profile —— 自定义调度策略](#s05)
- [06 · 自定义 Scheduler Plugin 开发](#s06)
- [07 · AI 算力调度实战](#s07)
- [08 · 调度全链路映射](#s08)

</details>

> **思考题**　Scheduler 的 Filter 和 Score 插件有哪些？打分权重怎么配置？怎么写自定义调度插件让 GPU Pod 调度到拓扑最优的节点？
>
> **前置知识**：本文是 [控制循环与调度](控制循环与调度.md) Scheduler 章节的深度延伸，聚焦 Scheduling Framework 插件化架构和打分算法源码。

---

<a id="s01"></a>

## 01 · Scheduling Framework 架构

K8s 1.19+ 正式引入 **Scheduling Framework**，将原先铁板一块的调度逻辑重构为**插件化架构**。Scheduler 本身只保留一条调度管线（Pipeline），每个阶段都是一个**扩展点（Extension Point）**，可注册任意数量的插件。

### 调度周期全景

```mermaid
graph LR
    subgraph SchedulingCycle ["调度周期（同步，串行处理一个 Pod）"]
        direction LR
        QS["QueueSort"] --> PF["PreFilter"]
        PF --> FI["Filter"]
        FI --> POF["PostFilter"]
        POF --> PRS["PreScore"]
        PRS --> SC["Score"]
        SC --> NS["NormalizeScore"]
        NS --> RE["Reserve"]
    end

    subgraph BindingCycle ["绑定周期（异步，不阻塞下一个 Pod）"]
        direction LR
        PE["Permit"] --> PRB["PreBind"]
        PRB --> BI["Bind"]
        BI --> POB["PostBind"]
    end

    RE --> PE

    style QS fill:#fdebd0,stroke:#e67e22
    style FI fill:#fadbd8,stroke:#e74c3c
    style SC fill:#d5f5e3,stroke:#27ae60
    style NS fill:#d5f5e3,stroke:#27ae60
    style BI fill:#d6eaf8,stroke:#2980b9
```

> **关键区分**：调度周期是**同步**的（一次只处理一个 Pod），绑定周期是**异步**的（Bind 操作涉及写 [etcd](etcd.md)，异步执行避免阻塞后续 Pod 调度）。

### 扩展点一览表

| 扩展点 | 阶段 | 作用 | 典型插件 |
|--------|------|------|----------|
| **QueueSort** | 排队 | 决定 Pod 在调度队列里的排列顺序 | PrioritySort（按 PriorityClass 排序） |
| **PreFilter** | 预处理 | 对 Pod 信息做预计算/校验，失败则 Pod 不可调度 | NodeResourcesFit（计算资源总和）、PodTopologySpread（预计算拓扑） |
| **Filter** | 过滤（预选） | 逐节点检查硬约束，**一票否决**不满足条件的节点 | NodeResourcesFit、NodePorts、NodeAffinity、TaintToleration |
| **PostFilter** | 过滤后 | 当所有节点被 Filter 淘汰时触发，尝试抢占（Preemption） | DefaultPreemption |
| **PreScore** | 打分前预处理 | 为 Score 阶段做共享状态准备 | InterPodAffinity（建立拓扑 Map）、TaintToleration（统计 Taint） |
| **Score** | 打分（优选） | 对每个 Filter 通过的节点打 0-100 分 | LeastAllocated、BalancedAllocation、ImageLocality |
| **NormalizeScore** | 归一化 | 将各 Score 插件的原始分数归一化到 [0, 100] | 各 Score 插件自带的 NormalizeScore 方法 |
| **Reserve** | 预留 | 乐观锁定资源（如 PVC），调度失败时 Unreserve 回滚 | VolumeBinding |
| **Permit** | 准入 | 允许 / 拒绝 / 等待，可实现 **Gang Scheduling** | — （Coscheduling 插件在此实现 WaitOnPermit） |
| **PreBind** | 绑定前 | 执行绑定前的准备工作（如挂载 Volume） | VolumeBinding |
| **Bind** | 绑定 | 将 Pod 与 Node 绑定，写入 [etcd](etcd.md) | DefaultBinder |
| **PostBind** | 绑定后 | 绑定成功后的清理/通知 | — |

---

<a id="s02"></a>

## 02 · Filter 阶段（预选）—— 源码级

Filter 阶段的核心逻辑：**遍历所有候选节点，对每个节点依次运行所有 Filter 插件，任意一个返回 Unschedulable 即淘汰该节点。**

源码入口（`pkg/scheduler/framework/runtime/framework.go`）：

```go
// RunFilterPlugins 对一个节点运行所有 Filter 插件
func (f *frameworkImpl) RunFilterPlugins(ctx context.Context, state *CycleState,
    pod *v1.Pod, nodeInfo *NodeInfo) *Status {
    for _, pl := range f.filterPlugins {
        status := pl.Filter(ctx, state, pod, nodeInfo)
        if !status.IsSuccess() {
            return status  // 任一插件失败 → 节点被淘汰
        }
    }
    return nil // 全部通过
}
```

### 核心 Filter 插件详解

| # | 插件名 | 检查内容 | 源码核心逻辑 |
|---|--------|----------|-------------|
| 1 | **NodeResourcesFit** | Node 剩余资源 >= Pod Request | `node.Allocatable - sum(existingPod.Request) >= incomingPod.Request`，分别检查 CPU、Memory、Ephemeral-Storage、扩展资源（如 `nvidia.com/gpu`） |
| 2 | **NodePorts** | HostPort 是否冲突 | 遍历 Pod 所有容器的 `hostPort`，检查 Node 上已占用端口集合是否有交集 |
| 3 | **NodeAffinity** | nodeSelector + nodeAffinity 规则 | `requiredDuringSchedulingIgnoredDuringExecution` 中的每条 matchExpression 做 Label 匹配，全部满足才通过 |
| 4 | **PodTopologySpread** | 拓扑分散约束 | 统计每个拓扑域（zone/node）中已有的匹配 Pod 数，检查新增 Pod 后是否超过 `maxSkew` |
| 5 | **TaintToleration** | Node Taint vs Pod Toleration | 遍历 Node 所有 Effect 为 `NoSchedule` 或 `NoExecute` 的 Taint，Pod 必须有对应的 Toleration |
| 6 | **InterPodAffinity** | Pod 间亲和/反亲和 | `requiredDuringScheduling` 的 anti-affinity：如果目标节点所在拓扑域已有"被排斥"的 Pod → 淘汰 |
| 7 | **VolumeBinding** | PV/PVC 绑定 + StorageClass 拓扑 | 检查 Pod 所需 PVC 是否有可用 PV、PV 所在拓扑域是否包含当前节点（如 EBS Volume 必须和 Node 同 AZ） |

> **Filter 性能优化**：K8s 引入 **percentageOfNodesToScore**（默认 50%），当集群节点数 > 100 时，只要找到足够多的可用节点就提前终止 Filter，避免遍历全部节点。

---

<a id="s03"></a>

## 03 · Score 阶段（优选）—— 源码级打分算法

Score 阶段是调度决策的**核心**。Filter 通过的每个节点，都会被所有已启用的 Score 插件打分，最终加权求和选出最优节点。

源码入口：

```go
// RunScorePlugins 对所有 Filter 通过的节点运行 Score 插件
func (f *frameworkImpl) RunScorePlugins(ctx context.Context, state *CycleState,
    pod *v1.Pod, nodes []*v1.Node) (PluginToNodeScores, *Status) {
    // 1. 并行对每个节点调用每个 Score 插件
    // 2. 调用 NormalizeScore 归一化
    // 3. 乘以 Weight
    // 4. 汇总
}
```

---

### NodeResourcesBalancedAllocation —— 资源均衡

**目标**：选择资源使用最**均衡**的节点——CPU 和 Memory 使用率尽量接近。

**算法**：

```
cpuFraction = requestedCPU / allocatableCPU
memFraction = requestedMem / allocatableMem

// 如有 GPU 等扩展资源，也计入
variance = abs(cpuFraction - memFraction)

score = (1 - variance) * MaxNodeScore   // MaxNodeScore = 100
```

| 场景 | cpuFraction | memFraction | variance | 得分 |
|------|------------|------------|----------|------|
| CPU 60%, Mem 60% | 0.6 | 0.6 | 0.0 | **100**（完美均衡） |
| CPU 90%, Mem 30% | 0.9 | 0.3 | 0.6 | **40**（严重失衡） |
| CPU 50%, Mem 45% | 0.5 | 0.45 | 0.05 | **95**（轻微偏差） |

> **意义**：避免"CPU 打满但内存空闲"或"内存打满但 CPU 空闲"的**碎片化**节点。碎片化节点虽然还有剩余资源，但无法再调度任何 Pod（因为总有一个维度不够），造成资源浪费。

---

### NodeResourcesLeastAllocated（默认策略）—— 最空闲优先

**目标**：选择**最空闲**的节点，实现 Spread（分散）策略。

**算法**：

```
cpuScore = (allocatableCPU - requestedCPU) / allocatableCPU * MaxNodeScore
memScore = (allocatableMem - requestedMem) / allocatableMem * MaxNodeScore

finalScore = (cpuScore * cpuWeight + memScore * memWeight) / (cpuWeight + memWeight)
```

| 节点 | 已用 CPU | 总 CPU | 已用 Mem | 总 Mem | cpuScore | memScore | 最终得分 |
|------|---------|--------|---------|--------|----------|----------|---------|
| Node-A | 2 核 | 8 核 | 4Gi | 16Gi | 75 | 75 | **75** |
| Node-B | 6 核 | 8 核 | 12Gi | 16Gi | 25 | 25 | **25** |
| Node-C | 1 核 | 8 核 | 2Gi | 16Gi | 87.5 | 87.5 | **87.5** |

> **适用场景**：通用工作负载，追求资源均匀分布在所有节点上，避免热点。这是 K8s **默认的打分策略**。

---

### NodeResourcesMostAllocated —— Bin-Packing（装箱策略）

**目标**：选择**最满**的节点，把 Pod 尽量塞满少数节点。

**算法**：

```
cpuScore = requestedCPU / allocatableCPU * MaxNodeScore
memScore = requestedMem / allocatableMem * MaxNodeScore

finalScore = (cpuScore * cpuWeight + memScore * memWeight) / (cpuWeight + memWeight)
```

| 节点 | 已用 CPU | 总 CPU | cpuScore | 选择倾向 |
|------|---------|--------|----------|---------|
| Node-A | 6 核 | 8 核 | **75** | 优先选 |
| Node-B | 2 核 | 8 核 | **25** | 不优先 |

> **适用场景**：**省钱！** 尤其是云上按节点计费的场景——把 Pod 塞满少数节点后，空出的节点可以被 Cluster Autoscaler 回收（关机不花钱）。AI 训练 GPU 集群也常用此策略，避免 GPU 碎片化。

---

### InterPodAffinity —— Pod 间亲和打分

根据 `preferredDuringSchedulingIgnoredDuringExecution` 规则打分：

```go
// 对 Pod 的每条 preferred affinity 规则
for _, term := range pod.Spec.Affinity.PodAffinity.PreferredDuringScheduling {
    if nodeMatchesTopology(node, term) {
        score += term.Weight  // Weight 范围 [1, 100]
    }
}
// Anti-affinity 则减分
for _, term := range pod.Spec.Affinity.PodAntiAffinity.PreferredDuringScheduling {
    if nodeMatchesTopology(node, term) {
        score -= term.Weight
    }
}
```

| 规则类型 | Weight | 节点上有匹配 Pod | 得分影响 |
|---------|--------|-----------------|---------|
| PodAffinity (preferred) | 50 | 是 | +50 |
| PodAntiAffinity (preferred) | 30 | 是 | -30 |

---

### TaintToleration —— 污点容忍打分

**目标**：Pod 不 Tolerate 的 Taint 数量越多，分数越低。

```go
// 统计 Node 上 Pod 不能 Tolerate 的 PreferNoSchedule Taint 数量
intolerantTaints := countIntolerantTaints(pod.Tolerations, node.Spec.Taints)

// Taint 越少 → 分数越高
score = MaxNodeScore - intolerantTaints
```

> **注意**：此处只统计 `PreferNoSchedule` 效果的 Taint。`NoSchedule` 和 `NoExecute` 已在 Filter 阶段硬性淘汰。

---

### ImageLocality —— 镜像本地性

**目标**：如果 Node 上已经拉取过 Pod 需要的镜像 → 加分，省去镜像拉取时间。

```go
// 累加 Node 上已有镜像的大小
totalSize := 0
for _, container := range pod.Spec.Containers {
    if nodeHasImage(node, container.Image) {
        totalSize += imageSize(container.Image)
    }
}

// 按镜像大小比例打分（23MB 以下不加分，上限 1000MB 时得满分）
score = scaledScore(totalSize, 23*1024*1024, 1000*1024*1024)
```

| 场景 | Node 上已有镜像 | 镜像大小 | 得分 |
|------|----------------|---------|------|
| AI 推理 Pod（vLLM） | 已有 `vllm:latest` | 50GB | **100** |
| 普通 Web Pod | 无缓存 | — | **0** |
| 部分缓存 | 有 base image | 200MB | **~20** |

> **AI 场景极其重要**：大模型镜像动辄 50GB+，从 Registry 拉取可能需要 10 分钟以上。有本地缓存可以将 Pod 启动时间从"分钟级"压缩到"秒级"。

---

### PodTopologySpread —— 拓扑分散打分

根据 `topologySpreadConstraints` 中 `whenUnsatisfiable: ScheduleAnyway`（软约束）的规则打分：

```
// 计算每个拓扑域中匹配 Pod 的数量
// 越均匀（skew 越小）→ 分数越高
skew = maxCount - minCount
score = MaxNodeScore - skew * normalizingFactor
```

| Zone | 已有匹配 Pod 数 | 新 Pod 调度到此 Zone 后的 skew | 得分 |
|------|---------------|---------------------------|------|
| zone-a | 3 | skew = 1 | 80 |
| zone-b | 2 | skew = 0 | **100** |
| zone-c | 4 | skew = 2 | 60 |

> 与 [控制循环与调度](控制循环与调度.md) 中提到的"Pod 分散在不同故障域"呼应，这里是具体的打分逻辑。

---

<a id="s04"></a>

## 04 · NormalizeScore —— 归一化与加权汇总

所有 Score 插件打分完毕后，执行两步操作：

### Step 1：归一化到 [0, 100]

每个插件可实现自己的 `NormalizeScore` 方法，将原始分数映射到 `[0, MaxNodeScore]`：

```go
// 典型的 NormalizeScore：线性映射
func (pl *MyPlugin) NormalizeScore(ctx context.Context, state *CycleState,
    pod *v1.Pod, scores NodeScoreList) *Status {
    maxScore := findMax(scores)
    for i := range scores {
        scores[i].Score = scores[i].Score * MaxNodeScore / maxScore
    }
    return nil
}
```

### Step 2：加权求和

```
finalScore(node) = SUM( pluginScore(node) * pluginWeight ) / SUM( pluginWeight )
```

### 默认权重表

| Score 插件 | 默认权重 | 说明 |
|-----------|---------|------|
| NodeResourcesLeastAllocated | **1** | 默认启用，Spread 策略 |
| NodeResourcesBalancedAllocation | **1** | 默认启用，均衡分配 |
| InterPodAffinity | **1** | 默认启用 |
| TaintToleration | **3** | 权重较高——污点匹配很重要 |
| ImageLocality | **1** | 默认启用 |
| PodTopologySpread | **2** | 权重较高——拓扑分散关乎可用性 |
| NodeAffinity | **1** | 默认启用（preferred 软亲和打分） |

> **核心公式**：`节点最终得分 = Σ(插件归一化分数 × 插件权重)`。得分最高的节点胜出，如果有多个相同最高分，随机选一个。

---

<a id="s05"></a>

## 05 · Scheduling Profile —— 自定义调度策略

通过 `KubeSchedulerConfiguration` 可以精细控制每个 Profile 的插件组合和权重：

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
leaderElection:
  leaderElect: true
profiles:
  # Profile 1：默认调度器
  - schedulerName: default-scheduler
    plugins:
      score:
        enabled:
          - name: NodeResourcesLeastAllocated
            weight: 1
          - name: NodeResourcesBalancedAllocation
            weight: 1
          - name: ImageLocality
            weight: 1

  # Profile 2：GPU 专用调度器（Bin-Packing）
  - schedulerName: gpu-scheduler
    plugins:
      score:
        enabled:
          - name: NodeResourcesMostAllocated   # GPU 场景用 Bin-Packing
            weight: 5
          - name: ImageLocality
            weight: 3                          # AI 镜像很大，本地有缓存加分
          - name: PodTopologySpread
            weight: 2
        disabled:
          - name: NodeResourcesLeastAllocated  # 禁用默认的 Spread 策略
      filter:
        enabled:
          - name: "*"                          # 启用所有 Filter 插件
```

Pod 引用自定义调度器：

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-training-job
spec:
  schedulerName: gpu-scheduler   # 指定使用 GPU 调度器
  containers:
    - name: trainer
      image: nvcr.io/nvidia/pytorch:24.01-py3
      resources:
        limits:
          nvidia.com/gpu: 8
```

> **多 Profile 共存**：一个 kube-scheduler 进程可以注册多个 Profile（不同 `schedulerName`），无需部署多个 Scheduler 实例。Pod 通过 `schedulerName` 选择对应的 Profile。

---

<a id="s06"></a>

## 06 · 自定义 Scheduler Plugin 开发

### ScorePlugin 接口

```go
// pkg/scheduler/framework/interface.go
type ScorePlugin interface {
    Plugin
    // Score 对单个节点打分，返回 [0, MaxNodeScore]
    Score(ctx context.Context, state *CycleState,
          pod *v1.Pod, nodeName string) (int64, *Status)
    // ScoreExtensions 返回 NormalizeScore 方法（可选）
    ScoreExtensions() ScoreExtensions
}

type ScoreExtensions interface {
    NormalizeScore(ctx context.Context, state *CycleState,
                   pod *v1.Pod, scores NodeScoreList) *Status
}
```

### 示例：GPU Topology Aware Scorer

**场景**：分布式训练 Pod 请求 8 卡 GPU + RDMA NIC → 优先调度到 GPU 和 NIC 在同一 PCIe/NVLink 拓扑域的节点，最大化卡间通信带宽。

```go
package gputoposcore

import (
    "context"
    "fmt"
    v1 "k8s.io/api/core/v1"
    "k8s.io/kubernetes/pkg/scheduler/framework"
)

const Name = "GPUTopologyAwareScorer"

type GPUTopoScorer struct {
    handle framework.Handle
}

func (g *GPUTopoScorer) Name() string { return Name }

func (g *GPUTopoScorer) Score(ctx context.Context, state *framework.CycleState,
    pod *v1.Pod, nodeName string) (int64, *framework.Status) {

    nodeInfo, err := g.handle.SnapshotSharedLister().NodeInfos().Get(nodeName)
    if err != nil {
        return 0, framework.AsStatus(fmt.Errorf("get node %s: %v", nodeName, err))
    }
    node := nodeInfo.Node()

    // 1. 从 Node 的 Label/Annotation 获取 GPU 拓扑信息
    //    （由 [[Device Plugin]] 或 NFD 上报）
    topoType := node.Labels["nvidia.com/gpu-topology"]   // nvlink / pcie
    rdmaLocality := node.Labels["network/rdma-gpu-same-pcie"]  // true / false

    var score int64
    switch {
    case topoType == "nvlink" && rdmaLocality == "true":
        score = 100  // NVLink 互联 + RDMA 同拓扑 → 满分
    case topoType == "nvlink":
        score = 70   // NVLink 互联但 RDMA 跨拓扑
    case rdmaLocality == "true":
        score = 50   // PCIe 互联但 RDMA 同拓扑
    default:
        score = 20   // 最差拓扑
    }

    return score, nil
}

func (g *GPUTopoScorer) ScoreExtensions() framework.ScoreExtensions {
    return nil  // 分数已在 [0, 100]，无需归一化
}

// 注册插件
func New(_ context.Context, _ runtime.Object, h framework.Handle) (framework.Plugin, error) {
    return &GPUTopoScorer{handle: h}, nil
}
```

注册到 Scheduling Framework：

```go
// cmd/kube-scheduler/app/server.go 或独立的 scheduler binary
import gputoposcore "your-repo/pkg/scheduler/plugins/gputoposcore"

func main() {
    command := app.NewSchedulerCommand(
        app.WithPlugin(gputoposcore.Name, gputoposcore.New),
    )
    // ...
}
```

配置启用：

```yaml
profiles:
  - schedulerName: gpu-scheduler
    plugins:
      score:
        enabled:
          - name: GPUTopologyAwareScorer
            weight: 10   # 高权重：GPU 拓扑对训练性能至关重要
          - name: NodeResourcesMostAllocated
            weight: 5
          - name: ImageLocality
            weight: 3
```

---

<a id="s07"></a>

## 07 · AI 算力调度实战

| 场景 | 调度策略组合 | 关键 Score 插件 & 权重 | 说明 |
|------|------------|----------------------|------|
| **AI 训练 Job（多卡）** | Bin-Packing + GPU 拓扑亲和 | `MostAllocated(w=5)` + `GPUTopoScorer(w=10)` + `ImageLocality(w=3)` | 把训练 Pod 塞满少数高配节点，NVLink 拓扑最优，大镜像本地缓存加速 |
| **AI 推理 Deployment** | Spread + 跨 AZ 高可用 | `LeastAllocated(w=2)` + `PodTopologySpread(w=5)` + `ImageLocality(w=3)` | Pod 分散到不同节点/AZ，单点故障不影响服务 |
| **混合部署（训练+推理）** | 多 Profile | 训练 Pod → `gpu-scheduler`，推理 Pod → `inference-scheduler` | 不同 `schedulerName` 走不同的插件组合，互不干扰 |
| **GPU 碎片化问题** | MIG 切片 + 细粒度设备分配 | [Device Plugin](Device%20Plugin.md) 注册 MIG 实例为独立资源（如 `nvidia.com/mig-3g.20gb`） | Scheduler Filter 按 MIG 粒度检查资源，避免整卡浪费 |
| **大规模分布式训练** | Gang Scheduling | Coscheduling 插件在 Permit 阶段实现 `WaitOnPermit`，等所有 Worker Pod 都调度成功后才一起放行 | 避免死锁：Worker-0 在 Node-A，Worker-1 等不到资源 → 全部回滚重调 |

```mermaid
graph TB
    subgraph TrainingJob ["AI 训练 Job 调度路径"]
        direction TB
        T1["Pod: gpu=8, schedulerName=gpu-scheduler"]
        T2["Filter: NodeResourcesFit<br/>(剩余 GPU >= 8)"]
        T3["Filter: TaintToleration<br/>(有 GPU Taint 容忍)"]
        T4["Score: MostAllocated<br/>(Bin-Packing, w=5)"]
        T5["Score: GPUTopoScorer<br/>(NVLink+RDMA, w=10)"]
        T6["Score: ImageLocality<br/>(50GB 镜像缓存, w=3)"]
        T7["NormalizeScore → 加权求和"]
        T8["Bind → Node-GPU-03"]

        T1 --> T2 --> T3 --> T4
        T4 --> T5 --> T6 --> T7 --> T8
    end

    subgraph InferenceDP ["AI 推理 Deployment 调度路径"]
        direction TB
        I1["Pod: gpu=1, schedulerName=default-scheduler"]
        I2["Filter: NodeResourcesFit + NodeAffinity"]
        I3["Score: LeastAllocated<br/>(Spread, w=2)"]
        I4["Score: PodTopologySpread<br/>(跨 AZ, w=5)"]
        I5["Bind → Node-GPU-12 (zone-b)"]

        I1 --> I2 --> I3 --> I4 --> I5
    end

    style T5 fill:#d5f5e3,stroke:#27ae60
    style T8 fill:#d6eaf8,stroke:#2980b9
    style I4 fill:#d5f5e3,stroke:#27ae60
    style I5 fill:#d6eaf8,stroke:#2980b9
```

---

<a id="s08"></a>

## 08 · 调度全链路映射

本文在 Obsidian Vault 中与其他笔记的关联关系：

| 关联笔记 | 关联方式 |
|---------|---------|
| [控制循环与调度](控制循环与调度.md) | 本文是其 Scheduler 章节的**源码级延伸**——从"Filter & Score 两步法"下沉到每个插件的算法实现 |
| [Device Plugin](Device%20Plugin.md) | 设备注册后 Scheduler 才能在 Filter 阶段检查 GPU / RDMA 等扩展资源；自定义 Score 插件读取设备拓扑 Label |
| [Operator与CRD](Operator与CRD.md) | 自定义 Operator 可配合自定义 Scheduler 实现 AI 训练任务的全生命周期管理 |
| [发布策略与资源管理](发布策略与资源管理.md) | QoS（Guaranteed / Burstable / BestEffort）影响 Pod 的调度优先级和抢占逻辑 |
| [生产运维与集群规划](生产运维与集群规划.md) | 集群节点池规划（GPU Pool / CPU Pool）直接决定调度策略和 Profile 配置 |
| [Cgroup](../操作系统/Cgroup.md) | Scheduler 分配的 Request/Limit 最终由 Kubelet 通过 cgroup 落地执行 |
| [安全与可观测性](安全与可观测性.md) | Scheduler 的调度延迟、队列长度、插件耗时等指标通过 Prometheus 暴露，是可观测性的重要一环 |

```mermaid
graph LR
    KL["控制循环与调度<br/>Scheduler 概览"] -->|"源码下沉"| THIS["本文<br/>Scheduler 打分机制"]
    DP["Device Plugin<br/>设备注册"] -->|"资源上报"| THIS
    THIS -->|"Plugin 开发"| OP["Operator与CRD"]
    THIS -->|"QoS 影响"| RM["发布策略与资源管理"]
    THIS -->|"集群规划"| PLAN["生产运维与集群规划"]
    THIS -->|"cgroup 落地"| CG["Cgroup"]
    THIS -->|"指标监控"| OB["安全与可观测性"]

    style THIS fill:#d5f5e3,stroke:#27ae60,stroke-width:3px
```

---

[← 上一篇 · Pod 容忍度与污点匹配](Toleration.md) · [本单元目录](../../CATALOG.md#unit-07) · [下一篇 · Device Plugin 与 GPU 分配 →](Device%20Plugin.md)
