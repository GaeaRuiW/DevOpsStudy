# nodeSelector 与节点标签

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [07 Kubernetes 调度与资源管理](../../CATALOG.md#unit-07) · 第 02 课

> **学习目标**　如何让 Pod 只选择带有指定标签的节点？

## 01 · 本质：最原始、最简单的强制调度

NodeSelector 是 Kubernetes 早期提供的第一代节点亲和性调度机制。
它的逻辑极其简单粗暴：你在 Pod 的 YAML 里写一个或多个 `Key-Value` 标签，调度器在调度时，只会去寻找**身上带有完全一样标签的 Node**。

## 02 · 优缺点

- **优点**：配置极度简单。比如加一行 `disktype: ssd`，Pod 就只会去挂了 SSD 硬盘的机器。
- **缺点（为什么逐渐被淘汰）**：
  1. **太僵硬**：只支持“等于（Exact Match）”，不支持“除了...之外”、“大于某个版本”等逻辑。
  2. **没有退路**：它是强限制。如果集群里刚好没有带 `disktype: ssd` 标签的节点，这个 Pod 就会永久卡在 `Pending` 状态，死活不调度。

因此，在现代的高级运维与架构中，大家通常会使用更灵活、更强大的替代品：**[NodeAffinity](NodeAffinity.md)**。

---

[← 上一篇 · kube-scheduler 与节点筛选](Scheduler.md) · [本单元目录](../../CATALOG.md#unit-07) · [下一篇 · 节点亲和性与调度偏好 →](NodeAffinity.md)
