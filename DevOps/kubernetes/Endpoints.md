## Endpoints

### 本质：Service 背后的真实 IP 花名册
Endpoints 是 K8s 中与 [[Service]] 同名自动创建的对象，记录着该 Service 所有**健康且就绪**的后端 [[Pod]] 的 IP + 端口列表。它才是真正决定流量去向的实体。

### 维护机制
1. **Endpoint Controller**（[[Kube-controller-manager]] 内部）通过 [[Kube-APIServer 与 etcd|List-Watch]] 监听 Service 的 Label Selector 和 Pod 状态。
2. Pod 启动且 **Readiness Probe 通过** → 该 Pod 的 IP:Port 被写入 Endpoints。
3. Pod 崩溃 / Readiness Probe 失败 → IP 被**秒级踢除**，新流量不再路由到该 Pod。
4. [[kube-proxy]] Watch 到 Endpoints 变化 → 刷新本机 iptables / IPVS 规则。详见 [[kube-proxy 与内核转发]]。

> Readiness Probe 是 Pod 进入 Endpoints 的"门票"——没有它或探针未通过，Pod 永远不会出现在转发列表中。

### EndpointSlice（K8s 1.21+ 标配）
早期 Endpoints 对象将所有 Pod IP 塞在一起，单 Pod 变动需全量更新整个对象。在万级 Pod 规模下引发 APIServer 性能灾难。

**EndpointSlice** 将 IP 切分为多个 Slice（每个默认 100 条）：
- 单 Pod 变动 → 只更新所在 Slice → 增量分发，影响极小
- APIServer 压力从 O(全量) 降为 O(单 Slice)

详见 [[Service 与 Endpoints]]。
