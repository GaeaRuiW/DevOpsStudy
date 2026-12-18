# Go 数据库连接池与事务

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [17 Go 服务开发与部署](../../CATALOG.md#unit-17) · 第 04 课

> **学习目标**　如何区分查询慢与等待连接导致的超时？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · database/sql 核心架构](#s01)
- [02 · sql.DB 生命周期与连接池](#s02)
- [03 · 连接池工作流程](#s03)
- [04 · 原生 database/sql CRUD](#s04)
- [05 · 事务处理](#s05)
- [06 · GORM 实战](#s06)
- [07 · N+1 查询问题](#s07)
- [08 · go-redis 客户端](#s08)
- [09 · Repository 模式](#s09)

</details>

> 数据库操作是后端开发的核心能力。Go 通过 `database/sql` 标准库提供了统一的数据库接口层，上层有 GORM（ORM）和 sqlx（增强 SQL）两大工具。理解连接池、事务、查询优化与 [Go 缓存设计与并发回源](Day25-Go缓存设计.md)（Redis 缓存策略）配合使用，是构建高性能服务的关键。数据层设计还涉及 [Go 分布式事务与一致性](Day23-分布式事务与一致性.md) 和 [Go 项目分层与工程化](Day13-Go项目结构与工程化.md) 中的 Repository 分层模式。

---

<a id="s01"></a>

## 01 · database/sql 核心架构

```mermaid
graph TB
    App[应用代码] --> DB[sql.DB 连接池管理器]
    DB --> |获取连接| Pool[连接池]
    Pool --> C1[sql.Conn 连接1]
    Pool --> C2[sql.Conn 连接2]
    Pool --> C3[sql.Conn 连接3]
    Pool --> CN[sql.Conn 连接N]

    C1 --> Driver[数据库驱动<br/>mysql/pgx/sqlite]
    Driver --> MySQL[(MySQL)]
    Driver --> PG[(PostgreSQL)]

    subgraph sql.DB 职责
        DB
        Pool
    end
```

<a id="s02"></a>

## 02 · sql.DB 生命周期与连接池

```go
import (
    "database/sql"
    _ "github.com/go-sql-driver/mysql" // 注册 MySQL 驱动（init 函数）
)

func NewDB() (*sql.DB, error) {
    // DSN 格式：user:password@tcp(host:port)/dbname?params
    dsn := "root:password@tcp(127.0.0.1:3306)/mydb?charset=utf8mb4&parseTime=True&loc=Local"

    // sql.Open 只是初始化连接池配置，不会立即建立连接
    db, err := sql.Open("mysql", dsn)
    if err != nil {
        return nil, fmt.Errorf("初始化数据库失败: %w", err)
    }

    // 验证连接可用性（此时才真正建立连接）
    if err := db.Ping(); err != nil {
        return nil, fmt.Errorf("数据库连接失败: %w", err)
    }

    // ========== 连接池关键参数 ==========
    db.SetMaxOpenConns(50)                  // 最大打开连接数（含活跃+空闲）
    db.SetMaxIdleConns(10)                  // 最大空闲连接数
    db.SetConnMaxLifetime(30 * time.Minute) // 连接最大存活时间（防止使用过期连接）
    db.SetConnMaxIdleTime(5 * time.Minute)  // 空闲连接最大存活时间

    return db, nil
}
```

| 参数 | 默认值 | 建议值 | 说明 |
|------|--------|--------|------|
| `MaxOpenConns` | 0（无限制） | 25-100 | 必须设置！否则高并发下可能耗尽数据库连接 |
| `MaxIdleConns` | 2 | MaxOpen 的 25-50% | 太小→频繁创建连接；太大→浪费资源 |
| `ConnMaxLifetime` | 0（永不过期） | 15-30min | 须小于 MySQL 的 `wait_timeout`（默认 8h） |
| `ConnMaxIdleTime` | 0（永不过期） | 5-10min | Go 1.15+ 新增，回收长期空闲的连接 |

<a id="s03"></a>

## 03 · 连接池工作流程

```mermaid
sequenceDiagram
    participant App as 应用代码
    participant Pool as 连接池
    participant MySQL as MySQL

    App->>Pool: db.Query() 请求连接
    alt 有空闲连接
        Pool->>Pool: 检查连接是否过期
        alt 连接有效
            Pool->>App: 返回空闲连接
        else 连接过期
            Pool->>MySQL: 关闭过期连接
            Pool->>MySQL: 创建新连接
            MySQL->>Pool: 返回新连接
            Pool->>App: 返回新连接
        end
    else 无空闲连接
        alt 未达 MaxOpenConns
            Pool->>MySQL: 创建新连接
            MySQL->>Pool: 返回新连接
            Pool->>App: 返回新连接
        else 已达上限
            Pool->>App: 阻塞等待...直到有连接释放
        end
    end
    App->>Pool: 查询完成，归还连接
    Note over Pool: 连接回到空闲池（如果空闲池未满）
```

<a id="s04"></a>

## 04 · 原生 database/sql CRUD

```go
// ========== 查询单行 ==========
func (r *UserRepo) GetByID(ctx context.Context, id uint64) (*User, error) {
    user := &User{}
    // QueryRowContext：查询单行，自动归还连接
    err := r.db.QueryRowContext(ctx,
        "SELECT id, username, email, age FROM users WHERE id = ?", id,
    ).Scan(&user.ID, &user.Username, &user.Email, &user.Age)

    if err == sql.ErrNoRows {
        return nil, ErrUserNotFound // 区分"无数据"和"查询出错"
    }
    if err != nil {
        return nil, fmt.Errorf("查询用户失败: %w", err)
    }
    return user, nil
}

// ========== 查询多行 ==========
func (r *UserRepo) List(ctx context.Context, limit, offset int) ([]*User, error) {
    rows, err := r.db.QueryContext(ctx,
        "SELECT id, username, email FROM users ORDER BY id DESC LIMIT ? OFFSET ?",
        limit, offset,
    )
    if err != nil {
        return nil, fmt.Errorf("查询列表失败: %w", err)
    }
    defer rows.Close() // 必须关闭！否则连接泄漏

    var users []*User
    for rows.Next() {
        u := &User{}
        if err := rows.Scan(&u.ID, &u.Username, &u.Email); err != nil {
            return nil, fmt.Errorf("扫描行数据失败: %w", err)
        }
        users = append(users, u)
    }
    // 检查遍历过程中是否出错
    if err := rows.Err(); err != nil {
        return nil, fmt.Errorf("遍历结果集出错: %w", err)
    }
    return users, nil
}

// ========== 插入操作 ==========
func (r *UserRepo) Create(ctx context.Context, user *User) error {
    result, err := r.db.ExecContext(ctx,
        "INSERT INTO users (username, email, age) VALUES (?, ?, ?)",
        user.Username, user.Email, user.Age,
    )
    if err != nil {
        return fmt.Errorf("创建用户失败: %w", err)
    }
    // 获取自增 ID
    id, _ := result.LastInsertId()
    user.ID = uint64(id)
    return nil
}
```

<a id="s05"></a>

## 05 · 事务处理

```go
// 事务封装函数：自动处理 Commit/Rollback
func WithTransaction(ctx context.Context, db *sql.DB, fn func(tx *sql.Tx) error) error {
    tx, err := db.BeginTx(ctx, &sql.TxOptions{
        Isolation: sql.LevelReadCommitted, // 设置隔离级别
    })
    if err != nil {
        return fmt.Errorf("开启事务失败: %w", err)
    }

    // 使用 defer + recover 确保异常时回滚
    defer func() {
        if p := recover(); p != nil {
            _ = tx.Rollback()
            panic(p) // 重新抛出 panic
        }
    }()

    // 执行业务逻辑
    if err := fn(tx); err != nil {
        if rbErr := tx.Rollback(); rbErr != nil {
            return fmt.Errorf("回滚失败: %v, 原始错误: %w", rbErr, err)
        }
        return err
    }

    return tx.Commit()
}

// 使用示例：转账操作
func (s *AccountService) Transfer(ctx context.Context, fromID, toID uint64, amount int64) error {
    return WithTransaction(ctx, s.db, func(tx *sql.Tx) error {
        // 扣减转出方余额（加行锁）
        _, err := tx.ExecContext(ctx,
            "UPDATE accounts SET balance = balance - ? WHERE id = ? AND balance >= ?",
            amount, fromID, amount)
        if err != nil {
            return fmt.Errorf("扣款失败: %w", err)
        }

        // 增加转入方余额
        _, err = tx.ExecContext(ctx,
            "UPDATE accounts SET balance = balance + ? WHERE id = ?",
            amount, toID)
        if err != nil {
            return fmt.Errorf("入账失败: %w", err)
        }

        return nil // 返回 nil 自动 Commit
    })
}
```

<a id="s06"></a>

## 06 · GORM 实战

```go
import "gorm.io/gorm"

// 模型定义
type User struct {
    ID        uint64         `gorm:"primaryKey;autoIncrement" json:"id"`
    Username  string         `gorm:"type:varchar(50);uniqueIndex;not null" json:"username"`
    Email     string         `gorm:"type:varchar(100);uniqueIndex" json:"email"`
    Age       int            `gorm:"type:int;default:0" json:"age"`
    Orders    []Order        `gorm:"foreignKey:UserID" json:"orders,omitempty"` // 一对多关联
    CreatedAt time.Time      `json:"created_at"`
    UpdatedAt time.Time      `json:"updated_at"`
    DeletedAt gorm.DeletedAt `gorm:"index" json:"-"` // 软删除
}

// GORM 初始化
func NewGormDB() (*gorm.DB, error) {
    dsn := "root:password@tcp(127.0.0.1:3306)/mydb?charset=utf8mb4&parseTime=True&loc=Local"
    db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{
        Logger: logger.Default.LogMode(logger.Info), // 打印 SQL 日志
        NamingStrategy: schema.NamingStrategy{
            SingularTable: true, // 禁用表名复数（user 而不是 users）
        },
    })
    if err != nil {
        return nil, err
    }

    // 获取底层 sql.DB 配置连接池
    sqlDB, _ := db.DB()
    sqlDB.SetMaxOpenConns(50)
    sqlDB.SetMaxIdleConns(10)
    sqlDB.SetConnMaxLifetime(30 * time.Minute)

    return db, nil
}

// ========== CRUD 操作 ==========

// 创建
func (r *UserRepo) Create(ctx context.Context, user *User) error {
    return r.db.WithContext(ctx).Create(user).Error
}

// 查询（带预加载关联）
func (r *UserRepo) GetByID(ctx context.Context, id uint64) (*User, error) {
    var user User
    err := r.db.WithContext(ctx).
        Preload("Orders", func(db *gorm.DB) *gorm.DB {
            return db.Order("created_at DESC").Limit(10) // 预加载最近 10 条订单
        }).
        First(&user, id).Error

    if errors.Is(err, gorm.ErrRecordNotFound) {
        return nil, ErrUserNotFound
    }
    return &user, err
}

// 条件查询（链式调用）
func (r *UserRepo) List(ctx context.Context, opts ListOptions) ([]*User, int64, error) {
    var users []*User
    var total int64

    query := r.db.WithContext(ctx).Model(&User{})
    if opts.Keyword != "" {
        query = query.Where("username LIKE ?", "%"+opts.Keyword+"%")
    }
    if opts.MinAge > 0 {
        query = query.Where("age >= ?", opts.MinAge)
    }

    // 先查总数，再分页
    query.Count(&total)
    err := query.Offset(opts.Offset).Limit(opts.Limit).Find(&users).Error
    return users, total, err
}

// 更新（只更新非零值字段）
func (r *UserRepo) Update(ctx context.Context, id uint64, updates map[string]interface{}) error {
    return r.db.WithContext(ctx).Model(&User{}).Where("id = ?", id).Updates(updates).Error
}
```

<a id="s07"></a>

## 07 · N+1 查询问题

```mermaid
graph LR
    subgraph N+1问题
        Q1[查询所有用户 - 1次 SQL] --> Q2[查询用户1的订单]
        Q1 --> Q3[查询用户2的订单]
        Q1 --> Q4[查询用户3的订单]
        Q1 --> QN[查询用户N的订单]
        style Q1 fill:#f99
        style Q2 fill:#fcc
        style Q3 fill:#fcc
        style Q4 fill:#fcc
        style QN fill:#fcc
    end

    subgraph Preload解决
        P1[查询所有用户 - 1次 SQL] --> P2[IN查询所有订单 - 1次 SQL]
        style P1 fill:#9f9
        style P2 fill:#9f9
    end
```

```go
// 错误写法：N+1 查询（查询 N 个用户，每个用户再查一次订单）
var users []User
db.Find(&users)
for _, u := range users {
    var orders []Order
    db.Where("user_id = ?", u.ID).Find(&orders) // 循环中查数据库！
}

// 正确写法：Preload 预加载（只需 2 次查询）
var users []User
db.Preload("Orders").Find(&users)
// SQL: SELECT * FROM users;
// SQL: SELECT * FROM orders WHERE user_id IN (1,2,3,...);
```

<a id="s08"></a>

## 08 · go-redis 客户端

```go
import "github.com/redis/go-redis/v9"

func NewRedisClient() *redis.Client {
    rdb := redis.NewClient(&redis.Options{
        Addr:         "localhost:6379",
        Password:     "",
        DB:           0,
        PoolSize:     100,              // 连接池大小
        MinIdleConns: 10,               // 最小空闲连接数
        DialTimeout:  5 * time.Second,  // 连接超时
        ReadTimeout:  3 * time.Second,  // 读超时
        WriteTimeout: 3 * time.Second,  // 写超时
    })
    return rdb
}

// ========== 常见操作 ==========

// 缓存用户信息（序列化为 JSON）
func (r *CacheRepo) SetUser(ctx context.Context, user *User) error {
    data, _ := json.Marshal(user)
    return r.rdb.Set(ctx,
        fmt.Sprintf("user:%d", user.ID),
        data,
        30*time.Minute, // TTL 过期时间
    ).Err()
}

// 获取缓存（Cache-Aside 模式）
func (r *CacheRepo) GetUser(ctx context.Context, id uint64) (*User, error) {
    key := fmt.Sprintf("user:%d", id)
    data, err := r.rdb.Get(ctx, key).Bytes()
    if err == redis.Nil {
        return nil, nil // 缓存未命中，返回 nil（调用方决定是否查数据库）
    }
    if err != nil {
        return nil, fmt.Errorf("读取缓存失败: %w", err)
    }

    var user User
    json.Unmarshal(data, &user)
    return &user, nil
}

// 分布式锁
func (r *CacheRepo) TryLock(ctx context.Context, key string, ttl time.Duration) (bool, error) {
    // SET key value NX EX seconds（原子操作）
    ok, err := r.rdb.SetNX(ctx, "lock:"+key, "1", ttl).Result()
    return ok, err
}

// Pipeline 批量操作（减少网络往返）
func (r *CacheRepo) BatchGet(ctx context.Context, ids []uint64) ([]*User, error) {
    pipe := r.rdb.Pipeline()
    cmds := make([]*redis.StringCmd, len(ids))
    for i, id := range ids {
        cmds[i] = pipe.Get(ctx, fmt.Sprintf("user:%d", id))
    }
    _, _ = pipe.Exec(ctx) // 一次网络请求发送所有命令

    var users []*User
    for _, cmd := range cmds {
        data, err := cmd.Bytes()
        if err == redis.Nil {
            continue
        }
        var u User
        json.Unmarshal(data, &u)
        users = append(users, &u)
    }
    return users, nil
}
```

<a id="s09"></a>

## 09 · Repository 模式

```go
// 定义接口（面向接口编程，方便单元测试 Mock）
type UserRepository interface {
    Create(ctx context.Context, user *User) error
    GetByID(ctx context.Context, id uint64) (*User, error)
    Update(ctx context.Context, id uint64, updates map[string]interface{}) error
    Delete(ctx context.Context, id uint64) error
    List(ctx context.Context, opts ListOptions) ([]*User, int64, error)
}

// GORM 实现
type gormUserRepo struct {
    db *gorm.DB
}

func NewUserRepository(db *gorm.DB) UserRepository {
    return &gormUserRepo{db: db}
}

// Service 层依赖接口而非具体实现
type UserService struct {
    repo  UserRepository  // 依赖接口
    cache *CacheRepo
}

func NewUserService(repo UserRepository, cache *CacheRepo) *UserService {
    return &UserService{repo: repo, cache: cache}
}

// 带缓存的查询（Cache-Aside 模式）
func (s *UserService) GetByID(ctx context.Context, id uint64) (*User, error) {
    // 先查缓存
    user, err := s.cache.GetUser(ctx, id)
    if err != nil {
        log.Printf("缓存查询异常: %v，降级查数据库", err)
    }
    if user != nil {
        return user, nil // 缓存命中
    }

    // 缓存未命中，查数据库
    user, err = s.repo.GetByID(ctx, id)
    if err != nil {
        return nil, err
    }

    // 异步回写缓存（不阻塞主流程）
    go func() {
        _ = s.cache.SetUser(context.Background(), user)
    }()

    return user, nil
}
```

---

[← 上一篇 · gRPC 与 Protobuf 接口设计](Day10-gRPC与Protobuf.md) · [本单元目录](../../CATALOG.md#unit-17) · [下一篇 · Go 与消息队列、缓存集成 →](Day12-Go中间件集成.md)
