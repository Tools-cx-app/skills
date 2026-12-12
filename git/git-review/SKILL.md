---
name: git-review
description: Use when performing a pre-commit review of staged changes, repository checks, hooks, tests, or commit results.
---

# Git Pre-Commit Review

Check that `git diff --cached` contains only the purpose of the current commit, and run `git diff --cached --check` to detect whitespace errors. Run the formatting, tests, lint, and generation steps required by the repository. Read the contribution guide, CI configuration, hooks, and project scripts first instead of guessing commands.

Classify checks as passed, failed, not run, or not applicable. Do not describe an unrun check as passing. After the commit completes, use `git show --stat --oneline HEAD` and `git status --short` to verify the commit contents and the remaining working-tree state.

## Results Reporting

Begin every results report or results file with an issue-count summary, before the detailed results. List the number of issues for each reported day in ascending numeric order (`day0`, `day1`, `day2`, and so on). Derive each count from the issues actually documented under that day's details; do not count passed checks as issues. Show `0` for a reported day with no issues, and ensure the summary counts match the detailed entries. Use a compact table with `Day` and `Issue count` columns or an equivalent structure in the requested output format.

When generating a results report or results file, organize entries by day, starting with `day0` and continuing downward in ascending numeric order: `day0`, `day1`, `day2`, and so on. Sort by the numeric suffix so that `day2` precedes `day10`. Use `day0` for the initial review day and subsequent labels for actual later review days; do not invent additional days to fill the report. Keep results from the same day together.

Each result must include a detailed `description` explaining the purpose of the check, the files or changes covered, the command and relevant configuration used, the observed outcome, and the evidence supporting its status. For failed checks, describe the failure and its effect on the review. For checks that were not run or are not applicable, explain why and identify any resulting verification limits. Do not use a bare status such as "passed" as the description or invent commands, observations, or evidence.

Keep the results report separate from commit message content; build and verification results must not be inserted into the commit subject, body, or trailers.

## Blocking Issues

If a hook fails, signing fails, conflicts occur, or the index contains unexpected files, stop the commit and report the blocking reason. Do not conceal the problem with `--no-verify`, force flags, or discarded changes.
