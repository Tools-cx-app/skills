---
name: git-history
description: Use when amending, rebasing, cherry-picking, reverting, recovering, or otherwise rewriting Git history.
---

# Git History Operations

History operations can change commit IDs, the working tree, or remote branches. First inspect `git status`, the current branch, its upstream relationship, and the relevant commits. Establish the operation's scope, conflict-handling approach, and whether the commits have already been pushed. Prefer recoverable steps and explain what will change before executing them.

Unless the user explicitly requests it, do not run `git commit --amend`, `git rebase`, `git reset --hard`, force-push, or delete untracked files. Rewriting history on a shared branch requires explicit user confirmation. Do not bypass conflicts with skipped hooks, force flags, or discarded changes.

When conflicts occur, pause and list the conflicted files and the available next steps. After completing an amend, rebase, cherry-pick, or revert, check `git status`, `git log`, and the necessary tests, then report the new commit range and any unresolved issues.
