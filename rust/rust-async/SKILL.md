---
name: rust-async
description: Use when Rust work involves async functions, await, futures, tasks, streams, async concurrency, runtimes, or blocking work in asynchronous code.
---

# Rust Async

## When to Use

Use for futures, async/await, tasks, concurrent futures, and streams in Book chapter 17. Rust provides async syntax; runtimes, executors, and I/O facilities come from specific libraries.

## Steps

1. Define the future's output, cancellation behavior, concurrency limits, and runtime boundary.
2. Distinguish creating and polling futures, spawning tasks, and awaiting results; calling an async function does not execute its body immediately.
3. Await independent futures concurrently and sequence dependent work with `await`; move blocking work off the async executor.
4. Check borrows held across await, `Send` requirements, propagation, cancellation, and resource cleanup.
5. Verify against the project's chosen runtime and features; do not infer runtime APIs from Book examples.

## Future, Pin, and Stream

`Future::poll` returns `Ready` or `Pending`. After Pending, use the waker to arrange later polling rather than busy-waiting. Do not poll after completion unless the API permits it. Different async blocks have different anonymous types even with the same Output; use generic composition or pinned trait objects when a collection needs a uniform type. `Pin` restricts movement of the pinned value; it does not mean heap allocation. `Unpin` permits ignoring that restriction; do not implement it merely to silence an error. Streams produce values asynchronously in sequence. Check the chosen crate's Stream/StreamExt, termination, and timeout contracts. The Book's trpl is a teaching helper, not a required project runtime.

## Example

```rust
async fn add(a: u32, b: u32) -> u32 { a + b }

fn main() {
    let future = add(2, 3);
    drop(future);
}
```

## Common Mistakes

- Async-function futures advance lazily; spawning a task may schedule it immediately. Whether dropping a task handle cancels it depends on the runtime.
- Concurrency is not parallelism; runtime threading and scheduling determine execution.
- Values held across await may face stricter lifetime or `Send` requirements; check the caller's context.

## Sources

[Book chapter 17](https://doc.rust-lang.org/book/ch17-00-async-await.html), [async Reference](https://doc.rust-lang.org/reference/items/async.html), [Future](https://doc.rust-lang.org/std/future/trait.Future.html).
