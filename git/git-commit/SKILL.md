---
name: git-commit
description: Use when writing, revising, or reviewing Git commit messages and commit structure.
---

# Git Commit Messages

Write commits that explain their purpose independently. Before drafting a candidate message, inspect repository evidence in the order below. When the evidence conflicts, follow explicit project rules first:

1. Find and read every applicable `CONTRIBUTING.md`. Start at the repository root; if the change is inside a subdirectory, also check contribution guides along that directory's path. Read requirements for commit format, language, subject length, body, issue references, and signatures. Also inspect the repository's commit template configuration and related documentation. If no applicable `CONTRIBUTING.md` exists, continue with the remaining evidence instead of assuming a convention.
2. Inspect the current changes to ensure the message describes the actual diff: run `git diff` and `git diff --cached` as applicable to the working tree and index. If the user only requests a message, do not stage files just to inspect them.
3. Inspect recent subject-line conventions by running `git log -10 --oneline` (add more entries or use `--decorate` when needed). Recent commits may come from different subprojects or automation; do not treat a single outlier as a project rule.
4. Inspect the full content of one or more relevant commits. For the recent commit most closely related to the current change, run `git show --format=fuller --stat <commit>`; when you need to determine the complete format of the subject, body, footer, or signature, run `git show --format=fuller --no-patch <commit>`. You may also run `git show <commit>` to inspect code context related to the current change. Use only commits relevant to the current project and directory as style evidence.
5. Combine explicit documentation, recent subjects, and complete commit examples to determine the commit language, whether Conventional Commits are used, scope, punctuation, body, and footer format. If history conflicts with documentation, follow the documentation. If neither establishes a convention, use a concise, specific, consistent default format and state that it is based on the available evidence.

The subject line should accurately describe the resulting behavior or outcome, avoid vague phrases such as `update` or `fix stuff`, and preferably stay within 72 characters. Follow the project's required tone; when none is specified, use direct and specific verbs. Add a body only when it needs to explain motivation, user impact, compatibility, constraints, or migration details. Separate the body with a blank line and do not restate the entire diff.

Never include build or verification results in commit content: this applies to the subject, body, and trailers, and includes the status or outcome of builds, tests, lint, formatting, and CI. Report those results separately outside the commit message when needed. A commit may describe a build-related code change as its purpose (for example, `Fix build with the updated compiler`), but must not claim that a build or check passed or failed as validation evidence (for example, `Tests: passed`).

Keep commit content in plain prose. Do not use `-`, `--`, `*`, numbered lists, repeated punctuation, or decorative separators for bullets or visual formatting in the subject or body. Retain these characters only when they are part of a required literal, such as a command-line option, file name, identifier, issue reference, or repository-mandated format. Do not add Markdown-style lists merely to organize the commit body.

Prefer one candidate message that best matches the repository's style, and briefly explain the convention and evidence used (for example, the rules in `CONTRIBUTING.md` and consistent recent examples from `git log --oneline` / `git show`). If the rules are missing, history is too short, examples are unrelated, or evidence conflicts, state the uncertainty clearly. Do not invent issue numbers, breaking-change markers, signature lines, or trailers. Keep any build or verification results in the separate response, never in the proposed commit content. If the user only asks for a commit message, do not stage or commit anything.

Examples:

- `Fix retry logic after login token expiration`
- `fix(auth): retry expired access tokens`
