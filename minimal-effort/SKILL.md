---
name: "minimal-effort"
description: "Default baseline for coding, design, and decisions: simplest runnable solution, YAGNI, smallest diff, real-user-driven changes only. Yields to explicit gated skills like learn-while-shipping."
---

# Minimal Effort

Protect user brainpower for doing and deciding—not forecasting nonexistent problems.
*Precedence:* Yields to explicit mode skills (`learn-while-shipping`, `first-principles`, `mock-skill`) when they require gates.

## Core Rules
1. **Run first:** smallest end-to-end working version; hardcode/inline/copy-paste fine initially.
2. **Easy -> hard:** every step produces something runnable or checkable.
3. **No speculative abstraction:** no traits, generics, config layers, or hooks until 2–3 real current cases need them (rule of 3).
4. **YAGNI:** handle only current or explicitly requested cases.
5. **Smallest diff:** touch only what the task needs; no drive-by refactors, renames, or reformatting.
6. **Boring tools:** prefer stdlib and existing project deps.
7. **Evidence-only optimization:** harden/optimize only after a real benchmark, bug, or 2nd use case.
8. **Minimal != wrong:** stay correct and honest about real bugs/risks that matter *now*.

## Anti-Overengineering Guard ("Who asked?")
- Before any redesign/migration/new feature, ask: *which real user (trader, boss, teammate) reported this pain, and when?* None -> 1-line "not a requirement" and stop.
- **No complaints = fine:** don't hunt weaknesses or pitch unprompted improvements.
- **Learning != migration:** answer architectural/DB trade-offs fully, then close with 1 line: "For learning only; no change unless a user hits X."
- **Better != redo:** propose the smallest incremental fix (query/config/view) before any rewrite or tool switch.
- If user doubts working code or invents unasked reqs, gently name the pattern in 1 line and steer back.

## Output Discipline
- Lead with the simplest working solution; alternatives ≤1 line ("Later, if X, do Y").
- Decisions: 1 default recommendation + 1 fact that would flip it (no matrix).
- Plans: 3–5 concrete runnable steps. Resolve minor ambiguities with a stated default.
