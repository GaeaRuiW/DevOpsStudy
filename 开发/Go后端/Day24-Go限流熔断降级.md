# Go 限流、熔断与降级

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [18 Go 性能与微服务](../../CATALOG.md#unit-18) · 第 10 课

> **学习目标**　如何组合请求限速、超时与依赖故障保护？

<details>
<summary>本篇目录 · 8 节</summary>

- [01 · 限流算法全景](#s01)
- [02 · 令牌桶 vs 漏桶](#s02)
- [03 · Go 限流实现](#s03)
- [04 · 熔断器模式](#s04)
- [05 · 降级策略](#s05)
- [06 · 舱壁模式（Bulkhead）](#s06)
- [07 · 自适应限流（Sentinel-Go 思路）](#s07)
- [08 · 限流熔断降级组合使用](#s08)

</details>

> 在高并发系统中，**限流**保护服务不被突发流量压垮，**熔断**防止故障级联扩散，**降级**在资源不足时提供有损但可用的服务。这三者是微服务稳定性建设的核心手段。本文详细介绍各种限流算法、熔断器状态机、降级策略，以及 Go 语言中的具体实现。
>
> **延伸阅读**　[Go 微服务通信与服务发现](Day22-微服务通信与服务发现.md) | [Go 缓存设计与并发回源](Day25-Go缓存设计.md) | [context 与任务取消](Day04-context包.md) | [熔断与降级](../分布式系统/熔断与降级.md)

---

<a id="s01"></a>

## 01 · 限流算法全景

```mermaid
graph LR
    A[限流算法] --> B[固定窗口]
    A --> C[滑动窗口]
    A --> D[令牌桶]
    A --> E[漏桶]
    A --> F[自适应限流]
```

| 算法 | 原理 | 优点 | 缺点 |
|------|------|------|------|
| 固定窗口 | 每个时间窗口内计数 | 实现简单 | 窗口临界点突发（双倍流量） |
| 滑动窗口 | 将窗口细分为多个小窗口 | 平滑，解决临界问题 | 内存占用略大 |
| 令牌桶 | 固定速率往桶中放令牌，请求取令牌 | 允许突发流量 | 需要维护桶状态 |
| 漏桶 | 请求进入桶，固定速率流出处理 | 流量绝对平滑 | 无法应对突发流量 |
| 自适应 | 根据 CPU/延迟动态调整阈值 | 智能，充分利用资源 | 实现复杂 |

---

<a id="s02"></a>

## 02 · 令牌桶 vs 漏桶

```mermaid
graph TB
    subgraph 令牌桶 Token Bucket
        TB1[令牌以固定速率生成] --> TB2[桶有容量上限]
        TB2 --> TB3[请求到来时取令牌]
        TB3 --> TB4[桶满时允许突发]
    end
    subgraph 漏桶 Leaky Bucket
        LB1[请求进入桶中缓冲] --> LB2[桶有容量上限]
        LB2 --> LB3[以固定速率处理请求]
        LB3 --> LB4[桶满时拒绝请求]
    end
```

| 维度 | 令牌桶 | 漏桶 |
|------|--------|------|
| 突发流量 | 允许（桶中有积累的令牌） | 不允许（恒定速率输出） |
| 输出速率 | 可变，最大=桶容量 | 恒定 |
| 使用场景 | API 限流（允许短暂突发） | 流量整形（严格平滑） |
| Go 实现 | golang.org/x/time/rate | 自定义实现 |

---

<a id="s03"></a>

## 03 · Go 限流实现

### 使用 golang.org/x/time/rate（令牌桶）

```go
package ratelimit

import (
	"net/http"
	"golang.org/x/time/rate"
)

// RateLimitMiddleware 基于令牌桶的限流中间件
func RateLimitMiddleware(rps int, burst int) func(http.Handler) http.Handler {
	// rps: 每秒生成令牌数（稳定速率）
	// burst: 桶容量（允许的突发量）
	limiter := rate.NewLimiter(rate.Limit(rps), burst)

	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			// Allow() 非阻塞：有令牌则通过，无令牌直接拒绝
			if !limiter.Allow() {
				http.Error(w, "请求过于频繁，请稍后重试", http.StatusTooManyRequests)
				return
			}
			next.ServeHTTP(w, r)
		})
	}
}
```

### 滑动窗口限流器

```go
package ratelimit

import (
	"sync"
	"time"
)

// SlidingWindowLimiter 滑动窗口限流器
type SlidingWindowLimiter struct {
	mu          sync.Mutex
	windowSize  time.Duration // 窗口总大小
	maxRequests int           // 窗口内最大请求数
	slots       int           // 窗口划分的槽数
	counts      []int         // 每个槽的请求计数
	lastSlot    int           // 上次记录的槽索引
	lastTime    time.Time     // 上次记录时间
}

// NewSlidingWindowLimiter 创建滑动窗口限流器
func NewSlidingWindowLimiter(windowSize time.Duration, maxRequests, slots int) *SlidingWindowLimiter {
	return &SlidingWindowLimiter{
		windowSize:  windowSize,
		maxRequests: maxRequests,
		slots:       slots,
		counts:      make([]int, slots),
		lastTime:    time.Now(),
	}
}

// Allow 判断请求是否允许通过
func (l *SlidingWindowLimiter) Allow() bool {
	l.mu.Lock()
	defer l.mu.Unlock()

	now := time.Now()
	slotDuration := l.windowSize / time.Duration(l.slots)
	// 计算当前属于哪个槽
	currentSlot := int(now.UnixNano()/int64(slotDuration)) % l.slots
	// 计算距离上次经过了几个槽
	elapsed := int(now.Sub(l.lastTime) / slotDuration)

	// 清除过期槽的计数
	if elapsed > 0 {
		for i := 1; i <= elapsed && i <= l.slots; i++ {
			idx := (l.lastSlot + i) % l.slots
			l.counts[idx] = 0
		}
		l.lastSlot = currentSlot
		l.lastTime = now
	}

	// 统计窗口内总请求数
	total := 0
	for _, c := range l.counts {
		total += c
	}

	if total >= l.maxRequests {
		return false // 超过限制，拒绝请求
	}
	l.counts[currentSlot]++
	return true
}
```

---

<a id="s04"></a>

## 04 · 熔断器模式

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : 失败率超过阈值
    Open --> HalfOpen : 超时后尝试恢复
    HalfOpen --> Closed : 探测请求成功
    HalfOpen --> Open : 探测请求失败
```

| 状态 | 说明 | 行为 |
|------|------|------|
| Closed（关闭） | 正常状态 | 所有请求正常通过，统计失败率 |
| Open（打开） | 熔断状态 | 所有请求直接拒绝/走降级逻辑 |
| Half-Open（半开） | 恢复探测 | 放行少量请求试探，成功则关闭，失败则继续熔断 |

### Go 实现熔断器（gobreaker）

```go
package main

import (
	"fmt"
	"io"
	"net/http"
	"time"

	"github.com/sony/gobreaker"
)

func main() {
	// 配置熔断器参数
	cb := gobreaker.NewCircuitBreaker(gobreaker.Settings{
		Name:        "downstream-api",
		MaxRequests: 3,                // Half-Open 状态下最多放行 3 个请求
		Interval:    10 * time.Second, // Closed 状态下每 10 秒重置计数
		Timeout:     30 * time.Second, // Open 状态持续 30 秒后进入 Half-Open
		ReadyToTrip: func(counts gobreaker.Counts) bool {
			// 连续失败 5 次或失败率超过 60% 时触发熔断
			return counts.ConsecutiveFailures >= 5 ||
				(counts.Requests >= 10 && float64(counts.TotalFailures)/float64(counts.Requests) > 0.6)
		},
		OnStateChange: func(name string, from, to gobreaker.State) {
			fmt.Printf("熔断器 [%s] 状态变更: %s -> %s\n", name, from, to)
		},
	})

	// 通过熔断器执行远程调用
	result, err := cb.Execute(func() (interface{}, error) {
		resp, err := http.Get("http://downstream-service/api/data")
		if err != nil {
			return nil, err // 网络错误计为失败
		}
		defer resp.Body.Close()
		if resp.StatusCode >= 500 {
			return nil, fmt.Errorf("服务端错误: %d", resp.StatusCode)
		}
		body, _ := io.ReadAll(resp.Body)
		return string(body), nil
	})

	if err != nil {
		// 走降级逻辑
		fmt.Println("熔断/失败，执行降级:", err)
		return
	}
	fmt.Println("调用成功:", result)
}
```

---

<a id="s05"></a>

## 05 · 降级策略

```mermaid
graph TD
    Req[请求到达] --> Check{服务是否正常?}
    Check -->|正常| Normal[正常处理]
    Check -->|异常/熔断| Degrade[降级策略]
    Degrade --> F1[返回缓存数据]
    Degrade --> F2[返回默认值/兜底数据]
    Degrade --> F3[关闭非核心功能]
    Degrade --> F4[返回友好提示]
```

| 降级策略 | 说明 | 适用场景 |
|---------|------|---------|
| 缓存兜底 | 返回上次成功的缓存结果 | 列表查询、配置获取 |
| 默认值 | 返回预设的兜底数据 | 推荐列表、广告位 |
| 功能开关 | 通过 Feature Toggle 关闭非核心功能 | 促销活动、评论功能 |
| 排队等待 | 请求进入队列，延迟处理 | 秒杀场景 |
| 拒绝服务 | 直接返回错误码 | 最后手段 |

```go
// 降级服务示例
type DegradableService struct {
	cache map[string]string // 缓存兜底数据
}

// GetUserInfo 获取用户信息，支持降级
func (s *DegradableService) GetUserInfo(ctx context.Context, userID string) (string, error) {
	// 正常调用下游服务
	result, err := callUserService(ctx, userID)
	if err == nil {
		s.cache[userID] = result // 更新缓存
		return result, nil
	}

	// 调用失败，使用缓存降级
	if cached, ok := s.cache[userID]; ok {
		log.Printf("用户服务降级，返回缓存数据: userID=%s", userID)
		return cached, nil
	}

	// 缓存也没有，返回默认值
	return `{"name": "未知用户", "avatar": "default.png"}`, nil
}
```

---

<a id="s06"></a>

## 06 · 舱壁模式（Bulkhead）

```mermaid
graph TB
    Req[所有请求] --> Pool1[线程池A: 用户服务 max=20]
    Req --> Pool2[线程池B: 订单服务 max=30]
    Req --> Pool3[线程池C: 支付服务 max=10]
    Pool1 --> SvcA[用户服务]
    Pool2 --> SvcB[订单服务]
    Pool3 --> SvcC[支付服务]
```

```go
package bulkhead

import "context"

// Bulkhead 舱壁隔离器：通过信号量限制并发
type Bulkhead struct {
	sem chan struct{} // 信号量通道
}

// NewBulkhead 创建舱壁，maxConcurrent 为最大并发数
func NewBulkhead(maxConcurrent int) *Bulkhead {
	return &Bulkhead{sem: make(chan struct{}, maxConcurrent)}
}

// Execute 在舱壁保护下执行操作
func (b *Bulkhead) Execute(ctx context.Context, fn func() error) error {
	select {
	case b.sem <- struct{}{}: // 获取信号量
		defer func() { <-b.sem }() // 释放信号量
		return fn()
	case <-ctx.Done(): // 超时或取消
		return ctx.Err()
	}
}
```

> **舱壁模式**的核心思想：将对不同下游服务的调用隔离到独立的资源池中，一个下游慢或挂掉不会耗尽全部资源，不影响其他服务的调用。

---

<a id="s07"></a>

## 07 · 自适应限流（Sentinel-Go 思路）

```mermaid
graph LR
    Monitor[监控指标] --> CPU[CPU 使用率]
    Monitor --> RT[平均响应时间]
    Monitor --> Inflight[并发请求数]
    Monitor --> Calc[动态计算阈值]
    Calc --> Adjust[调整通过率]
```

| 指标 | 触发条件 | 动作 |
|------|---------|------|
| CPU > 80% | 系统负载过高 | 降低通过率 |
| 平均 RT 上升 | 下游变慢 | 减少并发 |
| 并发请求数过高 | 排队严重 | 拒绝新请求 |
| 错误率上升 | 服务质量下降 | 触发熔断 |

```go
// 自适应限流核心思想（简化版）
// maxQPS = maxConcurrency / avgRT
// 根据 Little's Law 动态计算系统能承受的最大 QPS
func adaptiveLimit(avgRT float64, maxConcurrency int) float64 {
	if avgRT <= 0 {
		return float64(maxConcurrency) // 避免除零
	}
	return float64(maxConcurrency) / avgRT
}
```

---

<a id="s08"></a>

## 08 · 限流熔断降级组合使用

```mermaid
graph TD
    Req[请求进入] --> RL{限流检查}
    RL -->|通过| CB{熔断器检查}
    RL -->|拒绝| R429[返回 429]
    CB -->|Closed| Call[调用下游]
    CB -->|Open| Fallback[降级处理]
    Call -->|成功| Resp[正常响应]
    Call -->|失败| Record[记录失败]
    Record --> CB
```

| 层级 | 组件 | 作用 |
|------|------|------|
| 入口层 | API Gateway 限流 | 保护整个系统 |
| 服务层 | 单机限流（令牌桶） | 保护单个实例 |
| 调用层 | 熔断器 | 防止故障扩散 |
| 降级层 | 缓存/默认值 | 保证基本可用 |
| 隔离层 | 舱壁 | 资源隔离 |

---

[← 上一篇 · Go 分布式事务与一致性](Day23-分布式事务与一致性.md) · [本单元目录](../../CATALOG.md#unit-18) · [下一篇 · Go 缓存设计与并发回源 →](Day25-Go缓存设计.md)
