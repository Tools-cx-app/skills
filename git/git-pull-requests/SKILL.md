---
name: git-pull-requests
description: Use when creating GitHub pull requests with the gh CLI or writing, revising, or reviewing their titles and descriptions.
---

# GitHub Pull Requests

When the user asks to open a pull request, create it directly with `gh pr create` and return its URL. If the user only wants a title, description, or review, provide the text without publishing anything. A request to open a draft PR means create it with `--draft`.

## Gather evidence

1. Identify the target repository and source branch with `git remote -v`, `git status --short --branch`, and `gh repo view --json nameWithOwner,defaultBranchRef`. Honor the requested base branch, then project instructions, then `branch.<branch>.gh-merge-base`, then the target repository's default branch. Do not assume `origin` is the target or `main` is the base.
2. Read the root `CONTRIBUTING.md` and any contribution guides along the changed paths. Look for `pull_request_template.md` and `PULL_REQUEST_TEMPLATE/` in the repository root, `.github/`, and `docs/`, including case variants. Use the applicable template from the target repository. Follow explicit rules over historical examples.
3. Inspect the entire proposed change using current Git refs for the base and head: `git log --oneline "$base_ref..$head_ref"` and `git diff "$base_ref...$head_ref"`. Describe the net effect, not just the latest commit. Exclude staged and unstaged work. If the comparison is empty, do not create a PR.
4. Inspect recent titles with `gh pr list --repo "$repo" --state merged --limit 10 --json number,title`. Read relevant examples with `gh pr view <number> --repo "$repo" --json title,body`. Prefer changes in the same area over unrelated or automated PRs. Use relevant commit messages as secondary evidence if PR history is sparse.

## Write the title and description

Match the repository's language, scope, capitalization, punctuation, and use of Conventional Commits. Prefer one specific, outcome-focused title within 72 characters unless the project says otherwise. Avoid vague titles such as `Update files`.

Explain the problem, what changes for users, and why the chosen approach matters. Mention compatibility, risks, or migration steps only when relevant. Do not paste a commit list or narrate the diff file by file. Preserve required template sections and check only items supported by evidence. Without a template or consistent examples, use short paragraphs in plain prose.

Keep build, test, lint, and CI results out of the title and description unless the user or project requires them. Report verification separately otherwise. Never invent results, issue numbers, or approvals. Use closing keywords such as `Fixes` only for a confirmed issue the PR is intended to close.

## Create directly with GitHub CLI

Check authentication with `gh auth status` for the target host. Set `repo` to the target `OWNER/REPO`, `base` to the target branch, and `branch` to the plain source branch name. Use `head="$branch"` for the same repository or `head="user:$branch"` for a personal fork.

Check for an existing PR with `gh pr list --repo "$repo" --state open --base "$base" --head "$branch" --json url,headRepositoryOwner,headRepository`. Match the source repository as well as the branch. If a match exists, return its URL instead of creating a duplicate or editing it.

Verify that the remote source branch points to the reviewed commit before publishing. If it is missing or behind, push only with explicit authorization to the intended remote and branch. Do not create commits, fork, force-push, or rewrite history to open a PR. If the target is ambiguous or publication is blocked, report the specific blocker.

Pass the finished title and multiline description as literal data. Run the command rather than opening a browser, relying on `--fill`, or stopping at a suggested command:

```bash
printf '%s\n' "$description" | gh pr create --repo "$repo" \
  --base "$base" --head "$head" --title "$title" --body-file -
```

Add `--draft` when requested. Return the URL printed by `gh` on success. If creation has an uncertain outcome, check for an existing PR before retrying.
