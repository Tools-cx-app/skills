# Rebuild Verification

Date: 2026-10-16. At the user's request, all 12 skills and supporting documents were rewritten in the existing rust/ directory without retaining old skill bodies or historical test conclusions.

## Checks Executed During the Rebuild

- Read local book/src/SUMMARY.md and selected sections on the introduction, async/Future/Pin, traits, macros, test organization, workspaces, error decisions, tools, and shutdown. The entire Book and all listings were not reviewed word for word.
- Initial compilation found a missing output-reference lifetime in the collections example. The signature was corrected to use the input strings' lifetime, and the check then passed.
- Compiled and ran nine complete examples using the current rustc. The example containing #[test] was also compiled with --test; its single test passed.
- All 12 frontmatters, descriptions, required sections, source files, relative links, and the skill directory set passed validation.
- A fresh OpenCode process resolved the expected directory/route and discovered all 12 skills. Only selected names and path assertions were printed, not the full configuration.
- git diff --check passed. New skills and tests were uncommitted; no commit or push was made.

## Environment and Limits

- rustc 1.101.0-nightly (0abfedbc7 2026-10-02), with edition2021 examples. This is not a minimum-version requirement or multi-version evidence.
- Shell/Cargo blocks were not executed in a target application; external URLs were not individually checked online.
- scenarios.md contains new acceptance cases; no independent-model behavioral experiment was run, so no behavioral RED/GREEN or zero-omission claim is made.
- The running OpenCode session retains its startup skill catalog. Restart to verify the new catalog and actual calls in that session.

## English Translation

All Markdown under rust/ was translated to English, including skill bodies, sources, README, loading instructions, scenarios, and this record. Skill names, paths, URLs, and Rust examples were preserved. The checker now expects English section headings.
