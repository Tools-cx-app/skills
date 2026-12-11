---
name: git-staging
description: Use when inspecting Git changes, splitting work into focused commits, or selecting files and hunks to stage.
---

# Git Staging

First run `git status --short` and `git diff`, and inspect `git diff --cached` when content is already staged. Confirm the current branch, conflict state, and source of the changes. Split changes into groups that can each be explained independently; keep unrelated formatting, debugging files, generated artifacts, and changes from other tasks out of the commit.

When staging, prefer specifying paths or using interactive staging (`git add <paths>`, `git add -p`); do not unconditionally use `git add -A`. After staging each group, inspect `git diff --cached` to confirm that every file and hunk serves the same purpose. If you find unexpected files, unresolved conflicts, or a hunk that cannot be safely split, stop and explain why.

Stage and commit only when the user has authorized creating a commit. When preparing recommendations only, leave the working-tree state unchanged.
