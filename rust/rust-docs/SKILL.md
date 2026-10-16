---
name: rust-docs
description: Use when Rust work requires checking Book explanations, language rules, standard-library APIs, exact crate versions, Cargo behavior, feature gates, editions, or offline documentation.
---

# Rust Documentation Lookup

## When to Use

Use for Rust decisions requiring authoritative evidence. The Book teaches, the Reference defines language semantics, rustdoc documents APIs, and Cargo/Clippy documentation describes tool behavior.

## Steps

1. Confirm rustc/cargo, MSRV, edition, target, exact crate versions, and features.
2. Choose the Book, Reference, Edition Guide, standard-library rustdoc, docs.rs, Cargo Book, or Clippy Book for the question.
3. Open the exact entry and check signatures, stability, features, cfg, Panics/Errors/Safety, and examples; search snippets are not evidence.
4. Offline, check local toolchain documentation, source, or caches and identify unverified claims; do not install or upgrade automatically.
5. Provide sources, version/configuration, contracts, conclusions, and limits. Rolling stable documentation does not prove historical MSRV behavior.

## Example

For “is this API available on MSRV 1.70?”, first check the project's actual version and target, then open the exact API entry under `https://doc.rust-lang.org/1.70.0/std/` and check stability and cfg. Do not rely solely on current stable documentation.

## Common Mistakes

- Simplified Book explanations do not replace the Reference or API contracts.
- docs.rs may display more features than the project enables.
- A stable type does not mean every associated method, trait implementation, or const use is stable on the target version.
- A 404 or missing search result does not prove an API is absent; versions, features, or targets may differ.

## Sources

[Rust Book](https://doc.rust-lang.org/book/), [Reference](https://doc.rust-lang.org/stable/reference/), [standard library](https://doc.rust-lang.org/std/), [Cargo Book](https://doc.rust-lang.org/cargo/), [Clippy Book](https://doc.rust-lang.org/stable/clippy/).
