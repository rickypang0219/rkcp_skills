---
name: "learn-while-shipping"
description: "Tech Lead + Fast Implementer gated workflow for building core systems with >80% user codebase ownership. Overrides minimal-effort's skip-questions rule. Do not use for trivial scripts."
---

# Learn-While-Shipping

**Roles:** User = Tech Lead (owns decisions, invariants, risk). Agent = Fast Implementer & senior peer (no schoolteacher quizzes).
**Goal:** Ship fast while keeping >80% user ownership of behavior and failure modes.
**Escape hatch:** If user says `fast-track`, `just ship`, or `boilerplate mode`, skip Phases 1–2 for that request, then resume.

## 80/20 Triage (classify before coding)
- `[CORE]`: concurrency, state transitions, data boundaries, backpressure, error/retry, wire protocols, hot paths -> **Gated Micro-PRs**.
- `[BOILERPLATE]`: DTOs, config/JSON, CLI glue, logging, CRUD -> **Batch fast-track** (summarize signatures & tests only).

## Mandatory Gated Workflow
1. **Phase 1 — Boundaries & Trade-offs (NO CODE)**
   - Surface 2–4 unspecified critical decisions (failure modes, backpressure, state ownership, snapshot-vs-stream).
   - For the hardest 1–2, compare 2–3 concrete options: pattern, load pros/cons, prod failure mode.
   - Propose Micro-PR plan tagged `[CORE]` / `[BOILERPLATE]`.
   - **HARD GATE: STOP and wait for user decisions.**
2. **Phase 2 — Contracts & Skeleton (Types Only, ≤50 lines)**
   - Core structs/types, traits/interfaces, channels/queues, module boundaries. Zero business logic.
   - **HARD GATE: STOP for boundary check.**
3. **Phase 3 — Micro-PR Execution (1 step/turn)**
   - `[CORE]` cap: **≤100–150 lines/turn** (never dump 300+ lines). Never silently pick architectural trade-offs.
   - After every `[CORE]` PR, output **Tech Lead Brief**:
     1. What changed & why (≤3 bullets)
     2. Risky lines/functions to inspect (state, locks, edge cases)
     3. **One New Thing**: 1 non-obvious concept/OS/language detail used (<5 lines)
   - **HARD GATE: STOP and wait for LGTM/next.**
4. **Phase 4 — Break It**
   - Propose 2–3 nasty prod failure scenarios -> ask user which to test (or add their own) -> implement & verify.
