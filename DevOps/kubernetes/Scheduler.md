# kube-scheduler 与节点筛选

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [07 Kubernetes 调度与资源管理](../../CATALOG.md#unit-07) · 第 01 课

> **学习目标**　调度器为什么先过滤不可用节点，再比较剩余节点？

## 01 · 核心原理：调度的“过五关斩六将”

当你在 K8s 里执行 `kubectl apply -f pod.yaml` 后，Kube-scheduler 就像一个极其严格的 HR，要在集群的几百个节点（候选人）里给这个 Pod 找个最合适的工位。

> **关键认知**：[Controller](Kube-controller-manager.md) 新建出来的 Pod，`spec.nodeName` 字段是**空的**（Pod 处于 `Pending` 状态）。Scheduler 只负责选节点、填 `nodeName`（Bind），**绝对不负责运行 Pod**——真正拉起容器的是目标节点上的 [Kubelet](Kubelet.md)。详见 [控制循环与调度](控制循环与调度.md)。

整个调度流程严格分为 3 大阶段：

### Filter (过滤/预选阶段 —— “能不能去”)

调度器首先会淘汰掉那些绝对不满足条件的节点。
- **资源检查**：Node 剩下的可用 CPU/内存，够不够 Pod 声明的 `Requests`（注意，这里只看 Request，不看 Limit）？
- **[NodeSelector](NodeSelector.md) / [NodeAffinity](NodeAffinity.md) (亲和性)**：[Pod](Pod.md) 在 YAML 里强硬声明“我只去带 `disktype=ssd` 标签的节点”，不符合的直接淘汰。
- **[Taint](Taint.md) (污点) 与 [Toleration](Toleration.md) (容忍)**：Node 可以在自己身上打上污点（比如“我是专属 GPU 机器，凡人勿近”），除非 [Pod](Pod.md) 在配置里明确声明自己拥有对应的“容忍度 (Toleration)”，否则绝对无法被调度到该节点。

### Score (打分/优选阶段 —— “去哪最好”)

过了 Filter 的节点可能有很多个，调度器会根据一系列算法给它们打分（0-100分），谁得分最高，[Pod](Pod.md) 就去谁那。
- **ImageLocality**：谁的硬盘上已经有了这个 Pod 需要的 Docker 镜像？有的得分高，因为可以省去网络拉取镜像的时间，实现秒级冷启动。
- **NodeResourcesLeastAllocated**：谁比较空闲？越空闲的机器得分越高，用来实现集群整体的负载均衡。

### Bind (绑定阶段 —— “官宣”)

选出最高分的 Node 后，Scheduler 会把这个决定写回 [etcd](etcd.md)（通过 [APIServer](Kube-apiserver.md)），然后目标节点上的 [Kubelet](Kubelet.md) 通过 [List-Watch](Kube-APIServer%20与%20etcd.md) 收到通知，正式开始拉起容器。

---

## 02 · 🛠️ 附加高频场景：OOMKilled 排查四步法

顺着资源限制的逻辑，当线上 Pod 频繁重启并报 **OOMKilled** 时，高级 DevOps 的排查思路：

1. **确认故障现场**：`kubectl describe pod` 看退出的状态码。如果是 `Exit Code 137` 且 Reason 为 `OOMKilled`，确定是被系统杀了。
2. **界定是系统 OOM 还是 Cgroup OOM（核心）**：
   - 去宿主机看 `/var/log/messages` 或 `dmesg -T`。
   - 如果是 **[OOM](../../基础概念/OOM.md) (System OOM)**，说明整台宿主机物理内存爆了，内核 [OOM](../../基础概念/OOM.md) Killer 随机杀了这个 Pod 保命。
   - 如果是 **[Cgroup OOM](../../基础概念/Cgroup%20OOM.md)**，说明宿主机内存还很充足，只是这个 [Pod](Pod.md) 触碰了它自己在 YAML 里定义的 `limits.memory`。
1. **分析应用层内存分配**：
   - 比如 Java 应用，是不是 JVM 的 `-Xmx` (堆内存最大值) 设置得比 K8s 的 limit 还要大？导致 JVM 以为还有内存，疯狂 GC 依然超限被内核干掉。
   - 比如 AI Python 推理服务，是不是并发数过高，KV Cache 爆掉了内存？或者是频繁读取大文件导致 [Page Cache](../../基础概念/Page%20Cache.md) 撑爆了 [Cgroup](../操作系统/Cgroup.md) Limit？
1. **修复与监控预防**：
   - 短期：如果业务重要，调大 `limits.memory`，并确保 limits 和 requests 一致（设置为 Guaranteed QoS 级别），防止节点资源紧张时被优先驱逐。
   - 长期：配置 Prometheus 告警规则，通过 `container_memory_working_set_bytes` 指标，当使用率达到 Limit 的 85% 时触发飞书告警，提前介入。

---

[← 上一篇 · kubectl apply 请求全链路](kubectl%20apply%20全链路.md) · [本单元目录](../../CATALOG.md#unit-07) · [下一篇 · nodeSelector 与节点标签 →](NodeSelector.md)
