# Rust Skill Loading

When handling a Rust project or Rust question, call `skill` for the relevant work before analysis, design, conclusions after file reads, edits, or commands. Rust signals include `.rs`, `Cargo.toml`, `Cargo.lock`, `rust-toolchain*`, `.cargo/`, `build.rs`, `rustc`, `cargo`, `rustup`, `rustfmt`, `clippy`, edition, MSRV, crate, feature, workspace, target, async/await, unsafe, trait, or macro. Availability, descriptions, memory, and prior familiarity do not count as loading; do not reload a skill already fully loaded in the current context.

| Work | Skill |
| --- | --- |
| Basic syntax, types, patterns, structs, enums, control flow | rust-foundations |
| Moves, borrowing, lifetimes, smart pointers, Drop, shared ownership | rust-ownership |
| Generics, traits, closures, trait objects, function pointers | rust-types |
| Option/Result, panic, error boundaries and propagation | rust-errors |
| Vec/String/HashMap, iteration, capacity, counting | rust-collections |
| Packages, modules, dependencies, Cargo, features, workspaces, publishing | rust-projects |
| Unit/integration/doc tests, test organization, regressions | rust-testing |
| Threads, channels, Send/Sync, shared state, thread pools | rust-concurrency |
| async/await, futures, tasks, streams, runtimes | rust-async |
| unsafe, raw pointers, FFI, safety invariants, macros | rust-unsafe |
| rustfmt, Clippy, compilation, CI, verification, MSRV checks | rust-quality |
| Book, Reference, Edition Guide, API and tool documentation | rust-docs |

## Required Order

1. **Discover:** identify every Rust work stage from the request, files, commands, and code before errors appear.
2. **Load:** call every relevant skill before entering that stage's analysis, design, comparison, or edit. Load all matching skills before a stage that spans multiple rows.
3. **Execute:** use the loaded skill bodies as the basis for the stage. Do not skip loading because the task is simple, the user did not name a skill, or an exception seems likely.
4. **Supplement:** when project reading reveals a new stage, pause and load the newly relevant skill before acting. For example, load rust-projects before changing features and rust-testing/rust-quality before verification.

Load only relevant skills; do not load all 12 for every Rust task. An async file read followed by tests needs rust-async, rust-errors, and rust-testing, plus rust-quality before verification and rust-projects if dependencies change. A task about ownership alone does not need unrelated skills.

If a required skill is unavailable, pause and check its path, `SKILL.md`, permissions, and whether a restart is needed. If the file is readable, read the complete body as a fallback and explicitly state that the skill tool failed and the file was used instead. A description-only read is not a loaded skill. If the body cannot be obtained, report the missing skill and follow existing project instructions without claiming it was applied. After changing routes, skills, or configuration, quit and restart OpenCode; an old session is not a reload.
