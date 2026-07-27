# Git Worktree Demo

This file was created inside the `feature/worktree-demo` worktree.

Key idea:
- A branch is a line of history.
- A worktree is a separate directory that checks out one branch.
- Multiple worktrees let different branches exist on disk at the same time.

Agent intuition:
- One agent can work in one worktree.
- Another agent can work in another worktree.
- Their uncommitted files do not overwrite each other because they are in different directories.
