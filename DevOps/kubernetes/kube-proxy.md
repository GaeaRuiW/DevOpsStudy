# kube-proxy 与服务转发

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [08 Kubernetes 服务与网络](../../CATALOG.md#unit-08) · 第 04 课

> **学习目标**　Service 的虚拟地址如何映射到具体后端？

## 01 · 本质：内核转发规则的配置下发员

kube-proxy 以 [DaemonSet](DaemonSet.md) 形式运行在集群每个 Node 上。它**不转发任何数据包**，而是通过 [List-Watch](Kube-APIServer%20与%20etcd.md) 监听 [Service](Service.md) 和 [Endpoints](Endpoints.md)（或 EndpointSlice）的变化，将映射关系翻译为 Linux 内核的网络规则。真正的流量转发由内核 netfilter 完成。

## 02 · 三代模式演进

| 模式 | 数据面 | 复杂度 | 说明 |
|------|--------|--------|------|
| userspace（已废弃） | 用户态转发 | — | kube-proxy 亲自转发，两次内核/用户态切换，性能极差 |
| **iptables**（当前默认） | 内核态 | **O(N)** | 线性规则链，全量刷新，大集群延迟达分钟级 |
| **IPVS**（推荐） | 内核态 | **O(1)** | Hash 表查找，增量更新，支持 rr/wrr/lc/wlc/dh/sh 等丰富算法 |

## 03 · 核心对比：iptables vs IPVS

| 维度 | iptables | IPVS |
|------|----------|------|
| 数据结构 | 线性链表 | Hash 表 |
| 匹配 | O(N) 逐条遍历 | O(1) 一次哈希 |
| 规则更新 | 全量重写（加锁） | 增量更新 |
| 负载均衡 | 概率轮询（粗糙） | rr / lc / wlc 等高级算法 |
| 适用规模 | < 1000 Service | 无上限 |

## 04 · 与 LVS 的血缘

IPVS 模式本质就是在每个 Node 上运行迷你 [LVS](../网络/LVS与Nginx.md)。ClusterIP = VIP，Pod = Real Server。04.07 的 LVS 调度算法在此完全复用。

详见 [kube-proxy 与内核转发](kube-proxy%20与内核转发.md)。

---

[← 上一篇 · Service 与后端地址的关联](Service%20与%20Endpoints.md) · [本单元目录](../../CATALOG.md#unit-08) · [下一篇 · kube-proxy 的内核转发路径 →](kube-proxy%20与内核转发.md)
