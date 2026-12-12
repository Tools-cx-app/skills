---
name: git-history
description: Use when amending, rebasing, cherry-picking, reverting, recovering, or otherwise rewriting Git history.
---

# Git History Operations

History operations can change commit IDs, the working tree, or remote branches. First inspect `git status`, the current branch, its upstream relationship, and the relevant commits. Establish the operation's scope, conflict-handling approach, and whether the commits have already been pushed. Prefer recoverable steps and explain what will change before executing them.

## Edited History Preview and Confirmation

Before executing any operation that modifies or rewrites commit history, generate an **Edited History Preview** and present it to the user for confirmation. This includes amend, reword, reorder, squash, fixup, drop, rebase, cherry-pick, revert, and moving a branch to a different commit. A general request to edit history authorizes preparation of the preview; it does not replace confirmation of the concrete preview.

Prepare the preview using read-only inspection. Do not modify the working tree, index, commits, or branch refs just to generate it. Include:

- The target branch, current HEAD commit ID, base commit, affected commit range, and whether the commits have been pushed or shared.
- The current history and proposed history in an explicitly stated order, preferably oldest to newest. Map each original commit ID and subject to its proposed position and action: keep, edit, combine, drop, replay, or add.
- The complete proposed commit messages for new or edited messages, and the intended content changes for amended, split, combined, or added commits. Follow `git-commit` when drafting messages.
- Changes to parent relationships, merge structure, or branch pointers, and any expected effects on collaborators or remote history. Mark newly created commit IDs as pending; do not invent hashes or claim an unexecuted preview is a verified result.
- The planned commands, any expected conflicts or unresolved choices, and a recovery plan based on the original commit IDs. State explicitly if a force-push would be needed; approval of a local rewrite does not authorize pushing it.

After presenting the preview, stop and ask the user to confirm it. Wait for explicit confirmation before running any command that applies the proposed history changes. If the user requests revisions, update the preview and obtain confirmation of the revised version. If the target HEAD, affected history, or planned operation changes before execution, refresh the preview and obtain confirmation again.

## Execution and Verification

Unless the user explicitly requests it, do not run `git commit --amend`, `git rebase`, `git reset --hard`, force-push, or delete untracked files. Rewriting history on a shared branch requires explicit user confirmation. Do not bypass conflicts with skipped hooks, force flags, or discarded changes.

When conflicts occur, pause and list the conflicted files and the available next steps. After completing an amend, rebase, cherry-pick, or revert, check `git status`, `git log`, and the necessary tests, then report the new commit range and any unresolved issues.
