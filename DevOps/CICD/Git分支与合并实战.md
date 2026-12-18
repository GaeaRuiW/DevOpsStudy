# Git 分支、合并与历史整理

[首页](../../README.md) / [课程目录](../../CATALOG.md) / [01 Git 版本控制](../../CATALOG.md#unit-01) · 第 02 课

> **学习目标**　用同一组提交比较快进、合并与变基，找出哪些操作会改变提交 ID。

<details>
<summary>本篇目录 · 8 节</summary>

- [01 · checkout、switch 和 restore 各改了什么](#s01)
- [02 · 快进合并与保留合并节点](#s02)
- [03 · merge --squash 为什么还要再 commit](#s03)
- [04 · 主线也动了，merge 和 rebase 怎么选](#s04)
- [05 · 交互式 rebase 里也有 squash，和第三节有什么区别](#s05)
- [06 · cherry-pick 只带走稳定版需要的修复](#s06)
- [07 · 冲突时按正在执行的操作处理](#s07)
- [08 · 用提交图做一次自测](#s08)

</details>

**为什么两条分支上的文件完全一样，Git 却说它们还没合并？** 做完第三节，用两条命令就能解释这个现象。

如果还分不清工作区、暂存区和 HEAD，先做 [Git 日常操作与团队协作](Git操作实战.md)。本篇可独立练习，约 35 分钟。使用 Git 2.28 及以上版本，在同一个 Bash 或 Zsh 终端里按顺序操作。每种方案都从保留好的分支出发，无需重置仓库。

| 你的目标 | 先学哪一节 |
|---|---|
| 换分支、看旧版本、取回单个文件 | 01 · checkout / switch / restore |
| 合入功能时决定是否保留分支痕迹 | 02 · fast-forward / --ff-only / --no-ff |
| 让主线只多一条功能记录 | 03 · merge --squash |
| 主线有更新，个人提交想接在后面 | 04 · merge / rebase |
| 提交前合并零碎修改 | 05 · rebase -i / squash / fixup |
| 给稳定版只补一个修复 | 06 · cherry-pick |

<a id="s01"></a>

## 01 · checkout、switch 和 restore 各改了什么

### 搭一个发布仓库

```bash
repo=$(mktemp -d)
echo "$repo"
cd "$repo"
git init -b main
git config --local user.name "Release Lab"
git config --local user.email "release@example.invalid"
printf 'replicas: 2\n' > api.yaml
git add api.yaml
git commit -m "A 初始化 API"
git tag base
```

分支是一个可移动的名字。正常情况下 HEAD 指向当前分支，当前分支指向一个提交。这里 `main` 和标签 `base` 都指向 A。下面用旧写法新建分支，再用新写法来回切换。

```bash
git checkout -b feature
printf 'timeoutSeconds: 10\n' > timeout.yaml
git add timeout.yaml
git commit -m "B 修复请求没有超时限制的问题"
printf 'metrics: enabled\n' > metrics.yaml
git add metrics.yaml
git commit -m "C 开启实验性指标"
git switch main
git branch --show-current
git ls-files
git switch -
git log --oneline --decorate -3
```

回到 main 时只看到 `api.yaml`，因为它还指向 A。`git switch -` 返回刚才的 feature，B 和 C 的文件也回来了。切换前先看 `git status -sb`。如果本地改动与目标分支兼容，改动会跟着你一起切走。如果切换会覆盖这些改动，Git 通常会拒绝切换。

| 操作 | checkout 写法 | 职责更明确的写法 |
|---|---|---|
| 切换已有分支 | `git checkout main` | `git switch main` |
| 从 main 建分支并切换 | `git checkout -b fix main` | `git switch -c fix main` |
| 查看旧提交，暂时离开分支 | `git checkout base` | `git switch --detach base` |
| 用暂存区版本恢复工作区文件 | `git checkout -- api.yaml` | `git restore -- api.yaml` |
| 从指定版本恢复文件，同时更新暂存区和工作区 | `git checkout feature -- timeout.yaml` | `git restore --source=feature --staged --worktree -- timeout.yaml` |

**试一下只取一个文件。** 下面的 main 还没有 `timeout.yaml`，所以可以清楚看到它是在哪一步进入暂存区的。

```bash
git switch main
git checkout feature -- timeout.yaml
git status --short
git diff --cached
git branch --show-current
git restore --source=HEAD --staged --worktree -- timeout.yaml
git status --short
```

应先看到 `A  timeout.yaml`，当前分支仍是 main。最后的 restore 让这个文件与 HEAD 一致，因 A 中还没有该文件，练习用的副本会被移除，原件仍在 feature。真实项目中先检查本地修改，恢复会覆盖目标路径。只想阅读内容时，用 `git show feature:timeout.yaml` 即可。

<a id="s02"></a>

## 02 · 快进合并与保留合并节点

**方向口诀**　先切到接收改动的分支，再把来源分支写在 `git merge` 后。我们保留 main 作为起点，让 `ff-demo` 和 `merge-demo` 分别扮演接收方。

```text
A ── B ── C
↑         ↑
main      feature
```

### Fast-forward 快进

```bash
git switch -c ff-demo main
git merge --ff-only feature
git log --oneline --graph --decorate
git rev-parse --short ff-demo
git rev-parse --short feature
```

A 是 C 的祖先。接收分支可以直接从 A 移到 C，最后两行 ID 相同。B、C 原样保留，没有额外的合并提交。**快进说的是分支指针能直接向前移动**，与提交数量、改了几个文件无关。

### 即使可以快进，也要留下合并记录

```bash
git switch -c merge-demo main
git merge --no-ff feature -m "M 合入超时和指标功能"
git log --graph --oneline --decorate
git show -s --format='%h 的父提交 %p' HEAD
git log --first-parent --oneline
```

```text
快进后      A ── B ── C  (ff-demo, feature)

保留合并    A ───────── M  (merge-demo)
             \         /
              B ───── C  (feature)
```

M 有两个父提交。第一个是合入前的 A，第二个是来源 C。用 `git show -s --oneline HEAD^1` 和 `git show -s --oneline HEAD^2` 分别确认。`--first-parent` 只沿第一条父链回看，所以主线视角是 M、A，适合看一次次合入的功能。

| 选项 | 能快进时 | 已分叉时 |
|---|---|---|
| `--ff` | 快进 | 尝试创建合并提交 |
| `--ff-only` | 快进 | 拒绝合并，接收分支不动 |
| `--no-ff` | 创建合并提交 | 尝试创建合并提交 |

表中假设来源有尚未合入的提交。来源已经是当前提交的祖先时，通常显示 `Already up to date`。

<a id="s03"></a>

## 03 · merge --squash 为什么还要再 commit

```bash
git switch -c squash-demo main
git merge --squash feature
git status --short
git diff --cached --stat
git log -1 --oneline
```

这时超时和指标两个文件都进了暂存区，HEAD 仍是 A。检查后再创建提交 S。

```bash
git commit -m "S 增加超时限制并开启指标"
git log --oneline --graph --decorate squash-demo feature
git diff --stat feature squash-demo
git log --oneline squash-demo..feature
```

```text
A ── S        (squash-demo)
 \
  B ── C      (feature)
```

倒数第二条命令没有输出，表示两个版本的文件一致。最后一条却列出了 C 和 B，因为沿着 S 的父链只能回到 A。**文件相同，提交的祖先关系不同。** 这也解释了为什么 squash 合入后，`git branch --merged squash-demo` 可能没有列出 feature。

如果一个 PR 里有十次小修，团队只想在主线上保留一条可回滚记录，可以用 squash。合入后，下个功能从更新后的主线另开分支，避免在原分支上继续堆提交，导致评审时又看到旧提交。

<a id="s04"></a>

## 04 · 主线也动了，merge 和 rebase 怎么选

让主线单独提交 D。D 只改副本数，B 和 C 都是新增文件。先预测一下，没有文件冲突，还能快进吗？

```bash
git switch main
printf 'replicas: 4\n' > api.yaml
git add api.yaml
git commit -m "D 主线扩容到 4"
git log --oneline --graph --decorate main feature
git merge-base main feature
```

```text
A ── D        (main)
 \
  B ── C      (feature)
```

单独执行下一条，预期报错 `Not possible to fast-forward`。D 不在 C 的祖先链上，所以即使文件互不重叠也不能快进。这次拒绝没有进入冲突状态，无需 abort。

```bash
git merge --ff-only feature
```

### 路线一，保留原来的分叉

```bash
git switch -c integrate main
git merge --ff feature -m "N 将功能合入已扩容的主线"
git log --graph --oneline --decorate
```

N 的两个父提交分别是 D、C，原来的 B 和 C 没变。适合需要保留协作历史的分支。

### 路线二，把个人提交重放到最新主线

```bash
git switch -c replay feature
git -c rebase.updateRefs=false rebase main
git log --graph --oneline --decorate
git range-diff base..feature main..replay
git switch -c linear main
git merge --ff-only replay
git diff --stat integrate linear
```

```text
merge      A ── D ───── N   (integrate)
            \          /
             B ────── C     (feature)

rebase     A ── D ── B′ ── C′  (replay, linear)
            \
             B ────── C        (feature，保留的原分支)
```

这里的核心命令是 `git rebase main`。练习中加上 `-c rebase.updateRefs=false`，保证即使全局开启了自动更新其他分支，作为对照的 feature 和 ff-demo 也留在原处。该选项只对这一次命令生效。

rebase 处理的是当前分支 replay，在 D 后重新应用 B、C 的改动。父提交变了，ID 也随之变化。`range-diff` 会把 B 对应到 B′、C 对应到 C′，本例中两行都应显示 `=`。最后一次 diff 没有输出，说明两条路线得到的文件一致。

真实项目中，先 `git fetch origin` 再在自己的功能分支执行 `git rebase origin/main`。如果旧提交已被其他人引用，改写历史会让他们的分支与远端分叉。共享分支优先按团队约定合并。个人分支确需更新已推送的历史时，先核对远端是否有别人新增的提交，再考虑 `--force-with-lease`。它会检查远端引用是否符合预期，不能替代协作确认。

<a id="s05"></a>

## 05 · 交互式 rebase 里也有 squash，和第三节有什么区别

第三节把整条功能分支的净变化交给接收方，feature 仍指向 C。这一节在个人分支上整理提交本身。假设你想保留两个独立功能 B 和 C，但后来发现 B 的超时值应该是 15 秒。怎么把修正放回 B，又不把指标功能揉进去？

```bash
git switch -c tidy feature
printf 'timeoutSeconds: 15\n' > timeout.yaml
git add timeout.yaml
git commit --fixup=HEAD~1
git log --oneline base..HEAD
```

创建修正提交前 HEAD 是 C，`HEAD~1` 是它的第一代父提交 B。`--fixup` 生成一条标题以 `fixup!` 开头的提交。现在历史是 B、C、修正。用交互式 rebase 让 Git 帮你把修正挪到 B 后面。

```bash
git -c rebase.updateRefs=false rebase -i --autosquash base
```

打开的待办列表按**从旧到新**排列。ID 因人而异，不要把示意字母复制进去。

```text
pick   <B> B 修复请求没有超时限制的问题
fixup  <修正> fixup! B 修复请求没有超时限制的问题
pick   <C> C 开启实验性指标
```

确认顺序，保持默认内容并保存退出。Vim 按 Esc，输入 `:wq` 后回车。Nano 按 Ctrl+O、回车，再按 Ctrl+X。想手动练习 squash，可以在新建的练习分支上重做这一节，把第二行的 `fixup` 改成 `squash`，保存后会再打开一次提交说明编辑器。

| 指令 | 用在当前这一行的效果 |
|---|---|
| `pick` | 保留这次提交 |
| `reword` | 保留改动，重新写提交说明 |
| `edit` | 暂停，允许修改或拆分这次提交，处理完再 `git rebase --continue` |
| `squash` | 并入上一条保留的提交，允许合并编辑两条说明 |
| `fixup` | 并入上一条保留的提交，默认丢弃本条说明 |
| `drop` | 移除这条提交及其改动，后续依赖它的提交可能冲突 |

```bash
git log --oneline --reverse base..tidy
git show tidy~1:timeout.yaml
git diff feature tidy
```

**验收**　只剩两条功能提交。第一条里已经是 15 秒，第二条仍独立添加指标。和 feature 相比，唯一差异是 10 秒改成了 15 秒。即使第二条改动没变，由于父提交变了，它的 ID 也会变化。

<a id="s06"></a>

## 06 · cherry-pick 只带走稳定版需要的修复

稳定版从 D 分出，只需要修复超时，暂时不发布实验性指标。直接合并 tidy 会同时带来两个功能。先列出候选，再挑第一条。

```bash
git switch -c release main
git log --reverse --oneline base..tidy
git show --stat tidy~1
git cherry-pick -x tidy~1
git ls-files
cat api.yaml timeout.yaml
git log -1 --format='%B'
```

**验收**　只有 `api.yaml` 和 `timeout.yaml`，分别是 4 个副本和 15 秒超时。提交消息末尾记录了来源 ID。这里挑选的是 tidy 上修正后的 B，如果误选 `feature~1`，就会带来原先的 10 秒版本。

挑多个提交时，先确认依赖。以下是不同场景的写法，无需在上面的仓库继续执行。

| 要带走的内容 | 命令示意 |
|---|---|
| 两个独立修复，先 X 后 Y | `git cherry-pick X Y` |
| 线性历史中从 X 到 Y，包含两端，且 X 有父提交 | 先用 `git log --reverse --oneline X^..Y` 核对，再用 `git cherry-pick X^..Y` |
| 只想先应用改动、检查后统一提交 | `git cherry-pick -n X Y`，检查 `git diff --cached`，再手动 commit |

注意 `X..Y` 不含 X。历史里有合并节点时，范围可能纳入侧分支提交，建议逐个确认 ID。即使没有文本冲突，修复仍可能依赖其他代码，回移后要跑稳定版的测试。

<a id="s07"></a>

## 07 · 冲突时按正在执行的操作处理

先看 `git status`，再用 `git diff --name-only --diff-filter=U` 找出冲突文件。逐个编辑并移除冲突标记，`git add <文件>` 后用 `git diff --cached --check` 和测试确认结果。

| 当前操作 | 解决后继续 | 放弃本次操作 |
|---|---|---|
| 普通 merge | `git merge --continue` | `git merge --abort` |
| rebase | `git rebase --continue` | `git rebase --abort` |
| cherry-pick | `git cherry-pick --continue` | `git cherry-pick --abort` |

rebase 或连续 cherry-pick 可能逐条停下来。`--skip` 会跳过当前提交的改动，确认这次改动确实不需要时再用。`merge --squash` 不记录普通 merge 的 `MERGE_HEAD`，解决冲突后用 `git commit` 收尾。开始前保持工作区干净，便于识别哪些变化来自这次操作。

<a id="s08"></a>

## 08 · 用提交图做一次自测

先遮住后两列，猜每个接收分支会在 A 之外多出多少条提交，再执行下面的命令。按默认练习路线，结果应当如下。

| 分支 | 相对 base 的提交数 | 为什么 |
|---|---:|---|
| ff-demo | 2 | 快进，B、C 原样保留 |
| merge-demo | 3 | B、C 加一个双父合并提交 M |
| squash-demo | 1 | 只新增普通提交 S |
| integrate | 4 | D、B、C 加合并提交 N |
| linear | 3 | D 后接重放的 B′、C′ |
| tidy | 2 | 修正合入 B，C 仍独立 |
| release | 2 | D 加挑选来的超时修复 |

```bash
for branch in ff-demo merge-demo squash-demo integrate linear tidy release
do
  printf '%s ' "$branch"
  git rev-list --count "base..$branch"
done
git log --graph --oneline --decorate --all
```

**思考**　如果团队要求主线历史线性，是否只能 squash？不一定。保留每个有意义的提交时，可以先在个人分支 rebase，再快进合入。希望每个 PR 只留下一个回滚点时，可以 squash。若发布分支只要其中一个修复，先看它是否有独立提交以及依赖是否齐备，再决定能否 cherry-pick。

---

[← 上一篇 · Git 日常操作与团队协作](Git操作实战.md) · [本单元目录](../../CATALOG.md#unit-01) · [下一篇 · 进程、线程与协程 →](../操作系统/进程线程协程.md)
