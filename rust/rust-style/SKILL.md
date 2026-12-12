---
name: rust-style
description: Use when writing, modifying, or reviewing Rust code or examples for import layout, generic bounds, documentation, expressions, and module style.
---

# Rust Style

## When to Use

Load this skill whenever writing, modifying, or reviewing Rust code, including documentation examples. Apply it alongside the relevant Rust topic skills. Follow the target project's explicit instructions and formatter configuration for import grouping and module file layout; otherwise, use the defaults below. Multiline generic bounds and the distinction between documentation and implementation comments are required by this skill; expression and organization guidance depends on readability and context.

## Steps

1. For functions, methods, and generic `impl` blocks, keep parameter names in `<...>` and put their bounds in a multiline `where` clause. Include method-specific `Self` bounds even when the method has no explicit generic parameters. Do this even for one parameter with one short bound.
2. Put `where` on its own line after the signature and return type or the `impl` header, aligned with `fn` or `impl`. Indent each predicate by four spaces, put each predicate on a separate line, and end every predicate with a comma. Put the opening body brace on the next line, aligned with `fn` or `impl`.
3. Move existing inline type and lifetime bounds into the clause when editing a function signature or `impl` header. Preserve the constraints, including `?Sized`, lifetime relationships, and associated type bounds; do not add bounds just to create a clause. Unconstrained generics and const parameters do not need an empty `where` clause.
4. Apply the same layout to free functions, methods, trait function declarations, and async functions. For a declaration without a body, place the semicolon after the final predicate instead of adding braces.
5. Use `///` to describe a function or method's purpose, behavior, and usage. Place documentation before any attributes on that item. Use ordinary comments for implementation rationale, invariants, and safety or performance constraints, including when such a comment needs to precede an item. Choose the comment form by its purpose.
6. Function documentation does not need explicit error-type annotations or a list of concrete `Error` types. Describe failure conditions when useful without repeating the error type already expressed by the signature. Preserve necessary `Result<T, E>` return types and error handling.
7. Apply explicit project import rules; otherwise, format `use` declarations according to the official Rust Style Guide's Imports section, summarized below. A single merged import tree per crate is not required by default.
8. Run the project's formatter when applicable, then inspect imports, generic bounds, and comment purposes against these rules. Formatting alone does not move inline generic bounds into `where` clauses or determine whether a comment belongs in documentation. Keep unrelated formatting changes outside the task's scope.

Use the Rust keyword `where` without a colon; the colon belongs between a bounded type or lifetime and its bounds. Join multiple bounds for one parameter with `+`. The bound placement rule covers explicit generic parameters and method-specific `Self` bounds; do not change argument-position or return-position `impl Trait` solely for formatting. Do not move bounds between a type definition, an `impl`, and a method solely to satisfy layout.

## Import Layout

Apply the project's explicit import rules before these defaults from [Rust Style Guide: Imports](https://doc.rust-lang.org/style-guide/items.html#imports-use-statements). Fixed group orders and merging by root path are project conventions. Without such a rule:

- Keep imports on one line when possible, with no spaces immediately inside braces. For newly written long lists, prefer several imports over one multiline import; do not automatically split existing imports by default.
- Version-sort imports within each existing group. Blank lines or other items separate groups; do not merge or reorder those groups. Attributes start a new group and prevent reordering across that boundary. The guide does not impose a universal standard-library/third-party grouping scheme.
- Recursively version-sort names within each import list, with `self` and `super` first and nested groups and glob imports last. Use these rules rather than a separate type-versus-function ordering rule.
- If an import needs multiple lines, break after the opening brace and before the closing brace, block-indent its contents, and include a trailing comma.
- If a list contains nested import groups, use multiline form even when it fits on one line. Put each nested group on its own line; pack non-nested entries onto as few lines as possible within the width limit.
- Recursively normalize `use a::self;` to `use a;`, remove empty imports such as `use a::{};`, and simplify `use a::{b};` to `use a::b;`. Otherwise, do not merge or unmerge import lists or adjust glob imports by default; those transformations require an explicit option or request.

Preserve aliases, visibility, attributes, conditional compilation, and scope under either policy. Never combine imports with different conditions or visibility merely because they share a root path.

Example of separate imports from the same crate (an import fragment with a third-party dependency, not a required grouping template):

```text
use std::cmp::Ordering;
use std::mem::{replace, take};
use std::net::{IpAddr, Ipv4Addr};

use serde::{Deserialize, Serialize};
```

## Documentation Content

- Describe observable behavior, defaults, and constraints that affect callers. Do not repeat names, types, or signatures without adding useful information.
- Keep implementation rationale in ordinary comments. Avoid filling public API documentation with internal architecture or source history.
- State each fact where readers need it; avoid duplicating item documentation in module, field, and implementation documentation.
- Private items need documentation when their behavior is not obvious; do not add comments merely to complete a template. Ordinary comments should explain non-obvious reasons or constraints rather than narrate the code.
- Explain failure conditions when useful without mechanically listing concrete error types. Preserve required safety contracts and relevant panic conditions.

## Expressions and Bindings

- Prefer guard clauses and `let ... else` when they make the main path easier to follow. Use `match` when alternatives each need meaningful work. Stay within the project's supported Rust version.
- Use tail expressions for final values and `return` for early exits. Keep intermediate bindings that name meaningful steps.
- Normalize conversion-based inputs near entry when useful, such as calling `as_ref()` on an `AsRef` parameter. Keep conversions at the point of use when ownership or borrowing requires it; do not introduce generics solely to match this pattern.
- Shadow a binding when it represents the same value at a new conversion stage; use distinct names when both representations remain relevant.
- Use iterator chains for clear transformations and loops for stateful work or substantial branching. Choose whichever makes the logic easier to follow.
- Capture existing values directly when ownership permits. Avoid redundant capture aliases and explicit cloning of `Copy` values; retain distinct bindings when independent ownership or clarity requires them.

## Module Organization

- Follow the project's module file convention, whether `foo.rs` or `foo/mod.rs`, and preserve visibility boundaries. Do not rename existing module files solely for style consistency.
- Extend existing private submodules and re-exports when they provide a clear interface. Avoid making implementation modules public merely to shorten import paths.
- Related inherent methods may live in separate implementation blocks across child modules. Split by responsibility when useful, without restructuring modules solely to satisfy a formatting preference.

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

struct PortInput<S> {
    input: S,
}

impl<S> PortInput<S>
where
    S: AsRef<str>,
{
    /// Parses the supplied port; fails if it is not a valid u16.
    fn parse(&self) -> Result<u16, std::num::ParseIntError> {
        let input = self.input.as_ref();
        parse_port(input)
    }
}

fn main() {
    assert_eq!(largest(&[3, 1, 2]), Some(3));
    assert_eq!(transform(3, |value| value.to_string()), "3");
    assert_eq!(parse_port("8080"), Ok(8080));
    assert!(parse_port("invalid").is_err());
    assert_eq!(PortInput { input: "8080" }.parse(), Ok(8080));
}
```

## Common Mistakes

- Keeping inline function, method, or `impl` bounds because they are short violates this style.
- Writing `where:` or using a full-width comma produces invalid Rust syntax.
- Adding `Sized`, `Clone`, or other bounds just to fill a clause can change the API's accepted types.
- Using `//` for API behavior or moving implementation rationale into `///` solely because it precedes a function confuses the purpose of the comment.
- Omitting an error-type annotation from documentation does not mean removing the error type from the function signature.
- Passing rustfmt does not establish compliance with these style rules.
- Imposing one merged import tree per crate without a project rule conflicts with the defaults; ignoring an explicit project merging rule also violates this skill. Preserve attribute boundaries under either policy.
- Forcing iterator chains, new generic parameters, module moves, or redundant documentation into a local edit expands the task without improving its style.

## Sources

Import defaults follow the official Rust Style Guide. The generic-bound and documentation rules are this collection's conventions; expression and organization guidance draws on the referenced projects. See [source references](references/sources.md) for official rules and project examples.
