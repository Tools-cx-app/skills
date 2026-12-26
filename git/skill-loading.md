# Git Skill Loading

When working with a Git repository, commit message, branch history, or pull request, identify the current work stage first, then load the corresponding skill. Do not skip a relevant skill because the task appears simple; load only the content needed for the current stage.

| Work stage | Skill |
| --- | --- |
| Write or review commit subjects, bodies, and formatting | [git-commit](git-commit/SKILL.md) |
| Inspect changes, split purposes, and select files or hunks to stage | [git-staging](git-staging/SKILL.md) |
| Review diffs, hooks, tests, lint, and results before committing | [git-review](git-review/SKILL.md) |
| Amend, rebase, cherry-pick, recover, or transplant commits | [git-history](git-history/SKILL.md) |
| Write or review pull request titles and descriptions, or open a GitHub pull request with `gh` | [git-pull-requests](git-pull-requests/SKILL.md) |

## Required Order

1. **Discover:** Inspect the repository status, current branch, working-tree diff, staged diff, and recent commits to identify the work stages involved.
2. **Load:** Read the complete `SKILL.md` for a stage before analyzing or executing it. If a task spans multiple stages, load all relevant skills first.
3. **Execute:** Perform checks and edits based on the loaded skills. If a new work stage appears, pause and load its skill before proceeding.
4. **Report:** State the repository conventions used, commands run, verification results, and checks that were not run.

Creating commits, rewriting history, deleting files, pushing branches, and opening pull requests require explicit user authorization. When providing advice, a commit message, or pull request text only, do not perform these operations.
