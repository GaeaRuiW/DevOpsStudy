# 节点亲和性与调度偏好

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [07 Kubernetes 调度与资源管理](../../CATALOG.md#unit-07) · 第 03 课

> **学习目标**　哪些规则必须满足，哪些只影响优先级？

## 01 · 本质：新一代的智能节点匹配机制

NodeAffinity 是为了解决 [NodeSelector](NodeSelector.md) 过于僵化的问题而诞生的。它不仅支持更复杂的匹配表达式（如 `In`, `NotIn`, `Exists`, `Gt`），更核心的是它引入了**“软（偏好）”**与**“硬（强制）”**的理念。

## 02 · 核心规则：硬亲和 vs 软亲和

1. **硬亲和（强制规则）**：`requiredDuringSchedulingIgnoredDuringExecution`
   - **语义**：“我**必须**去这种节点，否则我宁可 Pending 到死！”
   - **场景**：大模型训练任务必须调度到 `gpu-type=a100` 的节点上，绝对不能去 CPU 节点凑合。如果集群里现在没有 A100 节点，这个 Pod 宁可等。

2. **软亲和（偏好规则）**：`preferredDuringSchedulingIgnoredDuringExecution`
   - **语义**：“我**尽量**想去这种节点（还会给个偏好权重 1-100），但如果实在没有，去别的节点凑合一下也行。”
   - **场景**：一个普通的 Web 服务，希望**尽量**跑在 `zone=us-east-1a` 的机房以减少网络延迟。但如果 1a 机房资源爆了，调度到 1b 机房也能接受，总比服务直接起不来要强。

*(注：后缀中的 `IgnoredDuringExecution` 意思是，一旦 Pod 已经调度进去了，哪怕后来把节点上的 Label 撕掉了，K8s 也不会把运行中的 Pod 踢走，即“只管上车不管售后”。)*

---

[← 上一篇 · nodeSelector 与节点标签](NodeSelector.md) · [本单元目录](../../CATALOG.md#unit-07) · [下一篇 · 节点污点与调度限制 →](Taint.md)
