# Ansible 自动化配置管理

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [12 云基础设施与自动化](../../CATALOG.md#unit-12) · 第 04 课

> **学习目标**　同一个 Playbook 连续执行两次，如何判断任务是否幂等？

<details>
<summary>本篇目录 · 9 节</summary>

- [01 · 全景图](#s01)
- [02 · Ansible 架构与核心定位](#s02)
- [03 · Inventory 与动态 Inventory](#s03)
- [04 · Playbook / Module / Handler / 变量与模板](#s04)
- [05 · Role / Collection 工程化](#s05)
- [06 · 幂等性原理与生产批量操作](#s06)
- [07 · Vault / Tower / Molecule / 性能优化](#s07)
- [08 · 常见坑与避坑指南](#s08)
- [09 · 知识地图](#s09)

</details>

> **延伸阅读**　[Terraform与IaC工程化](Terraform与IaC工程化.md) · [DevOps脚本自动化实战](DevOps脚本自动化实战.md) · [安全治理与合规](../CICD/安全治理与合规.md) · [Kubernetes生产排障Runbook](../kubernetes/Kubernetes生产排障Runbook.md) · [CICD](../CICD/DAG流水线与质量门禁.md)

---

<a id="s01"></a>

## 01 · 全景图

```mermaid
graph TB
    subgraph Control["Control Node"]
        CLI["ansible / ansible-playbook"]
        INV["Inventory<br/>(Static + Dynamic)"]
        PB["Playbook / Role / Collection"]
        CFG["ansible.cfg"]
    end
    subgraph Exec["执行层"]
        FACT["Gather Facts"]
        MOD["Module 执行"]
        HAND["Handler 触发"]
        CB["Callback / 报告"]
    end
    subgraph Targets["Managed Nodes"]
        N1["Node-1 (SSH)"]
        N2["Node-2 (SSH)"]
        N3["Node-N (SSH)"]
    end
    subgraph Enterprise["企业级扩展"]
        TOWER["Tower / AWX"]
        MOLE["Molecule 测试"]
        EE["Execution Environment"]
    end

    CLI --> INV
    CLI --> PB
    CLI --> CFG
    PB --> FACT --> MOD --> HAND --> CB
    MOD -->|SSH Push| N1
    MOD -->|SSH Push| N2
    MOD -->|SSH Push| N3
    TOWER --> CLI
    MOLE --> PB
    EE --> CLI

    style CLI fill:#3498db,stroke:#2980b9,color:#fff
    style INV fill:#2ecc71,stroke:#27ae60,color:#fff
    style PB fill:#9b59b6,stroke:#8e44ad,color:#fff
    style TOWER fill:#e74c3c,stroke:#c0392b,color:#fff
    style MOLE fill:#f39c12,stroke:#e67e22,color:#fff
    style EE fill:#f39c12,stroke:#e67e22,color:#fff
    style N1 fill:#2ecc71,stroke:#27ae60,color:#fff
    style N2 fill:#2ecc71,stroke:#27ae60,color:#fff
    style N3 fill:#2ecc71,stroke:#27ae60,color:#fff
```

**工具分工速查表**

| 维度 | Terraform | Ansible | Kubernetes | Helm/ArgoCD | Bash |
|------|-----------|---------|------------|-------------|------|
| **核心职责** | 云资源编排 | 机器内部配置管理 | 容器应用编排 | 应用发布/GitOps | 临时胶水脚本 |
| **执行方式** | Provider API | SSH Push | API Server | K8s API | 本地 Shell |
| **状态管理** | State 文件 | 无中心 State | etcd | Git 仓库 | 无 |
| **幂等性** | ✅ 声明式 | ✅ Module 级 | ✅ 声明式 | ✅ 声明式 | ❌ 需自行保证 |
| **典型对象** | VPC/EKS/IAM/S3 | Package/Config/Service | Pod/Deployment/Service | Chart/Application | 文件/进程 |
| **Agent** | 无 | 无（SSH） | kubelet | 无 | 无 |

> 🔑 **一句话分层**：Terraform 管"资源从无到有" → Ansible 管"机器里面变成什么样" → K8s 管"容器应用生命周期" → ArgoCD 管"集群内持续同步"。

---

<a id="s02"></a>

## 02 · Ansible 架构与核心定位

Ansible 是 **agentless 的配置管理和自动化运维工具**，通过 SSH 将期望状态推送到目标机器。

**为什么是 agentless？** 目标机器不需要安装守护进程。控制机通过 SSH 连接目标，临时传输 Python module 执行，执行完返回结果并清理。唯一前提：目标机器有 Python 和 SSH。

**它最适合处理机器内部状态**：安装软件包、管理 systemd 服务、渲染配置文件、下发证书、配置 sysctl/ulimit/内核参数、初始化 VM/bare metal 节点、K8s worker node 滚动维护、安全基线加固。

**Ansible vs Shell for loop**：

```bash
# ❌ 原始做法：不可读、不幂等、难审计、难灰度
for host in $(cat hosts.txt); do
  ssh root@$host "yum install -y nginx && systemctl restart nginx"
done
```

Ansible 把上述动作变成 **结构化、幂等、可审计** 的声明：

```text
Inventory  → 哪些机器          Module     → 用什么能力改状态
Playbook   → 要达到什么状态    Role       → 封装成可复用组件
Collection → 把 Role/Module/Plugin 打包分发
```

---

<a id="s03"></a>

## 03 · Inventory 与动态 Inventory

### 静态 Inventory

```ini
[web]
web-01 ansible_host=10.0.1.11
web-02 ansible_host=10.0.1.12

[db]
db-01 ansible_host=10.0.2.11 ansible_user=dba

[prod:children]
web
db

[prod:vars]
env=production
ntp_server=ntp.example.com
```

### 动态 Inventory — 生产必备

静态 Inventory 无法跟踪云上弹性伸缩的实例。动态 Inventory 通过 **插件或脚本** 实时查询 CMDB/云 API。

**aws_ec2 插件示例**（`inventory/aws_ec2.yml`）：

```yaml
plugin: amazon.aws.aws_ec2
regions:
  - us-east-1
  - us-west-2
filters:
  tag:Environment: production
  instance-state-name: running
keyed_groups:
  - key: tags.Role
    prefix: role
  - key: placement.availability_zone
    prefix: az
compose:
  ansible_host: private_ip_address
cache: true
cache_plugin: jsonfile
cache_connection: /tmp/aws_inventory_cache
cache_timeout: 300
```

**常用动态 Inventory 插件**：

| 插件 | 场景 | 说明 |
|------|------|------|
| `amazon.aws.aws_ec2` | AWS EC2 | 按 tag/region/VPC 自动分组 |
| `kubernetes.core.k8s` | K8s | 获取 Node/Pod 列表 |
| `azure.azcollection.azure_rm` | Azure VM | 按资源组/tag 分组 |
| `community.general.cobbler` | 裸金属 | 从 Cobbler 获取主机 |
| 自定义脚本 | 内部 CMDB | 输出 JSON 格式即可 |

> ⚠️ **多源合并**：`ansible.cfg` 中设置 `inventory = inventory/static.ini,inventory/aws_ec2.yml` 可同时使用静态和动态 Inventory。

---

<a id="s04"></a>

## 04 · Playbook / Module / Handler / 变量与模板

### Playbook 执行流程

```mermaid
graph LR
    A["解析 Inventory"] --> B["Gather Facts"]
    B --> C["执行 Tasks"]
    C --> D["触发 Handlers"]
    D --> E["输出 Recap"]

    style A fill:#3498db,stroke:#2980b9,color:#fff
    style B fill:#2ecc71,stroke:#27ae60,color:#fff
    style C fill:#9b59b6,stroke:#8e44ad,color:#fff
    style D fill:#f39c12,stroke:#e67e22,color:#fff
    style E fill:#e74c3c,stroke:#c0392b,color:#fff
```

**Playbook 示例**：

```yaml
- name: Configure nginx servers
  hosts: web
  become: true
  tasks:
    - name: Install nginx
      ansible.builtin.yum:
        name: nginx
        state: present

    - name: Render nginx config
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
      notify: reload nginx

    - name: Ensure nginx is running
      ansible.builtin.systemd:
        name: nginx
        state: started
        enabled: true

  handlers:
    - name: reload nginx
      ansible.builtin.systemd:
        name: nginx
        state: reloaded
```

### Module — 幂等性的来源

| Module | 用途 | 幂等行为 |
|--------|------|----------|
| `yum` / `apt` | 安装软件包 | 已安装则 ok，不重复 |
| `template` | 渲染 Jinja2 | 内容不变则 ok |
| `copy` | 拷贝静态文件 | checksum 一致则 ok |
| `systemd` | 管理服务 | 已 started 则 ok |
| `lineinfile` | 修改单行 | 行已存在则 ok |
| `sysctl` | 内核参数 | 值一致则 ok |
| `user` / `group` | 用户管理 | 已存在则 ok |
| `file` | 目录/权限/软链接 | 状态一致则 ok |
| `shell` / `command` | 执行命令 | ❌ 默认不幂等，需 `creates`/`changed_when` |

### Handler — 只在变更时执行

> 🔑 配置没变化 → 不重启；多个 task notify 同一个 handler → play 结束时只执行一次。这是 Ansible 比 Shell 更安全的核心。

### 变量优先级（由低到高）

| 优先级 | 来源 | 说明 |
|--------|------|------|
| 1 | `role/defaults/main.yml` | 角色默认值，最容易被覆盖 |
| 2 | `group_vars/all` | 全局组变量 |
| 3 | `group_vars/<group>` | 特定组变量 |
| 4 | `host_vars/<host>` | 主机级变量 |
| 5 | `role/vars/main.yml` | 角色变量，不易覆盖 |
| 6 | `set_fact` / `register` | 运行时动态变量 |
| 7 | `--extra-vars` | 最高优先级，命令行覆盖一切 |

> ⚠️ 生产建议：变量带 **role 前缀**（如 `node_exporter_version`），避免跨 role 命名冲突。环境差异放 `group_vars`，不要复制 playbook。

### Jinja2 模板示例

```jinja2
{# templates/nginx.conf.j2 #}
worker_processes {{ ansible_processor_vcpus }};

upstream backend {
{% for host in groups['app'] %}
    server {{ hostvars[host]['ansible_host'] }}:{{ app_port }};
{% endfor %}
}

server {
    listen {{ nginx_port | default(80) }};
    server_name {{ server_name }};
    location /healthz { return 200 "ok"; }
}
```

> ⚠️ 模板中避免时间戳、随机值，否则每次渲染都 changed，导致无意义 handler 触发。

---

<a id="s05"></a>

## 05 · Role / Collection 工程化

### Role 目录结构

```text
roles/
  node_exporter/
    tasks/main.yml        # 任务入口
    templates/             # Jinja2 模板
      node_exporter.service.j2
    defaults/main.yml      # 默认变量（最低优先级）
    vars/main.yml          # 角色变量（高优先级）
    handlers/main.yml      # Handler
    files/                 # 静态文件
    meta/main.yml          # 依赖声明、Galaxy 元数据
    molecule/default/      # Molecule 测试场景
```

调用：`roles: [{ role: node_exporter, vars: { node_exporter_version: "1.8.2" } }]`

> 🔑 Playbook 适合表达一次编排，Role 适合沉淀成团队可复用的标准运维能力。

### Collection — 现代 Ansible 的分发单元

从 Ansible 2.10 起，核心引擎（**ansible-core**）与模块/插件（**Collection**）解耦。

```bash
ansible-galaxy collection install amazon.aws:==7.0.0    # 安装指定版本
ansible-galaxy collection install -r requirements.yml   # 批量安装+版本锁定
```

```yaml
# requirements.yml — 版本锁定
collections:
  - name: amazon.aws
    version: ">=7.0.0,<8.0.0"
  - name: kubernetes.core
    version: "3.1.0"
```

**Execution Environment (EE)**：容器化的 Ansible 运行环境（ansible-core + Collection + Python 依赖），用 `ansible-navigator` 在 EE 中执行，解决控制机依赖冲突问题，是 Tower/AWX 2.x+ 默认执行方式。

```bash
ansible-navigator run site.yml -i inventory/ --eei my-custom-ee:latest
```

---

<a id="s06"></a>

## 06 · 幂等性原理与生产批量操作

### 幂等性

**好的写法 — Module 自带幂等**：

```yaml
- name: Ensure sysctl setting
  ansible.posix.sysctl:
    name: net.ipv4.ip_forward
    value: '1'
    state: present
    reload: true
# ✅ 重复执行不追加、值一致时 ok
```

**危险写法**：

```yaml
- name: Bad example
  ansible.builtin.shell: echo 'net.ipv4.ip_forward=1' >> /etc/sysctl.conf
# ❌ 执行 N 次追加 N 行
```

**Shell 幂等化技巧**：

```yaml
# creates — 文件存在则跳过
- name: Initialize database once
  ansible.builtin.command: /usr/local/bin/init-db
  args:
    creates: /var/lib/app/.db_initialized

# changed_when — 自定义变更判断
- name: Check service status
  ansible.builtin.shell: systemctl is-active app
  register: app_status
  changed_when: false
  failed_when: app_status.rc not in [0, 3]
```

### 控制 Blast Radius

| 参数 | 作用 | 示例 |
|------|------|------|
| `serial` | 分批执行 | `serial: 1` 或 `serial: "25%"` |
| `max_fail_percentage` | 失败阈值即停 | `max_fail_percentage: 0` |
| `--limit` | 限制目标范围 | `--limit web-01` |
| `--check --diff` | Dry-run 预览 | 模拟执行+显示 diff |
| `--tags` | 只执行部分任务 | `--tags deploy` |
| `delegate_to` | 委派到其他节点执行 | API 调用委派到 localhost |
| `run_once` | 全局只执行一次 | DB migration |

**滚动更新示例**：

```yaml
- name: Rolling update web nodes
  hosts: web
  become: true
  serial: 1
  max_fail_percentage: 0
  pre_tasks:
    - name: Remove from LB
      ansible.builtin.uri:
        url: "http://lb.example.com/api/deregister/{{ inventory_hostname }}"
        method: POST
      delegate_to: localhost
  tasks:
    - name: Update app config
      ansible.builtin.template:
        src: app.conf.j2
        dest: /etc/app/app.conf
      notify: restart app
  post_tasks:
    - name: Health check and re-register to LB
      ansible.builtin.uri:
        url: "http://{{ ansible_host }}:8080/healthz"
        status_code: 200
      retries: 5
      delay: 10
  handlers:
    - name: restart app
      ansible.builtin.systemd:
        name: app
        state: restarted
```

### 场景一：批量安装 node_exporter

```yaml
- name: Install node exporter
  hosts: all
  become: true
  serial: "25%"
  roles:
    - role: node_exporter
      vars:
        node_exporter_version: "1.8.2"
# Role 内部：创建 user → 下发 binary → 渲染 systemd unit → daemon-reload → 启动
```

### 场景二：K8s 节点滚动维护

```yaml
- name: Rolling maintain K8s workers
  hosts: k8s_workers
  become: true
  serial: 1
  tasks:
    - name: Drain node
      ansible.builtin.command: >
        kubectl drain {{ inventory_hostname }}
        --ignore-daemonsets --delete-emptydir-data --timeout=300s
      delegate_to: localhost
    - name: Upgrade packages
      ansible.builtin.yum: { name: '*', state: latest }
    - name: Reboot and wait
      ansible.builtin.reboot: { reboot_timeout: 900 }
    - name: Wait for kubelet Ready
      ansible.builtin.shell: |
        kubectl get node {{ inventory_hostname }} \
          -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}'
      register: node_ready
      until: node_ready.stdout == "True"
      retries: 30
      delay: 10
      delegate_to: localhost
      changed_when: false
    - name: Uncordon node
      ansible.builtin.command: kubectl uncordon {{ inventory_hostname }}
      delegate_to: localhost
```

> ⚠️ 生产补充：drain 前检查 PDB、每次只维护一个 AZ 的少量节点、出错立即停止。

### 场景三：批量更新证书

关键流程：**验证新证书 → 分批下发（key `0600`）→ `nginx -t` 自检 → reload → `openssl s_client` 验证 → 失败停止**。

---

<a id="s07"></a>

## 07 · Vault / Tower / Molecule / 性能优化

### Ansible Vault 与 Secret 管理

```bash
ansible-vault encrypt group_vars/prod/secrets.yml
ansible-vault edit group_vars/prod/secrets.yml
ansible-playbook site.yml --vault-password-file ~/.vault_pass
```

| ✅ 能做 | ❌ 不能替代 |
|---------|------------|
| 加密变量文件，避免明文入库 | HashiCorp Vault 的动态 Secret |
| 加密 string 级别变量 | AWS Secrets Manager 的自动轮转 |
| 多 vault-id 分级管理 | 运行时 Secret 注入（需配合 lookup） |

> 🔑 生产最佳实践：CI/CD 通过 Secret Manager 注入 vault password；用 `ansible.builtin.lookup` 运行时从 HashiCorp Vault 读取；`no_log: true` 防止敏感信息出现在日志。

### Ansible Tower/AWX 企业级

**为什么需要 Tower/AWX？**

| 痛点 | Tower/AWX 解决方案 |
|------|-------------------|
| 谁执行了什么？无审计 | **审计日志** — 记录用户/时间/变更 |
| 运维权限混乱 | **RBAC** — 按团队/项目细分权限 |
| 手动 SSH 不可追溯 | **Job Template** — 标准化执行入口 |
| 定时任务散落 crontab | **Schedule** — 集中调度 |
| CI/CD 集成困难 | **Webhook / API** — GitOps 触发 |
| 密钥到处拷贝 | **Credential Management** — 集中加密存储 |

**核心概念**：

| 概念 | 说明 |
|------|------|
| **Project** | 关联 Git 仓库，自动同步 Playbook |
| **Inventory** | 支持静态/动态/SCM 同步 |
| **Credential** | SSH Key / Vault Password / Cloud Token，加密存储 |
| **Job Template** | Playbook + Inventory + Credential 的组合，一键执行 |
| **Workflow** | 串/并联多个 Job Template，支持条件分支 |
| **Notification** | 执行结果推送 Slack/Email/Webhook |

**API 触发示例**：

```bash
curl -X POST https://tower.example.com/api/v2/job_templates/42/launch/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"extra_vars": {"target_env": "staging", "app_version": "2.1.0"}}'
```

> 🔑 Tower/AWX 的核心价值：把"SSH 到跳板机手动跑 ansible-playbook"变成 **可审计、可授权、可调度、可集成** 的标准化执行平台。

### Molecule 测试

**测试生命周期**：

```mermaid
graph LR
    A["molecule create"] --> B["molecule converge"]
    B --> C["molecule idempotence"]
    C --> D["molecule verify"]
    D --> E["molecule destroy"]

    style A fill:#3498db,stroke:#2980b9,color:#fff
    style B fill:#2ecc71,stroke:#27ae60,color:#fff
    style C fill:#f39c12,stroke:#e67e22,color:#fff
    style D fill:#9b59b6,stroke:#8e44ad,color:#fff
    style E fill:#e74c3c,stroke:#c0392b,color:#fff
```

| 阶段 | 作用 |
|------|------|
| `create` | 启动测试实例（Docker 容器/Vagrant VM） |
| `converge` | 执行 Role/Playbook |
| `idempotence` | 二次执行，确认 0 changed |
| `verify` | 运行 Testinfra/Ansible 断言 |
| `destroy` | 销毁测试实例 |

**Molecule 配置示例**：

```yaml
# molecule/default/molecule.yml
driver:
  name: docker
platforms:
  - name: centos8
    image: geerlingguy/docker-centos8-ansible
    pre_build_image: true
    privileged: true
    command: /usr/sbin/init
  - name: ubuntu2204
    image: geerlingguy/docker-ubuntu2204-ansible
    pre_build_image: true
    privileged: true
    command: /usr/sbin/init
provisioner:
  name: ansible
verifier:
  name: testinfra
```

```python
# molecule/default/tests/test_default.py
def test_node_exporter_running(host):
    svc = host.service("node_exporter")
    assert svc.is_running
    assert svc.is_enabled

def test_node_exporter_port(host):
    assert host.socket("tcp://0.0.0.0:9100").is_listening

def test_node_exporter_user(host):
    user = host.user("node_exporter")
    assert user.exists
    assert user.shell == "/usr/sbin/nologin"
```

**测试工具对比**：

| 工具 | 定位 | 使用场景 |
|------|------|----------|
| **Molecule** | Role 集成测试框架 | 创建实例 → 执行 → 断言 → 销毁 |
| **Testinfra** | 基础设施断言库 | 验证服务/端口/文件/用户状态 |
| **ansible-lint** | 静态代码检查 | CI 中检查最佳实践和语法 |
| **yamllint** | YAML 格式检查 | 缩进/语法错误 |

> ✅ CI 集成流水线：`ansible-lint → molecule test → deploy`，确保每次 Role 变更都经过测试。

### 大规模性能优化

**性能参数速查表**：

| 参数 | 默认值 | 建议值 | 效果 |
|------|--------|--------|------|
| `forks` | 5 | 20-50 | 并发连接数，显著提升大批量速度 |
| `pipelining` | False | True | 减少 SSH 操作次数，提速 2-3x |
| `gathering` | implicit | smart | 避免重复收集 Facts |
| `fact_caching` | memory | jsonfile/redis | 跨 play 缓存 Facts |
| `fact_caching_timeout` | 0 | 3600 | Facts 缓存过期时间（秒） |
| `ControlPersist` | 60s | 300s | SSH 连接复用持续时间 |
| `host_key_checking` | True | False（内网） | 跳过 SSH 指纹确认 |
| `callback_whitelist` | — | timer,profile_tasks | 查看每个 task 耗时 |

**ansible.cfg 调优模板**：

```ini
[defaults]
forks = 30
gathering = smart
fact_caching = jsonfile
fact_caching_connection = /tmp/ansible_facts_cache
fact_caching_timeout = 3600
host_key_checking = False
callback_whitelist = timer, profile_tasks
stdout_callback = yaml

[ssh_connection]
pipelining = True
ssh_args = -o ControlMaster=auto -o ControlPersist=300s -o PreferredAuthentications=publickey
```

**异步任务**：

```yaml
- name: Long running upgrade
  ansible.builtin.yum:
    name: '*'
    state: latest
  async: 3600
  poll: 0
  register: yum_job

- name: Wait for upgrade to finish
  ansible.builtin.async_status:
    jid: "{{ yum_job.ansible_job_id }}"
  register: job_result
  until: job_result.finished
  retries: 60
  delay: 30
```

**Mitogen 加速插件**：通过优化 Python 解释器传输，可将 Ansible 速度提升 **1.5-7x**。复用连接通道传输 Python 代码，避免每个 task 建立临时文件。

```ini
[defaults]
strategy_plugins = /path/to/mitogen/ansible_mitogen/plugins/strategy
strategy = mitogen_linear
```

> ⚠️ Mitogen 不兼容所有模块和 Ansible 版本，大规模使用前需充分测试。

---

<a id="s08"></a>

## 08 · 常见坑与避坑指南

### ❌ 坑 1：滥用 shell

```yaml
shell: echo xxx >> config    # 不幂等、不可 diff、难判断 changed
```

✅ 优先用 `template` / `lineinfile` / `blockinfile` / `sysctl` / `systemd`。

### ❌ 坑 2：不控制批次

```yaml
hosts: all    # 然后直接 restart，全站中断
```

✅ 加 `serial: 1` + `max_fail_percentage: 0`。

### ❌ 坑 3：不做 dry-run

```bash
ansible-playbook site.yml --check --diff --limit web-01
```

> ⚠️ 不是所有 module 都完美支持 check mode，但仍是 review 的重要手段。

### ❌ 坑 4：模板导致无意义 changed

模板含时间戳/随机值 → 每次渲染都 changed → 每次都触发 restart。模板内容必须 **确定性**。

### ❌ 坑 5：变量优先级混乱

同名变量在 `group_vars`、`host_vars`、`role defaults`、`extra-vars` 多处定义 → 行为不可预测。✅ 变量命名加 role 前缀。

### ❌ 坑 6：忽略 ansible-lint

```bash
ansible-lint roles/ playbooks/
```

常见检查项：FQCN 模块名、`no_log` 遗漏、`command` 代替 module、`become` 范围过大。

<a id="s09"></a>

## 09 · 知识地图

```text
Ansible 自动化运维
├── 架构基础
│   ├── Agentless / SSH Push → Linux网络与系统排障
│   ├── 控制机 → Managed Nodes
│   └── ansible-core vs ansible → Collection 体系
├── 核心概念
│   ├── Inventory（静态 + 动态） → Terraform与IaC工程化
│   ├── Playbook / Task / Handler
│   ├── Module（幂等性来源） → 幂等性
│   ├── Role / Collection / Galaxy
│   └── 变量体系 / Jinja2 模板
├── 生产实践
│   ├── 批量操作（serial / max_fail_percentage）
│   ├── 场景：node_exporter / K8s 节点维护 / 证书更新
│   ├── Vault / Secret 管理 → 安全治理与合规
│   └── 常见坑与避坑
├── 企业级扩展
│   ├── Tower / AWX（RBAC / 审计 / 调度 / API）
│   ├── Execution Environment → ansible-navigator
│   └── 与 CI/CD 集成 → CICD
├── 测试体系
│   ├── Molecule（create/converge/verify/destroy）
│   ├── Testinfra 断言
│   └── ansible-lint / yamllint
├── 性能优化
│   ├── Pipelining / ControlPersist
│   ├── Forks / Fact Caching
│   ├── Mitogen 加速
│   └── async / poll 异步任务
└── 工具分工
    ├── Terraform → 云资源 → Terraform与IaC工程化
    ├── Ansible → 机器内部 → DevOps脚本自动化实战
    ├── K8s → 容器应用 → Kubernetes生产排障Runbook
    └── ArgoCD → GitOps → CICD
```

---

[← 上一篇 · Terraform 状态与多环境管理](Terraform与IaC工程化.md) · [本单元目录](../../CATALOG.md#unit-12) · [下一篇 · 云资源用量与成本优化 →](成本优化与资源管理.md)
