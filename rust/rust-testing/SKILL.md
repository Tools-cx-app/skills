---
name: rust-testing
description: Use when Rust work involves unit tests, integration tests, doctests, test organization, test commands, regression tests, CLI behavior, or test-driven development.
---

# Rust Testing

## When to Use

Use when designing and verifying Rust behavior. Follow Book chapters 11 and 12 and Appendix D.

## Steps

1. Write the smallest test that observes the requirement or regression; for a bug fix, first confirm it fails.
2. Keep unit tests near their modules, integration tests on public interfaces, and doctests on user-facing usage.
3. Separate normal, boundary, failure, and environmental cases; do not test only implementation details or mocks themselves. Each top-level Rust file in `tests/` is a separate crate using public APIs. Put shared helpers in `tests/common/mod.rs` to avoid empty test targets. Extract testable binary logic into a library; keep argument handling, output, and exits in main.
4. Run the actual packages, targets, features, and toolchain; record commands, test counts, and coverage limits.
5. After tests pass, review the changes for test-driven API expansion or bypassed error handling.

## Example

```rust
fn classify(value: i32) -> &'static str {
    if value < 0 { "negative" } else { "non-negative" }
}

#[cfg(test)]
mod tests {
    use super::classify;
    #[test]
    fn classifies_zero_without_special_case() {
        assert_eq!(classify(0), "non-negative");
    }
}

fn main() { assert_eq!(classify(-1), "negative"); }
```

## Common Mistakes

- `cargo test` proves only that the executed tests passed, not all features, platforms, or inputs.
- Adding tests afterward does not prove they caught the defect; observe regression-test failure first.
- Doctests, integration tests, and unit tests have different visibility and do not replace one another.

## Sources

[Book chapter 11](https://doc.rust-lang.org/book/ch11-00-testing.html), [chapter 12](https://doc.rust-lang.org/book/ch12-00-an-io-project.html), [Appendix D](https://doc.rust-lang.org/book/appendix-04-useful-development-tools.html), [Cargo test](https://doc.rust-lang.org/cargo/commands/cargo-test.html).
