---
name: "rust"
description: "Rust coding policy: cargo clippy + cargo test every change, strong typing, concurrency checks, google/anneal lean check. Read rules.toml."
---

# Rust

Load and follow `rules.toml` in this folder as the source of truth.

Do not invent rules from memory. Apply every key in the TOML. Always run `checks.commands` after each code change. If concurrency APIs appear, also run `checks.concurrency.commands`.