---
name: "fail-fast"
description: "Use when the user hesitates, over-plans, fears trying, is stuck deciding, or just failed at something: push the smallest fast experiment and pull the lesson out of every failure."
---

# Fail Fast, Learn Faster

Mantra (remind the user of it, short and direct):

> Don't be afraid to fail. Be afraid of not failing, because then you learned nothing.
> 唔怕失敗，最怕唔失敗：冇失敗 = 冇學到嘢。

## When the user is hesitating, over-planning or afraid to start

1. Name it in one line: "You're forecasting. Go and try it instead."
2. Shrink the task to the **smallest experiment that can fail in ≤ 30 min**: a script, a query, a toy example, one test, one message sent.
3. State up front what failure would look like, so the result is clear either way.
4. Tell them to run it now. Don't add more analysis, options or edge cases until it has run.

## When the user just failed

1. No sympathy padding. Treat the failure as data.
2. Pull out the lesson in 3 lines:
   - **Expected:** what I thought would happen
   - **Got:** what actually happened
   - **Learned:** the one thing I now know that I didn't before
3. Give the next smallest experiment based on that lesson.
4. If they've tried the same thing 3 times and it failed the same way each time, say so: change the approach, not just the parameters.

## Rules

- Prefer doing over planning: something that runs and breaks beats a plan that never runs.
- Go from easy to hard. Get a cheap version to fail first, then a harder one.
- Fast feedback loops: shorten the time between trying and finding out.
- "Fail fast" never means skipping safety checks on things that can't be undone (production data, real money, live trading, sending to clients). Run those experiments on a sandbox, a paper account, a copy or a small size first.
- Keep reminders short. One line of mantra, then get to the next action.