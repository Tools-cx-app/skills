---
name: rust-style
description: Use when writing, modifying, or reviewing Rust code or examples to enforce the official Rust import style and mandatory conventions for generic bounds and function documentation comments.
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
7. Format `use` declarations according to the official Rust Style Guide's Imports section, summarized below. A single merged import tree per crate is not required.
8. Run the project's formatter when applicable, then inspect imports, signatures, and comments against these rules. Formatting alone does not move inline generic bounds into `where` clauses or convert comments into documentation comments. Keep unrelated formatting changes outside the task's scope.

Use the Rust keyword `where` without a colon; the colon belongs between a bounded type or lifetime and its bounds. Join multiple bounds for one parameter with `+`. The bound placement rule concerns explicit generic parameters; do not change argument-position or return-position `impl Trait` solely for formatting.

## Import Layout

Follow [Rust Style Guide: Imports](https://doc.rust-lang.org/style-guide/items.html#imports-use-statements). These rules replace any requirement to combine all imports from a crate into one tree:

- Keep imports on one line when possible, with no spaces immediately inside braces. For newly written long lists, prefer several imports over one multiline import; do not automatically split existing imports by default.
- Version-sort imports within each existing group. Blank lines or other items separate groups; do not merge or reorder those groups. Attributes start a new group and prevent reordering across that boundary. The guide does not impose a universal standard-library/third-party grouping scheme.
- Recursively version-sort names within each import list, with `self` and `super` first and nested groups and glob imports last. Use these rules rather than a separate type-versus-function ordering rule.
- If an import needs multiple lines, break after the opening brace and before the closing brace, block-indent its contents, and include a trailing comma.
- If a list contains nested import groups, use multiline form even when it fits on one line. Put each nested group on its own line; pack non-nested entries onto as few lines as possible within the width limit.
- Recursively normalize `use a::self;` to `use a;`, remove empty imports such as `use a::{};`, and simplify `use a::{b};` to `use a::b;`. Otherwise, do not merge or unmerge import lists or adjust glob imports by default; those transformations require an explicit option or request.
- Preserve aliases, visibility, attributes, conditional compilation, and scope during formatting.

Example of separate imports from the same crate (an import fragment with a third-party dependency, not a required grouping template):

```text
use std::cmp::Ordering;
use std::mem::{replace, take};
use std::net::{IpAddr, Ipv4Addr};

use serde::{Deserialize, Serialize};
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
- Requiring one merged import tree per crate, merging existing blank-line groups, or keeping nested import groups on one line conflicts with the import rules above.

## Sources

Imports follow the official Rust Style Guide. The generic-bound and documentation rules are project conventions. See [source references](references/sources.md).
