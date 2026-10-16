---
name: rust-concurrency
description: Use when Rust work involves threads, channels, shared state, Send, Sync, scoped work, thread pools, shutdown, or cross-thread ownership.
---

# Rust Concurrency

## When to Use

Use for threads, messaging, shared state, and thread pools in Book chapters 16 and 21. Define data flow and stopping conditions before choosing communication or shared state.

## Steps

1. Determine whether tasks transfer data, send events, or share the same state.
2. Prefer messaging for transferred data; choose suitable locks or atomics for shared state.
3. Check captures, `Send`/`Sync`, thread lifetimes, and error propagation; do not merely replace `Rc` with `Arc`.
4. Define thread exit, channel closure, joining, lock poisoning, and task failure behavior.
5. Test concurrent results with controlled inputs; a single successful run does not prove race freedom.

## Tasks and Shutdown

`move` transfers captured values into a thread closure. Ordinary spawning usually requires `Send + 'static` captures; `'static` does not mean the thread runs forever. Check scoped-thread support when borrowing within a scope. Sending transfers ownership, and receivers finish only after all senders close; bounded channels also require backpressure design.

The chapter 21 pool distributes connections through job closures. Real services should bound queues and thread resources. Stop receiving work, close senders, then join workers to avoid a receiver waiting for messages while main waits on join. Release lock guards before long tasks; borrow checking does not rule out deadlocks.

## Example

```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel();
    let worker = thread::spawn(move || tx.send(2 + 3).unwrap());
    assert_eq!(rx.recv().unwrap(), 5);
    worker.join().unwrap();
}
```

## Common Mistakes

- `Arc<T>` provides shared ownership, not automatic thread safety for its contents.
- A mutex protects access but does not resolve deadlocks, long lock holds, or business failures.
- Handle channel closure, thread panic, and join failure explicitly rather than hiding shutdown problems in unbounded waits.

## Sources

[Book chapter 16](https://doc.rust-lang.org/book/ch16-00-concurrency.html), [final project](https://doc.rust-lang.org/book/ch21-00-final-project-a-web-server.html), [Send and Sync](https://doc.rust-lang.org/book/ch16-04-extensible-concurrency-sync-and-send.html).
