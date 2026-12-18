# Git 日常操作与团队协作

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [01 Git 版本控制](../../CATALOG.md#unit-01) · 第 01 课

> **学习目标**　同一个文件改了两次，提交时怎样只带上第一次修改？

<details>
<summary>本篇目录 · 6 节</summary>

- [01 · 只提交扩容，把日志改动留在本地](#s01)
- [02 · 同事先改了 main，怎样同步并解决冲突](#s02)
- [03 · 上线后发现扩容有误，怎样撤销](#s03)
- [04 · 切换分支后，刚才的提交去哪了](#s04)
- [05 · 日常操作速查](#s05)
- [06 · 练习回顾](#s06)

</details>

一次上线前，你把 API 的副本数从 2 调到 3，还顺手改了日志级别。同事同时把副本数改成了 4。**怎么只提交扩容、保留日志改动，最后合入双方确认的配置？** 下面用一个本地仓库模拟整个过程。

| 练习 | 预计用时 | 做完后能回答的问题 |
|---|---|---|
| 01 · 分次提交 | 10 分钟 | 文件改了两次，下一次 commit 到底会提交哪一版？ |
| 02 · 同步与冲突 | 15 分钟 | 为什么 fetch 之后文件没变？冲突时怎样看懂双方的内容？ |
| 03 · 合入与回滚 | 10 分钟 | 已经推到共享分支的改动，怎么撤销并保留记录？ |
| 04 · 找回提交 | 5 分钟 | 切换分支后找不到刚才的提交，怎么把它留住？ |

> **准备**　在 macOS 或 Linux 的同一个终端里，按顺序运行各节代码块。使用 Bash 或 Zsh，建议 Git 2.28 及以上。所有写入都发生在新建的临时目录中，无需联网或 Git 托管账号。如果创建目录或 `cd` 失败，请先停下检查路径。重练时从第一节新建目录即可。

<a id="s01"></a>

## 01 · 只提交扩容，把日志改动留在本地

### 在本机搭一个协作环境

```bash
git --version
lab=$(mktemp -d)
echo "$lab"
git init --bare --initial-branch=main "$lab/origin.git"
git clone "$lab/origin.git" "$lab/me"
cd "$lab/me"
git config --local user.name "Student Lab"
git config --local user.email "student@example.invalid"
git remote -v
```

`origin.git` 是只用来收发提交的裸仓库，`me` 是你编辑文件的地方。第一次 clone 会提示仓库为空，这是预期结果。`origin` 是 Git 给克隆来源起的名字，`git remote -v` 列出的路径应当指向刚才的临时目录。上面的身份只在练习仓库内生效。

先建一个所有人都能拉取的初始版本。

```bash
printf 'replicas: 2\nlogLevel: info\n' > api.yaml
git status --short
git add api.yaml
git diff --cached
git commit -m "初始化 API 配置"
git push -u origin main
```

第一次看到的 `?? api.yaml` 表示文件还没被跟踪。`add` 把当时的内容放入暂存区，`commit` 把暂存区的快照记到本地历史里。`push -u` 把提交推到远端，并给本地分支设置上游，之后可用 `git branch -vv` 查看。

### 同一个文件，三个版本

```bash
git switch -c feat/scale
printf 'replicas: 3\nlogLevel: info\n' > api.yaml
git add api.yaml
printf 'replicas: 3\nlogLevel: debug\n' > api.yaml
git status --short
git diff --cached
git diff
```

你应该看到 `MM api.yaml`。左边的 M 表示已暂存的修改，右边的 M 表示暂存后又改了文件。先猜一下，现在执行 `git commit` 会包含 debug 吗？

| 在哪里看 | 副本数 | 日志级别 | 读取命令 |
|---|---|---|---|
| HEAD，当前提交 | 2 | info | `git show HEAD:api.yaml` |
| 暂存区，下次提交的快照 | 3 | info | `git show :api.yaml` |
| 工作区，编辑器中的文件 | 3 | debug | `cat api.yaml` |

`git diff --cached` 比较前两行，只看到副本数变化。`git diff` 比较后两行，只看到日志级别变化。**现在直接提交，debug 会留在工作区。** 如果再执行一次 `git add api.yaml`，就会把 debug 一起放进暂存区。

```bash
git commit -m "将 API 副本数调到 3"
git show HEAD:api.yaml
git status --short
git stash push -m "稍后验证 debug 日志" -- api.yaml
git stash list
git status --short
```

**验收**　提交里是 3 和 info。暂存本地日志改动前，状态显示 ` M api.yaml`。保存到 stash 后，最后一次 status 没有输出。stash 留在本机，不会随 push 发给同事。

> 两处改动已经一起写完时，可以用 `git add -p` 逐块选择。输入 `y` 暂存，`n` 跳过，`s` 尝试拆块。相邻行可能无法自动拆开，提交前再用 `git diff --cached` 确认范围。

<a id="s02"></a>

## 02 · 同事先改了 main，怎样同步并解决冲突

### 模拟同事提交

再克隆一份仓库。这里的 `git -C` 只让该条 Git 命令在指定目录执行，你的终端仍留在 `me`。

```bash
git clone "$lab/origin.git" "$lab/peer"
git -C "$lab/peer" config --local user.name "Peer Lab"
git -C "$lab/peer" config --local user.email "peer@example.invalid"
printf 'replicas: 4\nlogLevel: info\n' > "$lab/peer/api.yaml"
git -C "$lab/peer" add api.yaml
git -C "$lab/peer" commit -m "按压测结果将 API 副本数调到 4"
git -C "$lab/peer" push origin main
```

### 先看分叉，再决定怎么合

```bash
git fetch origin
git log --oneline --graph --decorate main origin/main HEAD
git show main:api.yaml
git show origin/main:api.yaml
cat api.yaml
```

同一份配置依次读到 **2、4、3**。本地 `main` 还在初始提交，`origin/main` 记录最近一次抓取到的远端主线，你仍在自己的 `feat/scale` 上。`fetch` 更新了远端跟踪分支，工作区保持原样。

```text
      B  调到 4  (origin/main)
     /
A  初始值 2  (main)
     \
      C  调到 3  (HEAD -> feat/scale)
```

| 你想做什么 | 常用操作 | 对历史的影响 |
|---|---|---|
| 先查看同事的更新 | `git fetch origin` | 可先比较差异，再决定是否整合 |
| 本地主线只接受快进 | 在 main 上用 `git pull --ff-only` | 先抓取，分叉时停止，方便检查本地独有的提交 |
| 把主线更新合到多人共用的分支 | 在该分支用 `git merge origin/main` | 分叉时通常新建合并提交，保留双方原提交 |
| 整理自己尚未推送的提交 | 在功能分支用 `git rebase origin/main` | 把本地提交依次重放到新基点上，重放后的提交 ID 会变 |

### 重放个人提交，亲手解决一次冲突

这里选择 rebase，因为 C 还只在自己本地。**下一条命令预期会因冲突暂停**，看到 `CONFLICT` 后继续检查。

```bash
git rebase origin/main
```

```bash
git status
git diff --name-only --diff-filter=U
cat api.yaml
```

默认冲突标记大致如下，末尾的提交 ID 每次都不同。

```text
  <<<<<<< HEAD
  replicas: 4
  =======
  replicas: 3
  >>>>>>> <提交 ID> (将 API 副本数调到 3)
  logLevel: info
```

这次 rebase 中，HEAD 一侧是同事已经合入的 4，另一侧是正在重放的 3。不要凭 `ours` 或 `theirs` 的字面意思选边。用 `git show :2:api.yaml` 和 `git show :3:api.yaml` 可以分别查看这两版完整文件。

假设你们确认压测需要 4 个副本，发布期间再预留 1 个，最终定为 5。实际项目要先核对容量和发布策略。练习文件只有两行，直接写出最终版即可。

```bash
printf 'replicas: 5\nlogLevel: info\n' > api.yaml
git add api.yaml
git diff --cached --check
git diff --cached
GIT_EDITOR=true git rebase --continue
git commit --amend -m "为发布预留容量，将 API 副本数调到 5"
git log --oneline --graph --decorate -3
```

`git add` 标记冲突已解决。`GIT_EDITOR=true` 只对这一次继续操作生效，先沿用原消息，再用 `--amend` 把还未推送的提交说明改准确。若想放弃本次重放，在冲突暂停时用 `git rebase --abort`。如果执行的是 merge，则用 `git merge --abort`。

**验收**　历史从旧到新应为 2 → 4 → 5。接下来查看准备交给同事审查的内容。

```bash
git diff origin/main...HEAD
git push -u origin feat/scale
```

对比结果应只有 4 改成 5，日志级别仍为 info。`...` 表示从两条分支的共同祖先比较到右侧提交。在 GitHub 或 GitLab 上，此时可以从 `feat/scale` 向 `main` 发起 PR 或 MR，写清扩容依据、验证方式和回滚方案。

<a id="s03"></a>

## 03 · 上线后发现扩容有误，怎样撤销

### 在本地模拟审查通过

这里用快进合并模拟平台接受了变更。真实项目有主分支保护时，按平台的审批和 CI 流程合入。

```bash
git switch main
git pull --ff-only
git merge --ff-only feat/scale
git push origin main
git tag -a lab-v1 -m "API 发布演练，5 个副本"
git show lab-v1:api.yaml
```

本地 main 先从 2 快进到 4，再快进到 5。标签 `lab-v1` 标记这次发布对应的提交，只保存在本地。排查发布问题时，可以用 `git log -p -- api.yaml` 追溯每一次修改，也可以用 `git blame api.yaml` 查看每行最近一次由哪个提交改动。

### 共享历史用 revert

假设发布后发现第 5 个副本一直无法调度。先看发布提交改了哪些行，再撤销那一次变更。练习中 `lab-v1` 指向普通的单父提交。

```bash
git show lab-v1
git switch -c fix/rollback
git revert --no-edit lab-v1
git diff main...HEAD
cat api.yaml
git log --oneline -3
```

**验收**　副本数从 5 回到 4，同事的扩容还在。历史中多了一条 Revert 记录，原发布提交仍可追溯。此时回滚只在本地修复分支上。真实项目还需要推送修复分支、发起评审，合入后检查流水线、部署状态和业务指标。遇到合并提交要先核对父提交，不能直接照搬这条 revert。

### 回到之前的日志实验

原来保存日志改动时副本数是 3，现在已经变成 5。两行紧挨着，Git 合并时会遇到上下文冲突。这正好可以练习如何恢复 stash。

```bash
git switch main
git switch -c test/debug
git stash list
git stash apply 'stash@{0}'
```

看到冲突后，先看当前版本和当时保存的差异。这里使用 `apply`，备份还在。只把日志设为 debug，保留主线的 5 个副本。

```bash
git status --short
git show HEAD:api.yaml
git stash show -p 'stash@{0}'
printf 'replicas: 5\nlogLevel: debug\n' > api.yaml
git add api.yaml
git diff --cached
```

确认暂存区只把 info 改成了 debug，再提交并移除这条练习用的 stash。

```bash
git commit -m "仅在测试分支开启 debug 日志"
git stash drop 'stash@{0}'
git switch main
git status --short --branch
```

<a id="s04"></a>

## 04 · 切换分支后，刚才的提交去哪了

有时为了排查故障，你会签出旧标签并临时做一处修复。此时 HEAD 直接指向一个提交，叫做 **detached HEAD**。如果还没离开，直接 `git switch -c fix/patch` 就能给当前提交建分支。下面练习已经离开的情况。

```bash
git switch --detach lab-v1
printf 'timeoutSeconds: 10\n' >> api.yaml
git add api.yaml
git commit -m "为 API 增加超时时间"
git switch main
git log -1 --oneline
git reflog -4
```

切回 main 时 Git 可能提示有提交没有分支指向它。在 reflog 中找到“为 API 增加超时时间”那一行。按上面顺序操作，它应当是 `HEAD@{1}`。**如果你中间又切过分支，请用实际查到的提交 ID 替换下面的引用。**

```bash
git branch rescue/timeout 'HEAD@{1}'
git show rescue/timeout:api.yaml
git diff main..rescue/timeout
```

**验收**　救回的分支多了 `timeoutSeconds: 10`，main 没有变化。reflog 是本地引用的移动记录，有保留期限，无法保证找回从未提交或保存过的编辑内容。

如果只想把超时修复带到刚才的回滚分支，可以挑选这个提交。在本例里救回的分支顶端恰好就是目标提交。

```bash
git switch fix/rollback
git cherry-pick -x rescue/timeout
cat api.yaml
git log --graph --oneline --decorate --all
```

最终应看到 4 个副本、info 日志和 10 秒超时。`cherry-pick` 将选中提交的改动应用到当前分支，`-x` 会在无冲突时把原提交 ID 写进新提交消息，方便跨版本追踪。

<a id="s05"></a>

## 05 · 日常操作速查

遇到意外先执行 `git status -sb`、`git diff`、`git diff --cached`，确认当前分支、未暂存和已暂存的内容。下表按情境查阅，各行独立。

| 遇到的情况 | 怎么做 | 要留意什么 |
|---|---|---|
| 刚接手项目 | `git clone <仓库地址>`，进入目录后执行 `git remote -v`、`git branch -a` | 确认远端和默认分支，有些团队用 develop 集成 |
| 文件误加入暂存区 | `git restore --staged -- api.yaml` | 工作区改动还在 |
| 想丢掉未暂存的修改 | 先看 `git diff -- api.yaml`，确认后再用 `git restore -- api.yaml` | 工作区会被暂存区版本覆盖，未保存的内容可能无法找回 |
| 本地最后一次提交漏了文件 | `git add <文件>` 后用 `git commit --amend --no-edit` | 会生成新提交 ID，适合尚未共享的提交 |
| 想拆开上一次本地提交重做 | 先确保工作区干净，建备份分支 `git branch backup/before-split`，再用 `git reset --soft HEAD~1` | 当前分支回退一代，改动留在暂存区。可再取消暂存并用 `add -p` 分批提交 |
| 临时切任务，还有新文件 | `git stash push -u -m "临时保存"`，回来后先看 `git stash list` | `-u` 包含未跟踪文件，默认不含被忽略的文件 |
| push 被拒绝，提示 non-fast-forward | `git fetch origin` 后用 `git log --left-right --oneline HEAD...@{u}` | 已设置上游时，左边是本地独有提交，右边是上游独有提交。先整合再推送，避免覆盖同事的工作 |
| 共享分支合入了错误改动 | 从最新主线建修复分支，检查 `git show <提交ID>`，再 `git revert <提交ID>` | 走评审流程，保留原始记录和撤销记录 |

<a id="s06"></a>

## 06 · 练习回顾

1. **为什么已经 add 了，status 还显示 modified？** add 记录了执行那一刻的文件内容。之后又编辑过，所以既有已暂存的差异，也有未暂存的差异。可以用两条 diff 分别证明。
2. **团队为什么允许个人分支 rebase，却限制共享分支改历史？** rebase 会重放提交，队友可能仍基于旧 ID 工作。合并共享分支时保留原历史，可以减少重复整合。
3. **GitOps 仓库里 revert 成功就算恢复了吗？** 还要确认回滚提交进入控制器监听的分支和路径，检查同步到的版本、工作负载就绪情况以及业务指标。如果故障涉及数据库变更，还要核对旧版本兼容性。

**延伸练习**　不看命令重做一次，把同事的改动换成 6，约定最终值为 7。提交评审前用 diff 证明只改了一个字段，再解释为什么 revert 后应当是 6。

接下来做 [Git 分支、合并与历史整理](Git分支与合并实战.md)，比较同一组提交的五种处理方式。再读 [DAG 流水线与质量门禁](DAG流水线与质量门禁.md)、[GitOps 与 Argo CD 同步](GitOps与ArgoCD深度.md) 和 [有状态服务与模型部署回滚](有状态与大模型部署回滚.md)，把提交记录与实际部署状态对应起来。

---

[← 学习路线](../../README.md) · [本单元目录](../../CATALOG.md#unit-01) · [下一篇 · Git 分支、合并与历史整理 →](Git分支与合并实战.md)
