---
name: rust-unsafe
description: Use when Rust work involves unsafe blocks, raw pointers, FFI, UnsafeCell, unsafe traits, macros, advanced types, or reviewing a safety invariant.
---

# Advanced and Unsafe Rust

## When to Use

Use for work with explicit safety boundaries in Book chapter 20 and Appendix D. Seek safe abstractions first; when unsafe is unavoidable, express invariants as reviewable contracts.

## Steps

1. Determine whether safe Rust, the standard library, or a mature crate can express the requirement.
2. Before each unsafe operation, state preconditions and aliasing, initialization, layout, threading, and lifetime invariants.
3. Keep unsafe within the smallest boundary and expose a safe API; check every caller preserves its invariants.
4. For FFI, check ABI, ownership, null pointers, error codes, threads, and library lifetimes; never guess contracts from names.
5. Review raw pointers, `UnsafeCell`, unsafe traits, and macro expansions separately; supplement evidence with Miri or checks supported by the target toolchain.

## Advanced Boundaries

The Book distinguishes dereferencing raw pointers, calling unsafe functions, accessing mutable statics, implementing unsafe traits, and accessing union fields. Borrow checking still applies inside unsafe blocks. A safe wrapper must uphold its invariants for every valid input a safe caller can provide. Check edition-specific extern ABI, unsafe extern, and attribute requirements.

Macros are not inherently unsafe. `macro_rules!` matches token patterns and expands repetitions. Procedural macros include derive, attribute, and function-like forms, defined in a separate proc-macro crate with TokenStream input/output. Use macros for syntax generation or variable forms, not to replace ordinary functions. Check scope, path hygiene, evaluation count, and diagnostics. Use rust-types for ordinary advanced trait/type design; being in chapter 20 does not require unsafe.

## Example

```rust
fn first(values: &[u8]) -> Option<u8> {
    values.first().copied()
}

fn main() {
    assert_eq!(first(&[7]), Some(7));
}
```

## Common Mistakes

- `unsafe` relaxes only specific compiler restrictions; it does not make code correct or faster automatically.
- Similar-looking layouts do not prove transmute, raw pointers, or FFI safe.
- `UnsafeCell` enables interior mutability without removing exclusive `&mut` or synchronization requirements.
- Macros may generate dangerous code; review expanded semantics and caller inputs.

## Sources

[Book chapter 20](https://doc.rust-lang.org/book/ch20-00-advanced-features.html), [Unsafe Rust](https://doc.rust-lang.org/book/ch20-01-unsafe-rust.html), [unsafe Reference](https://doc.rust-lang.org/stable/reference/unsafe-keyword.html).
