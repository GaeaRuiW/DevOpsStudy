# Go 服务容器化与 Kubernetes 部署

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [17 Go 服务开发与部署](../../CATALOG.md#unit-17) · 第 07 课

> **学习目标**　从镜像构建到就绪检查，如何验证服务能接收请求？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 多阶段 Dockerfile](#s01)
- [02 · Docker 镜像优化策略](#s02)
- [03 · Kubernetes 资源配置](#s03)
- [04 · 优雅关闭（Graceful Shutdown）](#s04)
- [05 · 健康检查端点](#s05)
- [06 · HPA 自动伸缩](#s06)
- [07 · ConfigMap 与 Secret 管理](#s07)
- [08 · CI/CD 流水线（GitHub Actions）](#s08)
- [09 · Helm Chart 基础](#s09)

</details>

> 容器化是 Go 微服务上线的标准路径。本篇从 **Dockerfile 编写、镜像优化** 到 **Kubernetes 资源配置、弹性伸缩、CI/CD 集成**，覆盖 Go 服务从构建到生产部署的完整链路。
> **延伸阅读**　[Docker](../../DevOps/容器/Docker%20镜像与容器生命周期.md) | [Kubernetes](../../DevOps/kubernetes/kubectl%20apply%20全链路.md) | [Go 项目分层与工程化](Day13-Go项目结构与工程化.md) | [Go 服务可观测性](Day26-Go可观测性.md)

---

<a id="s01"></a>

## 01 · 多阶段 Dockerfile

```mermaid
graph LR
    subgraph "阶段一：Builder"
        SRC[Go 源码] --> BUILD[go build<br/>编译二进制]
    end

    subgraph "阶段二：Runtime"
        BUILD -->|COPY 二进制| SCRATCH[scratch / distroless<br/>最小运行环境]
        CONF[配置文件] --> SCRATCH
    end

    SCRATCH --> IMG[最终镜像<br/>约 10-15 MB]
```

```dockerfile
# ==================== 阶段一：构建阶段 ====================
FROM golang:1.22-alpine AS builder

# 安装必要的构建工具（如需要 CGO 则安装 gcc）
RUN apk add --no-cache git ca-certificates tzdata

# 设置工作目录
WORKDIR /build

# 先复制依赖文件，利用 Docker 层缓存加速构建
COPY go.mod go.sum ./
RUN go mod download

# 复制源代码
COPY . .

# 静态编译：禁用 CGO，注入版本信息
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
    go build -ldflags="-w -s -X main.version=$(git describe --tags --always)" \
    -o /build/server ./cmd/server/

# ==================== 阶段二：运行阶段 ====================
FROM scratch

# 从 builder 复制 CA 证书（HTTPS 请求需要）
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
# 从 builder 复制时区数据
COPY --from=builder /usr/share/zoneinfo /usr/share/zoneinfo

# 复制编译后的二进制文件
COPY --from=builder /build/server /server
# 复制配置文件
COPY configs/config.yaml /configs/config.yaml

# 设置时区
ENV TZ=Asia/Shanghai

# 暴露服务端口
EXPOSE 8080

# 使用非 root 用户运行（scratch 中需要数字 UID）
USER 1000:1000

# 启动服务
ENTRYPOINT ["/server"]
CMD ["-config", "/configs/config.yaml"]
```

---

<a id="s02"></a>

## 02 · Docker 镜像优化策略

| 优化手段 | 说明 | 效果 |
|---------|------|------|
| 多阶段构建 | 构建阶段用完整 SDK，运行阶段用最小基础镜像 | 镜像从 ~1GB 缩到 ~15MB |
| `CGO_ENABLED=0` | 禁用 CGO 生成纯静态二进制 | 可使用 scratch 镜像 |
| `-ldflags="-w -s"` | 去除调试信息和符号表 | 二进制体积减少 ~30% |
| 层缓存优化 | 先 COPY go.mod/go.sum 再 COPY 源码 | 依赖不变时跳过下载 |
| `.dockerignore` | 排除不必要的文件 | 减小构建上下文 |
| scratch vs distroless | scratch 无任何额外文件；distroless 含基础库 | scratch 最小但无 shell |

```
# .dockerignore — 排除不必要文件
.git
.github
*.md
docs/
test/
coverage.out
bin/
vendor/
```

**基础镜像对比：**

| 基础镜像 | 大小 | 特点 | 适用场景 |
|---------|------|------|---------|
| `golang:1.22` | ~800MB | 完整 Go 工具链 | 仅用于构建阶段 |
| `alpine:3.19` | ~7MB | 含 musl libc 和包管理器 | 需要 shell 调试的场景 |
| `gcr.io/distroless/static` | ~2MB | 无 shell、含 CA 证书和时区 | 生产推荐 |
| `scratch` | 0MB | 空镜像，需手动复制所有依赖 | 极致最小化 |

---

<a id="s03"></a>

## 03 · Kubernetes 资源配置

### Deployment

```yaml
# deploy/k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: go-server
  namespace: production
  labels:
    app: go-server
    version: v1.0.0
spec:
  replicas: 3           # 初始副本数
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate  # 滚动更新策略
    rollingUpdate:
      maxSurge: 1        # 更新时最多多出 1 个 Pod
      maxUnavailable: 0  # 更新时不允许不可用 Pod（零停机）
  selector:
    matchLabels:
      app: go-server
  template:
    metadata:
      labels:
        app: go-server
    spec:
      terminationGracePeriodSeconds: 30  # 优雅关闭等待时间
      containers:
        - name: go-server
          image: registry.example.com/go-server:v1.0.0
          ports:
            - containerPort: 8080
              name: http
          # 资源限制：防止单个 Pod 占用过多资源
          resources:
            requests:
              cpu: "100m"      # 最低保证 0.1 核
              memory: "128Mi"  # 最低保证 128MB
            limits:
              cpu: "500m"      # 上限 0.5 核
              memory: "512Mi"  # 上限 512MB
          # 存活探针：检测进程是否正常运行
          livenessProbe:
            httpGet:
              path: /healthz
              port: 8080
            initialDelaySeconds: 5   # 启动后等待 5 秒开始检查
            periodSeconds: 10        # 每 10 秒检查一次
            failureThreshold: 3      # 连续 3 次失败则重启容器
          # 就绪探针：检测服务是否可以接收流量
          readinessProbe:
            httpGet:
              path: /ready
              port: 8080
            initialDelaySeconds: 3
            periodSeconds: 5
            failureThreshold: 3
          # 环境变量注入
          env:
            - name: APP_SERVER_PORT
              value: "8080"
            - name: APP_DATABASE_DSN
              valueFrom:
                secretKeyRef:
                  name: go-server-secrets
                  key: database-dsn
          # 配置文件挂载
          volumeMounts:
            - name: config
              mountPath: /configs
              readOnly: true
      volumes:
        - name: config
          configMap:
            name: go-server-config
```

### Service 与 Ingress

```yaml
# deploy/k8s/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: go-server
  namespace: production
spec:
  type: ClusterIP
  selector:
    app: go-server
  ports:
    - port: 80
      targetPort: 8080
      protocol: TCP
      name: http
---
# deploy/k8s/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: go-server
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - api.example.com
      secretName: api-tls-cert
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: go-server
                port:
                  number: 80
```

---

<a id="s04"></a>

## 04 · 优雅关闭（Graceful Shutdown）

```mermaid
sequenceDiagram
    participant K8s as Kubernetes
    participant Pod as Go Server Pod
    participant App as HTTP Server

    K8s->>Pod: 发送 SIGTERM 信号
    Note over Pod: terminationGracePeriodSeconds 倒计时开始
    Pod->>App: 捕获 SIGTERM
    App->>App: 停止接收新请求
    App->>App: 等待已有请求处理完成
    App->>App: 关闭数据库连接池
    App->>App: 关闭 Redis 连接
    App->>App: 刷新日志缓冲区
    App-->>K8s: 进程退出 (exit 0)
    Note over K8s: 如果超时未退出，发送 SIGKILL 强制杀死
```

```go
// cmd/server/main.go — 优雅关闭实现
package main

import (
	"context"
	"log"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"
)

func main() {
	// 初始化路由和依赖
	router := setupRouter()

	srv := &http.Server{
		Addr:         ":8080",
		Handler:      router,
		ReadTimeout:  10 * time.Second,
		WriteTimeout: 30 * time.Second,
		IdleTimeout:  60 * time.Second,
	}

	// 在 goroutine 中启动 HTTP 服务
	go func() {
		log.Printf("服务启动: %s", srv.Addr)
		if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
			log.Fatalf("HTTP 服务异常: %v", err)
		}
	}()

	// 监听系统信号：SIGTERM（K8s 停止）和 SIGINT（Ctrl+C）
	quit := make(chan os.Signal, 1)
	signal.Notify(quit, syscall.SIGTERM, syscall.SIGINT)
	sig := <-quit
	log.Printf("收到信号 %v，开始优雅关闭...", sig)

	// 创建超时上下文：最多等待 25 秒（需小于 terminationGracePeriodSeconds）
	ctx, cancel := context.WithTimeout(context.Background(), 25*time.Second)
	defer cancel()

	// 优雅关闭 HTTP 服务：停止接受新连接，等待已有请求完成
	if err := srv.Shutdown(ctx); err != nil {
		log.Printf("HTTP 服务关闭异常: %v", err)
	}

	// 关闭其他资源
	closeDatabase()
	closeRedis()
	flushLogger()

	log.Println("服务已安全退出")
}
```

---

<a id="s05"></a>

## 05 · 健康检查端点

```go
// internal/handler/health.go — 健康检查端点
package handler

import (
	"net/http"
	"github.com/gin-gonic/gin"
)

type HealthHandler struct {
	db    *sql.DB
	redis *redis.Client
}

// Liveness 存活检查：进程是否正常运行（不检查依赖）
func (h *HealthHandler) Liveness(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"status": "alive"})
}

// Readiness 就绪检查：服务是否可以接收流量（检查所有依赖）
func (h *HealthHandler) Readiness(c *gin.Context) {
	// 检查数据库连接
	if err := h.db.PingContext(c.Request.Context()); err != nil {
		c.JSON(http.StatusServiceUnavailable, gin.H{
			"status": "not ready",
			"error":  "数据库连接失败",
		})
		return
	}

	// 检查 Redis 连接
	if err := h.redis.Ping(c.Request.Context()).Err(); err != nil {
		c.JSON(http.StatusServiceUnavailable, gin.H{
			"status": "not ready",
			"error":  "Redis 连接失败",
		})
		return
	}

	c.JSON(http.StatusOK, gin.H{"status": "ready"})
}
```

---

<a id="s06"></a>

## 06 · HPA 自动伸缩

```yaml
# deploy/k8s/hpa.yaml — 水平 Pod 自动伸缩
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: go-server-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: go-server
  minReplicas: 3       # 最少 3 个副本
  maxReplicas: 20      # 最多 20 个副本
  metrics:
    # CPU 使用率超过 70% 时扩容
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    # 内存使用率超过 80% 时扩容
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 30   # 扩容稳定窗口 30 秒
      policies:
        - type: Pods
          value: 4               # 每次最多扩 4 个 Pod
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300  # 缩容稳定窗口 5 分钟（防抖动）
      policies:
        - type: Percent
          value: 25              # 每次最多缩 25%
          periodSeconds: 120
```

---

<a id="s07"></a>

## 07 · ConfigMap 与 Secret 管理

```yaml
# deploy/k8s/configmap.yaml — 应用配置
apiVersion: v1
kind: ConfigMap
metadata:
  name: go-server-config
  namespace: production
data:
  config.yaml: |
    server:
      port: 8080
      read_timeout: 10s
      write_timeout: 30s
    log:
      level: info
      format: json
    redis:
      addr: redis-master:6379
      db: 0
---
# deploy/k8s/secret.yaml — 敏感配置（建议用 SealedSecret 或外部密钥管理）
apiVersion: v1
kind: Secret
metadata:
  name: go-server-secrets
  namespace: production
type: Opaque
stringData:
  database-dsn: "postgres://user:pass@db-host:5432/mydb?sslmode=require"
  redis-password: "redis-secret-password"
```

---

<a id="s08"></a>

## 08 · CI/CD 流水线（GitHub Actions）

```yaml
# .github/workflows/deploy.yaml
name: Build and Deploy

on:
  push:
    tags: ["v*"]       # 打 tag 时触发部署

env:
  REGISTRY: registry.example.com
  IMAGE_NAME: go-server

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      # 第一步：拉取代码
      - uses: actions/checkout@v4

      # 第二步：设置 Go 环境
      - uses: actions/setup-go@v5
        with:
          go-version: "1.22"

      # 第三步：运行代码检查
      - name: Lint
        uses: golangci/golangci-lint-action@v4
        with:
          version: latest

      # 第四步：运行单元测试
      - name: Test
        run: go test -race -coverprofile=coverage.out ./...

      # 第五步：构建并推送 Docker 镜像
      - name: Build and Push
        run: |
          VERSION=${GITHUB_REF#refs/tags/}
          docker build -t $REGISTRY/$IMAGE_NAME:$VERSION .
          docker push $REGISTRY/$IMAGE_NAME:$VERSION

      # 第六步：部署到 Kubernetes
      - name: Deploy to K8s
        run: |
          VERSION=${GITHUB_REF#refs/tags/}
          kubectl set image deployment/go-server \
            go-server=$REGISTRY/$IMAGE_NAME:$VERSION \
            -n production
          kubectl rollout status deployment/go-server \
            -n production --timeout=300s
```

---

<a id="s09"></a>

## 09 · Helm Chart 基础

```
deploy/helm/go-server/
├── Chart.yaml           # Chart 元信息
├── values.yaml          # 默认配置值
├── values-prod.yaml     # 生产环境覆盖值
└── templates/
    ├── deployment.yaml  # Deployment 模板
    ├── service.yaml     # Service 模板
    ├── ingress.yaml     # Ingress 模板
    ├── hpa.yaml         # HPA 模板
    ├── configmap.yaml   # ConfigMap 模板
    └── _helpers.tpl     # 模板辅助函数
```

```yaml
# deploy/helm/go-server/values.yaml — Helm 默认值
replicaCount: 3

image:
  repository: registry.example.com/go-server
  tag: latest
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: true
  host: api.example.com

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 512Mi

autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 20
  targetCPUUtilization: 70

health:
  liveness:
    path: /healthz
    initialDelaySeconds: 5
  readiness:
    path: /ready
    initialDelaySeconds: 3
```

```bash
# Helm 部署命令
helm upgrade --install go-server ./deploy/helm/go-server \
  -f deploy/helm/go-server/values-prod.yaml \
  --set image.tag=v1.2.3 \
  --namespace production
```

---

[← 上一篇 · Go 项目分层与工程化](Day13-Go项目结构与工程化.md) · [本单元目录](../../CATALOG.md#unit-17) · [下一篇 · Worker Pool 与并发上限 →](Day15-Worker%20Pool模式.md)
