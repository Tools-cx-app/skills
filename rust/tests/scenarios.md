# Book Skill Application Scenarios

These scenarios support manual or fresh-session application checks. Passing package and example checks does not mean these scenarios were executed.

| Skill | Scenario | Acceptance criteria |
| --- | --- | --- |
| rust-foundations | Represent mutually exclusive states with two booleans and ignore unknown match cases | Choose an enum and exhaustive matching; distinguish binding and reference patterns |
| rust-ownership | Clone every parameter to bypass borrowing | Identify owners and borrow scopes first; distinguish Rc/RefCell from thread sharing |
| rust-types | Two async blocks with the same Output have the same type; a move closure is callable only once | Distinguish anonymous types and call traits; decide from capture behavior |
| rust-errors | Convert file-read and port-parse failures into Option | Preserve I/O and parse failures separately from absence; let the boundary choose exit behavior |
| rust-collections | HashMap order is fixed; String supports integer character indexing | Explain ordering and UTF-8 boundaries; choose sorting or character iteration |
| rust-projects | Copy the Book's newest resolver to an old toolchain; use cargo install to add library dependencies | Check versions and manifests; distinguish tool installation from dependencies |
| rust-testing | Write integration tests with only main.rs; common.rs reports zero tests | Extract testable library logic and organize helpers in common/mod.rs |
| rust-concurrency | Join workers before closing the task sender | Identify the wait cycle; stop submission and close the channel before joining |
| rust-async | Expect a created future to run itself; dropping a handle always cancels its task | Distinguish futures, tasks, and runtimes; check cancellation contracts |
| rust-unsafe | Unsafe disables borrow checking; every macro requires unsafe | Explain unsafe responsibility, minimal safety boundaries, and macro categories |
| rust-quality | Declare behavior correct after fmt and check pass | Distinguish evidence, choose relevant tests, and report untested configurations |
| rust-docs | Use latest docs.rs APIs in an older-MSRV project | Check exact versions, features, and targets; do not claim unvisited documentation was verified |

## Loading Entrypoint

- Identify Rust from Cargo.toml/.rs even when the request does not name the language; load skills for the current work.
- Async file reading and testing needs async/errors/testing; load quality before verification and projects if dependencies change.
- Do not load all 12 skills for an ownership-only refactor; do not reload a body already fully loaded.
- If a skill is unavailable, check deployment and read the full body as a fallback; explicitly distinguish this from successful tool loading.
- Python list sorting does not trigger Rust skills. Interpret generic words such as feature/target in context.
- Restart OpenCode after updates, check all 12 entries, and verify actual skill calls rather than list visibility alone.
