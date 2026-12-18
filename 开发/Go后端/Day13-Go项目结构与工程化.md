# Go 项目分层与工程化

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [17 Go 服务开发与部署](../../CATALOG.md#unit-17) · 第 06 课

> **学习目标**　把一个新接口拆到处理层、业务层和存储层。

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 标准 Go 项目布局](#s01)
- [02 · Clean Architecture 在 Go 中的实现](#s02)
- [03 · 依赖注入（Wire）](#s03)
- [04 · 配置管理（Viper）](#s04)
- [05 · 结构化日志（Zap）](#s05)
- [06 · 错误处理模式](#s06)
- [07 · Makefile 构建自动化](#s07)
- [08 · 测试策略](#s08)
- [09 · golangci-lint 配置](#s09)

</details>

> 良好的项目结构和工程化实践是 Go 项目长期可维护的基石。本篇覆盖标准项目布局、Clean Architecture、依赖注入、配置管理、日志、错误处理、构建自动化与测试策略，帮助你构建 **生产级 Go 应用**。
> **延伸阅读**　[Gin 路由与中间件](Day09-Gin框架实战.md) | [Go 服务容器化与 Kubernetes 部署](Day14-Go服务Docker与K8s部署.md) | [Go 服务可观测性](Day26-Go可观测性.md)

---

<a id="s01"></a>

## 01 · 标准 Go 项目布局

```mermaid
graph TD
    ROOT[项目根目录] --> CMD[cmd/]
    ROOT --> INTERNAL[internal/]
    ROOT --> PKG[pkg/]
    ROOT --> API[api/]
    ROOT --> CONFIGS[configs/]
    ROOT --> DEPLOY[deploy/]
    ROOT --> DOCS[docs/]
    ROOT --> TEST[test/]

    CMD --> CMDAPP[cmd/server/main.go<br/>应用入口]
    CMD --> CMDMIGRATE[cmd/migrate/main.go<br/>数据库迁移]

    INTERNAL --> HANDLER[internal/handler/<br/>HTTP 处理层]
    INTERNAL --> SERVICE[internal/service/<br/>业务逻辑层]
    INTERNAL --> REPO[internal/repository/<br/>数据访问层]
    INTERNAL --> MODEL[internal/model/<br/>领域模型]
    INTERNAL --> MIDDLEWARE[internal/middleware/<br/>中间件]

    PKG --> PKGUTIL[pkg/utils/<br/>可复用工具]
    PKG --> PKGCLIENT[pkg/httpclient/<br/>通用客户端]
```

```
myproject/
├── cmd/
│   ├── server/          # 主服务入口
│   │   └── main.go
│   └── worker/          # 后台 worker 入口
│       └── main.go
├── internal/            # 私有代码，不可被外部引用
│   ├── handler/         # HTTP/gRPC 处理器（控制器层）
│   ├── service/         # 业务逻辑层
│   ├── repository/      # 数据访问层（DAO）
│   ├── model/           # 领域模型与数据库模型
│   ├── middleware/      # HTTP 中间件
│   └── config/          # 配置结构定义与加载
├── pkg/                 # 可被外部项目引用的公共库
│   ├── errors/          # 自定义错误类型
│   ├── logger/          # 日志封装
│   └── response/        # 统一响应格式
├── api/                 # API 定义（OpenAPI/Protobuf）
│   └── v1/
├── configs/             # 配置文件
│   ├── config.yaml
│   └── config.prod.yaml
├── deploy/              # 部署配置
│   ├── Dockerfile
│   └── k8s/
├── scripts/             # 脚本工具
├── test/                # 集成测试与 e2e 测试
├── Makefile             # 构建自动化
├── go.mod
└── go.sum
```

---

<a id="s02"></a>

## 02 · Clean Architecture 在 Go 中的实现

```mermaid
graph LR
    subgraph "外层：基础设施"
        H[Handler<br/>HTTP/gRPC] --> S
        DB[(Database)] --> R
        CACHE[(Redis)] --> R
    end

    subgraph "中层：应用逻辑"
        S[Service<br/>业务逻辑] --> R[Repository<br/>数据访问接口]
    end

    subgraph "内层：领域模型"
        M[Model<br/>实体/值对象]
    end

    S --> M
    R --> M

    style M fill:#f96,stroke:#333
    style S fill:#9cf,stroke:#333
    style H fill:#cfc,stroke:#333
```

**核心原则：依赖方向从外向内，内层不依赖外层。**

```go
// internal/model/user.go — 领域模型层：纯数据结构，不依赖任何外部包
type User struct {
	ID        int64     `json:"id"`
	Username  string    `json:"username"`
	Email     string    `json:"email"`
	CreatedAt time.Time `json:"created_at"`
}

// internal/repository/user_repo.go — 数据访问接口：定义在业务层，由基础设施层实现
type UserRepository interface {
	GetByID(ctx context.Context, id int64) (*model.User, error)
	Create(ctx context.Context, user *model.User) error
	Update(ctx context.Context, user *model.User) error
	Delete(ctx context.Context, id int64) error
}

// internal/service/user_service.go — 业务逻辑层：依赖接口而非具体实现
type UserService struct {
	repo   repository.UserRepository  // 依赖接口
	cache  cache.Cache                // 依赖缓存接口
	logger *zap.Logger
}

func NewUserService(repo repository.UserRepository, cache cache.Cache, logger *zap.Logger) *UserService {
	return &UserService{repo: repo, cache: cache, logger: logger}
}

func (s *UserService) GetUser(ctx context.Context, id int64) (*model.User, error) {
	// 先查缓存
	if user, err := s.cache.GetUser(ctx, id); err == nil {
		return user, nil
	}

	// 缓存未命中，查数据库
	user, err := s.repo.GetByID(ctx, id)
	if err != nil {
		s.logger.Error("查询用户失败", zap.Int64("userID", id), zap.Error(err))
		return nil, fmt.Errorf("获取用户失败: %w", err)
	}

	// 回填缓存
	_ = s.cache.SetUser(ctx, user, 10*time.Minute)
	return user, nil
}
```

---

<a id="s03"></a>

## 03 · 依赖注入（Wire）

```go
// internal/wire/wire.go — Wire 依赖注入定义
//go:build wireinject

package wire

import (
	"github.com/google/wire"
	"myproject/internal/handler"
	"myproject/internal/repository"
	"myproject/internal/service"
)

// ProviderSet 按层组织 Provider
var repoSet = wire.NewSet(
	repository.NewMySQLUserRepo,
	// 将具体实现绑定到接口
	wire.Bind(new(repository.UserRepository), new(*repository.MySQLUserRepo)),
)

var serviceSet = wire.NewSet(
	service.NewUserService,
)

var handlerSet = wire.NewSet(
	handler.NewUserHandler,
)

// InitializeApp 注入入口：Wire 自动生成依赖装配代码
func InitializeApp(cfg *config.Config) (*App, error) {
	wire.Build(
		provideDatabase,    // 提供数据库连接
		provideRedis,       // 提供 Redis 客户端
		provideLogger,      // 提供日志实例
		repoSet,
		serviceSet,
		handlerSet,
		NewApp,
	)
	return nil, nil
}
```

```bash
# 生成依赖注入代码
wire ./internal/wire/
```

---

<a id="s04"></a>

## 04 · 配置管理（Viper）

```go
// internal/config/config.go — 配置结构定义
package config

import (
	"github.com/spf13/viper"
	"time"
)

// Config 应用配置：使用 mapstructure tag 映射 YAML 字段
type Config struct {
	Server   ServerConfig   `mapstructure:"server"`
	Database DatabaseConfig `mapstructure:"database"`
	Redis    RedisConfig    `mapstructure:"redis"`
	Log      LogConfig      `mapstructure:"log"`
}

type ServerConfig struct {
	Port         int           `mapstructure:"port"`
	ReadTimeout  time.Duration `mapstructure:"read_timeout"`
	WriteTimeout time.Duration `mapstructure:"write_timeout"`
}

type DatabaseConfig struct {
	DSN             string `mapstructure:"dsn"`
	MaxOpenConns    int    `mapstructure:"max_open_conns"`
	MaxIdleConns    int    `mapstructure:"max_idle_conns"`
	ConnMaxLifetime time.Duration `mapstructure:"conn_max_lifetime"`
}

type RedisConfig struct {
	Addr     string `mapstructure:"addr"`
	Password string `mapstructure:"password"`
	DB       int    `mapstructure:"db"`
}

type LogConfig struct {
	Level  string `mapstructure:"level"`  // debug/info/warn/error
	Format string `mapstructure:"format"` // json/console
}

// Load 加载配置：支持文件、环境变量、命令行参数三级覆盖
func Load(configPath string) (*Config, error) {
	v := viper.New()
	v.SetConfigFile(configPath)
	v.SetConfigType("yaml")

	// 环境变量覆盖：APP_SERVER_PORT -> server.port
	v.SetEnvPrefix("APP")
	v.AutomaticEnv()

	if err := v.ReadInConfig(); err != nil {
		return nil, fmt.Errorf("读取配置文件失败: %w", err)
	}

	var cfg Config
	if err := v.Unmarshal(&cfg); err != nil {
		return nil, fmt.Errorf("解析配置失败: %w", err)
	}
	return &cfg, nil
}
```

---

<a id="s05"></a>

## 05 · 结构化日志（Zap）

```go
// pkg/logger/logger.go — Zap 日志封装
package logger

import (
	"go.uber.org/zap"
	"go.uber.org/zap/zapcore"
	"os"
)

// NewLogger 创建生产级 Logger，支持 JSON 输出和日志级别控制
func NewLogger(level, format string) (*zap.Logger, error) {
	// 解析日志级别
	var zapLevel zapcore.Level
	if err := zapLevel.UnmarshalText([]byte(level)); err != nil {
		return nil, fmt.Errorf("无效的日志级别 %s: %w", level, err)
	}

	// 编码器配置
	encoderConfig := zapcore.EncoderConfig{
		TimeKey:        "ts",
		LevelKey:       "level",
		NameKey:        "logger",
		CallerKey:      "caller",
		MessageKey:     "msg",
		StacktraceKey:  "stacktrace",
		LineEnding:     zapcore.DefaultLineEnding,
		EncodeLevel:    zapcore.LowercaseLevelEncoder,   // 小写级别名
		EncodeTime:     zapcore.ISO8601TimeEncoder,      // ISO8601 时间格式
		EncodeDuration: zapcore.MillisDurationEncoder,
		EncodeCaller:   zapcore.ShortCallerEncoder,      // 短路径调用者
	}

	// 根据 format 选择编码器
	var encoder zapcore.Encoder
	if format == "json" {
		encoder = zapcore.NewJSONEncoder(encoderConfig)  // 生产环境用 JSON
	} else {
		encoder = zapcore.NewConsoleEncoder(encoderConfig) // 开发环境用控制台
	}

	core := zapcore.NewCore(encoder, zapcore.AddSync(os.Stdout), zapLevel)
	return zap.New(core, zap.AddCaller(), zap.AddStacktrace(zapcore.ErrorLevel)), nil
}

// 使用示例：结构化字段比 fmt.Sprintf 性能高 5-10 倍
// logger.Info("用户登录成功",
//     zap.String("username", "zhangsan"),
//     zap.Int64("userID", 12345),
//     zap.Duration("latency", elapsed),
// )
```

---

<a id="s06"></a>

## 06 · 错误处理模式

| 模式 | 说明 | 适用场景 |
|------|------|---------|
| Sentinel Error | 预定义全局错误变量 | 已知的业务错误 |
| Error Wrapping | `fmt.Errorf("...: %w", err)` 包装 | 保留调用链上下文 |
| 自定义错误类型 | 实现 `error` 接口的结构体 | 需要携带额外信息（错误码等） |
| errors.Is/As | 错误链判断与类型断言 | 调用方根据错误类型做决策 |

```go
// pkg/errors/errors.go — 自定义业务错误
package errors

import "fmt"

// 预定义 Sentinel 错误
var (
	ErrNotFound     = &AppError{Code: 404, Message: "资源不存在"}
	ErrUnauthorized = &AppError{Code: 401, Message: "未授权访问"}
	ErrInternal     = &AppError{Code: 500, Message: "内部服务错误"}
)

// AppError 应用错误：携带错误码和上下文信息
type AppError struct {
	Code    int    `json:"code"`
	Message string `json:"message"`
	Err     error  `json:"-"` // 原始错误，不序列化
}

func (e *AppError) Error() string {
	if e.Err != nil {
		return fmt.Sprintf("[%d] %s: %v", e.Code, e.Message, e.Err)
	}
	return fmt.Sprintf("[%d] %s", e.Code, e.Message)
}

// Unwrap 支持 errors.Is/As 进行错误链判断
func (e *AppError) Unwrap() error { return e.Err }

// Wrap 包装底层错误为应用错误
func Wrap(err error, code int, message string) *AppError {
	return &AppError{Code: code, Message: message, Err: err}
}

// 在 Handler 层统一处理错误
func errorHandler(c *gin.Context, err error) {
	var appErr *AppError
	if errors.As(err, &appErr) {
		// 已知业务错误：返回对应状态码
		c.JSON(appErr.Code, gin.H{"error": appErr.Message})
	} else {
		// 未知错误：返回 500 并记录日志
		logger.Error("未处理的错误", zap.Error(err))
		c.JSON(500, gin.H{"error": "服务内部错误"})
	}
}
```

---

<a id="s07"></a>

## 07 · Makefile 构建自动化

```makefile
# Makefile — Go 项目构建自动化
APP_NAME := myserver
VERSION  := $(shell git describe --tags --always)
BUILD_TIME := $(shell date -u +%Y-%m-%dT%H:%M:%SZ)
LDFLAGS  := -X main.version=$(VERSION) -X main.buildTime=$(BUILD_TIME)

.PHONY: all build test lint clean run migrate

# 默认目标：格式化 -> 检查 -> 测试 -> 构建
all: fmt lint test build

# 构建二进制文件：静态编译，禁用 CGO
build:
	CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
	go build -ldflags "$(LDFLAGS)" -o bin/$(APP_NAME) ./cmd/server/

# 运行单元测试，生成覆盖率报告
test:
	go test -race -coverprofile=coverage.out ./internal/...
	go tool cover -func=coverage.out

# 运行集成测试（需要外部依赖）
test-integration:
	go test -tags=integration -v ./test/...

# golangci-lint 静态分析
lint:
	golangci-lint run ./... --config .golangci.yml

# 代码格式化
fmt:
	gofmt -w .
	goimports -w .

# 启动本地开发服务
run:
	go run ./cmd/server/ -config configs/config.yaml

# 数据库迁移
migrate:
	go run ./cmd/migrate/ -config configs/config.yaml

# 生成 Wire 依赖注入代码
wire:
	wire ./internal/wire/

# 清理构建产物
clean:
	rm -rf bin/ coverage.out
```

---

<a id="s08"></a>

## 08 · 测试策略

```mermaid
pyramid
    title 测试金字塔
    "E2E 测试" : 10
    "集成测试" : 30
    "单元测试" : 60
```

| 测试类型 | 覆盖范围 | 工具 | 运行频率 |
|---------|---------|------|---------|
| 单元测试 | 函数/方法级别 | `testing` + `testify` + `gomock` | 每次提交 |
| 集成测试 | 模块间交互 | `testcontainers-go` | 每次 PR |
| E2E 测试 | 全链路场景 | `httptest` + 真实服务 | 每次发布 |

```go
// internal/service/user_service_test.go — 单元测试示例
func TestUserService_GetUser(t *testing.T) {
	ctrl := gomock.NewController(t)
	defer ctrl.Finish()

	// 创建 mock 对象
	mockRepo := mocks.NewMockUserRepository(ctrl)
	mockCache := mocks.NewMockCache(ctrl)
	logger, _ := zap.NewDevelopment()

	svc := service.NewUserService(mockRepo, mockCache, logger)

	t.Run("缓存命中时直接返回", func(t *testing.T) {
		expectedUser := &model.User{ID: 1, Username: "zhangsan"}

		// 设置 mock 期望：缓存命中
		mockCache.EXPECT().GetUser(gomock.Any(), int64(1)).Return(expectedUser, nil)
		// 数据库不应被调用
		mockRepo.EXPECT().GetByID(gomock.Any(), gomock.Any()).Times(0)

		user, err := svc.GetUser(context.Background(), 1)
		assert.NoError(t, err)
		assert.Equal(t, expectedUser, user)
	})

	t.Run("缓存未命中时查数据库并回填", func(t *testing.T) {
		expectedUser := &model.User{ID: 2, Username: "lisi"}

		// 缓存未命中
		mockCache.EXPECT().GetUser(gomock.Any(), int64(2)).Return(nil, errors.New("miss"))
		// 查数据库
		mockRepo.EXPECT().GetByID(gomock.Any(), int64(2)).Return(expectedUser, nil)
		// 回填缓存
		mockCache.EXPECT().SetUser(gomock.Any(), expectedUser, 10*time.Minute).Return(nil)

		user, err := svc.GetUser(context.Background(), 2)
		assert.NoError(t, err)
		assert.Equal(t, expectedUser, user)
	})

	t.Run("数据库查询失败时返回错误", func(t *testing.T) {
		mockCache.EXPECT().GetUser(gomock.Any(), int64(999)).Return(nil, errors.New("miss"))
		mockRepo.EXPECT().GetByID(gomock.Any(), int64(999)).Return(nil, sql.ErrNoRows)

		user, err := svc.GetUser(context.Background(), 999)
		assert.Error(t, err)
		assert.Nil(t, user)
		assert.Contains(t, err.Error(), "获取用户失败")
	})
}
```

---

<a id="s09"></a>

## 09 · golangci-lint 配置

```yaml
# .golangci.yml — 静态分析配置
run:
  timeout: 5m
  go: "1.22"

linters:
  enable:
    - errcheck       # 检查未处理的错误
    - govet          # 可疑代码检查
    - ineffassign    # 无效赋值检查
    - staticcheck    # 高级静态分析
    - gosimple       # 代码简化建议
    - gocritic       # 代码风格与性能建议
    - misspell       # 拼写检查
    - bodyclose      # HTTP 响应体关闭检查
    - contextcheck   # context 使用检查

linters-settings:
  gocritic:
    enabled-tags:
      - diagnostic
      - performance
    disabled-checks:
      - ifElseChain

issues:
  exclude-rules:
    - path: _test\.go    # 测试文件放宽检查
      linters:
        - errcheck
```

---

[← 上一篇 · Go 与消息队列、缓存集成](Day12-Go中间件集成.md) · [本单元目录](../../CATALOG.md#unit-17) · [下一篇 · Go 服务容器化与 Kubernetes 部署 →](Day14-Go服务Docker与K8s部署.md)
