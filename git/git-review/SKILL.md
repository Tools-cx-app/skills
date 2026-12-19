---
name: git-review
description: Use when performing a pre-commit review of staged changes, repository checks, hooks, tests, or commit results.
---

# Git Pre-Commit Review

Check that `git diff --cached` contains only the purpose of the current commit, and run `git diff --cached --check` to detect whitespace errors. Run the formatting, tests, lint, and generation steps required by the repository. Read the contribution guide, CI configuration, hooks, and project scripts first instead of guessing commands.

Classify checks as passed, failed, not run, or not applicable. Do not describe an unrun check as passing. After the commit completes, use `git show --stat --oneline HEAD` and `git status --short` to verify the commit contents and the remaining working-tree state.

## Results Reporting

Begin every results report or results file with an issue-count summary, before the detailed results. If the review uses day labels, include the number of issues associated with each reported day; this summary is metadata and must not determine the order of the detailed results. Derive each count from the issues actually documented in the report; do not count passed checks as issues. Show `0` for a reported day with no issues, and ensure the summary counts match the detailed entries. Use a compact table with `Day` and `Issue count` columns or an equivalent structure in the requested output format.

Do not order detailed results by `day0`, `day1`, or any other day label. For each security issue, query authoritative sources such as the vendor's advisory, the relevant CVE record, or NVD for a published CVSS score. Verify that the advisory applies to the affected component, version, and issue. Record the CVSS version, numeric base score, severity, vector when available, source URL, and lookup date. Sort detailed issue entries by numeric CVSS base score in descending order; use a stable issue identifier to break ties. Do not use the day label as a primary or tie-breaking sort key. Do not silently combine different CVSS versions; use the same version where available and identify any mixed-version comparison explicitly.

Issues with no verifiable CVSS score go after scored issues and must state why the score could not be verified, including missing published scores or unavailable lookup access. For non-security findings such as build or formatting failures, mark CVSS as not applicable and include them after scored issues. Do not calculate or invent a score to fill a missing published value, and do not omit an issue merely because it lacks a score.

Keep the original day label as metadata on each issue when it is available, but do not group or reorder results by day. Do not invent a day label or a CVSS score. If multiple authoritative sources disagree, prefer the vendor or official advisory for the affected component, record the disagreement, and explain which score controls the ordering.

Each result must include a detailed `description` explaining the purpose of the check, the files or changes covered, the command and relevant configuration used, the observed outcome, and the evidence supporting its status. For failed checks, describe the failure and its effect on the review. For checks that were not run or are not applicable, explain why and identify any resulting verification limits. Do not use a bare status such as "passed" as the description or invent commands, observations, or evidence.

Keep the results report separate from commit message content; build and verification results must not be inserted into the commit subject, body, or trailers.

## Blocking Issues

If a hook fails, signing fails, conflicts occur, or the index contains unexpected files, stop the commit and report the blocking reason. Do not conceal the problem with `--no-verify`, force flags, or discarded changes.
