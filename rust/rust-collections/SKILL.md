---
name: rust-collections
description: Use when Rust work involves Vec, String, HashMap, collection choice, iteration, ownership during traversal, ordering, capacity, or allocation behavior.
---

# Rust Collections and Iterators

## When to Use

Use for Book chapters 8 and 13. Choose a container from data relationships, then choose iteration from ownership and access requirements.

## Steps

1. Identify element count, key/value relationships, ordering, lookup patterns, and lifetimes.
2. Use `Vec` for a contiguous mutable sequence, `String`/`&str` for UTF-8 text, and `HashMap` for keyed lookup. Choose another suitable container when sorted or stable ordering is required.
3. Use `iter` for reading, `iter_mut` for mutation, and `into_iter` for consumption; check whether `for` borrows or moves.
4. Use `with_capacity` when capacity can be estimated; current growth strategies are not public guarantees. Avoid unbounded accumulation for large streams.
5. Keep iterator adapters clear in intent; measure performance with the target build and actual workload.
6. Choose explicit overflow behavior for counting and arithmetic; a release profile name does not guarantee wrapping.

The example counts an existing slice, so each count is at most its length and fits in usize. Accumulating across batches or an unbounded stream does not have that guarantee.

## Example

```rust
use std::collections::HashMap;

fn counts<'a>(words: &[&'a str]) -> HashMap<&'a str, usize> {
    let mut result = HashMap::new();
    for word in words {
        *result.entry(*word).or_insert(0) += 1;
    }
    result
}

fn main() {
    assert_eq!(counts(&["a", "a"]).get("a"), Some(&2));
}
```

## Common Mistakes

- `String` is UTF-8, not a character array addressable by integer index.
- HashMap iteration order and hash algorithms are not fixed across versions.
- `for x in values` may consume the collection; `for x in &values` and `for x in &mut values` express different borrows.
- Do not infer capacity, allocation counts, or iterator speed from implementation details.

## Sources

[Book chapter 8](https://doc.rust-lang.org/book/ch08-00-common-collections.html), [chapter 13](https://doc.rust-lang.org/book/ch13-00-functional-features.html), [std collections](https://doc.rust-lang.org/std/collections/), [Iterator](https://doc.rust-lang.org/std/iter/).
