# Git Worktree 实操学习教程

这份教程不是命令速查，而是一套可以照着做的练习。目标是让你亲手感受到：`branch` 是一条历史线，`worktree` 是把某条历史线展开成一个独立目录。

官方文档：<https://git-scm.com/docs/git-worktree.html>

## 0. 当前环境说明

当前主仓库目录：

```powershell
D:\learnWorktree
```

当前远端仓库：

```powershell
git@github.com:rookie2000/learnWorktree.git
```

因为这个 Windows 目录触发了 Git 的 `safe.directory` 保护，本教程里的命令统一写成：

```powershell
git -c safe.directory=D:/learnWorktree <command>
```

如果你后续想长期消除这个提示，可以单独学习 `git config --global --add safe.directory ...`，但本教程不依赖全局配置。

## 1. 先建立心智模型

普通分支切换：

```text
一个目录
  main
  feature/a
  feature/b
```

你每次 `checkout` 或 `switch`，同一个目录里的文件会变成另一个分支的样子。

worktree 模式：

```text
D:\learnWorktree             -> main
D:\learnWorktree-agent-docs  -> agent/docs-note
D:\learnWorktree-agent-exp   -> agent/experiment-note
```

每个分支有自己的目录。你不用在同一个目录里来回切分支，也不用为了切分支而 stash 当前改动。

记住这句话：

```text
branch 是历史线，worktree 是工作目录。
```

## 2. 检查当前仓库状态

进入主仓库：

```powershell
cd D:\learnWorktree
```

检查当前分支和状态：

```powershell
git -c safe.directory=D:/learnWorktree status --short --branch
```

预期看到类似：

```text
## main...origin/main
```

查看当前有哪些 worktree：

```powershell
git -c safe.directory=D:/learnWorktree worktree list
```

如果你接着上一轮学习，现在可能会看到：

```text
D:/learnWorktree             ... [main]
D:/learnWorktree-agent-docs  ... [agent/docs-note]
D:/learnWorktree-agent-exp   ... [agent/experiment-note]
```

这说明你已经有一个主 worktree 和两个临时 linked worktree。

## 3. 观察 linked worktree 的内部结构

进入 docs worktree：

```powershell
cd D:\learnWorktree-agent-docs
```

查看它绑定的分支：

```powershell
git -c safe.directory=D:/learnWorktree-agent-docs branch --show-current
```

预期：

```text
agent/docs-note
```

查看它的 `.git`：

```powershell
Get-Content -Raw -Encoding UTF8 .git
```

你会看到类似：

```text
gitdir: D:/learnWorktree/.git/worktrees/learnWorktree-agent-docs
```

重点：linked worktree 里的 `.git` 不是完整目录，而是一个指针文件。

继续看它的 Git 管理目录：

```powershell
git -c safe.directory=D:/learnWorktree-agent-docs rev-parse --git-dir
```

再看共享的 Git common dir：

```powershell
git -c safe.directory=D:/learnWorktree-agent-docs rev-parse --git-common-dir
```

你应该能观察到：

```text
自己的 git-dir:     D:/learnWorktree/.git/worktrees/learnWorktree-agent-docs
共享 common dir:    D:/learnWorktree/.git
```

结论：

```text
工作目录分开
HEAD 分开
暂存区/index 分开
对象库和历史共享
```

这就是 worktree 比重新 clone 更轻量的原因。

## 4. 练习：模拟两个 agent 并行工作

这一节会让两个 worktree 分别产生一个提交。

### 4.1 docs agent 写文档

进入 docs worktree：

```powershell
cd D:\learnWorktree-agent-docs
```

创建一个文件：

```powershell
New-Item -ItemType Directory -Force -Path notes
Set-Content -Encoding UTF8 -LiteralPath notes\agent-docs.md -Value @(
  '# Agent Docs Worktree',
  '',
  'This file simulates one agent improving documentation.',
  '',
  'Observation: this file exists only in the docs worktree until the branch is merged.'
)
```

检查状态：

```powershell
git -c safe.directory=D:/learnWorktree-agent-docs status --short --branch
```

预期：

```text
## agent/docs-note
?? notes/agent-docs.md
```

提交：

```powershell
git -c safe.directory=D:/learnWorktree-agent-docs add notes/agent-docs.md
git -c safe.directory=D:/learnWorktree-agent-docs commit -m "Add docs agent note"
```

### 4.2 experiment agent 做实验

进入 experiment worktree：

```powershell
cd D:\learnWorktree-agent-exp
```

创建一个文件：

```powershell
New-Item -ItemType Directory -Force -Path experiments
Set-Content -Encoding UTF8 -LiteralPath experiments\agent-experiment.txt -Value @(
  'Agent experiment worktree',
  '',
  'This file simulates a separate agent running an isolated experiment.',
  '',
  'Observation: this file exists only in the experiment worktree until the branch is merged.'
)
```

检查状态：

```powershell
git -c safe.directory=D:/learnWorktree-agent-exp status --short --branch
```

预期：

```text
## agent/experiment-note
?? experiments/agent-experiment.txt
```

提交：

```powershell
git -c safe.directory=D:/learnWorktree-agent-exp add experiments/agent-experiment.txt
git -c safe.directory=D:/learnWorktree-agent-exp commit -m "Add experiment agent note"
```

## 5. 回到 main，观察隔离效果

进入主仓库：

```powershell
cd D:\learnWorktree
```

检查状态：

```powershell
git -c safe.directory=D:/learnWorktree status --short --branch
```

检查 docs agent 的文件是否出现在 main：

```powershell
Test-Path notes\agent-docs.md
```

检查 experiment agent 的文件是否出现在 main：

```powershell
Test-Path experiments\agent-experiment.txt
```

在合并前，两个结果都应该是：

```text
False
```

这说明两个 agent 的改动还没有污染主分支。

## 6. 推送两个 agent 分支

推送 docs 分支：

```powershell
cd D:\learnWorktree-agent-docs
git -c safe.directory=D:/learnWorktree-agent-docs push -u origin agent/docs-note
```

推送 experiment 分支：

```powershell
cd D:\learnWorktree-agent-exp
git -c safe.directory=D:/learnWorktree-agent-exp push -u origin agent/experiment-note
```

到 GitHub 上观察：远端现在应该有两个普通分支。GitHub 不知道你本地用了 worktree，它只看到普通 Git 分支和提交。

## 7. 在 main 里选择性合并

回到主仓库：

```powershell
cd D:\learnWorktree
```

查看历史：

```powershell
git -c safe.directory=D:/learnWorktree log --oneline --decorate --graph --all -10
```

合并 docs agent：

```powershell
git -c safe.directory=D:/learnWorktree merge agent/docs-note
```

检查文件：

```powershell
Test-Path notes\agent-docs.md
```

预期：

```text
True
```

此时你可以选择是否合并 experiment agent：

```powershell
git -c safe.directory=D:/learnWorktree merge agent/experiment-note
```

推送 main：

```powershell
git -c safe.directory=D:/learnWorktree push origin main
```

这里的关键理解是：多个 agent 可以并行产出分支，最后由主分支选择哪些要合并。

## 8. 清理 worktree 和临时分支

确认 worktree 状态：

```powershell
cd D:\learnWorktree
git -c safe.directory=D:/learnWorktree worktree list
```

移除 linked worktree：

```powershell
git -c safe.directory=D:/learnWorktree worktree remove D:/learnWorktree-agent-docs
git -c safe.directory=D:/learnWorktree worktree remove D:/learnWorktree-agent-exp
```

删除本地分支：

```powershell
git -c safe.directory=D:/learnWorktree branch -d agent/docs-note
git -c safe.directory=D:/learnWorktree branch -d agent/experiment-note
```

删除远端分支：

```powershell
git -c safe.directory=D:/learnWorktree push origin --delete agent/docs-note
git -c safe.directory=D:/learnWorktree push origin --delete agent/experiment-note
```

最后检查：

```powershell
git -c safe.directory=D:/learnWorktree worktree list
git -c safe.directory=D:/learnWorktree branch --list
git -c safe.directory=D:/learnWorktree status --short --branch
```

理想结果：

```text
只剩 D:/learnWorktree [main]
只剩 main 分支
main 和 origin/main 同步
```

## 9. 必须记住的限制

### 限制 1：同一个分支不能被两个 worktree 同时 checkout

如果你在主仓库里运行：

```powershell
cd D:\learnWorktree
git -c safe.directory=D:/learnWorktree checkout agent/docs-note
```

而 `agent/docs-note` 已经被 `D:\learnWorktree-agent-docs` 使用，Git 会拒绝：

```text
fatal: 'agent/docs-note' is already used by worktree at 'D:/learnWorktree-agent-docs'
```

这是保护机制。正确做法是：

```text
一个任务 -> 一个 worktree -> 一个分支
```

### 限制 2：不要手动删除 worktree 目录

优先用：

```powershell
git worktree remove <path>
```

如果你直接在文件管理器里删目录，Git 可能残留 worktree 管理信息。之后需要：

```powershell
git worktree prune
```

### 限制 3：依赖目录通常不共享

例如 Node 项目的 `node_modules`、Python 的 `.venv`、Rust 的 `target` 等，通常是每个 worktree 自己一份。代码历史共享，不代表运行环境完全共享。

## 10. 复盘题

先不要看答案，自己回答：

1. branch 和 worktree 的区别是什么？
2. 为什么 worktree 比重新 clone 一个仓库更轻量？
3. 为什么一个分支不能同时被两个 worktree 使用？
4. agent 并行时，为什么建议一个 agent 一个分支？
5. 合并前，为什么 main 看不到其他 worktree 的新文件？
6. GitHub 能看出来你本地用了 worktree 吗？

参考答案：

1. branch 是提交历史线，worktree 是某个分支对应的工作目录。
2. 因为 linked worktree 共享主仓库的 Git 对象库，不重新复制完整 `.git` 历史。
3. 为了避免两个工作目录同时移动同一个分支指针，造成状态混乱。
4. 因为每个 agent 的修改、暂存区、提交历史都能隔离，最后再选择性合并。
5. 因为其他 worktree 的文件只存在于对应分支，main 没合并前不会出现。
6. 不能。GitHub 只看到普通分支、提交和推送。

## 11. 常用命令速查

```powershell
# 查看 worktree
git worktree list

# 创建新 worktree 和新分支
git worktree add <path> -b <branch>

# 给已有分支创建 worktree
git worktree add <path> <branch>

# 删除 worktree
git worktree remove <path>

# 清理手动删除后残留的 worktree 元数据
git worktree prune

# 查看当前 worktree 的 Git 管理目录
git rev-parse --git-dir

# 查看共享 Git common dir
git rev-parse --git-common-dir
```

