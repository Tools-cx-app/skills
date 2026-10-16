---
name: rust-projects
description: Use when Rust work involves rustup, Cargo.toml, packages, crates, modules, paths, visibility, workspaces, profiles, features, publishing, installation, editions, or dependency selection.
---

# Rust Projects and Cargo

## When to Use

Use for project decisions from package structure through building and publishing. Follow Book chapters 1, 7, and 14 and Appendices E/G.

## Steps

1. Read `rust-toolchain*`, `Cargo.toml`, `Cargo.lock`, `.cargo/`, CI, edition, and rust-version; do not assume toolchain upgrades.
2. Distinguish packages, crates, modules, paths, and visibility; make module boundaries reflect responsibilities.
3. Before implementing new functionality, search crates.io and check exact versions, MSRV, features, targets, licenses, and maintenance.
4. After loading this skill, follow exceptions when the user explicitly requests a custom implementation or forbids third-party dependencies, or the standard library or existing dependencies already suffice.
5. Review manifest and lockfile changes after workspace, resolver, feature, or profile edits; do not update the whole dependency graph without a request.
6. Before publishing or installing, check package names, binary entrypoints, documentation, licenses, versions, and the target toolchain.

## Project Operations

- `src/main.rs` is a conventional binary root and `src/lib.rs` a library root. Modules define naming and privacy boundaries; splitting files does not create crates. `use` imports paths and `pub use` re-exports public interfaces without arbitrarily bypassing privacy.
- Workspaces share a lockfile and typically a target directory, but member dependencies still need explicit declarations. Select packages with `-p`. The Book's resolver 3 example does not require older projects to adopt it; check Cargo version and edition.
- Development and release profiles are configurable strategies. Check optimization, debugging, and overflow settings separately. Consult the Cargo Book for feature and resolver details beyond the Book.
- Before publishing, check examples, `cargo doc`, package contents, and semver. `cargo publish` publishes to a registry and requires user authorization. `cargo install` installs binary tools rather than library dependencies. Custom `cargo-<name>` subcommands are external programs.

## Example

```sh
rustc --version --verbose
cargo --version
cargo metadata --no-deps --format-version 1 --frozen
cargo tree --help
```

## Common Mistakes

- Package names, crate names, and import names may differ.
- `--all-features` may enable incompatible configurations; it is not a complete test matrix.
- `rust-version` is a declaration, not completed MSRV verification.
- A failed network lookup means unverified, not that no suitable crate exists.

## Sources

[Book chapter 1](https://doc.rust-lang.org/book/ch01-00-getting-started.html), [chapter 7](https://doc.rust-lang.org/book/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html), [chapter 14](https://doc.rust-lang.org/book/ch14-00-more-about-cargo-and-crates-io.html), [Cargo Book](https://doc.rust-lang.org/cargo/).
