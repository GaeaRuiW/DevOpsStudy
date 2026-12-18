# kubelet 与节点执行

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [06 Kubernetes 控制面与工作负载](../../CATALOG.md#unit-06) · 第 07 课

> **学习目标**　Pod 被分配到节点后，谁负责拉起容器并上报状态？

## 01 · 本质：宿主机上的“包工头”

Kubelet 是运行在 Kubernetes 集群**每一个计算节点（Node）**上的核心 Agent（代理程序）。如果把 [APIServer](Kube-apiserver.md) 比作董事长，那 Kubelet 就是在每个工地现场负责干活的工头。

## 02 · 核心职责

1. **Pod 生命周期管理**：
   Kubelet 通过 [List-Watch](Kube-APIServer%20与%20etcd.md) 向 [APIServer](Kube-apiserver.md) 订阅事件，一旦发现有指派给自己这台机器的 Pod，它就会立刻开始干活：
   - 调用底层的 **[CRI](../容器/CRI.md)**（如 [containerd](../容器/containerd.md)）拉取镜像、启动容器。
   - 调用底层的 **CSI** 挂载存储卷。
   - 调用底层的 **[CNI](CNI.md)** 为容器分配 IP 和网络（详见 [Ingress 与 CNI](Ingress%20与%20CNI.md)）。
2. **健康检查（Probes）**：它负责执行 Liveness、Readiness 和 Startup 探针，发现容器假死会自动重启它。
3. **资源监控（cAdvisor）**：Kubelet 内部集成了 cAdvisor，负责采集当前节点和容器的 CPU、内存（结合 [Cgroup](../操作系统/Cgroup.md)）等使用数据，用于监控和 OOM 驱逐评估。

**注意**：Kubelet **不直接**和底层的 runc 或 Docker 对话，而是通过标准化的 CRI 接口，这极大解耦了 K8s 和底层容器运行时。

---

[← 上一篇 · kube-controller-manager 与控制器](Kube-controller-manager.md) · [本单元目录](../../CATALOG.md#unit-06) · [下一篇 · Deployment 与无状态副本 →](Deployment.md)
