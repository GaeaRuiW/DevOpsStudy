# DevSecOps 与软件供应链安全

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [10 持续集成与交付](../../CATALOG.md#unit-10) · 第 02 课

> **学习目标**　从源码到部署，在哪些环节验证制品来源和完整性？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 安全左移 Shift-Left —— 越早发现越便宜修](#s01)
- [02 · 代码层安全 —— SAST 静态分析](#s02)
- [03 · 依赖层安全 —— SCA 软件成分分析](#s03)
- [04 · 镜像层安全 —— 容器扫描三阶段](#s04)
- [05 · 镜像签名 —— 防篡改的最后保障](#s05)
- [06 · 准入控制 —— 最后一道防线](#s06)
- [07 · 分支保护与代码审计](#s07)
- [08 · 完整 DevSecOps 流水线全景](#s08)
- [09 · 知识地图](#s09)

</details>

> **思考题**　什么是安全左移？SAST 和 SCA 各扫什么？SBOM 是什么、为什么重要？镜像扫描在流水线哪个阶段做？Cosign 签名和 Keyless 签名有什么区别？OPA Gatekeeper 和 Kyverno 怎么选？如何构建一条完整的 DevSecOps 流水线？
>
> **深度延伸**：准入控制 Webhook 底层机制详见 [Kube-APIServer 与 etcd](../kubernetes/Kube-APIServer%20与%20etcd.md)；镜像构建与分层原理详见 [Docker 镜像与容器生命周期](../容器/Docker%20镜像与容器生命周期.md)；GitOps 交付体系详见 [GitOps与ArgoCD深度](GitOps与ArgoCD深度.md)。

---

<a id="s01"></a>

## 01 · 安全左移 Shift-Left —— 越早发现越便宜修

### 传统模式 vs 左移模式

传统安全审计发生在上线之后：开发 → 测试 → 上线 → 安全团队审计 → 发现漏洞 → 回退修复。此时代码已经上线甚至面向用户，修复成本是开发阶段的 **100 倍**（IBM Systems Sciences Institute 数据）。

> **一句话**：安全左移 = 把安全检查从"上线后补救"前移到"写代码时就拦截"，越早发现越便宜修。

```mermaid
graph LR
    subgraph Traditional ["传统模式（发现太晚）"]
        direction LR
        T1["编码"] --> T2["测试"] --> T3["上线"] --> T4["安全审计<br/>❌ 发现漏洞"]
        T4 --> T5["回退修复<br/>成本 100x"]
    end

    subgraph ShiftLeft ["左移模式（尽早拦截）"]
        direction LR
        S1["编码<br/>SAST 扫描"] --> S2["构建<br/>SCA + 镜像扫描"] --> S3["准入<br/>签名验证 + 策略"] --> S4["运行时<br/>定时巡检"]
    end

    style T4 fill:#fadbd8,stroke:#e74c3c
    style T5 fill:#fadbd8,stroke:#e74c3c
    style S1 fill:#d5f5e3,stroke:#27ae60
    style S2 fill:#d5f5e3,stroke:#27ae60
    style S3 fill:#d5f5e3,stroke:#27ae60
```

### 修复成本与阶段关系

| 发现阶段 | 修复成本（相对值） | 原因 |
|---------|-----------------|------|
| **编码阶段（IDE / PR）** | **1x** | 改一行代码，PR 里直接修 |
| **CI 构建阶段** | **5x** | 需要重新提交、重新构建 |
| **测试阶段** | **10x** | 需要重新测试、可能影响排期 |
| **上线后** | **30x** | 紧急回退、通知用户、可能有数据泄露 |
| **被攻击后** | **100x+** | 法律合规、品牌损失、用户信任崩塌 |

> **WHY**：安全左移的本质是**反馈循环缩短**——开发者在 IDE 里写完代码 30 秒就看到漏洞告警，比上线一个月后安全团队发邮件通知，反馈效率差 1000 倍。这和 [DAG流水线与质量门禁](DAG流水线与质量门禁.md) 中"质量门禁越早拦截越好"是同一个道理。

---

<a id="s02"></a>

## 02 · 代码层安全 —— SAST 静态分析

> **一句话**：SAST = 不运行代码就能发现漏洞，像代码的 X 光机。

### SonarQube 深度

SonarQube 是最主流的 SAST 平台，核心概念：

| 概念 | 说明 |
|------|------|
| **Bug** | 代码错误（空指针、数组越界），会导致运行时崩溃 |
| **Vulnerability** | 安全漏洞（SQL 注入、XSS、硬编码密码） |
| **Code Smell** | 坏味道（过长函数、重复代码），不会崩但增加维护成本 |
| **Technical Debt** | 技术债，用时间量化——"修掉所有 Code Smell 需要 40 小时" |
| **Quality Gate** | 质量门禁——不达标的代码**禁止合并** |

**GitHub Actions 集成 SonarQube + Quality Gate**：

```yaml
# .github/workflows/sonar.yml
name: SonarQube Analysis
on:
  pull_request:
    branches: [main]

jobs:
  sonarqube:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0          # 全量 clone，SonarQube 需要 blame 信息

      - name: SonarQube Scan
        uses: SonarSource/sonarqube-scan-action@v2
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}

      - name: Quality Gate Check
        uses: SonarSource/sonarqube-quality-gate-action@v1
        timeout-minutes: 5
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        # Quality Gate 不通过 → 此 step 失败 → PR 无法合并
```

### Semgrep —— 比 regex 更强的 AST 匹配

Semgrep 用 YAML DSL 编写规则，基于 **AST（抽象语法树）** 匹配而非正则，能理解代码结构：

```yaml
# .semgrep/rules/no-hardcoded-secrets.yml
rules:
  - id: hardcoded-password
    patterns:
      - pattern: password = "..."      # AST 匹配：任意字符串赋值给 password
    message: "禁止硬编码密码，请使用环境变量或 Vault"
    severity: ERROR
    languages: [python, javascript, go]
```

| 工具 | 匹配方式 | 优势 | 劣势 |
|------|---------|------|------|
| **SonarQube** | 内置规则 + 插件 | 生态完整、Dashboard 可视化、技术债追踪 | 规则自定义门槛高 |
| **Semgrep** | YAML DSL + AST | 自定义规则极简、CI 友好、开源免费 | 无 Dashboard，需配合其他工具 |

---

<a id="s03"></a>

## 03 · 依赖层安全 —— SCA 软件成分分析

> **一句话**：你的代码可能只占 10%，另外 90% 是开源依赖——攻击者瞄准的正是这 90%。

### 为什么依赖是最大攻击面

| 事件 | 影响 | 根因 |
|------|------|------|
| **Log4Shell（2021）** | 全球数百万 Java 服务受影响 | Log4j 依赖中的 JNDI 注入漏洞 |
| **left-pad（2016）** | npm 生态半数项目构建失败 | 11 行代码的包被作者删除 |
| **event-stream（2018）** | 比特币钱包被盗 | 恶意开发者获得维护权后植入后门 |

### SBOM —— 软件物料清单

**SBOM（Software Bill of Materials）** = 软件的"配料表"，记录每个服务用了哪些依赖、什么版本。

> **WHY**：Log4Shell 爆发时，没有 SBOM 的团队花了数周排查"我们哪些服务用了 Log4j"。有 SBOM 的团队**秒级查询**——这就是 SBOM 的价值。

### Syft 生成 SBOM + Grype 扫描

```bash
# 1. 用 Syft 生成 SBOM（CycloneDX 格式）
syft packages myapp:v1.2.3 -o cyclonedx-json > sbom.json

# 2. 用 Syft 生成 SBOM（SPDX 格式，适用于合规审计）
syft packages myapp:v1.2.3 -o spdx-json > sbom-spdx.json

# 3. 用 Grype 基于 SBOM 扫描已知漏洞
grype sbom:sbom.json --fail-on critical
# 发现 CRITICAL 漏洞 → 退出码非 0 → CI 阻断

# 4. 也可以直接扫描镜像（Grype 内部自动生成 SBOM）
grype myapp:v1.2.3 --fail-on high
```

| 工具 | 作用 | 输出格式 |
|------|------|---------|
| **Syft** | 生成 SBOM | CycloneDX / SPDX JSON |
| **Grype** | 基于 SBOM 扫描 CVE | 漏洞报告（severity 分级） |
| **Dependabot** | 自动提 PR 升级有漏洞的依赖 | GitHub PR |
| **Renovate** | 同上，支持更多平台和策略 | PR（支持 GitLab/Bitbucket） |

---

<a id="s04"></a>

## 04 · 镜像层安全 —— 容器扫描三阶段

> **一句话**：镜像扫描不是做一次就够——构建时、准入时、运行时三道关卡缺一不可。

### Trivy 三阶段扫描策略

```mermaid
graph LR
    subgraph Phase1 ["阶段一：构建时扫描"]
        BUILD["CI 构建镜像"] --> SCAN1["Trivy 扫描<br/>CRITICAL/HIGH → 阻断 CI"]
    end

    subgraph Phase2 ["阶段二：准入时扫描"]
        PUSH["镜像推送 Registry"] --> ADMIT["Admission Webhook<br/>验证签名 + CVE 结果"]
    end

    subgraph Phase3 ["阶段三：运行时巡检"]
        CRON["CronJob 定时扫描<br/>已部署镜像"] --> ALERT["新 CVE 披露 → 告警"]
    end

    Phase1 --> Phase2 --> Phase3

    style SCAN1 fill:#d5f5e3,stroke:#27ae60
    style ADMIT fill:#d6eaf8,stroke:#2980b9
    style ALERT fill:#f9e79f,stroke:#f39c12
```

**WHY 需要三阶段？**
- **构建时**：拦截已知漏洞，不让带病镜像进入 Registry
- **准入时**：防止有人绕过 CI 直接推镜像部署（供应链攻击）
- **运行时**：漏洞是动态的——今天安全的镜像，明天可能因为新 CVE 披露而变得危险

### Trivy 集成 CI 完整示例

```yaml
# .github/workflows/trivy.yml
name: Container Security Scan
on:
  push:
    branches: [main]

jobs:
  trivy-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build Image
        run: docker build -t myapp:${{ github.sha }} .

      - name: Trivy Vulnerability Scan
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: myapp:${{ github.sha }}
          format: table
          exit-code: 1                      # 发现漏洞 → 退出码 1 → CI 失败
          severity: CRITICAL,HIGH           # 只阻断 CRITICAL 和 HIGH
          ignore-unfixed: true              # 忽略尚无修复版本的漏洞

      - name: Trivy SBOM Generation
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: myapp:${{ github.sha }}
          format: cyclonedx
          output: sbom.json

      - name: Upload SBOM
        uses: actions/upload-artifact@v4
        with:
          name: sbom
          path: sbom.json
```

---

<a id="s05"></a>

## 05 · 镜像签名 —— 防篡改的最后保障

> **一句话**：签名 = 证明"这个镜像确实是我的 CI 构建的，没被任何人动过手脚"。

### 为什么需要签名

供应链攻击的典型手法：攻击者入侵 Registry，将恶意镜像替换为同名 tag。没有签名验证的集群会直接拉取并运行恶意镜像——**tag 是可变的（mutable），digest 和签名才是不可篡改的**。

### Cosign 签名 + 验证

```bash
# === 传统密钥对签名 ===
cosign generate-key-pair                                    # 生成密钥对
cosign sign --key cosign.key myregistry.com/myapp:v1.2.3   # CI 构建后签名
cosign verify --key cosign.pub myregistry.com/myapp:v1.2.3 # 部署前验证

# === Keyless 签名（推荐，无需管理密钥）===
# 签名（通过 OIDC 身份验证，Fulcio 签发短期证书 → Rekor 记录签名）
cosign sign myregistry.com/myapp:v1.2.3

# 验证（指定可信身份 + OIDC 签发方）
cosign verify myregistry.com/myapp:v1.2.3 \
  --certificate-identity=https://github.com/myorg/myrepo/.github/workflows/build.yml@refs/heads/main \
  --certificate-oidc-issuer=https://token.actions.githubusercontent.com
```

### Keyless 签名链路

```mermaid
sequenceDiagram
    participant CI as GitHub Actions
    participant FUL as Fulcio（CA 签发短期证书）
    participant REK as Rekor（透明日志）
    participant REG as Container Registry
    participant K8S as K8s Admission

    CI ->> FUL: 1. 携带 OIDC Token 请求证书
    FUL ->> FUL: 验证身份（GitHub 工作流）
    FUL -->> CI: 2. 签发 10 分钟短期证书
    CI ->> REG: 3. 用短期证书签名镜像
    CI ->> REK: 4. 签名记录写入透明日志（不可篡改）
    Note over REK: 任何人可审计签名历史

    K8S ->> REG: 5. 部署时拉取镜像 + 签名
    K8S ->> REK: 6. 验证签名 + 查询透明日志
    K8S ->> K8S: 7. 验证通过 → 允许部署 ✅
```

> **WHY Keyless？** 传统密钥对有密钥泄露风险、需要轮换机制。Keyless 签名基于 OIDC 身份（GitHub Actions 的 JWT），Fulcio 只签发 10 分钟有效期的短期证书，签名事件记录在 Rekor 透明日志中不可篡改。**没有长期密钥 = 没有密钥泄露风险**。这是 Sigstore 项目的核心创新。

---

<a id="s06"></a>

## 06 · 准入控制 —— 最后一道防线

> **一句话**：准入控制 = K8s 集群的安检门——不合规的 Pod 压根创建不出来。

Admission Webhook 原理回顾（详见 [Kube-APIServer 与 etcd](../kubernetes/Kube-APIServer%20与%20etcd.md)）：所有写请求经过 AuthN/AuthZ 后，还要过 **MutatingWebhook**（修改请求）和 **ValidatingWebhook**（拒绝不合规请求）。

### OPA Gatekeeper

**Gatekeeper** = OPA（Open Policy Agent）的 K8s 原生集成。使用 **Rego 语言** 编写策略：

```yaml
# ConstraintTemplate：定义策略模板（Rego 语言）
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: k8sdisallowedtags
spec:
  crd:
    spec:
      names:
        kind: K8sDisallowedTags
      validation:
        openAPIV3Schema:
          type: object
          properties:
            tags:
              type: array
              items:
                type: string
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8sdisallowedtags
        violation[{"msg": msg}] {
          container := input.review.object.spec.containers[_]
          tag := split(container.image, ":")[1]
          tag == input.parameters.tags[_]
          msg := sprintf("镜像 %v 使用了禁止的 tag: %v", [container.image, tag])
        }

---
# Constraint：应用策略（禁止 latest tag）
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sDisallowedTags
metadata:
  name: no-latest-tag
spec:
  match:
    kinds:
      - apiGroups: [""]
        kinds: ["Pod"]
  parameters:
    tags: ["latest"]
```

### Kyverno —— YAML 原生策略

Kyverno 不需要学 Rego，直接用 YAML 写策略，学习曲线更平：

```yaml
# Kyverno ClusterPolicy：禁止 privileged 容器
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: disallow-privileged
spec:
  validationFailureAction: Enforce    # Enforce = 直接拒绝; Audit = 只记录
  rules:
    - name: deny-privileged
      match:
        any:
          - resources:
              kinds: ["Pod"]
      validate:
        message: "禁止运行 privileged 容器"
        pattern:
          spec:
            containers:
              - securityContext:
                  privileged: "!true"

---
# Kyverno ClusterPolicy：要求镜像必须签名
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-image-signature
spec:
  validationFailureAction: Enforce
  rules:
    - name: verify-cosign-signature
      match:
        any:
          - resources:
              kinds: ["Pod"]
      verifyImages:
        - imageReferences: ["myregistry.com/*"]
          attestors:
            - entries:
                - keyless:
                    issuer: "https://token.actions.githubusercontent.com"
                    subject: "https://github.com/myorg/*"
```

### OPA Gatekeeper vs Kyverno 选型

| 维度 | OPA Gatekeeper | Kyverno |
|------|---------------|---------|
| **策略语言** | Rego（需学习新语言） | **YAML 原生**（K8s 用户零学习成本） |
| **功能** | 纯验证（Validate） | 验证 + 变更 + 生成 + **镜像签名验证** |
| **社区** | CNCF 毕业项目，通用性强 | CNCF 孵化项目，K8s 原生 |
| **调试** | 较难（Rego Playground） | 简单（YAML 直接看） |
| **适用场景** | 需要跨平台策略（不只 K8s） | K8s 专用，快速落地 |
| **镜像验证** | 需额外集成 | **内置 `verifyImages`** |

> **选型建议**：纯 K8s 环境 + 快速落地 → **Kyverno**；需要跨平台（K8s + Terraform + API Gateway）统一策略引擎 → **OPA Gatekeeper**。

---

<a id="s07"></a>

## 07 · 分支保护与代码审计

> **一句话**：代码安全的第一道门不是工具，是人——Code Review 是最有效的安全防线。

### PR 必须过 CI + Code Review

```yaml
# GitHub Branch Protection Rules（通过 UI 或 API 配置）
# main 分支保护规则：
- require_pull_request_reviews:
    required_approving_review_count: 2     # 至少 2 人 Approve
    dismiss_stale_reviews: true            # 新 push 后旧 Approve 失效
    require_code_owner_reviews: true       # CODEOWNERS 中的人必须 Review
- require_status_checks:
    strict: true                           # 必须与 main 同步
    contexts:
      - "SonarQube Analysis"               # SAST 必须通过
      - "Container Security Scan"          # 镜像扫描必须通过
      - "Unit Tests"                       # 单元测试必须通过
- require_signed_commits: true             # 必须 GPG/SSH 签名 commit
```

### CODEOWNERS 文件

```bash
# .github/CODEOWNERS
# 安全相关文件变更必须由安全团队 Review
/Dockerfile              @security-team
/deploy/                 @devops-team @security-team
*.yaml                   @devops-team
/src/auth/               @security-team
/src/crypto/             @security-team

# 基础设施即代码
/terraform/              @infra-team @security-team
/.github/workflows/      @devops-team
```

---

<a id="s08"></a>

## 08 · 完整 DevSecOps 流水线全景

```mermaid
graph TB
    subgraph Code ["代码阶段"]
        COMMIT["git commit<br/>（GPG 签名）"] --> PR["Pull Request"]
        PR --> SAST["SAST 扫描<br/>SonarQube / Semgrep"]
        PR --> REVIEW["Code Review<br/>CODEOWNERS 审批"]
    end

    subgraph Build ["构建阶段"]
        SAST --> SCA["SCA 依赖扫描<br/>Grype + SBOM"]
        REVIEW --> SCA
        SCA --> IMAGE["构建镜像<br/>docker build"]
        IMAGE --> TRIVY["镜像扫描<br/>Trivy (CRITICAL → 阻断)"]
    end

    subgraph Sign ["签名阶段"]
        TRIVY --> COSIGN["镜像签名<br/>Cosign Keyless"]
        COSIGN --> PUSH["推送 Registry<br/>+ SBOM 附件"]
    end

    subgraph Deploy ["部署阶段"]
        PUSH --> ARGO["ArgoCD Sync"]
        ARGO --> ADMIT["准入控制<br/>Kyverno / Gatekeeper<br/>验证签名 + CVE + 策略"]
        ADMIT --> K8S["K8s 集群<br/>部署成功 ✅"]
    end

    subgraph Runtime ["运行时"]
        K8S --> CRON["定时巡检<br/>Trivy CronJob"]
        CRON --> ALERT["新 CVE → 告警<br/>通知 + 自动 PR"]
    end

    style SAST fill:#d5f5e3,stroke:#27ae60
    style SCA fill:#d5f5e3,stroke:#27ae60
    style TRIVY fill:#d5f5e3,stroke:#27ae60
    style COSIGN fill:#d6eaf8,stroke:#2980b9
    style ADMIT fill:#f9e79f,stroke:#f39c12
```

| 阶段 | 工具 | 检查项 | 不通过后果 |
|------|------|-------|-----------|
| **代码** | SonarQube / Semgrep | Bug、漏洞、代码坏味道、覆盖率 | PR 无法合并 |
| **依赖** | Grype / Dependabot | 已知 CVE、许可证合规 | CI 阻断 |
| **镜像** | Trivy | 系统包 CVE、应用依赖 CVE | CI 阻断 |
| **签名** | Cosign | 镜像完整性、来源可追溯 | 未签名不可部署 |
| **准入** | Kyverno / Gatekeeper | 禁止 latest、禁止 privileged、必须签名 | Pod 创建被拒绝 |
| **运行时** | Trivy CronJob | 新披露的 CVE | 告警 + 自动升级 PR |

> **WHY 需要这么多层？** 纵深防御（Defense in Depth）——任何单点都可能被绕过。CI 被跳过？准入控制拦住。签名被伪造？透明日志可审计。SAST 漏报？运行时巡检兜底。**安全不是一把锁，是一套免疫系统**。这与 [安全与可观测性](../kubernetes/安全与可观测性.md) 中 RBAC + NetworkPolicy + PDB 的纵深防御理念一脉相承。

---

<a id="s09"></a>

## 09 · 知识地图

| 本文主题 | 关联笔记 | 连接点 |
|---------|---------|--------|
| Admission Webhook 原理 | [Kube-APIServer 与 etcd](../kubernetes/Kube-APIServer%20与%20etcd.md) | 准入控制是 APIServer 请求链路的一环 |
| 镜像构建与分层 | [Docker 镜像与容器生命周期](../容器/Docker%20镜像与容器生命周期.md) | base image 扫描需要理解镜像分层 |
| CI/CD 流水线结构 | [DAG流水线与质量门禁](DAG流水线与质量门禁.md) | DevSecOps 各阶段门禁是 DAG 流水线的安全节点 |
| GitOps 交付 | [GitOps与ArgoCD深度](GitOps与ArgoCD深度.md) | ArgoCD 部署时触发准入控制链 |
| 渐进式交付 | [渐进式交付](渐进式交付.md) | 金丝雀发布前应完成安全门禁 |
| RBAC 与 NetworkPolicy | [安全与可观测性](../kubernetes/安全与可观测性.md) | 准入控制 + RBAC + NetworkPolicy 构成纵深防御 |
| Operator 与 CRD | [Operator与CRD](../kubernetes/Operator与CRD.md) | Gatekeeper/Kyverno 本身是 Operator 模式 |
| Helm Chart 安全 | [扩展模式与配置管理](../kubernetes/扩展模式与配置管理.md) | Helm Chart 发布前应做安全扫描 |
| 镜像发布策略 | [发布策略与资源管理](../kubernetes/发布策略与资源管理.md) | 滚动更新的镜像必须经过签名验证 |

---

[← 上一篇 · DAG 流水线与质量门禁](DAG流水线与质量门禁.md) · [本单元目录](../../CATALOG.md#unit-10) · [下一篇 · GitOps 与 Argo CD 同步 →](GitOps与ArgoCD深度.md)
