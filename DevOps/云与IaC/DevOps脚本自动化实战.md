# Bash 与 Python 运维脚本

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [12 云基础设施与自动化](../../CATALOG.md#unit-12) · 第 01 课

> **学习目标**　脚本批量操作失败时，如何控制并发、退出和重试？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 全景图](#s01)
- [02 · Bash 脚本基本模板](#s02)
- [03 · 练习 — 日志分析](#s03)
- [04 · 练习 — K8s 运维](#s04)
- [05 · 练习 — 监控告警与 API](#s05)
- [06 · 并发控制](#s06)
- [07 · 信号处理与优雅退出](#s07)
- [08 · Python 最佳实践与脚本测试](#s08)
- [09 · 知识地图](#s09)

</details>

> **延伸阅读**　[Ansible自动化运维](Ansible自动化运维.md) · [Linux网络与系统排障](../操作系统/Linux网络与系统排障.md) · [Kubernetes生产排障Runbook](../kubernetes/Kubernetes生产排障Runbook.md) · [IncidentResponse与RCA](../可观测性/IncidentResponse与RCA.md) · [CICD](../CICD/DAG流水线与质量门禁.md)

---

<a id="s01"></a>

## 01 · 全景图

```mermaid
flowchart TD
    ROOT["🔧 DevOps 脚本自动化"] --> LOG["📄 日志分析"]
    ROOT --> K8S["☸️ K8s 运维"]
    ROOT --> MON["📡 监控告警"]
    ROOT --> API["🌐 API 自动化"]
    ROOT --> CONC["⚡ 并发控制"]
    ROOT --> SIG["🛡️ 信号与优雅退出"]
    ROOT --> TEST["🧪 脚本测试"]
    LOG --> L1["Nginx Top-N / 5xx 统计"] & L2["Jenkins 失败 stage / 日志轮转"]
    K8S --> K1["异常 Pod 扫描"] & K2["滚动重启 / 清理 Evicted"]
    MON --> M1["证书过期 / 磁盘告警"] & M2["健康检查自动重启"]
    API --> A1["GitHub API / Webhook"]
    CONC --> C1["xargs -P / parallel / asyncio / flock"]
    SIG --> S1["trap + cleanup / PID / 容器信号转发"]
    TEST --> T1["bats-core / pytest / ShellCheck"]
    style ROOT fill:#e74c3c,stroke:#c0392b,color:#fff
    style LOG fill:#3498db,stroke:#2980b9,color:#fff
    style K8S fill:#3498db,stroke:#2980b9,color:#fff
    style MON fill:#3498db,stroke:#2980b9,color:#fff
    style API fill:#3498db,stroke:#2980b9,color:#fff
    style CONC fill:#f39c12,stroke:#e67e22,color:#fff
    style SIG fill:#f39c12,stroke:#e67e22,color:#fff
    style TEST fill:#9b59b6,stroke:#8e44ad,color:#fff
    style L1 fill:#2ecc71,stroke:#27ae60,color:#fff
    style L2 fill:#2ecc71,stroke:#27ae60,color:#fff
    style K1 fill:#2ecc71,stroke:#27ae60,color:#fff
    style K2 fill:#2ecc71,stroke:#27ae60,color:#fff
    style M1 fill:#2ecc71,stroke:#27ae60,color:#fff
    style M2 fill:#2ecc71,stroke:#27ae60,color:#fff
    style A1 fill:#2ecc71,stroke:#27ae60,color:#fff
    style C1 fill:#2ecc71,stroke:#27ae60,color:#fff
    style S1 fill:#2ecc71,stroke:#27ae60,color:#fff
    style T1 fill:#2ecc71,stroke:#27ae60,color:#fff
```

| 分类 | 典型题目 | 核心知识点 |
|------|---------|-----------|
| 📄 日志分析 | Nginx Top-N、5xx 统计、Jenkins 失败 stage | awk/sed/grep、字段定位、排序去重 |
| ☸️ K8s 运维 | 异常 Pod、滚动重启、清理 Evicted | kubectl + jq、JSON 解析、状态判断 |
| 📡 监控告警 | 证书过期、磁盘告警、健康检查 | openssl/df/curl、阈值比较、exit code |
| 🌐 API 自动化 | GitHub/Slack/Webhook 批量操作 | requests/retry、rate limit、token 安全 |
| ⚡ 并发控制 | 批量 SSH、并发 HTTP 检查 | xargs -P / parallel / asyncio、flock |
| 🛡️ 信号处理 | 优雅退出、cleanup、PID 管理 | trap / SIGTERM / exec / 容器信号转发 |
| 🧪 脚本测试 | bats-core、pytest、ShellCheck | mock、CI 集成 |

**Bash vs Python 选型**：

| 维度 | Bash ✅ | Python ✅ |
|------|---------|----------|
| 最佳场景 | 管道组合、文件操作、系统命令编排 | API 交互、JSON 解析、复杂逻辑 |
| 行数阈值 | < 100 行 | > 100 行 |
| 错误处理 | set -euo pipefail + trap | try/except + logging |
| 并发 | xargs -P / GNU parallel | asyncio / multiprocessing |
| 可测试性 | bats-core（较弱） | pytest + mock（强） |
| ⚠️ 建议 | 胶水脚本、一次性运维 | 长期维护的自动化工具 |

---

<a id="s02"></a>

## 02 · Bash 脚本基本模板

```bash
#!/usr/bin/env bash
set -euo pipefail
IFS=$'\n\t'

readonly SCRIPT_NAME="$(basename "$0")"
readonly LOG_FILE="/var/log/${SCRIPT_NAME%.sh}.log"

log()  { echo "[$(date '+%F %T')] [INFO]  $*" | tee -a "$LOG_FILE"; }
warn() { echo "[$(date '+%F %T')] [WARN]  $*" | tee -a "$LOG_FILE" >&2; }
die()  { echo "[$(date '+%F %T')] [FATAL] $*" | tee -a "$LOG_FILE" >&2; exit 1; }

usage() {
  cat <<EOF
Usage: $SCRIPT_NAME [options] <file>
  -t, --threshold NUM   告警阈值 (默认 85)
  -d, --dry-run         预演模式
  -h, --help            帮助信息
EOF
  exit 0
}

main() {
  local threshold=85 dry_run=false
  while [[ $# -gt 0 ]]; do
    case "$1" in
      -t|--threshold) threshold="$2"; shift 2 ;;
      -d|--dry-run)   dry_run=true; shift ;;
      -h|--help)      usage ;;
      *)              break ;;
    esac
  done
  [[ $# -lt 1 ]] && die "Usage: $SCRIPT_NAME <file>"
  local file="$1"
  [[ -f "$file" ]] || die "file not found: $file"
  log "processing $file (threshold=$threshold, dry_run=$dry_run)"
}

main "$@"
```

| 写法 | 作用 | ⚠️ 不用会怎样 |
|------|------|--------------|
| `set -e` | 命令失败立即退出 | 错误静默继续，雪崩扩大 |
| `set -u` | 未定义变量直接报错 | 空变量导致 `rm -rf /` 级灾难 |
| `set -o pipefail` | 管道中任一命令失败都算失败 | `curl \| grep` 中 curl 失败被 grep 吞掉 |
| `"$var"` | 防止空格和 glob 展开 | 文件名含空格时行为不可预期 |
| `mktemp` | 安全临时文件 | /tmp 文件名冲突或被注入 |
| `readonly` | 防止关键变量被覆盖 | 意外赋值导致路径错误 |
| `IFS=$'\n\t'` | 避免空格分词陷阱 | for 循环遍历文件名出错 |

---

<a id="s03"></a>

## 03 · 练习 — 日志分析

### 题目 1：Nginx Top 10 慢请求

日志格式（最后一列 request_time）：`10.0.0.1 ... "GET /api/v1/users HTTP/1.1" 200 123 "-" "curl" 0.532`

```bash
awk '{print $NF, $7}' access.log | sort -k1,1nr | head -10
# 增强版：过滤非数字
awk '$NF ~ /^[0-9]+\.?[0-9]*$/ { printf "%.3f\t%s\t%s\n", $NF, $4, $7 }' access.log \
  | sort -k1,1nr | head -10
```

```python
#!/usr/bin/env python3
import sys
rows = []
with open(sys.argv[1]) as f:
    for line in f:
        parts = line.split()
        if len(parts) < 2: continue
        try: rt = float(parts[-1])
        except ValueError: continue
        rows.append((rt, parts[6] if len(parts) > 6 else "-"))
for rt, path in sorted(rows, reverse=True)[:10]:
    print(f"{rt:.3f}\t{path}")
```

### 题目 2：统计 5xx 最多的 endpoint

```bash
awk '$9 ~ /^5/ {count[$7]++} END {for (p in count) print count[p], p}' access.log \
  | sort -nr | head -10
```

> "真实生产要先确认 log_format。JSON log 用 jq 不硬 awk 列号。GB 级日志用 `zcat | awk` 流式处理。"

### 题目 3：解析 Jenkins log 找失败 stage

```python
#!/usr/bin/env python3
import re, sys
from collections import deque
stage, ctx = "unknown", deque(maxlen=20)
stage_re = re.compile(r"\[Pipeline\] \{ \((.+)\)")
err_re = re.compile(r"(ERROR|Exception|FAILURE|FAILED)", re.I)
with open(sys.argv[1], errors="ignore") as f:
    for lineno, line in enumerate(f, 1):
        ctx.append(f"{lineno}: {line.rstrip()}")
        m = stage_re.search(line)
        if m: stage = m.group(1)
        if err_re.search(line):
            print(f"❌ Failed stage: {stage} (line {lineno})")
            print("\n".join(list(ctx)[-5:])); break
```

---

<a id="s04"></a>

## 04 · 练习 — K8s 运维

### 题目 4：找异常 Pod

```python
#!/usr/bin/env python3
import json, subprocess
out = subprocess.check_output(["kubectl", "get", "pods", "-A", "-o", "json"], timeout=30)
for item in json.loads(out)["items"]:
    ns, name = item["metadata"]["namespace"], item["metadata"]["name"]
    phase = item["status"].get("phase")
    reasons, restarts = [], 0
    for st in item["status"].get("containerStatuses", []):
        restarts += st.get("restartCount", 0)
        for k in ("waiting", "terminated"):
            s = st.get("state", {}).get(k)
            if s: reasons.append(s.get("reason", k))
    if phase not in ("Running", "Succeeded") or reasons:
        print(f"{ns}/{name}\tphase={phase}\treasons={','.join(reasons) or '-'}\trestarts={restarts}")
```

**kubectl + jq 快速版**：

```bash
kubectl get pods -A -o json | jq -r '.items[] |
  select(.status.phase != "Running" and .status.phase != "Succeeded") |
  "\(.metadata.namespace)/\(.metadata.name)\t\(.status.phase)"'
```

✅ CrashLoopBackOff 在 containerStatuses 不在 phase ✅ 支持 `-A` ✅ 输出 restartCount

### 题目 5：滚动重启 Deployment 并等待 Ready

```bash
#!/usr/bin/env bash
set -euo pipefail
NS="${1:?Usage: $0 <ns> <deploy> [timeout]}" ; DEPLOY="${2:?}" ; TIMEOUT="${3:-300s}"

BEFORE=$(kubectl get deploy "$DEPLOY" -n "$NS" -o jsonpath='{.status.readyReplicas}')
echo "Before: $BEFORE ready"
kubectl rollout restart deployment "$DEPLOY" -n "$NS"
if kubectl rollout status deployment "$DEPLOY" -n "$NS" --timeout="$TIMEOUT"; then
  echo "✅ Rollout complete"
else
  echo "❌ Rollout timed out"; exit 1
fi
```

### 题目 6：自动清理 Completed/Evicted Pod

```bash
#!/usr/bin/env bash
set -euo pipefail
DRY_RUN="${1:-true}"

EVICTED=$(kubectl get pods -A --field-selector=status.phase=Failed \
  -o jsonpath='{range .items[?(@.status.reason=="Evicted")]}{.metadata.namespace}/{.metadata.name}{"\n"}{end}')
COMPLETED=$(kubectl get pods -A --field-selector=status.phase=Succeeded \
  -o jsonpath='{range .items[*]}{.metadata.namespace}/{.metadata.name}{"\n"}{end}')
ALL=$(printf '%s\n%s' "$EVICTED" "$COMPLETED" | grep -v '^$' | sort -u)

echo "Found $(echo "$ALL" | grep -c . || true) pods to clean"
[[ "$DRY_RUN" == "true" ]] && { echo "🔍 DRY-RUN:"; echo "$ALL"; exit 0; }

echo "$ALL" | while IFS='/' read -r ns name; do
  [[ -z "$ns" ]] && continue
  kubectl delete pod "$name" -n "$ns" --grace-period=0 --force 2>/dev/null || true
done
```

---

<a id="s05"></a>

## 05 · 练习 — 监控告警与 API

### 题目 7：检查证书过期时间（批量版）

```bash
#!/usr/bin/env bash
set -euo pipefail
HOSTS="${1:?Usage: $0 <hosts_file> [threshold_days]}" ; THRESHOLD="${2:-30}" ; EXIT_CODE=0

while IFS= read -r line; do
  [[ -z "$line" || "$line" =~ ^# ]] && continue
  host="${line%%:*}" ; port="${line##*:}" ; [[ "$port" == "$host" ]] && port=443
  end_date=$(echo | openssl s_client -servername "$host" -connect "$host:$port" 2>/dev/null \
    | openssl x509 -noout -enddate 2>/dev/null | cut -d= -f2) \
    || { echo "❌ $host:$port connect failed"; EXIT_CODE=1; continue; }
  end_ts=$(date -d "$end_date" +%s 2>/dev/null || date -jf "%b %d %T %Y %Z" "$end_date" +%s)
  left=$(( (end_ts - $(date +%s)) / 86400 ))
  if (( left < THRESHOLD )); then
    echo "⚠️  $host:$port expires in $left days"; EXIT_CODE=1
  else echo "✅ $host:$port expires in $left days"; fi
done < "$HOSTS"
exit "$EXIT_CODE"
```

关键：`-servername` SNI、批量读文件、exit code 接入告警、兼容 Linux/macOS date。

### 题目 8：磁盘使用率告警（含 inode）

```bash
#!/usr/bin/env bash
set -euo pipefail
THRESHOLD="${1:-85}" ; HOST="$(hostname)" ; EXIT=0
check() {
  df "$1" -x tmpfs -x devtmpfs | awk -v t="$THRESHOLD" -v h="$HOST" -v l="$2" '
  NR>1 { u=$5+0; gsub(/%/,"",u); if(u>=t) { printf "⚠️ [%s] %s %s %s%%\n",h,l,$6,$5; c=1 } }
  END { exit c+0 }'
}
check "-P" "DISK"  || EXIT=1
check "-iP" "INODE" || EXIT=1
exit "$EXIT"
```

### 题目 9：健康检查失败自动重启（含冷却）

```bash
#!/usr/bin/env bash
set -euo pipefail
URL="${1:?}" ; DEPLOY="${2:?}" ; NS="${3:-default}" ; COOLDOWN="${4:-300}"
LOCK="/tmp/healthcheck-${DEPLOY}.lock"

if [[ -f "$LOCK" ]]; then
  (( $(date +%s) - $(cat "$LOCK") < COOLDOWN )) && { echo "⏳ Cooldown"; exit 0; }
fi
curl -fsS --max-time 5 "$URL" >/dev/null 2>&1 && { echo "✅ Healthy"; exit 0; }

echo "❌ Unhealthy, restarting $NS/$DEPLOY"
kubectl rollout restart deployment "$DEPLOY" -n "$NS"
kubectl rollout status deployment "$DEPLOY" -n "$NS" --timeout=120s
date +%s > "$LOCK"
```

> ⚠️ "自动重启需要 **冷却时间**、**限流** 和 **审计日志**，否则掩盖根因或造成重启风暴。"

### 题目 10：GitHub API 批量操作

```python
#!/usr/bin/env python3
import os, sys, time, requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

TOKEN = os.environ.get("GITHUB_TOKEN") or sys.exit("GITHUB_TOKEN not set")
ORG = os.environ.get("GITHUB_ORG", "myorg")
s = requests.Session()
s.headers.update({"Authorization": f"Bearer {TOKEN}", "Accept": "application/vnd.github+json"})
s.mount("https://", HTTPAdapter(max_retries=Retry(total=3, backoff_factor=1, status_forcelist=[429,500,502,503])))

url = f"https://api.github.com/orgs/{ORG}/repos?per_page=100"
while url:
    resp = s.get(url, timeout=10); resp.raise_for_status()
    if int(resp.headers.get("X-RateLimit-Remaining", 999)) < 10:
        time.sleep(max(int(resp.headers.get("X-RateLimit-Reset", 0)) - int(time.time()), 1))
    for repo in resp.json():
        print(f"{repo['full_name']}\t⭐{repo['stargazers_count']}")
    url = resp.links.get("next", {}).get("url")
```

✅ token 环境变量 ✅ timeout ✅ retry + backoff ✅ rate limit ✅ 分页

### 题目 11：日志轮转与压缩

```bash
#!/usr/bin/env bash
set -euo pipefail
LOG_DIR="${1:?Usage: $0 <log_dir> [retention_days] [max_size_mb]}"
RETENTION="${2:-30}" ; MAX_SIZE="${3:-100}"
find "$LOG_DIR" -name '*.log' -size +"${MAX_SIZE}M" -print0 | xargs -0 -r gzip -v
find "$LOG_DIR" -name '*.gz' -mtime +"$RETENTION" -print0 | xargs -0 -r rm -fv
find "$LOG_DIR" -mindepth 1 -type d -empty -delete 2>/dev/null || true
```

---

<a id="s06"></a>

## 06 · 并发控制

| 工具 | 语言 | 特点 | 适合场景 |
|------|------|------|---------|
| `xargs -P` | Bash | 内置、管道友好 | 简单命令并发 |
| GNU `parallel` | Bash | 进度条、重试、日志 | 复杂批量任务 |
| `wait` + `&` | Bash | 原生后台 job | 少量并发（< 10） |
| `asyncio` | Python | 异步 I/O、协程 | 大量 HTTP / 网络请求 |
| `multiprocessing` | Python | 多进程 | CPU 密集型计算 |

### xargs -P 并发

```bash
# 并发检查多台主机证书（最多 10 并发）
check_cert() {
  local host="$1"
  days=$(echo | openssl s_client -servername "$host" -connect "$host:443" 2>/dev/null \
    | openssl x509 -noout -enddate 2>/dev/null | cut -d= -f2)
  [[ -n "$days" ]] && echo "$host: $(( ($(date -d "$days" +%s) - $(date +%s)) / 86400 )) days" \
    || echo "$host: FAILED"
}
export -f check_cert
cat hosts.txt | xargs -P 10 -I {} bash -c 'check_cert "$@"' _ {}
```

### flock 锁防止 cron 重复执行

```bash
exec 200>/var/lock/my-job.lock
flock -n 200 || { echo "Already running"; exit 0; }
# ... 主逻辑（锁在脚本退出时自动释放）
```

🔑 flock 基于文件描述符，进程崩溃时 fd 自动关闭，**不会死锁**。

### GNU parallel

```bash
parallel -j 10 --retries 2 --progress 'ssh {} "uptime && df -h /"' :::: hosts.txt
cat urls.txt | parallel -j 20 --timeout 5 'curl -so /dev/null -w "%{http_code} %{url}\n" {}'
```

### Python asyncio 并发 HTTP 检查

```python
#!/usr/bin/env python3
import asyncio, sys, aiohttp

CONCURRENCY, TIMEOUT = 20, 5

async def check(session, sem, url):
    async with sem:
        try:
            async with session.get(url, timeout=aiohttp.ClientTimeout(total=TIMEOUT)) as r:
                print(f"{'✅' if r.status < 400 else '❌'} {r.status} {url}")
        except Exception as e:
            print(f"💀 FAIL {url} — {e}")

async def main(urls):
    sem = asyncio.Semaphore(CONCURRENCY)
    async with aiohttp.ClientSession() as s:
        await asyncio.gather(*[check(s, sem, u) for u in urls])

if __name__ == "__main__":
    asyncio.run(main([l.strip() for l in open(sys.argv[1]) if l.strip()]))
```

⚠️ 不加 Semaphore 会一次性打开所有连接 → 打爆目标或触发 rate limit。

---

<a id="s07"></a>

## 07 · 信号处理与优雅退出

| 信号 | 编号 | 默认行为 | 常见触发 | 可 trap |
|------|------|---------|---------|--------|
| SIGTERM | 15 | 终止 | `kill`、K8s Pod 停止 | ✅ |
| SIGINT | 2 | 终止 | Ctrl+C | ✅ |
| SIGHUP | 1 | 终止 | 终端关闭 | ✅ |
| SIGKILL | 9 | 立即终止 | `kill -9` | ❌ |
| EXIT | - | - | 脚本退出（Bash 伪信号） | ✅ |

```mermaid
flowchart LR
    A["进程运行中"] -->|"SIGTERM/SIGINT"| B["trap 捕获"]
    B --> C["cleanup()"]
    C --> D["删临时文件/PID/锁"] --> G["exit"]
    C --> E["关闭连接/通知"] --> G
    style A fill:#3498db,stroke:#2980b9,color:#fff
    style B fill:#f39c12,stroke:#e67e22,color:#fff
    style C fill:#e74c3c,stroke:#c0392b,color:#fff
    style D fill:#2ecc71,stroke:#27ae60,color:#fff
    style E fill:#2ecc71,stroke:#27ae60,color:#fff
    style G fill:#9b59b6,stroke:#8e44ad,color:#fff
```

### trap + cleanup 完整模式

```bash
#!/usr/bin/env bash
set -euo pipefail
TMPDIR="" ; PID_FILE="/var/run/my-daemon.pid"

cleanup() {
  local rc=$?
  echo "[cleanup] exit_code=$rc"
  [[ -n "$TMPDIR" && -d "$TMPDIR" ]] && rm -rf "$TMPDIR"
  [[ -f "$PID_FILE" ]] && rm -f "$PID_FILE"
  exit "$rc"
}
trap cleanup EXIT SIGTERM SIGINT

echo $$ > "$PID_FILE"
TMPDIR=$(mktemp -d)
echo "Running (PID=$$) in $TMPDIR"
sleep 300   # 模拟长时间任务
```

### 容器信号转发 — exec 替代 fork

```dockerfile
# ❌ shell form：shell 作为 PID 1，不转发 SIGTERM
CMD /app/start.sh
# ✅ exec form：应用直接成为 PID 1
CMD ["/app/start.sh"]
```

```bash
#!/usr/bin/env bash
export APP_CONFIG="/etc/app/config.yaml"
exec /usr/bin/my-app --config "$APP_CONFIG"   # ✅ 替换当前进程
```

🔑 容器里 PID 1 收 SIGTERM。shell 不转发 → 应用被 SIGKILL 强杀 → 无 graceful shutdown。解决：`exec` / `tini` / `dumb-init`。

---

<a id="s08"></a>

## 08 · Python 最佳实践与脚本测试

### argparse + logging + requests 模板

```python
#!/usr/bin/env python3
import argparse, logging, sys
from pathlib import Path
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

logging.basicConfig(level=logging.INFO, format="%(asctime)s [%(levelname)s] %(message)s")
log = logging.getLogger(__name__)

def parse_args():
    p = argparse.ArgumentParser(description="批量健康检查")
    p.add_argument("urls_file", help="URL 列表文件")
    p.add_argument("-t", "--timeout", type=int, default=5)
    p.add_argument("-r", "--retries", type=int, default=3)
    p.add_argument("--dry-run", action="store_true")
    return p.parse_args()

def make_session(retries=3):
    s = requests.Session()
    s.mount("https://", HTTPAdapter(max_retries=Retry(
        total=retries, backoff_factor=0.5, status_forcelist=[429,500,502,503])))
    return s

def main():
    args = parse_args()
    urls = [l.strip() for l in Path(args.urls_file).read_text().splitlines() if l.strip()]
    if args.dry_run:
        for u in urls: log.info("[DRY-RUN] %s", u)
        return
    session, ok, fail = make_session(args.retries), 0, 0
    for url in urls:
        try:
            r = session.get(url, timeout=args.timeout); r.raise_for_status()
            ok += 1; log.info("✅ %s → %d", url, r.status_code)
        except requests.RequestException as e:
            fail += 1; log.error("❌ %s → %s", url, e)
    log.info("Summary: %d OK, %d FAIL", ok, fail)
    sys.exit(1 if fail else 0)

if __name__ == "__main__":
    main()
```

### subprocess 安全调用

```python
import subprocess, shlex
# ✅ 列表参数 → 无 shell injection
subprocess.run(["kubectl", "get", "pods", "-n", ns, "-o", "json"],
               capture_output=True, text=True, timeout=30, check=True)
# ❌ shell=True + 拼接 → ns 可含 ; rm -rf /
subprocess.run(f"kubectl get pods -n {ns}", shell=True)
# ✅ 必须 shell 时用 shlex.quote
subprocess.run(f"kubectl get pods -n {shlex.quote(ns)} | grep Error", shell=True, text=True)
```

### bats-core（Bash 测试）

```bash
#!/usr/bin/env bats
@test "exit 0 when all disks below threshold" {
  function df() { echo -e "Filesystem\tSize\tUsed\tAvail\tUse%\tMounted\n/dev/sda1\t100G\t50G\t50G\t50%\t/"; }
  export -f df
  run bash scripts/disk_check.sh 85
  [ "$status" -eq 0 ]
}
@test "exit 1 when disk exceeds threshold" {
  function df() { echo -e "Filesystem\tSize\tUsed\tAvail\tUse%\tMounted\n/dev/sda1\t100G\t90G\t10G\t90%\t/"; }
  export -f df
  run bash scripts/disk_check.sh 85
  [ "$status" -eq 1 ]
  [[ "$output" =~ "⚠️" ]]
}
```

### pytest + mock subprocess

```python
import json, subprocess
from unittest.mock import patch
import pytest
from scripts.pod_scanner import find_abnormal_pods

MOCK_PODS = {"items": [
    {"metadata": {"namespace": "default", "name": "ok-pod"},
     "status": {"phase": "Running", "containerStatuses": [{"state": {"running": {}}, "restartCount": 0}]}},
    {"metadata": {"namespace": "prod", "name": "crash-pod"},
     "status": {"phase": "Running", "containerStatuses": [
         {"state": {"waiting": {"reason": "CrashLoopBackOff"}}, "restartCount": 15}]}},
]}

@patch("scripts.pod_scanner.subprocess.check_output")
def test_find_abnormal(mock_kubectl):
    mock_kubectl.return_value = json.dumps(MOCK_PODS).encode()
    result = find_abnormal_pods()
    assert len(result) == 1 and "CrashLoopBackOff" in result[0]["reasons"]

@patch("scripts.pod_scanner.subprocess.check_output")
def test_kubectl_timeout(mock_kubectl):
    mock_kubectl.side_effect = subprocess.TimeoutExpired(cmd="kubectl", timeout=30)
    with pytest.raises(subprocess.TimeoutExpired): find_abnormal_pods()
```

### ShellCheck + CI 集成

```bash
find scripts/ -name '*.sh' -print0 | xargs -0 shellcheck -x --severity=warning
```

| ShellCheck 规则 | 问题 | 修复 |
|----------------|------|------|
| SC2086 | 变量未加引号 | `"$var"` |
| SC2155 | local + 赋值同行 | `local var; var=$(...)` |
| SC2164 | cd 可能失败 | `cd /path \|\| exit 1` |

CI 集成：GitHub Actions 中依次跑 ShellCheck → bats → pytest，PR merge 前必须全绿。

### 通用注意事项与常见陷阱

| 点 | ❌ 陷阱 | ✅ 最佳实践 |
|----|---------|------------|
| timeout | curl 无 timeout → 永远挂着 | `curl --max-time 10` / `timeout 30 cmd` |
| retry | 无限快速重试 → 打爆对端 | 指数退避 + 最大重试次数 |
| exit code | 永远 exit 0 → 静默失败 | 失败 exit 1，CI 能感知 |
| dry-run | 直接删除 → 误操作 | `--dry-run` 先打印再执行 |
| logging | print 到 stdout → 混入数据 | 日志写 stderr 或文件 |
| secret | token 硬编码 → 泄露 | `os.environ["TOKEN"]` |
| quoting | `$var` 不引号 → word split | 永远 `"$var"` |
| 幂等性 | `>>` 追加 → 重复配置 | grep 检查 / tmpfile + mv 原子替换 |

```bash
# ❌ 不幂等
echo "export PATH=/opt/bin:$PATH" >> ~/.bashrc
# ✅ 幂等
grep -qF '/opt/bin' ~/.bashrc || echo "export PATH=/opt/bin:\$PATH" >> ~/.bashrc
# ✅ 原子写入
tmpfile=$(mktemp); generate_config > "$tmpfile"; mv "$tmpfile" /etc/app/config.yaml
```

---

<a id="s09"></a>

## 09 · 知识地图

```text
DevOps 脚本自动化
├── Bash 基础 Linux网络与系统排障
│   ├── set -euo pipefail / IFS / readonly
│   ├── awk / sed / grep / jq 文本处理
│   └── trap / cleanup / PID 管理
├── 日志分析
│   ├── Nginx Top-N（awk + sort）/ 5xx 统计
│   ├── Jenkins 失败 stage（正则 + 上下文）
│   └── 日志轮转与压缩（find + gzip）
├── K8s 运维 Kubernetes生产排障Runbook
│   ├── 异常 Pod 扫描（kubectl + jq / Python）
│   ├── 滚动重启 + 等待 Ready
│   └── 清理 Completed / Evicted Pod
├── 监控告警
│   ├── 证书过期检查（openssl + SNI）
│   ├── 磁盘 + inode（df -P / df -i）
│   └── 健康检查自动重启（curl + cooldown）
├── API 自动化 CICD
│   └── GitHub API（retry + rate limit + 分页）
├── 并发控制
│   ├── xargs -P / GNU parallel / wait + &
│   ├── Python asyncio + Semaphore
│   └── flock 锁防重复
├── 信号处理
│   ├── trap SIGTERM/SIGINT/EXIT + cleanup
│   └── 容器 exec / tini 信号转发 Kubernetes生产排障Runbook
├── Python 最佳实践
│   ├── argparse + logging（替代 print）
│   ├── requests + retry / subprocess 安全调用
│   └── 配置管理（yaml / env 优先级）
├── 脚本测试 CICD
│   ├── bats-core / pytest + mock / ShellCheck
│   └── CI 集成（GitHub Actions）
└── 方法论 IncidentResponse与RCA Ansible自动化运维
    ├── Bash vs Python 选型（100 行阈值）
    ├── 幂等性（grep-before-append / apply / ignore-not-found）
    └── dry-run / exit code / timeout / retry / 断点续跑
```

---

[← 上一篇 · 混沌工程与故障注入](../可观测性/混沌工程与故障注入.md) · [本单元目录](../../CATALOG.md#unit-12) · [下一篇 · AWS 网络、身份管理与 EKS →](AWS核心服务与EKS基础.md)
