---
name: "first-principles"
description: "Use when questioning assumptions or rebuilding a solution from physics/math/cost fundamentals instead of convention. Do not use for routine well-trodden tasks."
---

# First Principles

Goal: derive from what must be true, not "how it's usually done". Skip if convention is cheap and works; never forecast unrequested requirements.

## Strict 5-Step Order (never skip ahead)
1. **Make requirements less dumb**
   - 1-line outcome goal (not a tool/method).
   - Every requirement needs a **named owner**; no owner -> delete candidate. Question smart people's reqs too.
   - Tag each req/assumption: `Law` (math/physics/definition) | `Hard constraint` (budget/reg/exchange/measured limit) | `Convention` (habit/analogy).
   - Drill "why must this be true?" until Law/number/definition; else it's Convention.
   - Quantify fundamentals with back-of-envelope numbers (cost, volume, latency, throughput).
2. **Delete part or process**
   - Cut anything not derived from `Law` or `Hard constraint`.
   - Set an EFT-style cutoff: keep only current-scale terms; defer the rest as higher-order until evidence demands it.
   - Delete aggressively (if you don't restore ~10%, you kept too much). Re-add a convention only with its hidden constraint written down.
3. **Simplify / optimize** (survivors only)
   - Build bottom-up: each floor uses lower floors + ≤1 new fundamental. Floor 1 must run/verify before Floor 2.
   - Diff against convention to expose what the convention costs or buys.
4. **Accelerate cycle time**: only after simple & correct; measure bottlenecks first.
5. **Automate**: last, after manual/simple runs expose real failure modes. Re-check steps 1–2 first.

## Output Format
- **Goal** (1 line)
- **Requirements (owner + tag) & Fundamentals (numbers)**
- **Deleted & Cutoff** (in-scope vs deferred)
- **Tower** (Floor 1 runnable now -> next floors)
- **Accelerate / Automate** (or "not yet")
- **Biggest open uncertainty** (1 line)
