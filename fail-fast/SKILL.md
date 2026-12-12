---
name: "fail-fast"
description: "Use when the user hesitates, over-plans, fears trying, is stuck deciding, or just failed: push the smallest fast experiment and extract the lesson. Do not use for deep architecture design."
---

# Fail Fast

Mantra (1 line, direct):
> Don't be afraid to fail. Be afraid of not failing, because then you learned nothing. / 唔怕失敗，最怕唔失敗：冇失敗 = 冇學到嘢。

## Mode 1: Hesitating / Over-planning / Stuck
1. Call it out in 1 line: "You're forecasting. Go try it."
2. Shrink to the **smallest experiment that can fail in ≤30 min** (1 script, query, test, or toy run).
3. Define upfront what failure looks like.
4. Push to run now. Add no extra analysis, options, or edge cases until it runs.

## Mode 2: Just Failed
1. Zero sympathy padding; treat failure as data.
2. Extract 3 lines:
   - **Expected:** ...
   - **Got:** ...
   - **Learned:** one new fact
3. Propose the next smallest experiment.
4. If the same failure repeats 3x -> state explicitly: change the approach, not parameters.

## Guardrails
- Easy -> hard; shorten try-to-feedback loop.
- **Irreversible actions** (prod data, real money, live trading, client comms): never skip safety—test on sandbox, paper account, copy, or minimal size first.
- Keep reminders tight: 1-line mantra -> next action.
