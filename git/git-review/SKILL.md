---
name: git-review
description: Use when performing a pre-commit review of staged changes, repository checks, hooks, tests, or commit results.
---

# Git Pre-Commit Review

Check that `git diff --cached` contains only the purpose of the current commit, and run `git diff --cached --check` to detect whitespace errors. Run the formatting, tests, lint, and generation steps required by the repository. Read the contribution guide, CI configuration, hooks, and project scripts first instead of guessing commands.

Classify checks as passed, failed, not run, or not applicable. Do not describe an unrun check as passing. After the commit completes, use `git show --stat --oneline HEAD` and `git status --short` to verify the commit contents and the remaining working-tree state.

If a hook fails, signing fails, conflicts occur, or the index contains unexpected files, stop the commit and report the blocking reason. Do not conceal the problem with `--no-verify`, force flags, or discarded changes.
