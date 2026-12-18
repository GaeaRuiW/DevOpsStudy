## Ingress

### 本质：七层路由大闸（南北向流量入口）
Ingress 是 K8s 中将集群外部 HTTP/HTTPS 流量路由到内部 [[Service]] 的 API 规则集合。它解决了 NodePort 端口受限和 LoadBalancer 成本爆炸的问题——只需一个公网 IP，就能按域名（Host）和路径（Path）精准路由到后端几千个 Service。

### 核心组件
- **Ingress 资源**：YAML 规则定义（Host + Path → Service 映射）
- **Ingress Controller**：真正干活的 [[Pod]]（Nginx / Envoy / Traefik / Kong），通过 [[Kube-APIServer 与 etcd|List-Watch]] 感知规则变化，自动生成配置并热更新（`nginx -s reload`），零停机

### 关键能力

| 能力 | 说明 |
|------|------|
| **域名 + 路径路由** | `/v1/chat` → vLLM Service，`/v1/embed` → 向量 Service |
| **SSL 终结** | 在 Controller 层解密 HTTPS，后端 Pod 只处理 HTTP |
| **灰度发布（Canary）** | `canary-weight: "10"` → 10% 流量切新版 |
| **限流 / 鉴权** | 通过 annotations 配置速率限制、BasicAuth、OAuth |
| **动态热更新** | List-Watch 驱动，配置变更实时生效 |

### 与 Nginx 的关系
Ingress Controller（nginx-ingress）本质就是一个 [[LVS与Nginx|Nginx]] Pod。Day 10 学的 Master-Worker 架构、epoll 事件循环在此完全复用。

详见 [[Ingress 与 CNI]]。
