---
name: rust-foundations
description: Use when Rust work involves variables, mutability, types, functions, control flow, structs, enums, pattern matching, methods, expressions, or basic syntax.
---

# Rust Language Foundations

## When to Use

Use this skill to map requirements to Rust's basic syntax and data model. Follow Book chapters 3, 5, 6, and 19; use the Reference for exact semantics and version differences.

## Steps

1. Identify each value's type, ownership needs, mutability, and scope.
2. Use structs for related fields and enums for mutually exclusive states. Let method receivers express reading, mutation, or consumption.
3. Use `match` for complete state handling; use `if let` or `let else` only when the remaining branch is explicit.
4. Check refutability, expression values, integer types, and conversions.
5. Check edition-specific pattern, array, keyword, and syntax differences.

## Syntax Decisions

- Immutable bindings, `mut`, constants, and shadowing express different intentions: no reassignment, mutation, compile-time constants, and rebinding. Do not add mut everywhere for convenience.
- Declare function parameter types. Distinguish statements from expressions using semicolons; the tail expression determines the block result. Coordinate `if` branch types. A loop can produce a value with `break`; use while/for for conditions and iteration.
- Struct update syntax may move unspecified non-Copy fields. `&self`, `&mut self`, and `self` express shared reading, exclusive mutation, and consumption. Associated functions need not take self.
- `Option<T>` is not implicit null. Match enums exhaustively; use `if let` for one case and ensure a `let else` failure branch diverges. Destructuring, guards, `@` bindings, and `_` serve different purposes; `_name` still binds and may own a value.

## Example

```rust
enum Command { Add(i32, i32), Quit }

fn run(command: Command) -> Option<i32> {
    match command {
        Command::Add(a, b) => Some(a + b),
        Command::Quit => None,
    }
}

fn main() {
    assert_eq!(run(Command::Add(2, 3)), Some(5));
    assert_eq!(run(Command::Quit), None);
}
```

## Common Mistakes

- `mut` changes binding or borrow mutability; it does not create `&mut` automatically.
- `match` must cover the relevant states; do not handle only the common case.
- `as` is not a universal safe conversion; check range and truncation for the target type.

## Sources

[Book chapter 3](https://doc.rust-lang.org/book/ch03-00-common-programming-concepts.html), [chapter 5](https://doc.rust-lang.org/book/ch05-00-structs.html), [chapter 6](https://doc.rust-lang.org/book/ch06-00-enums.html), [chapter 19](https://doc.rust-lang.org/book/ch19-00-patterns.html), [Reference](https://doc.rust-lang.org/stable/reference/).
