---
name: "rust"
description: "Rust coding policy: clippy+test every change, strong domain types, concurrency gates, optional cargo-anneal. Use when editing .rs files; do not use for Python or docs."
---

Apply every rule below. Deterministic lint rules live in project `Cargo.toml` (`[lints]`) and `clippy.toml`; if missing, copy from `Cargo.lints.template.toml` and `clippy.template.toml` in this folder.

```toml
[style]
typing = "domain newtypes/enums over primitives; prefer types over comments"
code = "minimal; minimal comments"

[anti_cheat]
forbid = ['#[allow(clippy::...)] without #[expect(..., reason = "...")]']

[concurrency]
triggers = ["std::thread", "tokio", "rayon", "crossbeam", "parking_lot", "Atomic", "Mutex", "RwLock", "mpsc"]

[checks]
every_change = [
  "cargo clippy --all-targets -- -D warnings",
  "cargo test",
]
concurrency = [
  "cargo clippy --all-targets -- -D warnings -W clippy::await_holding_lock -W clippy::mutex_atomic",
  "cargo test -- --test-threads=1",
]
anneal = "if anneal request.json exists: cargo anneal verify --request <path> (alpha; report failures, do not block unrelated code)"
```
