# Learn Git Worktree

一个用于**实操学习 `git worktree`** 的个人学习仓库。

这里不是命令速查，而是一套"照着做就能学会"的练习：亲手创建 worktree、在多个 worktree 里模拟 agent 并行工作、验证隔离效果、选择性合并、最后清理，从而真正理解 `branch` 与 `worktree` 的区别，以及 agent 并行工作时为什么常用"一任务一 worktree 一分支"的模式。

## 核心心智模型

```text
branch 是历史线，worktree 是工作目录。
```

- **普通分支切换**：一个目录来回 `checkout`，文件会变成另一个分支的样子，切分支前可能还要 `stash`。
- **worktree 模式**：每个分支拥有独立的目录，文件、暂存区、HEAD 各自分开，互不干扰，无需 stash。

```text
D:\learnWorktree             -> main
D:\learnWorktree-agent-docs  -> agent/docs-note
D:\learnWorktree-agent-exp   -> agent/experiment-note
```

多个 linked worktree 共享同一个 Git 对象库（common dir），所以比重新 clone 一个仓库更轻量。

## 仓库结构

| 路径 | 说明 |
| --- | --- |
| `docs/git-worktree-practice-guide.md` | 实操学习教程（核心内容，建议按顺序做完） |
| `notes/worktree-demo.md` | 第一次实操留下的学习笔记 |
| `notes/agent-docs.md` | 模拟 docs agent 在独立 worktree 中的产出 |
| `experiments/agent-experiment.txt` | 模拟 experiment agent 在独立 worktree 中的产出 |
| `prompt.txt` | 最初的学习目标（GBK 编码，中文） |

## 建议的学习路径

1. 阅读 [实操学习教程](docs/git-worktree-practice-guide.md)，按顺序完成每一节练习。
2. 在教程之外，用自己的仓库再走一遍"建 worktree → 并行产出 → 选择性合并 → 清理"的完整流程。
3. 完成后做一遍教程第 10 节的复盘题，检验自己的理解。

## 学习目标

- 理解 branch 和 worktree 的区别。
- 能自己创建、查看、提交、推送、合并、清理 worktree。
- 理解 agent 并行工作时为什么常用"一任务一 worktree 一分支"的模式。

## 当前状态

- 主分支：`main`，与 `origin/main` 同步（远端：`git@github.com:rookie2000/learnWorktree.git`）。
- 教程中用于练习的两个 linked worktree（`agent/docs-note`、`agent/experiment-note`）已完成练习并清理干净。
- 学习进度：教程的完整流程已实操过一轮，两个 agent 分支的产出均已选择性合并回 `main`。

## 环境说明

- 主仓库目录：`D:\learnWorktree`。
- 该目录已加入 Git 全局 `safe.directory`，所以教程中的命令可以直接写成普通 `git` 命令。
- 如果在其他机器或新建 worktree 后遇到 `detected dubious ownership`，执行：

```powershell
git config --global --add safe.directory <仓库路径>
```

## 常用命令速查

```powershell
git worktree list                      # 查看 worktree
git worktree add <path> -b <branch>    # 创建新 worktree 和新分支
git worktree add <path> <branch>       # 给已有分支创建 worktree
git worktree remove <path>             # 删除 worktree
git worktree prune                     # 清理手动删除后残留的元数据
```

详细内容见 [实操学习教程](docs/git-worktree-practice-guide.md)。
