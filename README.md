# rkcp_skills

Personal coding & thinking skills. One folder per skill, each with a compact `SKILL.md`.

| Skill | When |
|---|---|
| `minimal-effort` | Default baseline: simplest runnable solution, YAGNI, smallest diff |
| `fail-fast` | Stuck, over-planning, or just failed: smallest ≤30 min experiment |
| `first-principles` | Rebuild from physics/math/cost fundamentals instead of convention |
| `learn-while-shipping` | Gated Tech Lead + Fast Implementer workflow (>80% ownership) |
| `mock-skill` | Learn docs/systems/papers 1 layer at a time with mocks & tiny PoCs |
| `python` | `.py` work: inline TOML policy + `pyproject.template.toml` (ruff, pyrefly, Polars) |
| `rust` | `.rs` work: inline TOML policy + `Cargo.lints.template.toml` (clippy, test, concurrency, anneal) |

## Symlink for Codex / Grok Build (Desktop & TUI) / AGY

```zsh
REPO="$HOME/code/rkcp_skills"
mkdir -p "$HOME/.agents/skills" "$HOME/.gemini/config/skills"
for d in "$REPO"/*/; do
  [ -f "${d}SKILL.md" ] || continue
  name="$(basename "$d")"
  ln -sfn "$d" "$HOME/.agents/skills/$name"
  ln -sfn "$d" "$HOME/.gemini/config/skills/$name"
done
```

- **Claude Code:** also symlink into `~/.claude/skills/`.
- **Grok Build Cloud Agents Sync:** also symlink into `~/.cursor/skills/`.
