# CRI 与 Kubernetes 运行时接口

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [05 容器隔离与运行时](../../CATALOG.md#unit-05) · 第 09 课

> **学习目标**　kubelet 如何通过统一接口请求创建容器？

## 01 · 核心本质：俄罗斯套娃式的分层架构

容器并不是由一个单一程序直接启动的，在现代 Kubernetes 体系下，它的启动是一个“层层外包、各司其职”的过程。
为了打破早年 Docker 一家独大的垄断，业界联合制定了 **OCI 标准 (Open Container Initiative)**，它只规定了两件事：
1. **Image Spec（镜像规范）**：镜像应该长什么样（表现为我们熟悉的各种分层 rootfs 压缩包和 `config.json`）。
2. **Runtime Spec（运行时规范）**：拿到镜像后，该怎么把它解压并跑起来。

基于 OCI 标准，现代容器运行时被拆分成了“高低两层”：

### 高层运行时 (High-level Runtime：containerd)

- 它们是“包工头”。负责从镜像仓库**拉取镜像**、**解压镜像**，以及管理存储卷（Volume）和网络。
- `containerd` 曾经是 Docker Engine 的一部分，后来被剥离出来独立开源。它纯粹、精简、高效，是目前 K8s 默认的运行时。

### 底层运行时 (Low-level Runtime：runc)

- 它们是真正干活的“泥瓦匠”。
- **`runc` 是 OCI 标准的官方参考实现**。它的唯一职责就是：拿到高层运行时（[containerd](containerd.md)）准备好的 rootfs 目录和 JSON 配置，**去向 Linux 内核发起系统调用，申请创建 [Namespace](../操作系统/Namespace.md) 和 [Cgroup](../操作系统/Cgroup.md)，最终把容器进程拉起来**。干完活它就退出了。

## 02 · 那个不可或缺的中间人：containerd-shim

既然 `runc` 创建完容器主进程后就退出了，那容器接下来怎么运行？如果容器挂了谁来收尸？标准输出日志由谁来收集？
答案是 **[containerd-shim](containerd-shim.md)**。
它是每个容器真正的“父进程”，负责接管容器的生命周期，监控状态，收集 stdout/stderr 日志，并防止主控的 [containerd](containerd.md) 进程重启或挂掉时导致运行中的容器变成孤儿。

## 03 · 为什么 K8s 要“弃用” Docker？ (CRI 接口的诞生)

K8s 的 [Kubelet](../kubernetes/Kubelet.md) 为了能够支持各种不同的运行时（而不只是 Docker），定义了一套统一的接口标准叫 **CRI (Container Runtime Interface)**。
- **旧时代的尴尬**：早年 [Kubelet](../kubernetes/Kubelet.md) 不得不维护一个叫 [dockershim](dockershim.md) 的丑陋适配器，调用链路极其臃肿：`Kubelet -> dockershim -> Docker Daemon -> containerd -> shim -> runc`。
- **新时代的清爽**：K8s 直接抛弃了臃肿的 Docker Engine（Docker 现在主要用于开发环境单机构建镜像），直接通过 CRI 插件对接 `containerd`，调用链变成了：`Kubelet -> CRI plugin -> containerd -> shim -> runc`。

## 04 · AI Infra 与架构师进阶：异构算力调度

普通的 `runc` 是无法把宿主机的 GPU 等硬件资源暴露给容器的。
在构建 AI 算力底座（如训练集群）时，我们需要把底层运行时从普通的 `runc` 替换为英伟达提供的 **`nvidia-container-runtime`**。
它的本质是对 `runc` 做了一层 Wrapper（包装）。在向内核请求创建 Namespace 启动容器之前，它会执行一个预处理钩子（Prestart Hook），强行把宿主机的 `/dev/nvidia*` 硬件设备文件和 CUDA 驱动库挂载到容器内部，从而让容器拥有了 GPU 算力。

---

[← 上一篇 · containerd-shim 与进程托管](containerd-shim.md) · [本单元目录](../../CATALOG.md#unit-05) · [下一篇 · dockershim 与运行时迁移 →](dockershim.md)
