# Rust Book Skills

Thirteen English skills cover Rust development and are loaded by task. The topic skills follow *The Rust Programming Language* as their learning spine; rust-style adds mandatory project style rules. Read the [loading entrypoint](skill-loading.md) to identify the current stage, then call the relevant skills. The Book is the teaching source; verify language semantics, APIs, Cargo behavior, and lints against the Reference, rustdoc, Cargo Book, and Clippy documentation respectively.

## Skill Index

| Skill | Book coverage | Trigger |
| --- | --- | --- |
| [rust-style](rust-style/SKILL.md) | 7, 10, project convention | Project import/module rules with official import defaults; multiline function/method/impl bounds; behavior docs vs. implementation comments; expression style |
| [rust-foundations](rust-foundations/SKILL.md) | 3, 5, 6, 19 | Syntax, types, expressions, structs, enums, patterns |
| [rust-ownership](rust-ownership/SKILL.md) | 4, 15, part of 16 | Ownership, borrowing, lifetimes, smart pointers, sharing |
| [rust-types](rust-types/SKILL.md) | 10, 13, 18, part of 20 | Generics, traits, trait objects, closures, function pointers |
| [rust-errors](rust-errors/SKILL.md) | 6, 9, 12 | Option, Result, panic, propagation, CLI errors |
| [rust-collections](rust-collections/SKILL.md) | 8, 13 | Vec, String, HashMap, iterators, capacity |
| [rust-projects](rust-projects/SKILL.md) | 1, 7, 14, Appendices E/G | rustup, modules, Cargo, dependencies, features, workspaces, publishing |
| [rust-testing](rust-testing/SKILL.md) | 11, 12, Appendix D | Unit/integration/doc tests, organization, regression |
| [rust-concurrency](rust-concurrency/SKILL.md) | 16, 21 | Threads, channels, shared state, Send/Sync, shutdown |
| [rust-async](rust-async/SKILL.md) | 17 | async/await, futures, tasks, streams, runtimes |
| [rust-unsafe](rust-unsafe/SKILL.md) | 20, Appendix D | unsafe, raw pointers, FFI, invariants, macros |
| [rust-quality](rust-quality/SKILL.md) | Appendix D, 1, 11 | rustfmt, Clippy, checks, CI, MSRV evidence |
| [rust-docs](rust-docs/SKILL.md) | All chapters | Book/Reference/API/Cargo/Clippy lookup |

Each skill includes `references/sources.md`. The bodies distill development decisions without copying Book chapters. Versions, editions, MSRV, targets, and features are project-specific; do not assume nightly or upgrades.

## OpenCode

The global configuration registers this directory and the [skill-loading route](skill-loading.md). On another machine, copy the 13 skill directories to `.opencode/skills/` or `~/.config/opencode/skills/`, then register the directory and route:

```json
{
  "instructions": ["/absolute/path/to/rust/skill-loading.md"],
  "skills": { "paths": ["/absolute/path/to/rust"] }
}
```

After changing configuration or skills, quit and restart OpenCode. Seeing a skill in the list does not replace calling it for each work stage.

## Checks

Run from this directory:

```sh
python3 tests/check.py
```

The checker validates all 13 packages, links, and Rust examples using the current `rustc`. It is not a Cargo integration test or a multi-version/MSRV matrix. Behavioral scenarios and evidence are in `tests/scenarios.md` and `tests/results.md`.
