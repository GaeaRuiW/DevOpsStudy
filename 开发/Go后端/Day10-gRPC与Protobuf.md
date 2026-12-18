# gRPC 与 Protobuf 接口设计

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [17 Go 服务开发与部署](../../CATALOG.md#unit-17) · 第 03 课

> **学习目标**　服务升级时，如何修改消息结构并保持兼容？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · gRPC 核心优势](#s01)
- [02 · gRPC vs REST 对比](#s02)
- [03 · Protobuf IDL 定义](#s03)
- [04 · 代码生成工作流](#s04)
- [05 · 四种通信模式](#s05)
- [06 · 拦截器（Interceptor）](#s06)
- [07 · gRPC 错误处理](#s07)
- [08 · 客户端配置与连接管理](#s08)
- [09 · 健康检查与反射](#s09)

</details>

> gRPC 是 Google 开源的高性能 RPC 框架，基于 HTTP/2 传输和 Protocol Buffers 序列化。它是 [Go 微服务通信与服务发现](Day22-微服务通信与服务发现.md) 的核心方案之一，底层传输机制与 [net/http 请求处理与连接复用](Day08-net-http标准库.md) 的 HTTP/2 支持紧密相关。在实际项目中常配合 [Go 与消息队列、缓存集成](Day12-Go中间件集成.md)（拦截器链）实现日志、认证、链路追踪等横切关注点。

---

<a id="s01"></a>

## 01 · gRPC 核心优势

```mermaid
graph TB
    A[gRPC 核心特性] --> B[HTTP/2 多路复用<br/>单连接并发流]
    A --> C[Protobuf 二进制序列化<br/>体积小/速度快]
    A --> D[四种通信模式<br/>Unary/流式]
    A --> E[强类型 IDL<br/>自动代码生成]
    A --> F[跨语言支持<br/>Go/Java/Python/...]
    A --> G[双向流式传输<br/>实时通信]
```

<a id="s02"></a>

## 02 · gRPC vs REST 对比

| 维度 | REST (JSON/HTTP) | gRPC (Protobuf/HTTP2) |
|------|-------------------|----------------------|
| 协议 | HTTP/1.1 | HTTP/2 |
| 序列化格式 | JSON（文本） | Protobuf（二进制） |
| 序列化速度 | 慢（反射解析） | 快 3-10x |
| 消息体积 | 大（冗余字段名） | 小 30-50% |
| 连接管理 | 每请求一连接 / Keep-Alive | 单连接多路复用 |
| 流式传输 | 不原生支持 | 原生四种模式 |
| 代码生成 | 手动/Swagger | protoc 自动生成 |
| 浏览器支持 | 原生支持 | 需要 gRPC-Web 代理 |
| 可读性 | JSON 可直接阅读 | 二进制不可读，需工具 |
| 适用场景 | 对外 API / 前端交互 | 内部微服务通信 |

<a id="s03"></a>

## 03 · Protobuf IDL 定义

```protobuf
// user.proto - 用户服务接口定义
syntax = "proto3";

package user.v1;

option go_package = "myproject/api/user/v1;userv1";

// 用户信息
message User {
    uint64 id = 1;                // 用户 ID
    string username = 2;          // 用户名
    string email = 3;             // 邮箱
    int32 age = 4;                // 年龄
    UserRole role = 5;            // 角色
    google.protobuf.Timestamp created_at = 6; // 创建时间
}

// 用户角色枚举
enum UserRole {
    USER_ROLE_UNSPECIFIED = 0;    // 未指定（proto3 要求 0 值）
    USER_ROLE_ADMIN = 1;         // 管理员
    USER_ROLE_MEMBER = 2;        // 普通成员
}

// 创建用户请求
message CreateUserRequest {
    string username = 1;
    string email = 2;
    int32 age = 3;
}

// 创建用户响应
message CreateUserResponse {
    User user = 1;
}

// 获取用户请求
message GetUserRequest {
    uint64 id = 1;
}

// 用户列表请求（服务端流式）
message ListUsersRequest {
    int32 page_size = 1;
    string page_token = 2;
}

// 用户服务定义
service UserService {
    // 一元 RPC：创建用户
    rpc CreateUser(CreateUserRequest) returns (CreateUserResponse);
    // 一元 RPC：获取用户
    rpc GetUser(GetUserRequest) returns (User);
    // 服务端流式：列表推送
    rpc ListUsers(ListUsersRequest) returns (stream User);
    // 客户端流式：批量上传
    rpc BatchCreateUsers(stream CreateUserRequest) returns (CreateUserResponse);
    // 双向流式：实时聊天
    rpc Chat(stream ChatMessage) returns (stream ChatMessage);
}

message ChatMessage {
    string sender = 1;
    string content = 2;
}
```

<a id="s04"></a>

## 04 · 代码生成工作流

```mermaid
graph LR
    A[.proto 文件] --> B[protoc 编译器]
    B --> C[protoc-gen-go<br/>生成消息结构体]
    B --> D[protoc-gen-go-grpc<br/>生成服务接口/客户端]
    C --> E[user.pb.go]
    D --> F[user_grpc.pb.go]
    E --> G[在服务端/客户端中使用]
    F --> G
```

```bash
# 安装工具链
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest

# 生成代码
protoc --go_out=. --go_opt=paths=source_relative \
       --go-grpc_out=. --go-grpc_opt=paths=source_relative \
       api/user/v1/user.proto
```

<a id="s05"></a>

## 05 · 四种通信模式

```mermaid
graph TB
    subgraph 一元RPC
        C1[Client] -->|单个请求| S1[Server]
        S1 -->|单个响应| C1
    end

    subgraph 服务端流式
        C2[Client] -->|单个请求| S2[Server]
        S2 -->|流式响应 1..N| C2
    end

    subgraph 客户端流式
        C3[Client] -->|流式请求 1..N| S3[Server]
        S3 -->|单个响应| C3
    end

    subgraph 双向流式
        C4[Client] <-->|双向流| S4[Server]
    end
```

```go
// ========== 服务端实现 ==========

// 一元 RPC：获取单个用户
func (s *userServer) GetUser(ctx context.Context, req *pb.GetUserRequest) (*pb.User, error) {
    // 参数校验
    if req.Id == 0 {
        return nil, status.Error(codes.InvalidArgument, "用户 ID 不能为空")
    }

    user, err := s.repo.FindByID(ctx, req.Id)
    if err != nil {
        if errors.Is(err, gorm.ErrRecordNotFound) {
            return nil, status.Errorf(codes.NotFound, "用户 %d 不存在", req.Id)
        }
        return nil, status.Error(codes.Internal, "查询用户失败")
    }

    return userToProto(user), nil
}

// 服务端流式：批量推送用户列表
func (s *userServer) ListUsers(req *pb.ListUsersRequest, stream pb.UserService_ListUsersServer) error {
    users, err := s.repo.ListAll(stream.Context())
    if err != nil {
        return status.Error(codes.Internal, "查询失败")
    }

    for _, user := range users {
        // 逐条发送给客户端
        if err := stream.Send(userToProto(user)); err != nil {
            return status.Error(codes.Internal, "流式发送失败")
        }
    }
    return nil // 返回 nil 表示流结束
}

// 客户端流式：批量接收创建请求
func (s *userServer) BatchCreateUsers(stream pb.UserService_BatchCreateUsersServer) error {
    var count int
    for {
        req, err := stream.Recv() // 接收客户端发送的请求
        if err == io.EOF {
            // 客户端发送完毕，返回结果
            return stream.SendAndClose(&pb.CreateUserResponse{
                User: &pb.User{Username: fmt.Sprintf("已创建 %d 个用户", count)},
            })
        }
        if err != nil {
            return status.Error(codes.Internal, "接收数据失败")
        }
        // 处理每条创建请求
        _ = s.repo.Create(stream.Context(), req)
        count++
    }
}
```

<a id="s06"></a>

## 06 · 拦截器（Interceptor）

```go
// ========== 一元 RPC 拦截器 ==========

// 日志拦截器
func LoggingUnaryInterceptor(
    ctx context.Context,
    req interface{},
    info *grpc.UnaryServerInfo,
    handler grpc.UnaryHandler,
) (interface{}, error) {
    start := time.Now()
    // 调用实际的 RPC 方法
    resp, err := handler(ctx, req)
    // 记录请求日志
    log.Printf("gRPC 调用: method=%s duration=%v err=%v",
        info.FullMethod, time.Since(start), err)
    return resp, err
}

// 认证拦截器
func AuthUnaryInterceptor(
    ctx context.Context,
    req interface{},
    info *grpc.UnaryServerInfo,
    handler grpc.UnaryHandler,
) (interface{}, error) {
    // 从 metadata 中提取 token
    md, ok := metadata.FromIncomingContext(ctx)
    if !ok {
        return nil, status.Error(codes.Unauthenticated, "缺少 metadata")
    }

    tokens := md.Get("authorization")
    if len(tokens) == 0 {
        return nil, status.Error(codes.Unauthenticated, "缺少认证令牌")
    }

    // 验证 token 并注入用户信息到 context
    userID, err := validateToken(tokens[0])
    if err != nil {
        return nil, status.Error(codes.Unauthenticated, "令牌无效")
    }

    newCtx := context.WithValue(ctx, "user_id", userID)
    return handler(newCtx, req)
}

// 注册拦截器链
func main() {
    server := grpc.NewServer(
        grpc.ChainUnaryInterceptor(
            LoggingUnaryInterceptor,  // 先执行日志
            AuthUnaryInterceptor,     // 再执行认证
        ),
        grpc.ChainStreamInterceptor(
            LoggingStreamInterceptor, // 流式 RPC 拦截器
        ),
    )

    pb.RegisterUserServiceServer(server, &userServer{})

    lis, _ := net.Listen("tcp", ":50051")
    log.Println("gRPC 服务启动于 :50051")
    server.Serve(lis)
}
```

<a id="s07"></a>

## 07 · gRPC 错误处理

```go
// gRPC 使用 status 包返回结构化错误

// 常用状态码对照表
// | gRPC Code            | HTTP 等价 | 含义           |
// |----------------------|-----------|----------------|
// | codes.OK             | 200       | 成功           |
// | codes.InvalidArgument| 400       | 参数错误       |
// | codes.Unauthenticated| 401       | 未认证         |
// | codes.PermissionDenied| 403      | 无权限         |
// | codes.NotFound       | 404       | 资源不存在     |
// | codes.AlreadyExists  | 409       | 已存在         |
// | codes.Internal       | 500       | 内部错误       |
// | codes.Unavailable    | 503       | 服务不可用     |
// | codes.DeadlineExceeded| 504      | 超时           |

// 服务端返回错误
func (s *userServer) GetUser(ctx context.Context, req *pb.GetUserRequest) (*pb.User, error) {
    if req.Id == 0 {
        // 返回带详细信息的错误
        st := status.New(codes.InvalidArgument, "用户 ID 不合法")
        st, _ = st.WithDetails(&errdetails.BadRequest_FieldViolation{
            Field:       "id",
            Description: "ID 必须大于 0",
        })
        return nil, st.Err()
    }
    return nil, status.Errorf(codes.NotFound, "用户 %d 未找到", req.Id)
}

// 客户端处理错误
func getUser(client pb.UserServiceClient, id uint64) {
    resp, err := client.GetUser(context.Background(), &pb.GetUserRequest{Id: id})
    if err != nil {
        // 从 error 中提取 gRPC 状态码
        st, ok := status.FromError(err)
        if ok {
            switch st.Code() {
            case codes.NotFound:
                log.Printf("用户不存在: %s", st.Message())
            case codes.InvalidArgument:
                log.Printf("参数错误: %s", st.Message())
            default:
                log.Printf("gRPC 错误: code=%s msg=%s", st.Code(), st.Message())
            }
        }
        return
    }
    log.Printf("用户信息: %v", resp)
}
```

<a id="s08"></a>

## 08 · 客户端配置与连接管理

```go
func NewUserClient() (pb.UserServiceClient, func(), error) {
    // 建立 gRPC 连接
    conn, err := grpc.Dial(
        "localhost:50051",
        grpc.WithTransportCredentials(insecure.NewCredentials()), // 非 TLS（开发环境）
        grpc.WithDefaultServiceConfig(`{
            "loadBalancingConfig": [{"round_robin": {}}],
            "methodConfig": [{
                "name": [{"service": "user.v1.UserService"}],
                "timeout": "5s",
                "retryPolicy": {
                    "maxAttempts": 3,
                    "initialBackoff": "0.1s",
                    "maxBackoff": "1s",
                    "backoffMultiplier": 2,
                    "retryableStatusCodes": ["UNAVAILABLE", "DEADLINE_EXCEEDED"]
                }
            }]
        }`),
        grpc.WithChainUnaryInterceptor(
            ClientLoggingInterceptor, // 客户端日志拦截器
        ),
    )
    if err != nil {
        return nil, nil, fmt.Errorf("连接 gRPC 服务失败: %w", err)
    }

    // 返回客户端和清理函数
    client := pb.NewUserServiceClient(conn)
    cleanup := func() { conn.Close() }

    return client, cleanup, nil
}
```

<a id="s09"></a>

## 09 · 健康检查与反射

```go
import (
    "google.golang.org/grpc/health"
    healthpb "google.golang.org/grpc/health/grpc_health_v1"
    "google.golang.org/grpc/reflection"
)

func main() {
    server := grpc.NewServer()

    // 注册业务服务
    pb.RegisterUserServiceServer(server, &userServer{})

    // 注册健康检查服务（Kubernetes 探针可用）
    healthServer := health.NewServer()
    healthpb.RegisterHealthServer(server, healthServer)
    healthServer.SetServingStatus("user.v1.UserService", healthpb.HealthCheckResponse_SERVING)

    // 注册反射服务（允许 grpcurl 等工具发现服务）
    reflection.Register(server)

    lis, _ := net.Listen("tcp", ":50051")
    server.Serve(lis)
}

// 使用 grpcurl 测试（无需 proto 文件）
// grpcurl -plaintext localhost:50051 list
// grpcurl -plaintext -d '{"id": 1}' localhost:50051 user.v1.UserService/GetUser
```

---

[← 上一篇 · Gin 路由与中间件](Day09-Gin框架实战.md) · [本单元目录](../../CATALOG.md#unit-17) · [下一篇 · Go 数据库连接池与事务 →](Day11-Go数据库操作.md)
