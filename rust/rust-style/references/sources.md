# Sources

- [Book chapter 10: where clauses](https://doc.rust-lang.org/book/ch10-02-traits.html#clearer-trait-bounds-with-where-clauses).
- [Reference: where clauses](https://doc.rust-lang.org/reference/items/generics.html#where-clauses).
- [Rust Style Guide: where clauses](https://doc.rust-lang.org/style-guide/items.html#where-clauses).
- [Reference: documentation comments](https://doc.rust-lang.org/reference/comments.html#doc-comments).
- [Reference: use declarations](https://doc.rust-lang.org/reference/items/use-declarations.html).
- [Rust Style Guide: imports](https://doc.rust-lang.org/style-guide/items.html#imports-use-statements).

Import defaults follow the official Rust Style Guide, including its rules for preserving groups and avoiding automatic merging or splitting. Explicit target-project import rules take precedence over these defaults. Multiline `where` clauses for functions, methods, and generic `impl` blocks, `///` for function behavior and usage, and omission of redundant error-type annotations are this skill collection's conventions. Rust itself also permits inline bounds and ordinary comments; ordinary comments remain appropriate for implementation rationale and invariants.

## Project References

These repositories provide examples and local conventions, not language requirements. Their source also contains exceptions; use the skill's stated rules rather than assuming every file follows them.

- [fas-rs](https://github.com/shadow3aaa/fas-rs): [src/framework/config/mod.rs](https://github.com/shadow3aaa/fas-rs/blob/master/src/framework/config/mod.rs) illustrates multiline function bounds, input conversion, and a module interface built from private child modules and re-exports. [src/framework/scheduler/looper/mod.rs](https://github.com/shadow3aaa/fas-rs/blob/master/src/framework/scheduler/looper/mod.rs) illustrates state grouping and early exits. [src/framework/extension/api/mod.rs](https://github.com/shadow3aaa/fas-rs/blob/master/src/framework/extension/api/mod.rs) includes method-specific `Self` bounds.
- [Tessera](https://github.com/tessera-ui/tessera): [AGENTS.md](https://github.com/tessera-ui/tessera/blob/main/AGENTS.md) distinguishes behavior documentation from implementation rationale and defines local import and module-file rules. [scripts/check-imports.rs](https://github.com/tessera-ui/tessera/blob/main/scripts/check-imports.rs) enforces its four import groups and merging by root path. [tessera-ui/src/prop.rs](https://github.com/tessera-ui/tessera/blob/main/tessera-ui/src/prop.rs) illustrates multiline generic function and `impl` bounds. [crates/tessera-shard/src/router/controller.rs](https://github.com/tessera-ui/tessera/blob/main/crates/tessera-shard/src/router/controller.rs) illustrates behavior documentation alongside ordinary comments explaining lifetime constraints.

The projects use different module-file layouts and import policies. Keep those choices local to the target project. Their platform, dependency, lint, and framework architecture choices are outside this style skill's scope.
