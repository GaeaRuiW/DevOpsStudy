# Pod 容忍度与污点匹配

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [07 Kubernetes 调度与资源管理](../../CATALOG.md#unit-07) · 第 05 课

> **学习目标**　容忍了专用节点的污点，为什么仍可能调度到其他节点？

## 01 · 本质：Pod 的“特权通行证”

与 [Taint](Taint.md)（污点）相生相伴，Toleration 是**配置在 Pod 身上**的属性。
如果说 Taint 是节点上的毒气，那 Toleration 就是 Pod 戴上的防毒面具。只要 Pod 声明了自己能够“容忍”某种特定的 Taint，调度器就会给它开绿灯，允许它无视该污点的排斥力，调度到对应的节点上。

## 02 · 核心用法与注意事项

在部署特殊算力服务（如大模型推理的 GPU 容器）、基础设施组件（如 [DaemonSet](DaemonSet.md)）时，Toleration 是必不可少的。

1. **精准匹配（Equal）**：
   Pod 明确声明：我能容忍 `key=hardware`, `value=gpu`, 且 `effect=NoSchedule` 的污点。拿到这张精准通行证，Pod 就能去独占昂贵的 GPU 机器，而其他普通 Pod 则会被污点挡在门外。
2. **粗暴兜底（Exists）**：
   你可以把操作符设置为 `Exists` 并且不写具体的 key 或 value。这意味着：“我能容忍这世上的**所有**污点！”
   这就是为什么像 Calico / Prometheus 等底层网络或监控代理的 [DaemonSet](DaemonSet.md) 即使在 Master 节点（默认带有 `NoSchedule` 污点）上也能强行部署起来的原因。

---

[← 上一篇 · 节点污点与调度限制](Taint.md) · [本单元目录](../../CATALOG.md#unit-07) · [下一篇 · 调度器打分与节点选择 →](Scheduler打分机制.md)
