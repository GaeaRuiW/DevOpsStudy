# Linux 网络与系统排障

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [03 Linux I/O 与排障](../../CATALOG.md#unit-03) · 第 09 课

> **学习目标**　服务响应变慢时，怎样按 CPU、内存、磁盘和网络逐项排查？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 全景图](#s01)
- [02 · Linux 排障总框架](#s02)
- [03 · 502/504 全链路排查](#s03)
- [04 · DNS 解析失败怎么排](#s04)
- [05 · TLS 证书问题怎么排](#s05)
- [06 · TCP 深度剖析](#s06)
- [07 · 系统资源排查（TIME_WAIT / FD / CPU / 内存 / 磁盘）](#s07)
- [08 · 内核参数调优 / iptables / eBPF / 性能基准](#s08)
- [09 · 知识地图](#s09)

</details>

> **延伸阅读**　[Kubernetes生产排障Runbook](../kubernetes/Kubernetes生产排障Runbook.md) · [IncidentResponse与RCA](../可观测性/IncidentResponse与RCA.md) · [CNI底层原理](../网络/CNI底层原理.md) · [tcp](../网络/tcp.md) · [可观测性](../可观测性/OpenTelemetry生产实战.md)

---

<a id="s01"></a>

## 01 · 全景图

```mermaid
graph TD
    A["🔍 Linux 排障分层地图"] --> B["应用层<br/>502/504 · DNS · TLS · 日志"]
    A --> C["进程层<br/>CPU · 内存 · FD · OOM"]
    A --> D["OS/内核层<br/>sysctl · iptables · conntrack · eBPF"]
    A --> E["网络层<br/>TCP 状态 · 拥塞控制 · 丢包"]
    A --> F["硬件/虚拟化层<br/>磁盘 IO · 网卡 · steal%"]

    B --> B1["curl -v / tcpdump"]
    C --> C1["top / pidstat / pprof"]
    D --> D1["sysctl / iptables -L / bpftrace"]
    E --> E1["ss -tnp / netstat / iperf3"]
    F --> F1["iostat / fio / perf"]

    style A fill:#9b59b6,stroke:#8e44ad,color:#fff
    style B fill:#e74c3c,stroke:#c0392b,color:#fff
    style C fill:#f39c12,stroke:#e67e22,color:#fff
    style D fill:#3498db,stroke:#2980b9,color:#fff
    style E fill:#2ecc71,stroke:#27ae60,color:#fff
    style F fill:#9b59b6,stroke:#8e44ad,color:#fff
```

**排障方法论速查**：

| 方法论 | 维度 | 适用场景 |
|--------|------|----------|
| **USE** | Utilization / Saturation / Errors | 基础设施资源排查 |
| **RED** | Rate / Errors / Duration | 微服务请求排查 |
| **TSA** | Thread / Stack / Allocation | 应用级深度排查 |

**USE 矩阵**（每种资源 × 三维度）：

| 资源 | Utilization（利用率） | Saturation（饱和度） | Errors（错误） |
|------|----------------------|---------------------|---------------|
| **CPU** | `mpstat -P ALL 1` | `vmstat` 中 `r` 列（runqueue） | `perf stat` 中 cache-miss |
| **内存** | `free -m` 已用占比 | `vmstat` 中 `si/so`（swap in/out） | `dmesg -T \| grep oom` |
| **网络** | `sar -n DEV 1` 带宽利用率 | `ss -s` 中 overflowed | `netstat -s \| grep error` |
| **磁盘** | `iostat -x 1` 中 `%util` | `iostat` 中 `avgqu-sz`（队列深度） | `smartctl -a /dev/sda` |
| **FD** | `lsof -p PID \| wc -l` | 接近 `ulimit -n` 上限 | `dmesg \| grep "Too many open"` |

---

<a id="s02"></a>

## 02 · Linux 排障总框架

生产排障 **先问四个问题**：

```text
1. 是单点问题还是全局问题？（blast radius）
2. 是网络问题、资源问题、配置问题还是应用问题？
3. 最近是否有发布、配置变更、证书变更、流量突增？
4. 先止血还是先深挖？（止血优先）
```

**常用命令分层**：

| 层次 | 命令 |
|------|------|
| 进程 | `ps aux`, `top`, `pidstat -u 1`, `systemctl status` |
| 端口 | `ss -lntp`, `ss -s`, `lsof -i :8080` |
| 网络 | `curl -v`, `dig`, `traceroute`, `tcpdump -nn -i eth0` |
| 磁盘 | `df -h`, `du -sh`, `iostat -x 1`, `lsblk` |
| 内存 | `free -m`, `vmstat 1`, `dmesg -T \| grep -i oom` |
| 日志 | `journalctl -u nginx --since "10min ago"`, `/var/log/*` |
| 文件描述符 | `lsof -p PID`, `ulimit -n`, `ls /proc/<pid>/fd \| wc -l` |

⚠️ **排障黄金法则**：先收集现场（日志/指标/现象），再止血（回滚/摘流量/扩容），最后深挖根因。

---

<a id="s03"></a>

## 03 · 502/504 全链路排查

| 状态码 | 含义 | 典型根因 |
|--------|------|----------|
| **502** Bad Gateway | 代理连不上 upstream 或收到非法响应 | backend 崩溃、端口未监听、协议不匹配 |
| **504** Gateway Timeout | 代理连上了但 upstream 超时未响应 | 后端慢查询、依赖服务超时、资源耗尽 |

**502/504 排查决策树**：

```mermaid
graph TD
    START["收到 502/504 告警"] --> Q1{"全局还是单实例？"}
    Q1 -->|全局| Q2{"最近有发布/变更？"}
    Q1 -->|单实例| Q3["检查该实例健康状态"]
    Q2 -->|是| A1["✅ 立即回滚"]
    Q2 -->|否| Q4{"Nginx error.log 显示什么？"}
    Q3 --> Q4
    Q4 -->|"connect() refused"| A2["Backend 未监听<br/>ss -lntp 确认"]
    Q4 -->|"upstream timed out"| A3["Backend 响应慢<br/>查 DB/依赖/资源"]
    Q4 -->|"no live upstreams"| A4["健康检查全部失败<br/>检查 upstream 配置"]
    Q4 -->|"SSL handshake"| A5["TLS 配置错误<br/>检查证书链"]

    style START fill:#e74c3c,stroke:#c0392b,color:#fff
    style A1 fill:#2ecc71,stroke:#27ae60,color:#fff
    style A2 fill:#f39c12,stroke:#e67e22,color:#fff
    style A3 fill:#f39c12,stroke:#e67e22,color:#fff
    style A4 fill:#3498db,stroke:#2980b9,color:#fff
    style A5 fill:#9b59b6,stroke:#8e44ad,color:#fff
```

**排查命令流**：

```bash
# 1. 确认 Nginx 日志
sudo tail -f /var/log/nginx/error.log
# 2. 确认 upstream 配置
sudo nginx -T | grep -A 10 "upstream"
# 3. 确认 backend 端口是否监听
ss -lntp | grep 8080
# 4. 从 Nginx 侧 curl backend
curl -v http://backend:8080/health
# 5. 抓包确认网络层
tcpdump -nn -i eth0 port 8080 -c 50
```

**504 重点检查 Nginx timeout 配置**：

```nginx
proxy_connect_timeout 5s;   # 连接 upstream 超时
proxy_read_timeout    60s;  # 等待 upstream 响应超时
proxy_send_timeout    30s;  # 发送请求到 upstream 超时
```

⚠️ 不要只盲目调大 timeout，先确认后端为什么慢（慢查询？锁？资源不足？）。

---

<a id="s04"></a>

## 04 · DNS 解析失败怎么排

```bash
cat /etc/resolv.conf              # 查看 nameserver 配置
nslookup example.com              # 基础查询
dig example.com +trace            # 完整解析链路追踪
dig @8.8.8.8 example.com          # 指定公网 DNS 验证
getent hosts example.com          # 走 nsswitch 完整解析路径
```

**排查路径**：

```text
域名拼写是否正确？
  → /etc/resolv.conf nameserver 是否可达？
  → 本机 DNS 服务器能否响应？（dig @本机DNS）
  → 指定公网 DNS 能否解析？（排除本地 DNS 问题）
  → search domain 是否影响？（resolv.conf 中 search 行）
  → /etc/hosts 是否有覆盖条目？
  → ndots 配置是否导致多余查询？（K8s 默认 ndots:5）
```

**K8s 里还要查 CoreDNS**：

```bash
kubectl logs -n kube-system deploy/coredns --tail=50
kubectl exec <pod> -- nslookup kubernetes.default.svc.cluster.local
kubectl get ep -n kube-system kube-dns    # 确认 CoreDNS endpoints
```

🔑 **K8s DNS 性能坑**：`ndots:5` 导致每次解析外部域名会先尝试 5 次集群内后缀拼接。对外部域名加 `.` 后缀（如 `example.com.`）可跳过。

---

<a id="s05"></a>

## 05 · TLS 证书问题怎么排

| 错误信息 | 原因 | 排查方向 |
|----------|------|----------|
| `certificate has expired` | 证书过期 | 检查 notAfter 日期 |
| `hostname mismatch` | SAN/CN 不含访问域名 | 检查证书 SAN 列表 |
| `unknown authority` | 客户端不信任 CA | 检查证书链完整性 |
| `handshake failure` | TLS 版本/密码套件不匹配 | 检查两端 TLS 配置 |
| `certificate verify failed` | 中间证书缺失 | 补全证书链 |

```bash
# 查看完整证书信息
openssl s_client -connect example.com:443 -servername example.com -showcerts
# 只看有效期和签发者
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -dates -subject -issuer -ext subjectAltName
# curl 显示 TLS 握手细节
curl -vI https://example.com 2>&1 | grep -E "SSL|subject|expire|issuer"
```

🔑 **SNI 陷阱**：一个 LB 后面挂多个域名时，不带 `-servername` 拿到的是默认证书，可能导致误判。**一定要带 SNI**。

---

<a id="s06"></a>

## 06 · TCP 深度剖析

### 三次握手详解

```text
Client                    Server
  |--- SYN (seq=x) ------->|    ① Client 发送 SYN，进入 SYN_SENT
  |<-- SYN-ACK (seq=y,     |    ② Server 收到 SYN，进入 SYN_RECV，放入半连接队列
  |    ack=x+1) -----------|
  |--- ACK (ack=y+1) ----->|    ③ Client 发送 ACK，连接建立（ESTABLISHED）
  |                         |       Server 从半连接队列移到全连接队列
```

**每步可能的故障**：

| 阶段 | 故障现象 | 排查 |
|------|----------|------|
| ① SYN 发不出 | 连接超时 | 防火墙/iptables DROP、路由不通 |
| ② SYN-ACK 丢失 | 客户端重传 SYN | 服务端半连接队列满（SYN Flood） |
| ③ ACK 丢失 | 服务端重传 SYN-ACK | 全连接队列满（accept queue overflow） |

### 四次挥手与状态

```text
主动关闭方              被动关闭方
  |--- FIN -------->|    主动方 → FIN_WAIT_1
  |<-- ACK ---------|    主动方 → FIN_WAIT_2，被动方 → CLOSE_WAIT
  |<-- FIN ---------|    被动方发送 FIN → LAST_ACK
  |--- ACK -------->|    主动方 → TIME_WAIT（等 2MSL）
```

**TCP 状态转换图**：

```mermaid
stateDiagram-v2
    [*] --> LISTEN: bind + listen
    LISTEN --> SYN_RECV: 收到 SYN
    SYN_RECV --> ESTABLISHED: 收到 ACK
    [*] --> SYN_SENT: connect()
    SYN_SENT --> ESTABLISHED: 收到 SYN-ACK
    ESTABLISHED --> FIN_WAIT_1: 主动 close()
    FIN_WAIT_1 --> FIN_WAIT_2: 收到 ACK
    FIN_WAIT_2 --> TIME_WAIT: 收到 FIN
    TIME_WAIT --> [*]: 2MSL 超时
    ESTABLISHED --> CLOSE_WAIT: 收到 FIN
    CLOSE_WAIT --> LAST_ACK: close()
    LAST_ACK --> [*]: 收到 ACK
```

**TCP 状态含义与排查命令表**：

| 状态 | 含义 | 大量出现说明 | 排查命令 |
|------|------|-------------|----------|
| **SYN_SENT** | 等待对端 SYN-ACK | 对端不可达或端口未监听 | `ss -tn state syn-sent` |
| **SYN_RECV** | 半连接状态 | 可能遭受 SYN Flood | `netstat -an \| grep SYN_RECV \| wc -l` |
| **ESTABLISHED** | 连接正常 | 正常，关注总数 | `ss -tn state established \| wc -l` |
| **CLOSE_WAIT** | 对端已关闭，本端未关闭 | ❌ 应用代码未调用 close() | `ss -tnp state close-wait` |
| **TIME_WAIT** | 主动关闭方等待 2MSL | 短连接多，可能端口耗尽 | `ss -tn state time-wait \| wc -l` |
| **FIN_WAIT_2** | 等对端 FIN | 对端 CLOSE_WAIT 堆积 | `ss -tn state fin-wait-2` |

```bash
# TCP 连接统计与状态分析
ss -s                                                  # 快速统计
cat /proc/net/sockstat                                 # 内核级统计
ss -ant | awk '{print $1}' | sort | uniq -c | sort -nr # 按状态分组
netstat -s | grep -i "SYNs to LISTEN"                  # 半连接队列溢出
netstat -s | grep -i "overflowed"                      # 全连接队列溢出
```

### 半连接队列与全连接队列

- **半连接队列**（SYN Queue）：存放 SYN_RECV 状态连接，大小由 `tcp_max_syn_backlog` 控制
- **全连接队列**（Accept Queue）：存放完成三次握手等待 `accept()` 的连接，大小由 `min(backlog, somaxconn)` 控制

```bash
# 查看全连接队列（Recv-Q 为当前积压，Send-Q 为队列大小）
ss -ltn | grep :80
# LISTEN 0  128  *:80    → Recv-Q > 0 说明 accept() 处理不过来
```

**SYN Flood 防护**：开启 `tcp_syncookies` 绕过半连接队列限制。

### 拥塞控制

**四个阶段**：慢启动 → 拥塞避免 → 快重传 → 快恢复

| 阶段 | 行为 | 触发条件 |
|------|------|----------|
| **慢启动** | cwnd 指数增长（每 RTT 翻倍） | 连接建立初期 |
| **拥塞避免** | cwnd 线性增长（每 RTT +1） | cwnd ≥ ssthresh |
| **快重传** | 收到 3 个重复 ACK 立即重传 | 丢包检测 |
| **快恢复** | ssthresh = cwnd/2，cwnd = ssthresh | 快重传后 |

**BBR vs CUBIC 对比**：

| 维度 | CUBIC（默认） | BBR（Google） |
|------|--------------|--------------|
| 核心思想 | 基于丢包的拥塞控制 | 基于带宽和 RTT 的模型 |
| 适用场景 | 低延迟低丢包网络 | 高延迟高丢包（跨国链路） |
| 优势 | 成熟稳定 | 高带宽利用率、低延迟 |
| 劣势 | 丢包就大幅降速 | 可能对非 BBR 流量不公平 |

```bash
# 查看 / 开启 BBR
sysctl net.ipv4.tcp_congestion_control
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
sysctl -p
```

---

<a id="s07"></a>

## 07 · 系统资源排查（TIME_WAIT / FD / CPU / 内存 / 磁盘）

### TIME_WAIT 多是不是问题

TIME_WAIT 是 TCP 主动关闭方保留连接状态（等待 2MSL），**防止旧包污染新连接**。

```bash
ss -s                                      # 快速查看 TCP 统计
ss -ant state time-wait | wc -l            # TIME_WAIT 数量
cat /proc/sys/net/ipv4/ip_local_port_range # 临时端口范围
```

TIME_WAIT 多 **不一定是问题**，关键看是否导致：临时端口耗尽、新连接失败、`Address already in use`。

| 根因 | 优化方案 |
|------|----------|
| 短连接太多 | 开启 HTTP keepalive，使用连接池 |
| upstream 没有 keepalive | Nginx upstream 配置 `keepalive 64` |
| 临时端口范围小 | `sysctl net.ipv4.ip_local_port_range="1024 65535"` |
| 无法复用 TIME_WAIT | `sysctl net.ipv4.tcp_tw_reuse=1` |

```nginx
upstream backend {
    server 10.0.0.1:8080;
    keepalive 64;
}
location / {
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_pass http://backend;
}
```

### 文件描述符耗尽

**现象**：`Too many open files` / `accept4() failed (24: Too many open files)`

```bash
ulimit -n                                   # 当前进程 FD 上限
cat /proc/sys/fs/file-max                   # 系统级 FD 上限
lsof -p <pid> | wc -l                       # 进程已用 FD
lsof -p <pid> | awk '{print $5}' | sort | uniq -c | sort -nr | head
```

**修复**（临时 `ulimit -n 65535`；永久写 limits.conf 或 systemd `LimitNOFILE=65535`）。

🔑 **根因**：连接未关闭、文件句柄泄漏、日志文件被删除但进程仍持有 FD、短连接风暴。

### CPU 高怎么排

```bash
top                                         # 全局概览（看 user/sys/iowait/steal）
pidstat -u 1                                # 逐进程 CPU 采样
perf top -p <pid>                           # 实时热点函数
```

| 现象 | 可能原因 |
|------|----------|
| **user%** 高 | 应用计算密集、死循环、正则回溯 |
| **system%** 高 | 系统调用多、频繁上下文切换 |
| **iowait%** 高 | 磁盘慢、网络存储延迟 |
| **steal%** 高 | 虚拟化宿主机 CPU 争抢（超卖） |

### 内存高 / OOM 怎么排

```bash
free -m
vmstat 1
dmesg -T | grep -i "killed process"        # OOM Killer 日志
ps -eo pid,ppid,cmd,%mem,rss --sort=-rss | head
```

**区分内存类型**：RSS（实际物理内存）/ Page Cache（文件缓存，可回收）/ Swap（交换分区）。

⚠️ **容器坑**：应用 heap 不高，但大文件读取导致 page cache 增长，也会触发 cgroup OOM。

### 磁盘满怎么排

```bash
df -h                                       # 文件系统使用率
df -i                                       # inode 使用率（经常被忽略）
du -sh /* 2>/dev/null | sort -h             # 找大目录
find /var/log -type f -size +1G             # 找大文件
lsof | grep deleted                         # 已删除但仍占用的文件
```

**常见原因**：日志未 rotate、Docker overlay 堆积、临时文件未清理、core dump、inode 耗尽。

---

<a id="s08"></a>

## 08 · 内核参数调优 / iptables / eBPF / 性能基准

### 内核参数调优速查表

| 参数 | 默认值 | 建议值 | 场景 |
|------|--------|--------|------|
| `net.core.somaxconn` | 128 | 4096~65535 | 高并发 accept 队列 |
| `net.ipv4.tcp_max_syn_backlog` | 1024 | 8192~65535 | 防 SYN Flood |
| `net.ipv4.tcp_tw_reuse` | 0 | 1 | 复用 TIME_WAIT 端口 |
| `net.ipv4.ip_local_port_range` | 32768-60999 | 1024-65535 | 扩大临时端口范围 |
| `net.ipv4.tcp_fin_timeout` | 60 | 15~30 | 缩短 FIN_WAIT_2 时间 |
| `net.ipv4.tcp_syncookies` | 1 | 1 | SYN Flood 防护 |
| `net.ipv4.tcp_keepalive_time` | 7200 | 600 | 更快检测死连接 |
| `net.netfilter.nf_conntrack_max` | 65535 | 262144+ | 防 conntrack 表溢出 |
| `vm.swappiness` | 60 | 10 | 减少 swap 使用（DB 场景） |
| `vm.overcommit_memory` | 0 | 0/1 | 0=启发式，1=总是允许 |
| `fs.file-max` | 系统决定 | 1000000+ | 系统级 FD 上限 |

```bash
# 查看 / 临时修改
sysctl net.core.somaxconn
sysctl -w net.core.somaxconn=65535

# 永久修改 — /etc/sysctl.d/99-tuning.conf
cat > /etc/sysctl.d/99-tuning.conf << 'EOF'
net.core.somaxconn = 65535
net.ipv4.tcp_max_syn_backlog = 65535
net.ipv4.tcp_tw_reuse = 1
net.ipv4.ip_local_port_range = 1024 65535
net.ipv4.tcp_fin_timeout = 15
net.ipv4.tcp_syncookies = 1
net.netfilter.nf_conntrack_max = 262144
vm.swappiness = 10
fs.file-max = 1000000
EOF
sysctl -p /etc/sysctl.d/99-tuning.conf
```

⚠️ **调优风险**：
- `tcp_tw_reuse` 在 NAT 环境下可能导致连接串（不同客户端 IP 被 NAT 成同一个）
- `vm.swappiness=0` 并非完全禁用 swap，只是尽量不用
- `vm.overcommit_memory=1` 要配合 OOM score 使用，避免关键进程被 kill
- 调参前 **必须理解默认值存在的原因**，盲目调参比不调更危险

### iptables 与防火墙调试

**四表五链基础**：

```text
表（Tables）：raw → mangle → nat → filter
链（Chains）：PREROUTING → INPUT → FORWARD → OUTPUT → POSTROUTING
入站：PREROUTING → INPUT | 转发：PREROUTING → FORWARD → POSTROUTING | 出站：OUTPUT → POSTROUTING
```

```bash
# 查看 NAT 表规则（含包计数）
iptables -t nat -L -nv --line-numbers
# 查看 filter 表规则
iptables -t filter -L -nv
# conntrack 表状态
conntrack -S                                            # 统计信息
conntrack -L | wc -l                                    # 当前连接数
cat /proc/sys/net/netfilter/nf_conntrack_max            # 上限
```

**conntrack 表溢出**——现象：`dmesg` 出现 `nf_conntrack: table full, dropping packet`，间歇性连接超时，极难定位。修复：`sysctl -w net.netfilter.nf_conntrack_max=524288`。

**容器环境 iptables 链路**（kube-proxy iptables mode）：

```text
Pod 出站 → PREROUTING(KUBE-SERVICES) → 匹配 Service ClusterIP
  → KUBE-SVC-xxx（负载均衡）→ KUBE-SEP-xxx（DNAT 到 Pod IP）
  → POSTROUTING（MASQUERADE 回源 IP）
```

```bash
iptables -t nat -L KUBE-SERVICES -nv | head -20
iptables -t nat -L KUBE-NODEPORTS -nv
```

💀 **NAT 排查要点**：SNAT（源地址转换，出站）、DNAT（目标地址转换，入站）、MASQUERADE（动态 SNAT）。问题常出在规则顺序（first match wins）和 conntrack 状态不一致。

### eBPF 可观测性

eBPF 允许在内核中安全运行沙箱程序，**无需修改内核或加载模块**，是新一代可观测性基础。

**BCC Tools 常用工具**：

| 工具 | 作用 | 示例 |
|------|------|------|
| `tcplife` | TCP 连接生命周期 | `tcplife -t` 显示连接时长/字节 |
| `tcpconnect` | 追踪出站连接 | `tcpconnect -p PID` |
| `tcpretrans` | TCP 重传追踪 | `tcpretrans` 定位丢包 |
| `biolatency` | 块设备 IO 延迟直方图 | `biolatency -D 10` |
| `execsnoop` | 追踪新进程创建 | `execsnoop`（排查 fork 炸弹） |
| `opensnoop` | 追踪文件打开 | `opensnoop -p PID`（排查 FD 泄漏） |

**bpftrace 单行脚本**：

```bash
# 统计系统调用 top 10
bpftrace -e 'tracepoint:raw_syscalls:sys_enter { @[comm] = count(); }'
# TCP 重传追踪
bpftrace -e 'kprobe:tcp_retransmit_skb { @[kstack] = count(); }'
# 追踪特定进程的 read 延迟
bpftrace -e 'kprobe:vfs_read /pid == 12345/ { @start[tid] = nsecs; }
  kretprobe:vfs_read /pid == 12345/ { @us = hist((nsecs - @start[tid]) / 1000); delete(@start[tid]); }'
```

**容器中使用 eBPF 的限制**：需要 `CAP_BPF`/`CAP_SYS_ADMIN`（privileged 或加 capabilities）、挂载 debugfs、内核 5.8+ 推荐。多租户环境仅在 debug 节点启用。

**eBPF vs SystemTap**：

| 维度 | eBPF | SystemTap |
|------|------|-----------|
| 安全性 | 验证器保证安全 | 可能 crash 内核 |
| 性能开销 | 极低（JIT 编译） | 较高 |
| 部署依赖 | 内核 4.x+ 内置 | 需要 kernel-devel 包 |
| 推荐 | ✅ 生产首选 | 遗留系统备选 |

### 性能基准测试

**工具对比表**：

| 工具 | 类型 | 用途 | 示例 |
|------|------|------|------|
| `wrk` | HTTP 压测 | API/Web 吞吐量 | `wrk -t12 -c400 -d30s URL` |
| `vegeta` | HTTP 压测 | 恒定 QPS 测试 | `echo "GET URL" \| vegeta attack -rate=1000 -duration=30s` |
| `iperf3` | 网络带宽 | 网络吞吐量 | `iperf3 -c server -t 30 -P 4` |
| `fio` | 磁盘 IO | 随机/顺序读写 | `fio --name=test --rw=randread ...` |
| `sysbench` | CPU/内存/DB | 综合基准 | `sysbench cpu --threads=4 run` |
| `perf` | CPU profiling | 热点函数分析 | `perf record -g -p PID` |
| `pprof` | Go profiling | Go 应用分析 | `go tool pprof URL/debug/pprof/profile` |

**HTTP 压测**：

```bash
# wrk — 12 线程, 400 并发, 持续 30 秒
wrk -t12 -c400 -d30s http://example.com/api
# vegeta — 恒定 1000 QPS
echo "GET http://example.com/api" | vegeta attack -rate=1000 -duration=30s | vegeta report
```

**网络带宽测试**：

```bash
iperf3 -s                          # 服务端
iperf3 -c 10.0.0.1 -t 30 -P 4     # 客户端：4 并行流，30 秒
```

**磁盘 IO 测试**：

```bash
# 随机读 — 4k 块，16 并发，iodepth=64（模拟数据库）
fio --name=randread --ioengine=libaio --rw=randread \
    --bs=4k --numjobs=16 --iodepth=64 --size=1G \
    --runtime=30 --time_based --group_reporting
# 顺序写 — 128k 块（模拟日志写入）
fio --name=seqwrite --ioengine=libaio --rw=write \
    --bs=128k --numjobs=4 --iodepth=32 --size=2G \
    --runtime=30 --time_based --group_reporting
```

**perf + 火焰图生成流程**：

```bash
# 1. 采集 CPU profile（-g 启用调用栈，30 秒）
perf record -g -p <pid> -- sleep 30
# 2. 生成可读文本
perf script > perf.out
# 3. 生成火焰图
git clone https://github.com/brendangregg/FlameGraph.git
./FlameGraph/stackcollapse-perf.pl perf.out | ./FlameGraph/flamegraph.pl > flamegraph.svg
```

**Go 应用 pprof**：

```bash
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30  # CPU
go tool pprof http://localhost:6060/debug/pprof/heap                # 内存
go tool pprof http://localhost:6060/debug/pprof/goroutine           # Goroutine 泄漏
# pprof 交互：top 20 / web / list funcName
```

---

<a id="s09"></a>

## 09 · 知识地图

```text
Linux 网络与系统排障
├── 排障方法论
│   ├── USE Method (Utilization/Saturation/Errors) → USE方法论
│   ├── RED Method (Rate/Errors/Duration) → RED方法论
│   └── 四个先问 (影响面/类型/变更/止血)
├── 应用层排障
│   ├── 502/504 全链路排查 → Nginx排障
│   ├── DNS 解析失败 → CoreDNS · K8s DNS
│   └── TLS 证书排查 → TLS与证书管理
├── TCP 深度
│   ├── 三次握手 / 四次挥手 → tcp
│   ├── TIME_WAIT / CLOSE_WAIT → TIME_WAIT
│   ├── 半连接队列 / 全连接队列 → SYN Flood 防护
│   └── 拥塞控制 BBR vs CUBIC → 网络优化
├── 系统资源排障
│   ├── CPU (user/system/iowait/steal) → CPU排障
│   ├── 内存 / OOM → Linux内存管理
│   ├── 磁盘 / inode → 磁盘排障
│   └── 文件描述符 → FD与ulimit
├── 内核调优
│   ├── sysctl 关键参数 → sysctl调优
│   ├── iptables 四表五链 → iptables
│   ├── conntrack 表 → conntrack排障
│   └── kube-proxy iptables/IPVS → CNI底层原理
├── 可观测性
│   ├── eBPF / BCC Tools → eBPF可观测性
│   ├── bpftrace → bpftrace
│   └── perf + 火焰图 → perf
├── 性能基准
│   ├── wrk / vegeta (HTTP) → 压测工具
│   ├── iperf3 (网络) → 网络测试
│   ├── fio (磁盘 IO) → 磁盘基准
│   └── pprof (Go) → Go性能分析
└── 关联主题
    ├── Kubernetes生产排障Runbook
    ├── IncidentResponse与RCA
    └── 可观测性
```

---

[← 上一篇 · eBPF 与内核可观测性](eBPF.md) · [本单元目录](../../CATALOG.md#unit-03) · [下一篇 · TCP 连接与可靠传输 →](../网络/tcp.md)
