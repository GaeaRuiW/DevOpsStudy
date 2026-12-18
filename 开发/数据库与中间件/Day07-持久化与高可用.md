# Redis 持久化与高可用

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [13 数据库与中间件](../../CATALOG.md#unit-13) · 第 07 课

> **学习目标**　按故障恢复目标比较 RDB、AOF 和副本切换。

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 全景：Redis 高可用演进路线](#s01)
- [02 · RDB 持久化](#s02)
- [03 · AOF 持久化](#s03)
- [04 · 混合持久化（4.0+）](#s04)
- [05 · 主从复制](#s05)
- [06 · 哨兵模式（Sentinel）](#s06)
- [07 · Redis Cluster](#s07)
- [08 · 持久化与 HA 选型决策](#s08)
- [09 · 知识地图](#s09)

</details>

> **延伸阅读**　持久化依赖 [Redis 数据结构与底层编码](Day06-数据结构底层实现.md) 中的编码格式。性能调优见 [Redis 性能调优与故障排查](Day08-实战与性能优化.md)。分布式锁依赖主从与 Cluster 部署，见 [分布式锁](../分布式系统/分布式锁.md)。缓存雪崩时 HA 是最后防线，见 [缓存三大灾难](../分布式系统/缓存三大灾难.md)。一致性模型关联 [CAP与BASE](../分布式系统/CAP与BASE.md)。哨兵选举简化自 [Raft](../分布式系统/Raft.md) 协议。

---

<a id="s01"></a>

## 01 · 全景：Redis 高可用演进路线

### 架构演进四阶段

```mermaid
graph LR
    subgraph evolution["Redis HA 演进路线"]
        style evolution fill:#d6eaf8,stroke:#2980b9,stroke-width:2px
        A["单机 Standalone<br/>开发测试"] -->|数据备份| B["主从 Master-Slave<br/>读写分离"]
        B -->|自动故障转移| C["哨兵 Sentinel<br/>高可用"]
        C -->|水平扩容| D["集群 Cluster<br/>分片+高可用"]
    end
    style A fill:#fadbd8,stroke:#e74c3c
    style B fill:#fdebd0,stroke:#e67e22
    style C fill:#d5f5e3,stroke:#27ae60
    style D fill:#d6eaf8,stroke:#2980b9
```

### 持久化 vs 复制 vs 分片 总览

| 维度 | **持久化（Persistence）** | **复制（Replication）** | **分片（Sharding）** |
|------|-------------------------|----------------------|---------------------|
| 解决的问题 | ✅ 数据不丢（宕机恢复） | ✅ 读扩展 + 热备 | ✅ 写扩展 + 存储扩展 |
| 核心机制 | RDB 快照 / AOF 日志 | 主从全量 + 增量同步 | 16384 Hash Slot 分配 |
| 数据一致性 | 取决于刷盘策略 | ⚠️ 异步复制，最终一致 | ⚠️ 异步复制，最终一致 |
| 性能影响 | fork 阻塞 + IO 开销 | 全量同步时主节点压力大 | MOVED/ASK 重定向开销 |
| 生产必须 | ✅ 必须开启 | ✅ 生产标配 | ⚠️ 单机容量不够时开启 |

---

<a id="s02"></a>

## 02 · RDB 持久化

### 核心原理：fork 子进程 + Copy-On-Write

RDB 通过生成某个时间点的内存快照（snapshot），将全量数据以二进制格式写入磁盘文件 `dump.rdb`。

```mermaid
graph TB
    subgraph rdb_flow["RDB 持久化流程"]
        style rdb_flow fill:#d6eaf8,stroke:#2980b9
        A["① 触发 BGSAVE"] --> B["② 主进程 fork() 子进程"]
        B --> C["③ 子进程继承父进程页表<br/>共享物理内存页"]
        C --> D["④ 子进程遍历内存<br/>写入 RDB 文件"]
        B --> E["⑤ 主进程继续处理命令"]
        E --> F["⑥ 写操作触发 COW<br/>内核复制被修改的页"]
        D --> G["⑦ 子进程写完退出<br/>替换旧 RDB 文件"]
    end
    style A fill:#d5f5e3,stroke:#27ae60
    style B fill:#fadbd8,stroke:#e74c3c
    style F fill:#fdebd0,stroke:#e67e22
    style G fill:#d5f5e3,stroke:#27ae60
```

### fork + COW 详解（Linux 内存管理）

```
fork() 前：
┌─────────────┐         ┌─────────────────────┐
│ 父进程页表    │ ──────→ │ 物理内存页（共享）      │
└─────────────┘         └─────────────────────┘

fork() 后（COW 前）：
┌─────────────┐
│ 父进程页表    │ ─┐
└─────────────┘  │      ┌─────────────────────┐
                  ├────→ │ 物理内存页（只读共享）  │
┌─────────────┐  │      └─────────────────────┘
│ 子进程页表    │ ─┘
└─────────────┘

父进程写操作触发 COW：
┌─────────────┐         ┌─────────────────────┐
│ 父进程页表    │ ──────→ │ 新物理页（修改后数据）  │
└─────────────┘         └─────────────────────┘
┌─────────────┐         ┌─────────────────────┐
│ 子进程页表    │ ──────→ │ 旧物理页（快照数据）    │
└─────────────┘         └─────────────────────┘
```

**关键点**：
- `fork()` 本身只拷贝页表（不拷贝数据），耗时与页表大小成正比
- 页表拷贝期间**主线程阻塞**（通常 ms 级，大内存可达百 ms）
- COW 的额外内存开销取决于 BGSAVE 期间写操作量（最坏 2 倍）
- Linux 建议关闭 THP（Transparent Huge Pages），否则 COW 粒度从 4KB 变为 2MB

### SAVE vs BGSAVE

| 对比维度 | **SAVE** | **BGSAVE** |
|---------|---------|-----------|
| 执行方式 | ❌ 主线程阻塞执行 | ✅ fork 子进程后台执行 |
| 阻塞时间 | 全程阻塞，直到写完 | 仅 fork 期间短暂阻塞 |
| 使用场景 | ❌ 生产禁用 | ✅ 生产标准方案 |
| 触发方式 | 手动 `SAVE` | 手动 `BGSAVE` / 自动触发 |

### RDB 文件结构

```
┌───────────┬──────────┬──────────────┬──────────────┬──────┬───────────┐
│ "REDIS"   │ db_ver   │ select_db(0) │  key-value   │ ...  │ EOF + CRC │
│ (5B 魔数)  │ (4B)     │ (1B+varlen)  │  pairs       │      │ (9B)      │
└───────────┴──────────┴──────────────┴──────────────┴──────┴───────────┘
```

- 二进制格式，紧凑高效
- 包含过期时间、LRU/LFU 信息
- 文件尾部有 8 字节 CRC64 校验，启动时自动校验

### 触发时机

```bash
# ① 自动触发：redis.conf 中 save 配置
save 900 1       # 900秒内至少1次写操作
save 300 10      # 300秒内至少10次写操作
save 60 10000    # 60秒内至少10000次写操作

# ② 手动触发
BGSAVE           # 后台生成 RDB（推荐）
SAVE             # 前台阻塞生成 RDB（禁用）

# ③ 其他触发场景
# - shutdown 正常关闭时自动执行 SAVE
# - 主从全量同步时主节点自动执行 BGSAVE
# - DEBUG RELOAD 时自动执行 SAVE
# - FLUSHALL 时生成空 RDB（如果配置了 save 规则）
```

### RDB 优缺点

| 优点 | 缺点 |
|------|------|
| ✅ 文件紧凑，适合备份与灾备传输 | ❌ 两次快照之间的数据可能丢失 |
| ✅ 恢复速度快（直接加载二进制） | ❌ fork 大内存实例耗时长（阻塞主线程） |
| ✅ 子进程执行，不影响主进程性能 | ❌ COW 可能导致内存翻倍 |
| ✅ 适合全量备份（定期 cron + 上传 S3） | ❌ 不适合对数据丢失零容忍的场景 |

---

<a id="s03"></a>

## 03 · AOF 持久化

### 核心原理：写后日志

AOF（Append Only File）记录每条写命令，以 Redis 协议格式（RESP）追加到文件末尾。

> 💡 **写后日志** vs MySQL 的写前日志（WAL）：Redis 先执行命令再记日志，保证只记录成功命令，且不阻塞当前命令。

### AOF 写入三步流程

```mermaid
graph LR
    subgraph aof_flow["AOF 写入流程"]
        style aof_flow fill:#d6eaf8,stroke:#2980b9
        A["① 执行写命令<br/>SET key value"] --> B["② 追加到 aof_buf<br/>（用户空间缓冲区）"]
        B --> C["③ write() 写入<br/>内核 page cache"]
        C --> D["④ fsync() 刷盘<br/>（取决于策略）"]
    end
    style A fill:#d5f5e3,stroke:#27ae60
    style B fill:#fdebd0,stroke:#e67e22
    style C fill:#fdebd0,stroke:#e67e22
    style D fill:#fadbd8,stroke:#e74c3c
```

### appendfsync 三种策略

| 策略 | **always** | **everysec** | **no** |
|------|-----------|-------------|--------|
| 刷盘时机 | ✅ 每条命令后 fsync | ⚠️ 每秒 fsync 一次 | ❌ 由 OS 决定（~30s） |
| 数据安全 | ✅ 最多丢 1 条命令 | ⚠️ 最多丢 ~2 秒数据 | ❌ 可能丢 30s+ 数据 |
| 性能影响 | ❌ 严重影响吞吐 | ✅ 折中，推荐生产使用 | ✅ 性能最好 |
| 适用场景 | 金融级数据安全 | **绝大多数生产环境** | 允许丢数据的缓存场景 |

> ⚠️ **everysec 最多丢 2 秒而非 1 秒**：当 fsync 阻塞超过 2 秒时，主线程会延迟 write()，此时如果宕机可能丢失上一秒 + 当前秒的数据。

```bash
# redis.conf 配置
appendonly yes
appendfsync everysec          # 推荐
appendfilename "appendonly.aof"
```

### AOF 重写（BGREWRITEAOF）

#### 为什么需要重写

```bash
# 重写前的 AOF（冗余）：
SET counter 1
INCR counter       # counter = 2
INCR counter       # counter = 3
INCR counter       # counter = 4
DEL counter
SET counter 100

# 重写后的 AOF（等价最终状态）：
SET counter 100
```

AOF 文件只增不减，不断膨胀 → 重写将内存中的当前数据直接转为写命令，去掉冗余。

#### 重写流程

```mermaid
graph TB
    subgraph rewrite["AOF 重写流程"]
        style rewrite fill:#d6eaf8,stroke:#2980b9
        A["① 触发 BGREWRITEAOF"] --> B["② fork 子进程"]
        B --> C["③ 子进程遍历内存<br/>写入新 AOF 文件"]
        B --> D["④ 主进程继续处理命令"]
        D --> E["⑤ 新命令同时写入：<br/>aof_buf + aof_rewrite_buf"]
        C --> F["⑥ 子进程写完通知父进程"]
        F --> G["⑦ 父进程将 aof_rewrite_buf<br/>追加到新 AOF 文件"]
        G --> H["⑧ 原子替换旧 AOF 文件"]
    end
    style B fill:#fadbd8,stroke:#e74c3c
    style E fill:#fdebd0,stroke:#e67e22
    style G fill:#fdebd0,stroke:#e67e22
    style H fill:#d5f5e3,stroke:#27ae60
```

**关键细节**：
- 重写期间的增量命令写入 `aof_rewrite_buf`（重写缓冲区），子进程完成后由父进程追加到新文件
- 步骤⑦⑧期间主线程短暂阻塞（通常很短）
- 重写不读旧 AOF，直接从内存生成

#### 自动重写配置

```bash
auto-aof-rewrite-percentage 100   # AOF 文件比上次重写后增长 100% 时触发
auto-aof-rewrite-min-size 64mb    # AOF 文件最小 64MB 才触发重写
```

### AOF 7.0 Multi Part（MP-AOF）新特性

Redis 7.0 之前 AOF 是单文件；7.0+ 改为多文件模式：

```
appendonlydir/
├── appendonly.aof.1.base.rdb     # 基础文件（RDB 格式）
├── appendonly.aof.1.incr.aof     # 增量文件 1
├── appendonly.aof.2.incr.aof     # 增量文件 2
└── appendonly.aof.manifest       # 清单文件（记录文件列表）
```

**优势**：
- 重写只需创建新 base 文件，无需合并旧文件
- 避免重写期间 `aof_rewrite_buf` 占用大量内存
- 原子性更好，通过 manifest 文件管理版本

---

<a id="s04"></a>

## 04 · 混合持久化（4.0+）

### 设计思路

RDB 恢复快但数据丢失多，AOF 数据安全但恢复慢 → 混合持久化取两者之长。

```bash
# redis.conf 开启混合持久化
aof-use-rdb-preamble yes   # 默认 yes（Redis 5.0+）
```

### 文件格式

```
┌───────────────────────────────────────────┐
│              AOF 文件                      │
├───────────────────┬───────────────────────┤
│  RDB 头部（二进制） │  AOF 尾部（RESP 文本） │
│  全量内存快照       │  重写期间的增量命令      │
│  恢复快 ✅         │  数据完整 ✅            │
└───────────────────┴───────────────────────┘
```

```mermaid
graph LR
    subgraph hybrid["混合持久化 AOF 文件"]
        style hybrid fill:#d6eaf8,stroke:#2980b9
        A["RDB 二进制头部<br/>全量数据快照"] --> B["AOF 文本尾部<br/>增量写命令"]
    end
    style A fill:#d5f5e3,stroke:#27ae60
    style B fill:#fdebd0,stroke:#e67e22
```

### 恢复流程

1. 先加载 RDB 部分 → 快速恢复大量数据
2. 再回放 AOF 部分 → 补齐增量数据
3. 兼顾 RDB 的恢复速度 + AOF 的数据完整性

### 生产推荐配置

```bash
# ===== 推荐生产持久化配置 =====
appendonly yes                      # 开启 AOF
appendfsync everysec                # 折中：最多丢 ~2 秒
aof-use-rdb-preamble yes            # 开启混合持久化
auto-aof-rewrite-percentage 100     # AOF 翻倍触发重写
auto-aof-rewrite-min-size 64mb      # 最小 64MB 触发重写

# RDB 作为额外备份（不关闭）
save 900 1
save 300 10
save 60 10000

# 性能优化
no-appendfsync-on-rewrite yes       # 重写期间不 fsync，减少 IO 竞争
rdbcompression yes                  # RDB 压缩（LZF）
rdbchecksum yes                     # RDB 校验
```

| 持久化方案 | **恢复速度** | **数据安全** | **文件体积** | **推荐度** |
|-----------|------------|------------|------------|-----------|
| 纯 RDB | ✅ 最快 | ❌ 可能丢分钟级数据 | ✅ 最小 | ⚠️ 仅缓存场景 |
| 纯 AOF | ❌ 最慢 | ✅ 最多丢 ~2 秒 | ❌ 最大 | ⚠️ 不推荐单独用 |
| 混合持久化 | ✅ 快 | ✅ 最多丢 ~2 秒 | ⚠️ 中等 | ✅ **生产首选** |

---

<a id="s05"></a>

## 05 · 主从复制

### 全量同步流程

```mermaid
sequenceDiagram
    participant S as Slave 从节点
    participant M as Master 主节点

    S ->> M: ① PSYNC ? -1（首次连接）
    M -->> S: ② +FULLRESYNC {runid} {offset}
    Note over M: ③ 执行 BGSAVE 生成 RDB
    M ->> S: ④ 发送 RDB 文件
    Note over S: ⑤ 清空旧数据，加载 RDB
    Note over M: ⑥ 期间新命令写入 repl_backlog
    M ->> S: ⑦ 发送 repl_backlog 中的增量命令
    Note over S: ⑧ 执行增量命令，追上主节点

    rect rgb(213, 245, 227)
        Note over S,M: 后续进入增量同步阶段
    end
    M ->> S: ⑨ 持续传播写命令（异步）
```

### 增量同步：repl_backlog_buffer

```
┌────────────────────────────────────────────┐
│        repl_backlog_buffer（环形缓冲区）     │
│                                             │
│  ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐   │
│  │  │  │  │  │██│██│██│██│██│  │  │  │   │
│  └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘   │
│              ↑              ↑               │
│         slave_offset   master_offset        │
│                                             │
│  slave 断线重连后：                           │
│  ① 如果 slave_offset 在 backlog 范围内       │
│     → 增量同步（PSYNC runid offset）          │
│  ② 如果 slave_offset 已被覆盖               │
│     → 全量同步（重新发送 RDB）                 │
└────────────────────────────────────────────┘
```

```bash
# 生产配置建议
repl-backlog-size 256mb        # 默认 1MB 太小！按写入量 × 断线容忍时间估算
                               # 例：写入 10MB/s × 30s 断线容忍 = 300MB
repl-backlog-ttl 3600          # 所有从节点断开后 backlog 保留时间
```

### 断线重连判断逻辑

```python
def psync_handler(slave_runid, slave_offset):
    """从节点断线重连时的 PSYNC 处理"""
    if slave_runid != master_runid:
        return "FULLRESYNC"              # runid 不匹配（主节点重启过）
    if slave_offset < repl_backlog_start:
        return "FULLRESYNC"              # offset 已被覆盖
    if slave_offset > master_offset:
        return "FULLRESYNC"              # offset 异常
    # 正常增量同步
    send_backlog(slave_offset, master_offset)
    return "CONTINUE"
```

### 主从复制的核心问题

| 问题 | **原因** | **后果** | **缓解方案** |
|------|---------|---------|-------------|
| 异步丢数据 | ✅ 主节点写完即返回客户端 | 主节点宕机，未同步数据丢失 | `min-replicas-to-write 1` |
| 脑裂 | ⚠️ 网络分区，从节点被提升为新主 | 旧主继续写入的数据被丢弃 | `min-replicas-max-lag 10` |
| 全量同步风暴 | ❌ 多个从节点同时全量同步 | 主节点 fork + 网络带宽爆满 | 级联复制、错峰启动 |
| 主从延迟 | ⚠️ 网络延迟 + 从节点执行慢 | 读到旧数据 | 监控 offset 差值 |

```bash
# 防脑裂配置
min-replicas-to-write 1          # 至少 1 个从节点确认才算写成功
min-replicas-max-lag 10          # 从节点延迟不超过 10 秒
# 效果：网络分区时旧主拒绝写入，减少数据丢失
```

---

<a id="s06"></a>

## 06 · 哨兵模式（Sentinel）

### 三大核心功能

| 功能 | **说明** |
|------|---------|
| **监控（Monitoring）** | 持续检查主从节点是否正常运行 |
| **通知（Notification）** | 通过 Pub/Sub 通知客户端主节点变更 |
| **自动故障转移（Failover）** | 主节点宕机时自动选举新主 + 切换从节点 |

### 主观下线 vs 客观下线

```mermaid
graph TB
    subgraph sdown["下线判断流程"]
        style sdown fill:#d6eaf8,stroke:#2980b9
        A["Sentinel 发送 PING"] --> B{"在 down-after-milliseconds<br/>内收到有效回复？"}
        B -->|否| C["标记为 SDOWN<br/>主观下线"]
        B -->|是| D["节点正常"]
        C --> E["向其他 Sentinel<br/>发送 is-master-down-by-addr"]
        E --> F{"达到 quorum<br/>个 Sentinel 同意？"}
        F -->|是| G["标记为 ODOWN<br/>客观下线"]
        F -->|否| H["仍为 SDOWN<br/>继续等待"]
        G --> I["开始故障转移"]
    end
    style C fill:#fdebd0,stroke:#e67e22
    style G fill:#fadbd8,stroke:#e74c3c
    style I fill:#d5f5e3,stroke:#27ae60
```

| 类型 | **主观下线（SDOWN）** | **客观下线（ODOWN）** |
|------|--------------------|--------------------|
| 判断者 | 单个 Sentinel | quorum 个 Sentinel 达成一致 |
| 触发条件 | 超过 `down-after-milliseconds` 无响应 | 超过 quorum 个 SDOWN 投票 |
| 适用对象 | 主节点 / 从节点 / Sentinel | ⚠️ 仅主节点（从节点不触发故障转移） |

### 哨兵选举 Leader（Raft 简化版）

当主节点被标记为 ODOWN 后，Sentinel 之间选举一个 Leader 执行故障转移：

1. 每个发现 ODOWN 的 Sentinel 向其他 Sentinel 发送 `SENTINEL is-master-down-by-addr`（带自己的 epoch）
2. 每个 Sentinel 在每个 epoch 只投票一次（先到先得）
3. 获得 **半数以上（N/2+1）** 投票的 Sentinel 成为 Leader
4. 如果没有选出 Leader，等待随机时间后重新选举（类似 Raft 的 election timeout）

> 💡 与 Raft 的区别：Sentinel 选举不需要日志复制，仅用于选出执行 failover 的节点。

### 新主节点选择算法

Leader Sentinel 按以下优先级选择新主：

```python
def select_new_master(slaves):
    """选择新主节点"""
    # ① 过滤：排除断线的、最近5秒无回复的、与旧主断开超时的
    candidates = [s for s in slaves if s.is_healthy()]

    # ② 优先级：slave-priority 最小者优先（0 表示永不为主）
    candidates.sort(key=lambda s: s.priority)
    if candidates[0].priority < candidates[1].priority:
        return candidates[0]

    # ③ 复制偏移量：offset 最大者优先（数据最完整）
    candidates.sort(key=lambda s: s.repl_offset, reverse=True)
    if candidates[0].repl_offset > candidates[1].repl_offset:
        return candidates[0]

    # ④ Run ID：字典序最小者优先（确定性兜底）
    candidates.sort(key=lambda s: s.run_id)
    return candidates[0]
```

### 故障转移全流程

```mermaid
sequenceDiagram
    participant S1 as Sentinel Leader
    participant M as 旧 Master（宕机）
    participant R1 as Slave-1（新主）
    participant R2 as Slave-2
    participant C as Client 客户端

    Note over S1,M: ① 检测到 Master ODOWN
    S1 ->> S1: ② Sentinel 选举 Leader
    S1 ->> R1: ③ SLAVEOF NO ONE（提升为新主）
    R1 -->> S1: OK
    S1 ->> R2: ④ SLAVEOF new-master-ip port
    R2 -->> S1: OK
    S1 ->> S1: ⑤ 更新 Sentinel 配置
    S1 ->> C: ⑥ Pub/Sub 通知 +switch-master
    Note over C: ⑦ 客户端重连新 Master

    rect rgb(253, 235, 208)
        Note over M: 旧 Master 恢复后
        S1 ->> M: ⑧ SLAVEOF new-master-ip port
        Note over M: 自动变为从节点
    end
```

### 为什么哨兵最少部署 3 个

| 部署数量 | **quorum=2 的容错** | **Leader 选举** | **推荐？** |
|---------|-------------------|----------------|-----------|
| 1 个 | ❌ 单点故障 | ❌ 无法选举 | ❌ 绝不使用 |
| 2 个 | ⚠️ 1 个宕机无法 ODOWN | ❌ 需 2 票但只剩 1 个 | ❌ 形同虚设 |
| **3 个** | ✅ 1 个宕机仍可达 quorum=2 | ✅ 剩 2 个 > 3/2 | ✅ **最小推荐** |
| 5 个 | ✅ 2 个宕机仍可用 | ✅ 剩 3 个 > 5/2 | ✅ 高可用场景 |

> 💡 Sentinel 选举需要 **半数以上**（N/2+1）投票。2 个 Sentinel 挂 1 个后只剩 1 个，无法获得 2/2+1=2 票。

### sentinel.conf 关键配置

```bash
# sentinel.conf
port 26379
sentinel monitor mymaster 192.168.1.10 6379 2     # 监控主节点，quorum=2
sentinel down-after-milliseconds mymaster 5000      # 5秒无响应视为 SDOWN
sentinel failover-timeout mymaster 60000            # 故障转移超时 60 秒
sentinel parallel-syncs mymaster 1                  # 同时同步的从节点数（避免都在同步导致不可读）

# 通知脚本
sentinel notification-script mymaster /opt/redis/notify.sh
sentinel client-reconfig-script mymaster /opt/redis/reconfig.sh
```

---

<a id="s07"></a>

## 07 · Redis Cluster

### 架构设计

```mermaid
graph TB
    subgraph cluster["Redis Cluster 架构"]
        style cluster fill:#d6eaf8,stroke:#2980b9,stroke-width:2px
        subgraph shard1["分片 1: Slot 0~5460"]
            M1["Master-1"] --> S1["Slave-1"]
        end
        subgraph shard2["分片 2: Slot 5461~10922"]
            M2["Master-2"] --> S2["Slave-2"]
        end
        subgraph shard3["分片 3: Slot 10923~16383"]
            M3["Master-3"] --> S3["Slave-3"]
        end
    end
    M1 <-.->|Gossip| M2
    M2 <-.->|Gossip| M3
    M1 <-.->|Gossip| M3
    style M1 fill:#d5f5e3,stroke:#27ae60
    style M2 fill:#d5f5e3,stroke:#27ae60
    style M3 fill:#d5f5e3,stroke:#27ae60
    style S1 fill:#fdebd0,stroke:#e67e22
    style S2 fill:#fdebd0,stroke:#e67e22
    style S3 fill:#fdebd0,stroke:#e67e22
```

**核心特点**：
- **去中心化**：无 proxy，节点间对等通信
- **16384 个 Hash Slot**：每个主节点负责一部分 slot
- **每个主节点配从节点**：自动故障转移

### 数据分片：CRC16(key) % 16384

```python
def get_slot(key):
    """计算 key 所属 slot"""
    # 如果有 Hash Tag，只用 {} 内的部分计算
    if '{' in key and '}' in key:
        start = key.index('{') + 1
        end = key.index('}')
        if end > start:
            key = key[start:end]
    return crc16(key) % 16384

# 示例
get_slot("user:1001")     # CRC16("user:1001") % 16384 = 某个 slot
get_slot("{user}:1001")   # CRC16("user") % 16384
get_slot("{user}:1002")   # CRC16("user") % 16384  → 同一 slot！
```

### 节点间通信：Gossip 协议

| 消息类型 | **说明** | **频率** |
|---------|---------|---------|
| **PING** | 携带自身状态 + 部分节点信息 | 每秒随机 PING 5 个节点 |
| **PONG** | 回复 PING / MEET | 收到后立即回复 |
| **MEET** | 邀请新节点加入集群 | `CLUSTER MEET ip port` |
| **FAIL** | 广播某节点下线 | 超过半数标记 PFAIL 时广播 |

> ⚠️ Gossip 消息体包含 slot 位图（16384 bit = 2KB）。这也是 slot 数量为 16384 而非更大的原因之一——每条 Gossip 消息的心跳包需携带 slot 信息，16384 个 slot 占 2KB 合理，65536 个 slot 就需要 8KB。

### 为什么是 16384 个 Slot

| 原因 | **说明** |
|------|---------|
| **心跳包大小** | 每条 Gossip 消息携带 16384 bit = 2KB 的 slot 位图，可接受 |
| **集群规模** | Redis 官方建议最多 ~1000 个主节点，16384 slot 足够分配 |
| **CRC16 范围** | CRC16 输出 16bit（0~65535），取模 16384（2^14）分布均匀 |
| **内存效率** | 如果 65536 slot，每个 Gossip 消息增加 6KB（作者 antirez 的原话） |

### 故障检测与转移

```mermaid
graph TB
    subgraph failover["Cluster 故障检测与转移"]
        style failover fill:#d6eaf8,stroke:#2980b9
        A["节点 A PING 节点 B 超时"] --> B["A 标记 B 为 PFAIL<br/>（疑似下线）"]
        B --> C["A 通过 Gossip 告知其他节点"]
        C --> D{"超过半数主节点<br/>标记 B 为 PFAIL？"}
        D -->|是| E["将 B 标记为 FAIL<br/>广播 FAIL 消息"]
        D -->|否| F["继续收集 PFAIL 投票"]
        E --> G["B 的从节点发起选举"]
        G --> H["从节点向所有主节点<br/>请求投票"]
        H --> I{"获得半数以上<br/>主节点投票？"}
        I -->|是| J["从节点晋升为新主<br/>接管 slot"]
        I -->|否| K["等待超时后重试"]
    end
    style B fill:#fdebd0,stroke:#e67e22
    style E fill:#fadbd8,stroke:#e74c3c
    style J fill:#d5f5e3,stroke:#27ae60
```

### 集群扩容与缩容：Slot 迁移

```bash
# 扩容：添加新节点 + 迁移 slot
redis-cli --cluster add-node 新节点IP:端口 已有节点IP:端口
redis-cli --cluster reshard 已有节点IP:端口

# 迁移单个 slot 的内部流程：
# ① 目标节点: CLUSTER SETSLOT <slot> IMPORTING <source-id>
# ② 源节点:   CLUSTER SETSLOT <slot> MIGRATING <target-id>
# ③ 循环:     CLUSTER GETKEYSINSLOT <slot> <count>
#             MIGRATE <target-ip> <target-port> "" 0 5000 KEYS <keys>
# ④ 通知所有节点: CLUSTER SETSLOT <slot> NODE <target-id>

# 缩容：先迁移 slot，再移除节点
redis-cli --cluster reshard 待移除节点IP:端口
redis-cli --cluster del-node 集群节点IP:端口 待移除节点ID
```

### Smart Client：MOVED / ASK 重定向

```mermaid
graph TB
    subgraph redirect["客户端重定向"]
        style redirect fill:#d6eaf8,stroke:#2980b9
        C["Client: GET user:1001"] --> N1["Node-1"]
        N1 --> D{"key 的 slot<br/>在本节点？"}
        D -->|是| R["返回数据"]
        D -->|否| M["返回 MOVED 5000 192.168.1.12:6379"]
        M --> C2["Client 更新 slot 映射<br/>重定向到 Node-2"]
    end
    style R fill:#d5f5e3,stroke:#27ae60
    style M fill:#fdebd0,stroke:#e67e22
```

| 重定向 | **MOVED** | **ASK** |
|--------|----------|---------|
| 含义 | slot 已永久迁移到新节点 | slot 正在迁移中，临时重定向 |
| 客户端行为 | ✅ 更新本地 slot 映射表 | ⚠️ 仅本次请求重定向，不更新映射 |
| 后续请求 | 直接发给新节点 | 仍发给原节点 |

### Cluster 的限制

| 限制 | **说明** | **解决方案** |
|------|---------|-------------|
| ❌ 跨 slot 多 key 操作 | `MGET key1 key2` 可能在不同 slot | ✅ Hash Tag: `{user}:1001` |
| ❌ 不支持 SELECT | 只有 db0 | 无（设计如此） |
| ❌ 事务/Lua 跨 slot | MULTI/EXEC 和 Lua 必须操作同一 slot | ✅ Hash Tag 保证同 slot |
| ❌ 大批量 key 操作 | `KEYS *` 只扫描当前节点 | ✅ 遍历所有节点 / SCAN |
| ⚠️ 单 key 不可拆分 | 单个大 key 无法分散到多节点 | ✅ 应用层拆分大 key |

### Hash Tag 详解

```bash
# Hash Tag：{} 内的部分用于计算 slot
SET {user}:1001:name "Alice"      # slot = CRC16("user") % 16384
SET {user}:1001:age "25"          # slot = CRC16("user") % 16384
SET {user}:1002:name "Bob"        # slot = CRC16("user") % 16384

# 以上三个 key 在同一 slot → 可以执行事务和 Lua
MULTI
  GET {user}:1001:name
  GET {user}:1002:name
EXEC   # ✅ 同 slot，事务成功
```

> ⚠️ Hash Tag 的风险：如果大量 key 使用相同 tag，会导致数据倾斜（热点 slot）。

### 生产集群规划

```yaml
# 最小生产集群：3 主 3 从
cluster:
  masters: 3                     # 至少 3 个主节点（故障转移需要半数投票）
  replicas_per_master: 1         # 每个主节点至少 1 个从节点
  total_nodes: 6                 # 最少 6 个节点

  # 推荐配置
  memory_per_node: 8~16GB        # 单节点不超过 16GB（fork 友好）
  slot_distribution: auto        # redis-cli --cluster create 自动分配
  cluster-node-timeout: 15000    # 节点超时判断 15 秒
  cluster-require-full-coverage: no  # 部分 slot 不可用时集群仍可对外服务
```

```bash
# 一键创建集群
redis-cli --cluster create \
  192.168.1.11:6379 192.168.1.12:6379 192.168.1.13:6379 \
  192.168.1.14:6379 192.168.1.15:6379 192.168.1.16:6379 \
  --cluster-replicas 1

# 查看集群状态
redis-cli -c -h 192.168.1.11 CLUSTER INFO
redis-cli -c -h 192.168.1.11 CLUSTER NODES
```

---

<a id="s08"></a>

## 08 · 持久化与 HA 选型决策

### 决策树

```mermaid
graph TD
    START["Redis 使用场景？"] --> Q1{"数据丢失<br/>可否接受？"}
    Q1 -->|完全可以| A1["纯缓存：关闭持久化<br/>或仅 RDB 低频备份"]
    Q1 -->|不可接受| Q2{"数据规模？"}
    Q2 -->|单机可承载| Q3{"需要自动<br/>故障转移？"}
    Q3 -->|不需要| A2["主从 + 混合持久化<br/>手动切换"]
    Q3 -->|需要| A3["Sentinel + 混合持久化<br/>3哨兵 + 1主2从"]
    Q2 -->|需要扩容| A4["Cluster 模式<br/>3主3从起步"]

    style START fill:#d6eaf8,stroke:#2980b9
    style A1 fill:#fdebd0,stroke:#e67e22
    style A2 fill:#fdebd0,stroke:#e67e22
    style A3 fill:#d5f5e3,stroke:#27ae60
    style A4 fill:#d5f5e3,stroke:#27ae60
```

### 场景推荐方案

| 场景 | **推荐方案** | **持久化** | **说明** |
|------|------------|-----------|---------|
| 本地缓存 / 开发测试 | 单机 | RDB 或关闭 | 无 HA 需求 |
| Session 存储 | Sentinel | 混合持久化 | 需要自动故障转移 |
| 计数器 / 排行榜 | Sentinel | 混合持久化 | 数据重要但量不大 |
| 分布式锁 | Sentinel / Cluster | 混合持久化 | 注意 RedLock 多节点 |
| 大规模缓存（>32GB） | Cluster | 混合持久化 | 水平扩展 + HA |
| 电商秒杀库存 | Cluster | 混合持久化 + MySQL 兜底 | 高并发 + 数据安全 |

### 云 Redis 的 HA 能力

| 云服务 | **高可用实现** | **持久化** | **特点** |
|--------|-------------|-----------|---------|
| AWS ElastiCache | Multi-AZ + 自动 failover | 自动管理 | ✅ 跨 AZ 副本 |
| 阿里云 Redis | 主从版/集群版/读写分离版 | 自动 AOF + RDB 备份 | ✅ 秒级切换 |
| 腾讯云 Redis | 标准版/集群版/只读实例 | 自动持久化 + 备份 | ✅ DTS 迁移工具 |

---

<a id="s09"></a>

## 09 · 知识地图

| 主题 | 关键内容 | 关联笔记 |
|------|---------|---------|
| RDB 持久化 | fork + COW 原理、BGSAVE 触发时机 | [Redis 数据结构与底层编码](Day06-数据结构底层实现.md) |
| AOF 持久化 | appendfsync 策略、重写流程、MP-AOF | [Redis 性能调优与故障排查](Day08-实战与性能优化.md) |
| 混合持久化 | RDB 头 + AOF 尾、生产推荐配置 | [Redis 性能调优与故障排查](Day08-实战与性能优化.md) |
| 主从复制 | 全量/增量同步、repl_backlog | [CAP与BASE](../分布式系统/CAP与BASE.md) |
| 哨兵模式 | SDOWN/ODOWN、Leader 选举、故障转移 | [Raft](../分布式系统/Raft.md) |
| Redis Cluster | 16384 slot、Gossip、MOVED/ASK | [分布式锁](../分布式系统/分布式锁.md) |
| 持久化选型 | 决策树、场景推荐 | [缓存三大灾难](../分布式系统/缓存三大灾难.md) |
| fork 与内存 | THP 影响、COW 内存翻倍 | [Redis 数据结构与底层编码](Day06-数据结构底层实现.md) |
| 脑裂防护 | min-replicas 配置 | [CAP与BASE](../分布式系统/CAP与BASE.md) |
| 云 Redis HA | ElastiCache / 阿里云 / 腾讯云 | [MySQL 高可用与分库分表](Day04-高可用与分库分表.md) |

---

[← 上一篇 · Redis 数据结构与底层编码](Day06-数据结构底层实现.md) · [本单元目录](../../CATALOG.md#unit-13) · [下一篇 · Redis 性能调优与故障排查 →](Day08-实战与性能优化.md)
