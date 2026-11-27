---
name: rust-style
description: Use when writing, modifying, or reviewing Rust code or examples to enforce mandatory style for grouped use imports, generic bounds, and function documentation comments.
---

# Rust Style

## When to Use

Load this skill whenever writing, modifying, or reviewing Rust code, including documentation examples. These are mandatory style rules, not optional readability suggestions. Apply them alongside the relevant Rust topic skills.

## Steps

1. For every function or method with explicit generic parameters, keep parameter names in `<...>` and put their bounds in a `where` clause. Do this even for one parameter with one short bound.
2. Put `where` on its own line after the signature and return type, aligned with `fn`. Indent each predicate by four spaces, put each predicate on a separate line, and end every predicate with a comma. Put the opening body brace on the next line, aligned with `fn`.
3. Move existing inline type and lifetime bounds into the clause when editing a function signature. Preserve the constraints, including `?Sized`, lifetime relationships, and associated type bounds; do not add bounds just to create a clause. Unconstrained generics and const parameters do not need an empty `where` clause.
4. Apply the same layout to free functions, methods, trait function declarations, and async functions. For a declaration without a body, place the semicolon after the final predicate instead of adding braces.
5. Use `///` for explanatory comments immediately preceding a function or method, including private functions. Place documentation before any attributes on that item. Do not use `//` or `/* ... */` for this purpose. Comments inside a function body may use `//`. Do not add documentation to every function solely to satisfy this rule.
6. Function documentation does not need explicit error-type annotations or a list of concrete `Error` types. Describe failure conditions when useful without repeating the error type already expressed by the signature. Preserve necessary `Result<T, E>` return types and error handling.
7. Organize `use` declarations using the mandatory import layout below.
8. Run the project's formatter when applicable, then inspect imports, signatures, and comments manually. Formatting alone does not ensure the required import grouping, move inline generic bounds into `where` clauses, or convert comments into documentation comments. Keep unrelated formatting changes outside the task's scope.

Use the Rust keyword `where` without a colon; the colon belongs between a bounded type or lifetime and its bounds. Join multiple bounds for one parameter with `+`. The bound placement rule concerns explicit generic parameters; do not change argument-position or return-position `impl Trait` solely for formatting.

## Import Layout

- Within the same scope, merge imports from the same crate into one nested `use` tree. Preserve separate declarations when their visibility, attributes, or `cfg` conditions differ.
- Put standard-library imports first, then a blank line, then third-party crate imports. Keep third-party crates together without blank lines between them, ordered by crate name.
- For a crate with several module paths, expand the outer braces over multiple lines. Indent each direct child by four spaces and add a trailing comma after every child. Keep short nested groups on one line, and leave a single imported path unwrapped.
- At each level, put `self` first, then uppercase-leading names before lowercase-leading names, sorting names within each group; put `*` last.
- Preserve imported names, aliases, visibility, and scope. Grouping imports does not require introducing wildcard imports; retain existing globs when appropriate.

Example layout (import fragment with third-party dependencies):

```text
use std::{
    fmt::{self, Debug},
    sync::{Arc, atomic::AtomicBool},
    thread::{JoinHandle, spawn},
    time::Duration,
};

use serde::{Deserialize, Serialize};
use tracing::{Level, info};
```

## Example

```rust
/// Returns the largest item, or None when the slice is empty.
fn largest<T>(items: &[T]) -> Option<T>
where
    T: Ord + Copy,
{
    items.iter().copied().max()
}

/// Applies a transformation to a copied value.
fn transform<T, U, F>(value: T, transform: F) -> U
where
    T: Copy,
    F: FnOnce(T) -> U,
{
    transform(value)
}

/// Parses a port number; fails if the input is not a valid u16.
fn parse_port(input: &str) -> Result<u16, std::num::ParseIntError> {
    input.parse()
}

fn main() {
    assert_eq!(largest(&[3, 1, 2]), Some(3));
    assert_eq!(transform(3, |value| value.to_string()), "3");
    assert_eq!(parse_port("8080"), Ok(8080));
    assert!(parse_port("invalid").is_err());
}
```

## Common Mistakes

- Keeping `fn foo<T: Trait>()` because the bound is short violates this style.
- Writing `where:` or using a full-width comma produces invalid Rust syntax.
- Adding `Sized`, `Clone`, or other bounds just to fill a clause can change the API's accepted types.
- Putting an ordinary `//` description immediately before a function violates the documentation comment rule.
- Omitting an error-type annotation from documentation does not mean removing the error type from the function signature.
- Passing rustfmt does not establish compliance with these style rules.
- Splitting imports from one crate into separate declarations, interleaving standard-library and third-party imports, or sorting lowercase names before uppercase names violates the import layout.

## Sources

These mandatory rules are project conventions. See [source references](references/sources.md) for the Rust syntax they use.
