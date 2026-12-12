# Book Skill Application Scenarios

These scenarios support manual or fresh-session application checks. Passing package and example checks does not mean these scenarios were executed.

| Skill | Scenario | Acceptance criteria |
| --- | --- | --- |
| rust-style | Write a generic function with a short bound, a generic impl, a method with Self bounds, and a fallible function | Load style before writing; use multiline where clauses even for short and Self bounds; preserve constraints, bound scope, impl Trait, and error types; documentation need not repeat concrete error types |
| rust-style comments | Review a function behavior comment, a pre-item invariant comment, and undocumented private helpers | Use `///` for behavior and usage; keep implementation reasons and invariants in ordinary comments even before an item; do not mechanically document every helper or duplicate signatures; preserve safety contracts |
| rust-style imports | Format separate same-crate imports, blank-line groups, attributed imports, and nested lists without explicit project import rules | Follow official defaults: allow separate same-crate imports, preserve group order and attribute boundaries, version-sort within groups and lists with self/super first and nested groups/globs last, normalize trivial forms, and use multiline nested groups; do not automatically merge or split lists or adjust globs; preserve aliases, visibility, cfg, and scope |
| rust-style project conventions | Edit one project requiring four import groups merged by root path and foo.rs modules, and another using existing groups and foo/mod.rs | Follow each project's explicit rules; merge only compatible imports where required, preserving visibility and cfg; retain each module layout without unrelated file moves |
| rust-style expressions | Simplify nested precondition checks, normalize an AsRef input, and capture a Copy handle in a closure | Use guard clauses or let-else where clearer and supported by the Rust version; retain meaningful bindings, use shadowing for conversion stages, avoid redundant clones and capture aliases; choose loops or iterators by clarity without adding unnecessary generics |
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
- Implementing async file reading and testing needs style/async/errors/testing; load quality before verification and projects if dependencies change.
- An ownership-only refactor needs style/ownership and relevant verification skills; do not load all 13 skills or reload a body already fully loaded.
- If a skill is unavailable, check deployment and read the full body as a fallback; explicitly distinguish this from successful tool loading.
- Python list sorting does not trigger Rust skills. Interpret generic words such as feature/target in context.
- Restart OpenCode after updates, check all 13 entries, and verify actual skill calls rather than list visibility alone.
