# CSI 与存储驱动

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [09 Kubernetes 存储与集群运维](../../CATALOG.md#unit-09) · 第 04 课

> **学习目标**　区分卷的创建、挂接和挂载发生在哪些组件。

## 01 · 核心痛点：为什么 K8s 要搞 CSI 标准？

在早期的 Kubernetes 中（**In-Tree 时代**），所有存储插件（如 AWS EBS、Ceph、NFS）的代码全部硬编码在 Kubernetes 的核心源码里。
- **痛点**：任何一家存储厂商的插件出现 Bug，都可能导致核心组件 [Kube-controller-manager](Kube-controller-manager.md) 崩溃。同时，存储厂商哪怕只修一个小 Bug，也必须苦等 K8s 官方几个月一次的版本发布。
为了打破这种极度耦合的困境，K8s 官方推出了 **CSI 标准（Out-of-Tree 时代）**。K8s 只定义一套标准的 gRPC 接口，各大存储厂商自己写代码实现这套接口，作为独立的 [Pod](Pod.md)（[DaemonSet](DaemonSet.md)/[StatefulSet](StatefulSet.md)）跑在集群里，从而实现了控制面与底层存储厂家的完美解耦。

## 02 · 底层揭秘：CSI 架构的“三大步”挂载流程

当一个应用 [Pod](Pod.md) 申请使用一块 100G 的云盘时，底层的 CSI 组件是如何干活的？

1. **Provision（划分空间） & Attach（挂载到节点） —— 由 Controller Plugin 负责**
   - **Controller Plugin** 通常以 [StatefulSet](StatefulSet.md) 或 [Deployment](Deployment.md) 运行在集群中。它负责跟后端的真实存储设备（比如 Ceph 集群或 AWS API）打交道。
   - 它先真真切切地在存储集群里划出一块 100G 的块存储（LUN）。
   - 然后，通过调用底层 API，把这块存储盘（如 `/dev/vdb`）“插”到 Pod 即将被调度到的目标**宿主机 (Node)** 上。
2. **Mount（格式化并挂载到系统目录） —— 由 Node Plugin 负责**
   - **Node Plugin** 通常以 [DaemonSet](DaemonSet.md) 的形式运行在每一台 Node 上。
   - 盘虽然插到了宿主机上，但没格式化，应用没法用。Node Plugin 负责将盘**格式化**（如 `ext4`），然后调用 Linux 底层的 `mount` 命令，把它挂载到 Kubelet 指定的一个特殊的宿主机目录上（通常位于 `/var/lib/kubelet/pods/...` 下）。
3. **Bind Mount（映射进容器） —— 结合 Namespace**
   - 最终，底层的容器运行时（如 runc）利用 **[Namespace](../操作系统/Namespace.md) (Mount Namespace)** 技术，将这块宿主机目录，绑定挂载（Bind Mount）到容器内部的目录（如 `/data`）中，至此数据链路彻底打通。

## 03 · 用户视角的“铁三角”：PV、PVC、StorageClass

对开发者来说，不需要关心底层有多复杂，只需掌握三层抽象：
- **[PVC](PVC.md) (Persistent Volume Claim)**：用户的**“需求单”**（例如：“我要 100G、能被多个 Pod 并发读写的存储！”）。
- **[PV](PV.md) (Persistent Volume)**：真正的**“物理盘”**在 K8s 里的数字资产映射。
- **[StorageClass](StorageClass.md) (SC)**：**自动化工厂**。当用户丢来一个 PVC 时，SC 会根据配置自动触发 CSI 插件的动态配置（Dynamic Provisioning），捏出一个 PV 并和真实盘绑定起来。

## 04 · AI Infra 架构师进阶：分布式大模型权重的加载

在部署大模型（如 Llama3，权重文件高达 100GB）且需要 10 个推理 Pod 并发读取时，底层存储设计极具挑战：
1. **RWX (ReadWriteMany)**：普通的云盘 (块存储) 只支持 RWO（单节点挂载）。AI 场景必须使用支持并行文件系统的 CSI 驱动，如 CephFS、NFS 或极端的高性能并行存储（如 Lustre/JuiceFS）。
2. **避免 OOM 崩溃**：如果 10 个 Pod 同时把 100GB 强行加载进内存，极易引发 **[Cgroup OOM](../../基础概念/Cgroup%20OOM.md)** 导致物理机宕机。
3. **架构解法**：通过 CSI 挂载并行文件系统到各个节点后，配合 **[mmap](../../基础概念/mmap.md)** 技术和操作系统的 **[Page Cache](../../基础概念/Page%20Cache.md)**。让 100GB 权重在宿主机的物理内存中只保留“一份”缓存，多个容器通过映射共享这块内存区域。这不仅能避免 [OOM](../../基础概念/OOM.md)，还能实现多个 [Pod](Pod.md) 副本极致的秒级冷启动。

---

[← 上一篇 · StorageClass 与动态供给](StorageClass.md) · [本单元目录](../../CATALOG.md#unit-09) · [下一篇 · Helm Chart 与应用安装 →](Helm.md)
