# 大规模 GPU 训练集群调度

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [22 AI 基础设施与平台设计](../../CATALOG.md#unit-22) · 第 09 课

> **学习目标**　多卡任务必须同时启动时，如何避免资源被部分占用？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · AI 训练底座四层架构](#s01)
- [02 · 原生 K8s 的灾难现场](#s02)
- [03 · 瓶颈深度分析](#s03)
- [04 · 优化方案](#s04)
- [05 · Volcano vs Kueue vs YuniKorn 选型](#s05)
- [06 · 完整数据流：从提交到完成](#s06)
- [07 · K8s / DevOps / SRE 视角](#s07)
- [08 · 与推理平台的对比](#s08)
- [09 · 课后作业（2 小时闭环）](#s09)

</details>

> **关键词**：原生 K8s 死锁 / All-or-Nothing / Gang Scheduling（Volcano / PodGroup）/ 拓扑感知（交换机 + NUMA）/ Checkpoint 断点续训
> **前置知识**：[控制循环与调度](../kubernetes/控制循环与调度.md)（06.11）、[Scheduler打分机制](../kubernetes/Scheduler打分机制.md)、[Device Plugin](../kubernetes/Device%20Plugin.md)、[RDMA与RoCEv2](../网络/RDMA与RoCEv2.md)、[大模型推理平台](大模型推理平台.md)（22.08）

---

<a id="s01"></a>

## 01 · AI 训练底座四层架构

千卡集群绝不是简单的机器堆叠——从任务编排到物理网络，每一层都需要专门设计。

```mermaid
graph TB
    subgraph L1 ["第一层：任务编排（Job Controller）"]
        JOB["Kubeflow PyTorchJob / MPIJob<br/>Kueue 多租户队列<br/>拆解 Master + N × Worker"]
    end

    subgraph L2 ["第二层：核心调度（Advanced Scheduler）"]
        SCHED["Volcano / Kueue / YuniKorn<br/>Gang Scheduling（全有或全无）<br/>拓扑感知 + 公平共享"]
    end

    subgraph L3 ["第三层：计算与网络"]
        subgraph NODE1 ["GPU Node-1（8×H100）"]
            GPU1["GPU 0~7<br/>机内 NVLink 900 GB/s"]
            NIC1["RDMA NIC<br/>同 PCIe 根节点"]
        end
        subgraph NODE2 ["GPU Node-2（8×H100）"]
            GPU2["GPU 0~7<br/>机内 NVLink 900 GB/s"]
            NIC2["RDMA NIC<br/>同 PCIe 根节点"]
        end
        NODE1 <-->|"RoCEv2 / InfiniBand<br/>400 Gbps"| NODE2
    end

    subgraph L4 ["第四层：并行存储"]
        STORE["CPFS / JuiceFS / Lustre（CSI）<br/>训练数据并发读取<br/>Checkpoint 快照写入"]
    end

    USER["算法工程师<br/>提交 PyTorchJob"] --> JOB
    JOB -->|"创建 PodGroup"| SCHED
    SCHED -->|"Gang Bind"| NODE1
    SCHED -->|"Gang Bind"| NODE2
    STORE -.->|"CSI Mount"| NODE1
    STORE -.->|"CSI Mount"| NODE2

    style L1 fill:#d6eaf8,stroke:#2980b9
    style L2 fill:#fdebd0,stroke:#e67e22
    style L3 fill:#fadbd8,stroke:#e74c3c
    style L4 fill:#d5f5e3,stroke:#27ae60
```

| 层级 | 原生 K8s | AI 训练底座 | 关键差异 |
|------|---------|-----------|---------|
| **任务编排** | Deployment / Job | PyTorchJob / MPIJob + Kueue 队列 | 训练任务有 Master-Worker 拓扑 |
| **调度器** | kube-scheduler（逐 Pod） | Volcano / Kueue（Gang 全局） | All-or-Nothing 防死锁 |
| **网络** | Flannel / Calico（TCP） | [RDMA / RoCEv2](../网络/RDMA与RoCEv2.md)（400 Gbps） | GPU 间通信必须绕过内核 |
| **存储** | 普通 PVC | 并行文件系统（CSI） | Checkpoint 高吞吐写入 |

> **与推理的本质差异**：[大模型推理平台](大模型推理平台.md)是**在线服务**（低延迟、流式响应）；训练是**离线批处理**（高吞吐、强同步、小时~月级运行）。调度哲学完全不同。

---

<a id="s02"></a>

## 02 · 原生 K8s 的灾难现场

### 死锁复现：100 卡训练任务 vs 99 张空闲卡

```mermaid
sequenceDiagram
    participant DS as 算法工程师
    participant API as kube-apiserver
    participant SCHED as kube-scheduler（原生）
    participant CLUSTER as 集群（99 张空闲 GPU）

    DS ->> API: 提交 PyTorchJob<br/>需要 100 × nvidia.com/gpu
    API ->> API: 创建 100 个 Worker Pod

    loop 逐个调度（Pod-by-Pod）
        SCHED ->> CLUSTER: Pod-1 → 找到空闲 GPU → Bind ✅
        SCHED ->> CLUSTER: Pod-2 → 找到空闲 GPU → Bind ✅
        Note over SCHED: ... 调度了 99 个 ...
        SCHED ->> CLUSTER: Pod-100 → 没有空闲 GPU → Pending ❌
    end

    Note over CLUSTER: ☠️ 灾难降临！<br/>99 个 Pod 已启动 → NCCL init_process_group()<br/>死等第 100 个节点建立通信环<br/>GPU 利用率 = 0%<br/>算力全部浪费！

    Note over CLUSTER: 其他小任务也分不到 GPU<br/>因为 99 张卡被"占"着空转<br/>整个集群资源死锁！
```

**为什么原生调度器会这样？**

原生 [kube-scheduler](../kubernetes/控制循环与调度.md) 的核心哲学是"**逐个 Pod 独立调度**"——它看的是单个 Pod 的 requests，从不关心"这 100 个 Pod 属于同一个任务、必须同时就绪"。这个设计完美适配微服务（每个 Pod 独立工作），但对 AI 分布式训练（NCCL 强同步）来说是致命缺陷。

| 维度 | 微服务 | AI 分布式训练 |
|------|-------|-------------|
| Pod 间关系 | **独立**（各自服务请求） | **强耦合**（NCCL All-Reduce 同步） |
| 部分就绪 | ✅ 正常工作 | ❌ 全部挂起等待 |
| 调度粒度 | 单 Pod | **整个 PodGroup** |
| 失败影响 | 1 个 Pod 挂 → 其余不受影响 | 1 张 GPU 挂 → **整个任务崩溃** |

---

<a id="s03"></a>

## 03 · 瓶颈深度分析

### 瓶颈 1：调度死锁（All-or-Nothing 缺失）

```mermaid
graph LR
    subgraph DEADLOCK ["死锁场景"]
        JOB_A["Job-A<br/>需要 64 GPU"]
        JOB_B["Job-B<br/>需要 64 GPU"]
        CLUSTER_D["集群空闲 100 GPU"]
    end

    JOB_A -->|"分到 64 ✅"| CLUSTER_D
    JOB_B -->|"分到 36 ❌<br/>还差 28 → Pending"| CLUSTER_D

    Note["Job-B 的 36 个 Pod 占着 GPU 空转<br/>Job-C/D/E 也拿不到足够的卡<br/>→ 连锁死锁！"]

    style DEADLOCK fill:#fadbd8,stroke:#e74c3c
```

### 瓶颈 2：网络木桶效应（拓扑盲区）

```
千卡集群物理拓扑：

        ┌──── Spine Switch ────┐
        │                      │
   ┌────┴────┐            ┌────┴────┐
   │  ToR-A  │            │  ToR-B  │
   │ Leaf SW │            │ Leaf SW │
   └─┬─┬─┬─┬┘            └┬─┬─┬─┬─┘
     │ │ │ │               │ │ │ │
    N1 N2 N3 N4           N5 N6 N7 N8

如果 Scheduler 把同一个训练任务的 8 个 Node
分散到 ToR-A 和 ToR-B 下：

  N1(ToR-A) ←──── 跨 Spine ────→ N5(ToR-B)
  延迟: 5μs → 50μs（10 倍！）
  带宽: 400Gbps → 受限于 Spine 上行链路

  → NCCL All-Reduce 被最慢的一条链路拖死
  → GPU 利用率从 90% 暴跌到 10%！
```

| 通信路径 | 延迟 | 带宽 | 场景 |
|---------|------|------|------|
| **机内 NVLink** | ~1μs | 900 GB/s | 同一台机器 8 卡互联 |
| **同 ToR RDMA** | ~5μs | 400 Gbps | 同一个机柜的机器 |
| **跨 Spine RDMA** | ~50μs | 受限上行链路 | 不同机柜（灾难！） |
| **跨 DC TCP** | ~1ms | 10 Gbps | 不同数据中心（不可能训练） |

### 瓶颈 3：硬件故障率 100%（千卡月级训练必遇）

| 故障类型 | 频率（千卡/月） | 影响 |
|---------|--------------|------|
| GPU Xid 错误（ECC） | 3~5 次 | 该卡计算结果不可信 → 任务崩溃 |
| GPU 过热降频 | 5~10 次 | 拖慢整个 All-Reduce → 全局变慢 |
| RDMA 网卡丢包 | 2~3 次 | NCCL 超时 → 任务中断 |
| 节点宕机 | 1~2 次 | 直接 Fail-Stop |
| **总计** | **~20 次** | 不做容灾 = 永远训不完 |

> 1000 张 GPU 跑一个月，**硬件故障是 100% 的必然事件**，不是意外。

---

<a id="s04"></a>

## 04 · 优化方案

### 优化 1：Gang Scheduling（帮派调度 / 全有或全无）

```mermaid
graph TB
    subgraph VOLCANO ["Volcano 调度流程"]
        SUBMIT["提交 PyTorchJob<br/>需要 100 GPU"]
        PG["创建 PodGroup<br/>minMember=100"]
        CHECK{"集群空闲 GPU ≥ 100？"}
        QUEUE["排队等待<br/>Pending（不占资源！）"]
        GANG["同时 Bind 100 个 Pod<br/>Gang Scheduling ✅"]
        RUN["NCCL 建环成功<br/>训练开始！"]
    end

    SUBMIT --> PG
    PG --> CHECK
    CHECK -->|"否（只有 99）"| QUEUE
    QUEUE -->|"等待资源释放"| CHECK
    CHECK -->|"是（≥100）"| GANG
    GANG --> RUN

    style QUEUE fill:#fdebd0,stroke:#e67e22
    style GANG fill:#d5f5e3,stroke:#27ae60
```

```yaml
# Volcano PodGroup 配置
apiVersion: scheduling.volcano.sh/v1beta1
kind: PodGroup
metadata:
  name: llama-70b-training
spec:
  minMember: 100          # 最少 100 个 Pod 同时就绪才开始
  queue: gpu-training      # 所属调度队列
  priorityClassName: high-priority
  minResources:
    nvidia.com/gpu: "100"  # 最少需要 100 张 GPU
---
# Volcano Queue（多租户公平共享）
apiVersion: scheduling.volcano.sh/v1beta1
kind: Queue
metadata:
  name: gpu-training
spec:
  weight: 4                # 权重越高，分到的资源越多
  capability:
    nvidia.com/gpu: "512"  # 该队列最多使用 512 张 GPU
```

**Volcano 的调度管线**：

```mermaid
graph LR
    subgraph PIPELINE ["Volcano 调度管线"]
        E["Enqueue<br/>准入检查"]
        A["Allocate<br/>资源预留"]
        P["Preempt<br/>抢占低优先级"]
        R["Reclaim<br/>回收超配资源"]
        B["Backfill<br/>填充碎片"]
    end

    E --> A --> P --> R --> B

    style E fill:#d6eaf8,stroke:#2980b9
    style A fill:#d5f5e3,stroke:#27ae60
    style P fill:#fadbd8,stroke:#e74c3c
    style R fill:#fdebd0,stroke:#e67e22
    style B fill:#f2f3f4,stroke:#95a5a6
```

| Action | 作用 | 解决的问题 |
|--------|------|-----------|
| **Enqueue** | 检查 PodGroup 的 minMember 和 minResources | 不满足条件的任务不进入调度循环 |
| **Allocate** | Gang：同时预留所有 Pod 的资源，全部满足才 Bind | **杜绝死锁** |
| **Preempt** | 高优先级任务可抢占低优先级任务 | 紧急训练任务优先 |
| **Reclaim** | 回收队列超配的资源给其他队列 | 多租户公平共享 |
| **Backfill** | 碎片 GPU 塞小任务 | 提升整体利用率 |

### 优化 2：Topology-Aware Scheduling（拓扑感知）

**集群级：交换机亲和性**

```yaml
# 节点 Label（运维预打标，标记所属 ToR 交换机）
kubectl label node gpu-node-01 topology.kubernetes.io/rack=rack-a
kubectl label node gpu-node-02 topology.kubernetes.io/rack=rack-a
kubectl label node gpu-node-03 topology.kubernetes.io/rack=rack-b

# Volcano Job 拓扑约束
apiVersion: batch.volcano.sh/v1alpha1
kind: Job
metadata:
  name: llama-70b-train
spec:
  schedulerName: volcano
  minAvailable: 8
  plugins:
    sla: []
    gang: []
    tdm: []        # Topology-Domain Manager 插件
  policies:
    - event: PodEvicted
      action: RestartJob
  tasks:
    - replicas: 8
      name: worker
      topologyPolicy:
        preferred:
          - topologyKey: topology.kubernetes.io/rack  # 同机柜优先
      template:
        spec:
          containers:
            - name: trainer
              image: pytorch/pytorch:2.3-cuda12.1
              resources:
                limits:
                  nvidia.com/gpu: "8"
```

**单机级：NUMA 亲和性**

```
┌───────────────────────────────────────────┐
│              GPU Node（双路 CPU）            │
├────────────────────┬──────────────────────┤
│    NUMA Node 0     │     NUMA Node 1      │
│  ┌──────────────┐  │  ┌──────────────┐    │
│  │  CPU 0~31    │  │  │  CPU 32~63   │    │
│  │  DDR5 256GB  │  │  │  DDR5 256GB  │    │
│  │  GPU 0~3     │  │  │  GPU 4~7     │    │
│  │  RDMA NIC 0  │  │  │  RDMA NIC 1  │    │
│  └──────┬───────┘  │  └──────┬───────┘    │
│         │ PCIe 直通 │         │ PCIe 直通   │
│         ↓          │         ↓            │
│    GPUDirect RDMA  │    GPUDirect RDMA    │
│   (零拷贝收发)      │   (零拷贝收发)        │
└────────────────────┴──────────────────────┘

✅ 正确：GPU0 + NIC0 + CPU0 全在 NUMA Node 0 → PCIe 直通
❌ 错误：GPU0(NUMA0) + NIC1(NUMA1) → 跨 NUMA 拷贝，延迟翻倍
```

```yaml
# Kubelet 配置 Topology Manager
# /var/lib/kubelet/config.yaml
topologyManagerPolicy: "single-numa-node"   # 强制同 NUMA
topologyManagerScope: "pod"                 # Pod 维度
```

| 拓扑层级 | 优化手段 | 效果 |
|---------|---------|------|
| **机内 NUMA** | Topology Manager `single-numa-node` | GPU↔NIC 同 NUMA，延迟 -50% |
| **同机柜 ToR** | Volcano `topologyKey: rack` | 避免跨 Spine 通信，带宽 +3~5× |
| **跨机柜** | 尽量避免；若不可避免则用 [RoCEv2](../网络/RDMA与RoCEv2.md) + ECN/PFC 无损网络 | 保证不丢包 |

### 优化 3：Checkpoint 断点续训（容错铁律）

```mermaid
sequenceDiagram
    participant TRAIN as 训练进程（100 Pod）
    participant FS as 并行文件系统（CSI）
    participant MON as 健康监控
    participant JC as Job Controller

    Note over TRAIN: Step 0~499：正常训练

    TRAIN ->> FS: Step 500：保存 Checkpoint<br/>(模型权重 + 优化器状态 + 步数)
    FS -->> TRAIN: 写入完成

    Note over TRAIN: Step 501~987：继续训练

    MON ->> MON: 检测到 Node-5 GPU Xid 错误！
    MON ->> JC: 上报故障

    JC ->> TRAIN: Kill 所有 100 个 Pod（Fail-Fast）
    JC ->> JC: 将 Node-5 标记为不可调度<br/>kubectl cordon gpu-node-5

    JC ->> JC: 重新调度 100 个 Pod<br/>（Volcano Gang Scheduling）
    JC ->> TRAIN: 拉起新的 100 个 Pod

    TRAIN ->> FS: 读取最近 Checkpoint（Step 500）
    FS -->> TRAIN: 加载完成

    Note over TRAIN: 从 Step 501 继续训练<br/>只损失 487 步（约几分钟）
```

**Checkpoint 策略设计**：

| 参数 | 推荐值 | 说明 |
|------|-------|------|
| **保存间隔** | 每 500~1000 步 | 太频繁 → IO 拖慢训练；太稀疏 → 回退太多 |
| **保存方式** | 异步写入 | 不阻塞 GPU 计算 |
| **存储位置** | 并行文件系统（CSI 挂载） | 所有新 Pod 都能立即读取 |
| **保留数量** | 最近 3 个 | 防止最新 Checkpoint 损坏 |
| **写入吞吐** | > 10 GB/s | 70B 模型 Checkpoint 约 140 GB |

```python
# PyTorch 断点续训代码骨架
import torch
import torch.distributed as dist

def save_checkpoint(model, optimizer, step, path):
    """每 500 步异步保存 Checkpoint"""
    if dist.get_rank() == 0:  # 只由 Rank-0 保存
        state = {
            "model": model.state_dict(),
            "optimizer": optimizer.state_dict(),
            "step": step,
            "rng_state": torch.cuda.get_rng_state()
        }
        torch.save(state, f"{path}/ckpt_step_{step}.pt")

def load_checkpoint(model, optimizer, path):
    """启动时自动检测并加载最新 Checkpoint"""
    ckpts = sorted(glob(f"{path}/ckpt_step_*.pt"))
    if ckpts:
        latest = torch.load(ckpts[-1])
        model.load_state_dict(latest["model"])
        optimizer.load_state_dict(latest["optimizer"])
        torch.cuda.set_rng_state(latest["rng_state"])
        return latest["step"]  # 从这一步继续
    return 0  # 从头开始
```

---

<a id="s05"></a>

## 05 · Volcano vs Kueue vs YuniKorn 选型

| 维度 | Volcano | Kueue | YuniKorn |
|------|---------|-------|----------|
| **出身** | CNCF 沙箱，华为主导 | K8s SIG-Scheduling 官方 | Apache 基金会 |
| **Gang Scheduling** | ✅ 原生支持（PodGroup） | ✅ 通过 Workload 抽象 | ✅ 原生支持 |
| **拓扑感知** | ✅ 插件式 | ⚠️ 有限 | ✅ 支持 |
| **多租户队列** | ✅ Queue + 权重 | ✅ ClusterQueue / LocalQueue | ✅ 层级队列 |
| **抢占** | ✅ 细粒度 | ✅ 优先级抢占 | ✅ 支持 |
| **弹性训练** | ⚠️ 需配合 | ⚠️ 需配合 | ⚠️ 需配合 |
| **侵入性** | 替换 Scheduler | 与原生 Scheduler 协同 | 替换 Scheduler |
| **适用场景** | 千卡级训练为主 | K8s 原生生态优先 | Hadoop 迁移用户 |

> **推荐**：纯 AI 训练集群 → **Volcano**（Gang + 拓扑最成熟）。混合集群（训练+推理+微服务）→ **Kueue**（侵入性最低，与原生 Scheduler 共存）。

---

<a id="s06"></a>

## 06 · 完整数据流：从提交到完成

```mermaid
graph TB
    subgraph SUBMIT ["i. 任务提交"]
        USER["算法工程师"] -->|"kubectl apply"| PYTORCHJOB["PyTorchJob<br/>replicas: 100<br/>gpu: 8/pod"]
        PYTORCHJOB --> PODGROUP["PodGroup<br/>minMember: 100"]
    end

    subgraph SCHEDULE ["ii. Gang 调度"]
        PODGROUP --> VOLCANO["Volcano Scheduler"]
        VOLCANO -->|"检查资源"| CHECK{"≥ 800 GPU<br/>且同 ToR？"}
        CHECK -->|"否"| QUEUE["队列排队"]
        CHECK -->|"是"| BIND["Gang Bind<br/>100 Pod 同时绑定"]
    end

    subgraph RUN ["iii. 训练运行"]
        BIND --> NCCL["NCCL init_process_group()<br/>建立 All-Reduce 通信环"]
        NCCL --> TRAIN["分布式训练<br/>每 500 步 Checkpoint"]
    end

    subgraph FAULT ["iv. 故障恢复"]
        TRAIN -->|"GPU 故障"| DETECT["DCGM 检测<br/>Xid Error"]
        DETECT --> KILL["Kill 所有 Pod"]
        KILL --> CORDON["Cordon 故障节点"]
        CORDON --> RESCHEDULE["重新 Gang 调度"]
        RESCHEDULE --> RESTORE["加载 Checkpoint<br/>断点续训"]
    end

    QUEUE -->|"资源释放"| CHECK

    style SUBMIT fill:#d6eaf8,stroke:#2980b9
    style SCHEDULE fill:#fdebd0,stroke:#e67e22
    style RUN fill:#d5f5e3,stroke:#27ae60
    style FAULT fill:#fadbd8,stroke:#e74c3c
```

---

<a id="s07"></a>

## 07 · K8s / DevOps / SRE 视角

| 维度 | 实战动作 |
|------|---------|
| **节点管理** | GPU 节点 Taint + Label（rack/topology/gpu-model）；NFD 自动发现硬件特征 |
| **调度器部署** | Volcano 以 Deployment 部署；配置 Queue 和 PodGroup CRD |
| **网络** | RDMA 网络独立物理平面；[Device Plugin](../kubernetes/Device%20Plugin.md) 暴露 RDMA 设备；PFC/ECN 无损网络配置 |
| **存储** | CSI 挂载并行文件系统；Checkpoint 目录 ReadWriteMany；数据集预加载 |
| **监控** | DCGM Exporter 监控 GPU 健康（Xid/ECC/温度）；NCCL 通信延迟监控；Volcano 队列指标 |
| **故障演练** | 注入 GPU 故障 → 验证 Checkpoint 恢复流程；模拟节点宕机 → 验证 Gang 重调度 |
| **成本优化** | Backfill 碎片 GPU 跑小任务；夜间空闲时段自动提交低优先级训练；Spot 实例跑评估任务 |

> **训练可观测**：GPU 指标采集、MFU 监控与 XID 故障自愈见 [DCGM与GPU可观测](../可观测性/DCGM与GPU可观测.md)。

---

<a id="s08"></a>

## 08 · 与推理平台的对比

| 维度 | [推理平台](大模型推理平台.md)（22.08） | 训练集群（22.09） |
|------|------------------------------|------------------|
| **工作负载** | 在线服务（7×24 常驻） | 离线批处理（小时~月） |
| **调度粒度** | 单 Pod（独立服务请求） | PodGroup（Gang 全有或全无） |
| **扩缩容** | KEDA 秒级弹性 | 任务级排队 + 抢占 |
| **核心瓶颈** | KV Cache 显存碎片 | 网络拓扑 + 调度死锁 |
| **网络** | 普通 TCP 即可 | RDMA 必须 |
| **容错** | Pod 重启即可 | Checkpoint 断点续训 |
| **优化核心** | PagedAttention | Gang + Topology-Aware |
| **存储** | 模型只读挂载 | 数据读取 + Checkpoint 读写 |

---

<a id="s09"></a>

## 09 · 课后作业（2 小时闭环）

**30 分钟画图（千卡集群死锁与解法推演）**：
- 左边画反面教材：需要 4 Pod 的任务 vs 只有 3 个空位 → 3 个 Pod 上去空转 → 大红叉 + 时钟 → "资源死锁，GPU 0% 浪费！"
- 右边画正面教材：PodGroup 大框包着 4 个 Pod → Volcano 看到只有 3 位 → 红牌"排队！" → 等到 4 位空出 → 同时拉起 ✅
- 下方画 NUMA 拓扑：Node 左右分割 → 左：CPU0 + GPU0~3 + NIC0（红线连接"PCIe 直通"）→ 右同理

**30 分钟开口讲（脱稿模拟）**：
- "All-or-Nothing"、"Gang Scheduling"、"Topology-Aware" 这三个词说出来时气场要稳
- 讲清为什么 99 张卡等 1 张卡 = 100% 浪费

**20 分钟写总结（笔记归档）**：
- 核心关键词：原生 K8s 死锁 / All-or-Nothing / Gang Scheduling (Volcano/PodGroup) / 拓扑感知 (交换机+NUMA) / Checkpoint 断点续训

---

[← 上一篇 · 多模型推理平台设计](大模型推理平台.md) · [本单元目录](../../CATALOG.md#unit-22) · [选择下一条路线 →](../../README.md)
