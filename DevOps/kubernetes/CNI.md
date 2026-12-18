## CNI（Container Network Interface）

### 本质：跨宿主机 Pod 通信的网络插件标准
K8s 不自己实现网络，而是定义了 CNI 标准接口。各厂商（Flannel、Calico、Cilium）编写插件，由 [[Kubelet]] 在创建 Pod 时调用，为容器分配 IP 并配置跨节点通信。

### K8s 网络铁律
**所有 Pod 都可以不经过 NAT 直接与任何其他 Pod 通信。**

### 两大派系

| 维度 | Overlay 隧道（Flannel VXLAN） | Underlay 路由（Calico BGP） | eBPF（Cilium） |
|------|-------------------------------|---------------------------|----------------|
| **机制** | Pod 包塞进 Node 的 UDP 包（封包/解包） | Node 变路由器，BGP 广播 Pod IP 段 | eBPF 内核态直转，绕过 netfilter |
| **性能** | 损耗 20-30% | 接近原生 | 接近原生 + 更低延迟 |
| **Network Policy** | 不支持 | 支持 | 支持（更高效） |
| **底层要求** | 无（任何网络） | 需 BGP 支持 | 需较新内核（≥4.19） |
| **适用场景** | 小集群 / 测试 | **生产 / AI 算力集群** | 大规模 + 可观测需求 |

### AI 选型决策
分布式训练（NCCL AllReduce）对延迟和带宽极其敏感，**坚决不用 Overlay 隧道**。应选 Calico BGP 或 Cilium，让容器网络性能逼近物理网卡原生水平。

详见 [[Ingress 与 CNI]]。
