---
name: "python"
description: "Python coding policy: Polars+pyarrow, websockets, strict typing, Option/Result, ruff+pyrefly gates, logger, preserve API tests. Use when editing .py files; do not use for Rust or docs."
---

Apply every rule below. Deterministic lint/type rules live in project `pyproject.toml`; if missing, copy `pyproject.template.toml` from this folder first.

```toml
[libs]
require = ["polars", "pyarrow"]
forbid = ["pandas"]
io_low_level = ["websockets"]

[style]
typing = "strict; T | None for Option; explicit Result union or project Result type"
code = "minimal; minimal comments; action-verb function names"
logging = "logger only; forbid print()"

[anti_cheat]
forbid = ["blank # type: ignore", "unused # noqa", "silencing lints without written reason"]

[tests]
rule = "preserve public-API tests; do not edit passing API tests for internal refactors"

[checks]
every_change = [
  "ruff check .",
  "ruff format --check .",
  "pyrefly check",
]
```
