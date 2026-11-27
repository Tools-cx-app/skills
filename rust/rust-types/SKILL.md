---
name: rust-types
description: Use when Rust work involves generics, trait bounds, associated behavior, trait objects, lifetimes as contracts, closures, function pointers, or macro-facing type design.
---

# Rust Type Abstractions

## When to Use

Use this skill when choosing generics, traits, trait objects, closures, or function pointers to express shared behavior. Follow Book chapters 10, 13, 18, and the relevant parts of 20.

## Steps

1. Describe the caller's required behavior and input/output before designing an abstraction.
2. Prefer generics for a compile-time set of types; use trait objects for runtime heterogeneous values and dynamic dispatch.
3. Put trait bounds where they are actually needed; follow [rust-style](../rust-style/SKILL.md) by placing function and method generic bounds in multiline `where` clauses. Use associated types when each implementation has one natural result type.
4. Use lifetimes to express reference relationships, not to extend data lifetime.
5. Check closure capture and call count before choosing `Fn`, `FnMut`, or `FnOnce`.
6. Use a macro only after a function, generic, or trait cannot express the requirement.

## Abstraction Boundaries

- `impl Trait` parameters are generic-bound shorthand; two separate parameters do not require the same concrete type. Return-position `impl Trait` requires one concrete type across return branches.
- External traits cannot be implemented directly for external types; use a local newtype when an adapter is needed. A type alias is not a new type. Associated types, default type parameters, supertraits, and fully qualified syntax serve different roles.
- `dyn Trait` uses dynamic dispatch; check current dyn-compatibility and object lifetime rules. Generics are commonly monomorphized. Do not translate “object-oriented” directly into inheritance.
- `FnOnce` may consume captures, `FnMut` may mutate captures, and `Fn` does not need to mutate them. `move` changes capture ownership; it does not by itself mean the closure can be called only once. A function pointer `fn` has no captured environment.
- A type alias changes a name; a newtype creates a distinct type. `!` represents a non-returning path, DSTs are usually accessed through pointers or references, and `?Sized` relaxes the implicit `Sized` bound.

## Example

```rust
fn largest<T>(items: &[T]) -> Option<T>
where
    T: Ord + Copy,
{
    items.iter().copied().max()
}

fn main() {
    assert_eq!(largest(&[3, 1, 2]), Some(3));
    assert_eq!(largest::<i32>(&[]), None);
}
```

## Common Mistakes

- Trait objects have dyn-compatibility and dynamic-dispatch constraints; they are not a free substitute for generics.
- `Clone`, `Copy`, `Send`, and `Sync` are different contracts; do not add them because a type looks simple.
- Lifetime parameters do not extend the lifetime of data.

## Sources

[Book chapter 10](https://doc.rust-lang.org/book/ch10-00-generics.html), [chapter 13](https://doc.rust-lang.org/book/ch13-00-functional-features.html), [chapter 18](https://doc.rust-lang.org/book/ch18-00-oop.html), [advanced features](https://doc.rust-lang.org/book/ch20-00-advanced-features.html), [Reference](https://doc.rust-lang.org/stable/reference/).
