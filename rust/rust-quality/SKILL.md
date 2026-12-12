---
name: rust-quality
description: Use when verifying Rust changes, running rustfmt, Clippy, tests, rust-analyzer, CI checks, or assessing MSRV and feature-matrix evidence.
---

# Rust Quality Verification

## When to Use

Use for tools discussed in Book Appendix D and chapters 1 and 11. Formatting, compilation, tests, lints, and MSRV checks provide different evidence.

## Steps

1. Read CI, toolchain, manifests, formatter, and Clippy configuration. Record actual rustc/cargo, edition, MSRV, target, and features.
2. Run the project's formatting, compilation, and relevant tests, then Clippy or rust-analyzer as needed. Check [rust-style](../rust-style/SKILL.md) as well: imports follow explicit project rules or the official Rust Style Guide defaults, which do not require a single merged tree per crate. Manually check function, method, and `impl` bounds and comment purposes; rustfmt does not move inline generic bounds into `where` clauses or determine whether a comment describes behavior or implementation rationale.
3. Verify valid feature combinations separately; all-features does not mean every platform or valid combination.
4. Before automatic fixes, confirm scope; review the diff and repeat affected checks. Do not default to `--fix` or toolchain upgrades.
5. Report commands, configurations, test counts, warnings, and unverified scope. Present unexecuted checks as suggestions only.

Appendix D distinguishes `cargo fmt`, `cargo fix`, `cargo clippy`, and rust-analyzer: formatting standardizes style, fix applies compiler suggestions, Clippy provides static diagnostics, and the language server supplies navigation, completion, and inline diagnostics. An IDE without errors does not replace CI. Report missing components rather than installing them automatically. Review automatic fixes, especially edition migrations, separately and retain the project's warning policy.

## Example

```sh
cargo fmt --all -- --check
cargo check
cargo test
cargo clippy
```

## Common Mistakes

- Formatting success does not prove compilation; compilation does not prove behavior.
- Clippy suggestions do not prove MSRV compatibility or performance; check categories and parameters for the installed version.
- `cargo clippy --fix` may expand the target scope; review automatic edits manually.
- `cargo test` does not cover unselected features, targets, or external environments.

## Sources

[Book Appendix D](https://doc.rust-lang.org/book/appendix-04-useful-development-tools.html), [Cargo test](https://doc.rust-lang.org/cargo/commands/cargo-test.html), [Clippy Book](https://doc.rust-lang.org/stable/clippy/), [rustfmt](https://github.com/rust-lang/rustfmt).
