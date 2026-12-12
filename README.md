# rkcp_skills

Personal Claude skills. One folder per skill, each with a `SKILL.md`.

| Skill | When |
|---|---|
| `minimal-effort` | Any coding/design/decision task: simplest thing that runs, ship first |
| `fail-fast` | Stuck, over-planning, or just failed: smallest fast experiment |
| `first-principles` | Rebuild from fundamentals instead of convention |
| `learn-while-shipping` | Tech Lead + Fast Implementer, keep >80% codebase ownership |
| `mock-skill` | Learn a doc/system/paper in small layers with mocks and PoCs |
| `python` | Python work: inline TOML policy + `pyproject.template.toml` (ruff, pyrefly, Polars) |
| `rust` | Rust work: inline TOML policy + `Cargo.lints.template.toml` (clippy, test, concurrency, anneal) |

## Use with Claude Code

```sh
git clone https://github.com/rickypang0219/rkcp_skills ~/code/rkcp_skills
mkdir -p ~/.claude/skills
for d in ~/code/rkcp_skills/*/; do ln -s "$d" ~/.claude/skills/; done
```

## Use with claude.ai

Upload the skill folder (zipped) via the Skills section in Settings. Re-upload after edits — the repo does not sync there automatically.
