# Terraform 状态与多环境管理

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [12 云基础设施与自动化](../../CATALOG.md#unit-12) · 第 03 课

> **学习目标**　如何识别配置漂移并避免多人并发修改同一状态？

<details>
<summary>本篇目录 · 11 节</summary>

- [01 · 全景图](#s01)
- [02 · IaC 本质与 Terraform 工作流](#s02)
- [03 · State 管理与远程后端](#s03)
- [04 · Module 设计与多环境管理](#s04)
- [05 · Drift 检测与修复](#s05)
- [06 · State 迁移与灾难恢复](#s06)
- [07 · 跨账户与跨区域架构](#s07)
- [08 · Secret 安全与测试质量体系](#s08)
- [09 · Infracost 成本估算与大规模运维](#s09)
- [10 · Terraform 与 Helm/Kustomize/Ansible 的边界](#s10)
- [11 · 知识地图](#s11)

</details>

> **延伸阅读**　[Ansible自动化运维](Ansible自动化运维.md) · [AWS核心服务与EKS基础](AWS核心服务与EKS基础.md) · [安全治理与合规](../CICD/安全治理与合规.md) · [成本优化与资源管理](成本优化与资源管理.md) · [CICD](../CICD/DAG流水线与质量门禁.md)

---

<a id="s01"></a>

## 01 · 全景图

```mermaid
graph LR
    subgraph DEV ["开发阶段"]
        CODE["📝 HCL 代码<br/>modules + envs"]
        PR["Pull Request<br/>fmt / validate / plan"]
    end

    subgraph REVIEW ["审批阶段"]
        PLANOUT["Plan 输出<br/>PR Comment"]
        COST["💰 Infracost<br/>成本估算"]
        POLICY["🛡️ OPA / Checkov<br/>策略检查"]
    end

    subgraph APPLY ["执行阶段"]
        MERGE["Merge to main"]
        APPLY_CMD["terraform apply<br/>受控执行"]
    end

    subgraph STATE ["状态管理"]
        S3["S3 Remote State<br/>加密 + 版本化"]
        LOCK["DynamoDB Lock<br/>防并发"]
        DRIFT["Drift Detection<br/>定时 plan"]
    end

    CODE --> PR --> PLANOUT
    PR --> COST
    PR --> POLICY
    PLANOUT --> MERGE --> APPLY_CMD
    APPLY_CMD --> S3
    APPLY_CMD --> LOCK
    S3 --> DRIFT

    style CODE fill:#3498db,stroke:#2980b9,color:#fff
    style POLICY fill:#9b59b6,stroke:#8e44ad,color:#fff
    style COST fill:#f39c12,stroke:#e67e22,color:#fff
    style APPLY_CMD fill:#2ecc71,stroke:#27ae60,color:#fff
    style DRIFT fill:#e74c3c,stroke:#c0392b,color:#fff
```

| 模块 | 核心问题 | 关键工具 / 概念 |
|------|----------|----------------|
| IaC 本质 | 为什么不能手工点控制台？ | 声明式、版本化、自动收敛 |
| State | 为什么 state 最危险？ | remote backend、state lock、加密 |
| Module | 怎么做多环境复用？ | 输入变量、输出引用、版本锁定 |
| Drift | 线上和代码不一致？ | plan 检测、import 导入、代码回写 |
| State 迁移 | state 怎么拆、怎么恢复？ | `state mv`、`import`、备份恢复 |
| 跨账户 | 多账户多区域怎么管？ | provider alias、assume_role |
| 测试与质量 | IaC 也要测试？ | Terratest、Checkov、tfsec、OPA |
| 成本估算 | 部署前知道花多少钱？ | Infracost + CI 集成 |
| 大规模运维 | 几百个 module 怎么管？ | Terragrunt、Atlantis、blast radius |

---

<a id="s02"></a>

## 02 · IaC 本质与 Terraform 工作流

Infrastructure as Code 的核心不是某个工具，而是三件事：

| 支柱 | 含义 | 反模式 |
|------|------|--------|
| **声明期望状态** | 代码描述"应该长什么样" | 手工点控制台，口头沟通 |
| **版本化管理** | 谁在什么时候改了什么 | SSH 上去改配置，没有记录 |
| **自动收敛** | 工具计算差异并执行变更 | 运维人员手动对比、手动执行 |

> ⚠️ IaC 不是为了少点几下控制台，而是为了让基础设施变得**可复现、可审计、可回滚、可 Review**。

### 核心命令

```bash
terraform init        # 初始化 provider、module、backend
terraform fmt         # 格式化 HCL
terraform validate    # 静态语法和引用校验（不访问云）
terraform plan -out=tfplan   # 计算差异并输出计划文件
terraform apply tfplan       # 执行变更
terraform destroy     # 删除所有管理资源（⚠️ 高危）
```

| 命令 | 作用 | 关键点 |
|------|------|-----------|
| `init` | 拉 provider 插件、配置远端 backend | 团队新成员第一步 |
| `fmt` | 格式化 HCL，CI 中作为质量门禁 | `fmt -check` 不修改只校验 |
| `validate` | 静态语法校验 | 不访问真实云资源，速度极快 |
| `plan` | 对比代码 ↔ state ↔ 真实资源 | apply 前**必须** review |
| `apply` | 执行变更，更新 state | 生产环境应带审批 |
| `destroy` | 删除资源 | 💀 生产慎用，需二次确认 |

### 典型 CI 流程

```text
PR 创建
  → terraform fmt -check       ← 格式不对直接拒绝
  → terraform validate         ← 语法错误早拦截
  → tfsec / checkov            ← 安全扫描
  → terraform plan             ← 差异预览
  → infracost diff             ← 成本变化
  → Plan 结果评论到 PR         ← Reviewer 审核
  → 人工 Approve → Merge 后 terraform apply
```

> 🔑 生产环境**永远不要**在 PR 阶段直接 apply。基础设施变更风险高，必须经过审批再执行。

---

<a id="s03"></a>

## 03 · State 管理与远程后端

### State 的本质

Terraform state 记录的是 **HCL 资源地址 → 真实云资源 ID** 的映射：

```text
aws_instance.web[0]  →  i-0123456789abcdef
aws_s3_bucket.logs   →  my-prod-logs-bucket
aws_iam_role.eks     →  arn:aws:iam::123456:role/eks-role
```

| 原因 | 说明 |
|------|------|
| **资源追踪** | Terraform 靠 state 知道哪些资源已存在 |
| **差异计算** | `plan` 需要对比代码、state 和真实云资源三方 |
| **敏感信息** | state 里可能包含数据库密码、access key |
| **依赖关系** | state 损坏会导致 Terraform 误判资源关系 |

本地 state 的致命问题：别人看不到最新状态、两人同时 apply 互相覆盖、电脑丢失 state 资源变成"孤儿"。

> 💀 **铁律**：生产环境**必须**用 remote backend，**必须**开启 state lock。

### S3 + DynamoDB 经典方案

```hcl
terraform {
  backend "s3" {
    bucket         = "company-terraform-state"
    key            = "prod/eks/terraform.tfstate"
    region         = "us-west-2"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}
```

| 组件 | 作用 | 必须？ |
|------|------|--------|
| S3 bucket | 存储 state 文件 | ✅ |
| S3 versioning | 历史版本恢复 | ✅ |
| S3 encryption | 加密 state（含敏感信息） | ✅ |
| DynamoDB table | state lock，防止并发 apply | ✅ |
| S3 bucket policy | 限制访问权限 | ✅ |

### State Lock 工作原理

```text
A 获取 lock → apply → 更新 state → 释放 lock
B 等待或报错 → 重新 plan → 基于最新 state 变更 ✅
```

> 🔑 State lock 是 Terraform 团队协作的安全带。没有 lock 的团队 Terraform = 定时炸弹。

---

<a id="s04"></a>

## 04 · Module 设计与多环境管理

### 目录结构

```text
modules/
  vpc/
    main.tf / variables.tf / outputs.tf
  eks/
    main.tf / variables.tf / outputs.tf
environments/
  dev/
    main.tf / backend.tf / terraform.tfvars
  prod/
    main.tf / backend.tf / terraform.tfvars
```

### Module 调用

```hcl
module "vpc" {
  source = "../../modules/vpc"

  name       = var.environment
  cidr_block = var.vpc_cidr
  azs        = var.availability_zones
  tags       = { Environment = var.environment, ManagedBy = "terraform" }
}

module "eks" {
  source       = "../../modules/eks"
  cluster_name = "${var.environment}-eks"
  vpc_id       = module.vpc.vpc_id           # 模块间引用
  subnet_ids   = module.vpc.private_subnet_ids
}
```

| 设计原则 | 说明 |
|---------|------|
| **接口最小化** | 输入变量不要太多，否则使用成本高 |
| **输出关键 ID** | 暴露 vpc_id、subnet_ids 供下游依赖 |
| **版本锁定** | 生产不要直接引用 main 分支，用 Git tag |
| **封装细节** | 对外暴露稳定接口，内部实现可演进 |

### Workspace vs 目录隔离

```mermaid
graph TB
    subgraph WS ["Workspace 模式"]
        CODE_WS["一套代码"] --> DEV_WS["workspace: dev"]
        CODE_WS --> PROD_WS["workspace: prod"]
    end
    subgraph DIR ["目录隔离模式 ✅"]
        MOD["共享 Modules"]
        MOD --> DEV_DIR["environments/dev/"]
        MOD --> PROD_DIR["environments/prod/"]
    end
    style WS fill:#fadbd8,stroke:#e74c3c
    style DIR fill:#d5f5e3,stroke:#27ae60
```

| 维度 | Workspace | 目录隔离 |
|------|-----------|---------|
| state 隔离 | 同一 backend 不同 key | 完全独立 backend |
| 环境差异 | `terraform.workspace` 条件判断 | 独立 `tfvars` |
| PR diff | 看不出改的是哪个环境 | ✅ 一目了然 |
| 误操作风险 | ⚠️ 容易选错 workspace | ✅ 目录即环境 |
| 适用场景 | 小团队、简单资源 | 生产多环境 |

> 🔑 **推荐**：目录隔离 + module 复用。目录代表环境，module 代表可复用组件。

---

<a id="s05"></a>

## 05 · Drift 检测与修复

**Drift** = 线上真实状态和 Git 代码不一致。典型场景：有人在 AWS Console 手工把 Security Group 开了 `0.0.0.0/0`，但 Git 里还是只允许示例 VPN CIDR。

```bash
# 检测：terraform plan
terraform plan
# 输出：~ ingress cidr_blocks: ["0.0.0.0/0"] -> ["10.0.0.0/8"]
```

| 场景 | 处理方式 |
|------|----------|
| 手工改错了 | 直接 `apply`，让 Terraform 修正 |
| 手工改是紧急修复 | 把变更补回代码，走 PR |
| 资源不在 Terraform 管理 | `terraform import` 导入 state |
| state 和真实资源不匹配 | `state rm` + `import` 重建映射（⚠️ 先备份） |

> Drift 不一定都要立刻覆盖，关键是把真实需要的变更**回写到 Git**，恢复声明式单一真相源。

---

<a id="s06"></a>

## 06 · State 迁移与灾难恢复

### State 迁移决策树

```mermaid
graph TD
    START["State 需要变更"] --> Q1{"什么类型？"}
    Q1 -->|"资源改名"| MV["terraform state mv"]
    Q1 -->|"导入已有资源"| IMP["terraform import"]
    Q1 -->|"local → remote"| MIGRATE["terraform init -migrate-state"]
    Q1 -->|"大 state 拆分"| SPLIT["state mv + state rm"]
    MV --> BACKUP["⚠️ 操作前必须备份"]
    IMP --> BACKUP
    MIGRATE --> BACKUP
    SPLIT --> BACKUP
    BACKUP --> PLAN["操作后 plan 确认 No changes ✅"]
    style START fill:#3498db,stroke:#2980b9,color:#fff
    style BACKUP fill:#e74c3c,stroke:#c0392b,color:#fff
    style PLAN fill:#2ecc71,stroke:#27ae60,color:#fff
```

### 常用操作

```bash
# 📦 备份（任何操作前必做！）
terraform state pull > state-backup-$(date +%Y%m%d).json

# 🔄 资源改名
terraform state mv 'aws_instance.old' 'aws_instance.new'
terraform state mv 'module.old_vpc' 'module.new_vpc'

# 📥 导入已有云资源
terraform import 'aws_s3_bucket.logs' 'my-existing-bucket'
terraform import 'aws_instance.web' 'i-0123456789abcdef'

# 🗑️ 从 state 移除（不删真实资源）
terraform state rm 'aws_instance.legacy'

# 🔍 查看 / 检查
terraform state list
terraform state show 'aws_instance.web'
```

### Local → Remote 迁移

```bash
# 1. backend.tf 添加 S3 backend 配置
# 2. 执行迁移
terraform init -migrate-state   # 提示复制 state，回答 yes
# 3. 验证
terraform plan   # 应显示 No changes
# 4. 删除本地 terraform.tfstate
```

### 大 State 拆分

```bash
# 原项目 infra/ 管理 VPC + EKS + RDS，拆成 network/ + compute/ + data/
cd infra/ && terraform state pull > backup.json

# 新项目 import
cd network/ && terraform import 'aws_vpc.main' 'vpc-abc123'

# 旧项目 rm
cd infra/ && terraform state rm 'aws_vpc.main'

# 各项目 plan 确认 No changes
```

### 灾难恢复

| 场景 | 恢复方式 |
|------|----------|
| state 损坏/误删 | S3 versioning 恢复上一版本 |
| 完全没有备份 | 逐一 `terraform import` 重建 |
| apply 一半失败 | 重新 `plan` 看差异，修复后再 `apply` |
| lock 卡死 | `terraform force-unlock <LOCK_ID>` |

> ⚠️ **铁律**：操作前**必须 `state pull` 备份**，操作后**必须 `plan` 验证 No changes**。

---

<a id="s07"></a>

## 07 · 跨账户与跨区域架构

### Provider Alias 多账户

```hcl
provider "aws" {
  region = "us-west-2"
}

provider "aws" {
  alias  = "security"
  region = "us-west-2"
  assume_role {
    role_arn = "arn:aws:iam::222222222222:role/TerraformCrossAccount"
  }
}

provider "aws" {
  alias  = "logging"
  region = "us-east-1"
  assume_role {
    role_arn = "arn:aws:iam::333333333333:role/TerraformCrossAccount"
  }
}

resource "aws_s3_bucket" "security_logs" {
  provider = aws.security
  bucket   = "security-audit-logs"
}
```

### 跨账户 Data Source

```hcl
data "aws_vpc" "shared" {
  provider = aws.shared_services
  filter {
    name   = "tag:Name"
    values = ["shared-vpc"]
  }
}
```

### 多区域 DR

| 策略 | 主区域 | DR 区域 | 切换时间 |
|------|--------|---------|---------|
| Pilot Light | 全量运行 | 仅核心数据复制 | 几十分钟 |
| Warm Standby | 全量运行 | 缩小版运行 | 几分钟 |
| Active-Active | 全量运行 | 全量运行 | 秒级 |

> 🔑 用 **provider alias** 管理多区域资源，用 **module** 参数化区域差异，用 **data source** 跨区域引用。

---

<a id="s08"></a>

## 08 · Secret 安全与测试质量体系

### Secret 不能裸写

```hcl
# ❌ 绝对禁止
variable "db_password" { default = "ProdPassword123" }

# ✅ 标记 sensitive
variable "db_password" {
  type      = string
  sensitive = true   # CLI 不显示明文，但 state 里仍有值！
}

# ✅ 从 Secrets Manager 动态获取
data "aws_secretsmanager_secret_version" "db" {
  secret_id = "prod/db/password"
}
resource "aws_db_instance" "main" {
  password = data.aws_secretsmanager_secret_version.db.secret_string
}
```

| 措施 | 说明 |
|------|------|
| CI secret 注入 | 从 GitHub Secrets / Vault 注入变量 |
| `sensitive = true` | 避免 CLI 明文展示 |
| State 加密 | S3 backend 必须 `encrypt = true` |
| State 访问控制 | IAM policy 限制谁能读 state |
| SOPS 加密 tfvars | 对含 secret 的 tfvars 文件加密 |

> ⚠️ `sensitive = true` **只是**避免 CLI 明文展示，**不代表** state 里没有值。

### 测试金字塔

| 层级 | 工具 | 速度 | 覆盖范围 |
|------|------|------|---------|
| **静态分析** | `fmt`、`validate`、tfsec、Checkov | ⚡ 秒级 | 语法、安全规则 |
| **单元测试** | `terraform test` (native) | 快 | module 逻辑 |
| **集成测试** | Terratest (Go) | 慢（真实部署） | 端到端验证 |
| **策略检查** | OPA/Rego、Sentinel、Checkov | ⚡ 秒级 | 合规策略 |

### Pre-commit Hooks

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/antonbabenko/pre-commit-terraform
    rev: v1.83.0
    hooks:
      - id: terraform_fmt
      - id: terraform_validate
      - id: terraform_tfsec
      - id: terraform_checkov
        args: ['--args=--framework terraform']
```

### tfsec / Checkov 安全扫描

```bash
tfsec .         # 安全扫描
checkov -d .    # 合规扫描
```

```hcl
# 规则豁免（需注释原因）
resource "aws_s3_bucket" "public_assets" {
  #tfsec:ignore:aws-s3-no-public-access  -- 公开静态资源，已确认风险
  #checkov:skip=CKV_AWS_18:Legacy bucket, migration planned Q3
  bucket = "public-assets-cdn"
}
```

### Terratest 集成测试（Go）

```go
package test

import (
    "testing"
    "github.com/gruntwork-io/terratest/modules/terraform"
    "github.com/stretchr/testify/assert"
)

func TestVpcModule(t *testing.T) {
    t.Parallel()
    opts := &terraform.Options{
        TerraformDir: "../modules/vpc",
        Vars: map[string]interface{}{
            "name":       "test",
            "cidr_block": "10.99.0.0/16",
            "azs":        []string{"us-west-2a", "us-west-2b"},
        },
    }
    defer terraform.Destroy(t, opts)   // 测试后销毁
    terraform.InitAndApply(t, opts)    // 真实部署

    vpcId := terraform.Output(t, opts, "vpc_id")
    assert.NotEmpty(t, vpcId)
    assert.Contains(t, vpcId, "vpc-")
}
```

> ⚠️ Terratest **真实创建云资源**，CI 中需要独立的测试 AWS 账户。

### 测试工具对比

| 工具 | 语言 | 真实部署？ | 适用场景 |
|------|------|-----------|---------|
| `terraform validate` | N/A | ❌ | 语法校验 |
| `terraform test` | HCL | ❌ (mock) | module 单元测试 |
| tfsec | N/A | ❌ | 安全规则扫描 |
| Checkov | Python | ❌ | 合规策略检查 |
| OPA/Rego | Rego | ❌ | 自定义策略引擎 |
| Sentinel | Sentinel | ❌ | Terraform Cloud 专用 |
| Terratest | Go | ✅ | 端到端集成测试 |

---

<a id="s09"></a>

## 09 · Infracost 成本估算与大规模运维

### Infracost CI 集成

```yaml
# .github/workflows/infracost.yml
name: Infracost
on: [pull_request]
jobs:
  infracost:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Infracost
        uses: infracost/actions/setup@v3
        with:
          api-key: ${{ secrets.INFRACOST_API_KEY }}
      - name: Generate cost diff
        run: |
          infracost diff --path=. --format=json \
            --out-file=/tmp/infracost.json
      - name: Post PR comment
        uses: infracost/actions/comment@v3
        with:
          path: /tmp/infracost.json
          behavior: update
```

> 🔑 Infracost 让成本审查变成 PR Review 的一部分——PR Comment 直接展示资源维度的月成本变化，实现 **FinOps 左移**。

### 管理工具对比

| 工具 | 定位 | 优势 | 劣势 |
|------|------|------|------|
| **原生 Terraform** | 基础 CLI | 简单直接 | 大规模重复代码多 |
| **Terragrunt** | DRY 包装层 | 消除 backend/provider 重复 | 多一层抽象 |
| **Atlantis** | PR 自动化 | PR 触发 plan/apply、lock | 需自建服务 |
| **Terraform Cloud** | SaaS 平台 | 远程执行、Sentinel | 收费、lock-in |

### Terragrunt DRY

```hcl
# terragrunt.hcl（根目录）— 所有环境共享
remote_state {
  backend = "s3"
  config = {
    bucket         = "company-tf-state"
    key            = "${path_relative_to_include()}/terraform.tfstate"
    region         = "us-west-2"
    dynamodb_table = "tf-locks"
    encrypt        = true
  }
}
```

```hcl
# environments/prod/vpc/terragrunt.hcl — 环境只需几行
include "root" { path = find_in_parent_folders() }
terraform { source = "../../../modules/vpc" }
inputs = { name = "prod", cidr_block = "10.0.0.0/16" }
```

### Blast Radius 控制

| 策略 | 说明 |
|------|------|
| **State 拆分** | 按层：network / compute / data / app |
| **小 PR 原则** | 一次 PR 只改一个 module 或一个环境 |
| **Destroy 保护** | `prevent_destroy = true` 防止关键资源被删 |
| **Plan Review** | 超过 N 个资源变更需 Senior 审批 |

```hcl
resource "aws_rds_instance" "main" {
  lifecycle {
    prevent_destroy = true   # 💀 删除前必须先去掉这个标记
  }
}
```

### Monorepo vs Polyrepo

| 维度 | Monorepo | Polyrepo |
|------|----------|----------|
| Module 共享 | ✅ 相对路径引用 | 需 Git tag 发布 |
| PR 可见性 | ✅ 跨模块一个 PR | 多 PR 协调 |
| CI 速度 | ⚠️ 需增量检测 | ✅ 天然隔离 |
| 权限控制 | ⚠️ 需 CODEOWNERS | ✅ 按仓库分权 |

---

<a id="s10"></a>

## 10 · Terraform 与 Helm/Kustomize/Ansible 的边界

| 层次 | 推荐工具 | 典型资源 |
|------|----------|---------|
| ☁️ 云基础设施 | **Terraform** | VPC、Subnet、EKS、RDS、IAM、S3 |
| ⚙️ K8s 平台组件 | Terraform Helm provider / GitOps | ingress-nginx、cert-manager |
| 📦 应用部署 | **Helm/Kustomize/ArgoCD** | Deployment、Service、Ingress |
| 🖥️ 机器配置 | **Ansible** | 软件安装、sysctl、证书分发 |

| 工具 | 范式 | State | 擅长 | 不擅长 |
|------|------|-------|------|--------|
| **Terraform** | 声明式 | 有 state | 创建/管理云资源 | 频繁变更的应用版本 |
| **Ansible** | 过程式+声明式 | 无持久 state | 配置机器内部状态 | 云资源编排 |
| **Helm** | 模板化声明式 | Release history | K8s 应用打包 | 云基础设施 |
| **Kustomize** | Overlay 声明式 | 无 state | K8s YAML 差异化 | 复杂逻辑 |

> 🔑 **Terraform 创建集群和基础设施，ArgoCD/Helm/Kustomize 管理集群内应用，CI 构建镜像并更新 image tag**。不要用 Terraform 管理频繁变更的应用版本。

---

<a id="s11"></a>

## 11 · 知识地图

```
Terraform 与 IaC
├── IaC 本质 Ansible自动化运维
│   ├── 声明式 vs 过程式
│   ├── 版本化 + 审计
│   └── 自动收敛 vs 手工运维
├── 工作流与 CI CICD
│   ├── init → fmt → validate → plan → apply
│   ├── PR 驱动的审批流
│   └── Atlantis / Terraform Cloud
├── State 管理 AWS核心服务与EKS基础
│   ├── Remote Backend (S3 + DynamoDB)
│   ├── State Lock 防并发
│   ├── State 迁移 (mv / import / split)
│   └── 灾难恢复 (versioning / backup)
├── Module 与多环境 扩展模式与配置管理
│   ├── Module 设计原则
│   ├── 目录隔离 vs Workspace
│   └── Terragrunt DRY
├── 跨账户架构 AWS核心服务与EKS基础
│   ├── Provider Alias + assume_role
│   ├── 多区域 DR
│   └── Data Source 跨账户引用
├── 测试与质量 DevSecOps供应链安全
│   ├── tfsec / Checkov 安全扫描
│   ├── OPA / Sentinel Policy-as-Code
│   ├── Terratest 集成测试 (Go)
│   └── Pre-commit Hooks
├── 成本估算 成本优化与资源管理
│   ├── Infracost CI 集成
│   └── Cost Policy 门禁
├── 安全 安全治理与合规
│   ├── Secret 不裸写 (Vault / SOPS)
│   ├── sensitive 标记
│   └── State 加密 + 访问控制
├── Drift 防治 GitOps与ArgoCD深度
│   ├── plan 检测 + 定时巡检
│   ├── import 导入孤儿资源
│   └── 代码回写 = 单一真相源
└── 工具边界 Ansible自动化运维
    ├── Terraform = 创建云资源
    ├── Ansible = 配置机器内部
    ├── Helm/Kustomize = K8s 应用
    └── ArgoCD = GitOps 交付
```

---

[← 上一篇 · AWS 网络、身份管理与 EKS](AWS核心服务与EKS基础.md) · [本单元目录](../../CATALOG.md#unit-12) · [下一篇 · Ansible 自动化配置管理 →](Ansible自动化运维.md)
