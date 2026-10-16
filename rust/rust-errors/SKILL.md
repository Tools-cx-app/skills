---
name: rust-errors
description: Use when Rust work involves Option, Result, panic!, the question-mark operator, error conversion, CLI failures, validation, or recoverability decisions.
---

# Rust Error Handling

## When to Use

Use for Book chapters 6, 9, and 12. Distinguish recoverable failures, unrecoverable bugs, and boundary-level exit decisions before choosing a return type or panic.

## Steps

1. List failure sources, whether callers can recover, and the context they need.
2. Use `Option` for absence and `Result<T, E>` for explainable failure; preserve sufficient source and boundary information.
3. Use `?` to propagate compatible errors; inside a closure or async block, confirm which return boundary it affects.
4. Turn failures at input, file, environment-variable, and external-command boundaries into understandable results.
5. Panic only for violated invariants or failures that cannot reasonably be recovered from; justify invariants behind `unwrap`/`expect`.
6. Test success, absence, corrupt input, and external failure paths, including exit codes and stderr behavior.

Following Book chapter 12, separate configuration parsing, business logic in `run`, and `main`: business functions return errors, while main writes diagnostics to stderr and chooses the exit code. Write normal output to stdout for pipelines. Consider `Result<Option<T>, E>` when absence and failure coexist; do not silently discard needed failures with `.ok()`. Explain the teaching context of unwrap in fixed examples or tests rather than copying it into external-input paths.

## Example

```rust
fn parse_port(input: &str) -> Result<u16, String> {
    input.parse::<u16>().map_err(|_| format!("invalid port: {input}"))
}

fn main() {
    assert_eq!(parse_port("80").unwrap(), 80);
    assert!(parse_port("nope").is_err());
}
```

## Common Mistakes

- `Option` is not a way to swallow errors; use `Result` when a reason matters.
- `?` returns early; it does not catch, retry, or log errors. Convert and add context explicitly when needed.
- With `panic=abort`, do not rely on stack-unwinding cleanup or recovery through `catch_unwind`.

## Sources

[Book chapter 9](https://doc.rust-lang.org/book/ch09-00-error-handling.html), [chapter 12](https://doc.rust-lang.org/book/ch12-00-an-io-project.html), [Result](https://doc.rust-lang.org/std/result/), [panic Reference](https://doc.rust-lang.org/stable/reference/panic.html).
