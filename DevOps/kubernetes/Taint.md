# 节点污点与调度限制

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [07 Kubernetes 调度与资源管理](../../CATALOG.md#unit-07) · 第 04 课

> **学习目标**　比较 NoSchedule 和 NoExecute 对已运行 Pod 的影响。

## 01 · 本质：节点的“驱逐力场”

在 Kubernetes 调度中，Taint 是一种**作用在节点（Node）上**的属性。它的作用和亲和性（Affinity）正好相反：亲和性是吸引 Pod 过来，而 Taint 是**排斥** Pod，让它们离远点。
如果一个节点被打上了 Taint（比如标明这是昂贵的 GPU 机器，或者节点出现了磁盘故障的异常状态），那么普通的 Pod 在调度器的 Filter 阶段就会被直接拦截，**绝对无法调度到这个节点上**。

## 02 · 核心作用效果 (Effect)

Taint 包含三个核心字段：`key=value:effect`。其中最关键的是排斥效果（Effect），分为三种强度：
1. **`NoSchedule`（强排斥）**：新的 Pod 绝对不准调度过来（除非有 [Toleration](Toleration.md)）。但如果 Pod 之前已经运行在这个节点上了，那它不受影响，可以继续呆着。
2. **`PreferNoSchedule`（软排斥）**：系统会**尽量**不要把 Pod 调度过来，但如果实在没别的节点可用了，也能勉强调度过来凑合。
3. **`NoExecute`（杀无赦）**：最严厉的级别。不仅新的 Pod 进不来，连**原本已经在这个节点上运行的 Pod 也会被立刻驱逐（杀掉）**（除非配置了容忍宽限期）。K8s 经常在节点处于 `NotReady` 或 `DiskPressure` 状态时自动打上这个污点来紧急疏散 Pod。

---

[← 上一篇 · 节点亲和性与调度偏好](NodeAffinity.md) · [本单元目录](../../CATALOG.md#unit-07) · [下一篇 · Pod 容忍度与污点匹配 →](Toleration.md)
