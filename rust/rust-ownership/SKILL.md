---
name: rust-ownership
description: Use when Rust work involves ownership, moves, borrowing, references, slices, lifetimes, Box, Rc, RefCell, Drop, interior mutability, or shared data.
---

# Rust Ownership

## When to Use

Use for Book chapters 4 and 15 and the shared-state portion of chapter 16. Express resource relationships through ownership before considering cloning, reference counting, or locks.

## Steps

1. Identify each value's owner, move points, borrow scope, and destruction point.
2. Borrow read-only parameters; take values when consuming them; use exclusive mutable borrows for mutation.
3. Use slices for views of contiguous data and lifetimes for relationships between input references; annotations cannot create a lifetime.
4. Use `Box` for recursive size or explicit heap ownership; choose `Rc`/`Arc` for multiple owners and `RefCell` for runtime borrow checking.
5. Check `Send`/`Sync` and synchronization across threads; `Arc` does not make its contents thread-safe.
6. Check partial moves, temporaries, and guard destruction against actual scopes rather than assumed end-of-statement release.

Lifetime annotations constrain references; they neither create nor extend storage. A returned borrow must come from input that remains alive; return owned data when borrowing is impossible. `Deref` supports smart-pointer dereferencing and limited coercions. `Drop` handles cleanup; use `std::mem::drop` for early cleanup rather than calling the drop method explicitly. Strong `Rc` cycles can leak; consider `Weak` for non-owning back-links. Safe Rust does not eliminate all memory leaks.

## Example

```rust
fn first_word(text: &str) -> &str {
    text.split_whitespace().next().unwrap_or("")
}

fn main() {
    let text = String::from("hello world");
    assert_eq!(first_word(&text), "hello");
}
```

## Common Mistakes

- Do not hide every borrow error with cloning; fix the ownership relationship first.
- `Clone` does not promise a deep copy, and `Copy` does not permit arbitrary duplication.
- Non-Copy fields cannot be moved directly out of a type implementing `Drop`; use an explicit replacement API when needed.
- `RefCell` moves checks to runtime; it does not remove borrow rules or data-race constraints.

## Sources

[Book chapter 4](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html), [chapter 15](https://doc.rust-lang.org/book/ch15-00-smart-pointers.html), [chapter 16](https://doc.rust-lang.org/book/ch16-00-concurrency.html), [Reference](https://doc.rust-lang.org/stable/reference/).
