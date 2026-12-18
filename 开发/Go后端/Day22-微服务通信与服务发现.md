# Go 微服务通信与服务发现

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [18 Go 性能与微服务](../../CATALOG.md#unit-18) · 第 08 课

> **学习目标**　依赖实例发生变化时，调用端如何更新可用地址？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 同步 vs 异步通信模式](#s01)
- [02 · 服务发现模式](#s02)
- [03 · 注册中心对比](#s03)
- [04 · 负载均衡策略](#s04)
- [05 · 服务注册与发现 Go 实现（etcd）](#s05)
- [06 · API Gateway 模式](#s06)
- [07 · Service Mesh（服务网格）](#s07)
- [08 · 健康检查与故障检测](#s08)
- [09 · 通信模式选择决策树](#s09)

</details>

> 微服务架构中，服务之间的**通信方式**和**服务发现机制**是系统稳定运行的基石。同步调用适合实时性要求高的场景，异步消息适合解耦与削峰。服务发现让调用方能够动态获取目标服务的地址，配合负载均衡策略实现高可用。本文涵盖通信模式、注册中心、负载均衡、API Gateway、Service Mesh 等核心知识点。
>
> **延伸阅读**　[gRPC 与 Protobuf 接口设计](Day10-gRPC与Protobuf.md) | [Go 限流、熔断与降级](Day24-Go限流熔断降级.md) | [Go 服务可观测性](Day26-Go可观测性.md) | [Kubernetes](../../DevOps/kubernetes/kubectl%20apply%20全链路.md)

---

<a id="s01"></a>

## 01 · 同步 vs 异步通信模式

```mermaid
graph LR
    A[客户端] -->|同步 HTTP/gRPC| B[服务A]
    A -->|异步 MQ| C[消息队列]
    C --> D[服务B]
    C --> E[服务C]
    B -->|同步调用| F[服务D]
```

| 维度 | 同步通信 | 异步通信 |
|------|---------|---------|
| 协议 | HTTP/REST、gRPC | AMQP、Kafka、NATS |
| 耦合度 | 较高，调用方需等待响应 | 较低，通过消息队列解耦 |
| 实时性 | 高，立即得到结果 | 低，最终一致 |
| 错误处理 | 调用方直接感知 | 需要重试/死信队列 |
| 适用场景 | 查询、需要立即响应的操作 | 通知、日志、订单处理 |
| 吞吐量 | 受限于下游服务 | 削峰填谷，吞吐量大 |

---

<a id="s02"></a>

## 02 · 服务发现模式

```mermaid
graph TB
    subgraph 客户端发现模式
        C1[服务消费者] -->|1.查询| R1[注册中心]
        R1 -->|2.返回实例列表| C1
        C1 -->|3.负载均衡+调用| S1[服务实例A]
        C1 -->|3.负载均衡+调用| S2[服务实例B]
    end

    subgraph 服务端发现模式
        C2[服务消费者] -->|1.请求| LB[负载均衡器]
        LB -->|2.查询| R2[注册中心]
        LB -->|3.转发| S3[服务实例A]
        LB -->|3.转发| S4[服务实例B]
    end
```

| 模式 | 优点 | 缺点 | 代表 |
|------|------|------|------|
| 客户端发现 | 无中间代理，延迟低 | 客户端逻辑复杂 | Netflix Eureka、go-micro |
| 服务端发现 | 客户端简单 | 负载均衡器成为瓶颈 | AWS ALB、Kubernetes Service |

---

<a id="s03"></a>

## 03 · 注册中心对比

| 特性 | Consul | etcd | Nacos | ZooKeeper |
|------|--------|------|-------|-----------|
| 一致性协议 | Raft | Raft | Raft+Distro | ZAB |
| 健康检查 | HTTP/TCP/gRPC/脚本 | TTL 租约 | 心跳 + HTTP | 临时节点 |
| KV 存储 | 支持 | 支持 | 支持 | 支持 |
| 多数据中心 | 原生支持 | 需自行搭建 | 支持 | 不支持 |
| 配置管理 | 支持 | 需配合 confd | 原生支持 | 需封装 |
| Go SDK | consul/api | go.etcd.io/etcd/client/v3 | nacos-sdk-go | go-zookeeper |

---

<a id="s04"></a>

## 04 · 负载均衡策略

```mermaid
graph LR
    subgraph 常见策略
        A[轮询 Round Robin]
        B[加权轮询 Weighted RR]
        C[随机 Random]
        D[一致性哈希 Consistent Hash]
        E[最少连接 Least Connections]
    end
```

| 策略 | 原理 | 适用场景 |
|------|------|---------|
| 轮询 | 依次分配到每个实例 | 实例性能相近 |
| 加权轮询 | 按权重比例分配 | 实例性能不同 |
| 一致性哈希 | 根据 key 哈希到固定节点 | 有状态服务、缓存亲和 |
| 最少连接 | 选择当前连接数最少的节点 | 长连接场景 |
| P2C | 随机选两个取负载低的 | gRPC 默认策略 |

### Go 实现一致性哈希

```go
package balancer

import (
	"hash/crc32"
	"sort"
	"strconv"
	"sync"
)

// ConsistentHash 一致性哈希负载均衡器
type ConsistentHash struct {
	mu       sync.RWMutex
	ring     []uint32        // 排序后的哈希环
	nodes    map[uint32]string // 哈希值 -> 节点地址
	replicas int             // 每个节点的虚拟节点数量
}

// NewConsistentHash 创建一致性哈希实例
func NewConsistentHash(replicas int) *ConsistentHash {
	return &ConsistentHash{
		nodes:    make(map[uint32]string),
		replicas: replicas,
	}
}

// Add 添加节点，创建多个虚拟节点分布在哈希环上
func (c *ConsistentHash) Add(addr string) {
	c.mu.Lock()
	defer c.mu.Unlock()
	for i := 0; i < c.replicas; i++ {
		hash := crc32.ChecksumIEEE([]byte(strconv.Itoa(i) + addr))
		c.ring = append(c.ring, hash)
		c.nodes[hash] = addr
	}
	sort.Slice(c.ring, func(i, j int) bool { return c.ring[i] < c.ring[j] })
}

// Get 根据 key 查找对应的节点
func (c *ConsistentHash) Get(key string) string {
	c.mu.RLock()
	defer c.mu.RUnlock()
	if len(c.ring) == 0 {
		return ""
	}
	hash := crc32.ChecksumIEEE([]byte(key))
	// 二分查找第一个 >= hash 的节点
	idx := sort.Search(len(c.ring), func(i int) bool { return c.ring[i] >= hash })
	if idx == len(c.ring) {
		idx = 0 // 环形结构，回到第一个节点
	}
	return c.nodes[c.ring[idx]]
}
```

---

<a id="s05"></a>

## 05 · 服务注册与发现 Go 实现（etcd）

```go
package discovery

import (
	"context"
	"log"
	"time"

	clientv3 "go.etcd.io/etcd/client/v3"
)

// ServiceRegistry 基于 etcd 的服务注册器
type ServiceRegistry struct {
	client  *clientv3.Client
	leaseID clientv3.LeaseID
}

// NewRegistry 创建注册器并连接 etcd
func NewRegistry(endpoints []string) (*ServiceRegistry, error) {
	client, err := clientv3.New(clientv3.Config{
		Endpoints:   endpoints,
		DialTimeout: 5 * time.Second,
	})
	if err != nil {
		return nil, err
	}
	return &ServiceRegistry{client: client}, nil
}

// Register 注册服务并通过租约保活
func (r *ServiceRegistry) Register(ctx context.Context, name, addr string, ttl int64) error {
	// 创建租约，TTL 为心跳间隔
	lease, err := r.client.Grant(ctx, ttl)
	if err != nil {
		return err
	}
	r.leaseID = lease.ID

	// 将服务地址写入 etcd，绑定租约
	key := "/services/" + name + "/" + addr
	_, err = r.client.Put(ctx, key, addr, clientv3.WithLease(lease.ID))
	if err != nil {
		return err
	}

	// 自动续约，防止服务异常退出后 key 残留
	ch, err := r.client.KeepAlive(ctx, lease.ID)
	if err != nil {
		return err
	}
	go func() {
		for ka := range ch {
			if ka == nil {
				log.Println("租约续约失败，服务可能已下线")
				return
			}
		}
	}()
	return nil
}

// Discover 发现服务：获取所有实例地址
func (r *ServiceRegistry) Discover(ctx context.Context, name string) ([]string, error) {
	prefix := "/services/" + name + "/"
	resp, err := r.client.Get(ctx, prefix, clientv3.WithPrefix())
	if err != nil {
		return nil, err
	}
	addrs := make([]string, 0, len(resp.Kvs))
	for _, kv := range resp.Kvs {
		addrs = append(addrs, string(kv.Value))
	}
	return addrs, nil
}

// Watch 监听服务变更事件（节点上下线）
func (r *ServiceRegistry) Watch(ctx context.Context, name string) clientv3.WatchChan {
	prefix := "/services/" + name + "/"
	return r.client.Watch(ctx, prefix, clientv3.WithPrefix())
}
```

---

<a id="s06"></a>

## 06 · API Gateway 模式

```mermaid
graph TB
    Client[客户端] --> GW[API Gateway]
    GW --> Auth[认证鉴权]
    GW --> RateLimit[限流]
    GW --> Route[路由转发]
    Route --> SvcA[用户服务]
    Route --> SvcB[订单服务]
    Route --> SvcC[商品服务]
    GW --> Log[日志/监控]
```

| 功能 | 说明 |
|------|------|
| 路由转发 | 根据路径/Header 路由到后端服务 |
| 认证鉴权 | 统一 JWT/OAuth2 校验 |
| 限流熔断 | 保护后端服务不被击垮 |
| 协议转换 | HTTP -> gRPC，聚合多个后端响应 |
| 灰度发布 | 基于 Header/Cookie 分流到不同版本 |
| 常见网关 | Kong、APISIX、Traefik、自研 Go 网关 |

---

<a id="s07"></a>

## 07 · Service Mesh（服务网格）

```mermaid
graph LR
    subgraph Pod A
        AppA[应用A] <-->|localhost| ProxyA[Envoy Sidecar]
    end
    subgraph Pod B
        AppB[应用B] <-->|localhost| ProxyB[Envoy Sidecar]
    end
    ProxyA <-->|mTLS| ProxyB
    CP[Istio 控制平面] -->|配置下发| ProxyA
    CP -->|配置下发| ProxyB
```

| 概念 | 说明 |
|------|------|
| Sidecar | 每个服务旁部署代理（Envoy），拦截所有进出流量 |
| 控制平面 | Istio/Linkerd 管理配置、证书、策略 |
| 数据平面 | Envoy 代理，负责流量转发、重试、熔断 |
| mTLS | 服务间自动加密通信 |
| 流量管理 | 金丝雀发布、故障注入、超时重试 |
| 优势 | 业务代码无需关心通信基础设施 |
| 劣势 | 增加运维复杂度和延迟（约 1-2ms） |

---

<a id="s08"></a>

## 08 · 健康检查与故障检测

```go
package health

import (
	"encoding/json"
	"net/http"
	"sync"
)

// Status 健康状态枚举
type Status string

const (
	StatusUp   Status = "UP"
	StatusDown Status = "DOWN"
)

// Checker 健康检查器
type Checker struct {
	mu     sync.RWMutex
	checks map[string]func() error // 各依赖的检查函数
}

// NewChecker 创建健康检查器
func NewChecker() *Checker {
	return &Checker{checks: make(map[string]func() error)}
}

// AddCheck 注册一个依赖的健康检查
func (c *Checker) AddCheck(name string, fn func() error) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.checks[name] = fn
}

// Handler 返回 HTTP 健康检查接口
func (c *Checker) Handler() http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		c.mu.RLock()
		defer c.mu.RUnlock()

		result := map[string]interface{}{"status": StatusUp}
		details := make(map[string]string)
		overall := StatusUp

		for name, check := range c.checks {
			if err := check(); err != nil {
				details[name] = err.Error()
				overall = StatusDown // 任一依赖不健康则整体不健康
			} else {
				details[name] = string(StatusUp)
			}
		}

		result["status"] = overall
		result["details"] = details

		if overall == StatusDown {
			w.WriteHeader(http.StatusServiceUnavailable)
		}
		json.NewEncoder(w).Encode(result)
	}
}
```

---

<a id="s09"></a>

## 09 · 通信模式选择决策树

```mermaid
graph TD
    Start[需要服务间通信] --> Q1{需要立即响应?}
    Q1 -->|是| Q2{内部服务间?}
    Q1 -->|否| Async[异步消息队列]
    Q2 -->|是| gRPC[gRPC - 高性能二进制协议]
    Q2 -->|否| REST[HTTP REST - 对外兼容性好]
    Async --> Q3{需要顺序保证?}
    Q3 -->|是| Kafka[Kafka - 分区有序]
    Q3 -->|否| NATS[NATS/RabbitMQ - 简单高效]
```

---

[← 上一篇 · Go 接口表示与反射](Day21-interface与反射.md) · [本单元目录](../../CATALOG.md#unit-18) · [下一篇 · Go 分布式事务与一致性 →](Day23-分布式事务与一致性.md)
