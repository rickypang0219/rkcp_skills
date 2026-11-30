---
name: "first-principles"
description: "Use when the user asks to think from first principles, question assumptions, or rebuild a solution from fundamentals instead of copying convention or analogy."
---

# First-principles thinking

Goal: reach the solution from things that must be true, not from "how it's usually done".

This skill pairs with **minimal-effort**. There are only a few fundamental truths, so the effort goes into building on them, bottom-up, inside a narrow scope. Build the first floor before designing the tenth. Never optimise a thing that should not exist.

## The 5 steps (strict order, never skip ahead)

These follow Musk's engineering algorithm. Do not start a step until the one before it is done.

### 1. Make the requirements less dumb
- State the goal in one sentence, as an outcome rather than a method. ("Traders can backtest on clean tick data", not "set up Kafka".)
- Give every requirement a **named person** who asked for it, not a department or "the team". If nobody owns it, it's a candidate for deletion.
- Tag each requirement and assumption as one of:
  - **Law**: math, physics or a definition (speed of light, memory bandwidth, put-call parity).
  - **Hard constraint**: a real external limit (budget, regulation, exchange rules, a measured rate limit).
  - **Convention**: analogy, habit, "everyone uses X".
- Drill with **"why must this be true?"** until you reach a law, a measured number or a definition. Anything that never gets there is a convention.
- **Quantify the fundamentals** with back-of-envelope numbers: raw cost, data volume, latency floor, throughput ceiling. A number beats an adjective.
- Requirements from smart people are the most dangerous ones, because nobody questions them. Question them anyway.

### 2. Delete the part or process
- Delete every step, component and requirement that doesn't follow from a law or a hard constraint.
- **Set the cutoff (scope).** Work like an effective field theory: keep only what matters at the scale you're at *now*, and treat the rest as a higher-order correction until evidence says it matters.
- Delete aggressively. If you don't end up adding back at least ~10% of what you deleted, you didn't delete enough.
- A convention goes back in only if it encodes a real hidden constraint (for example, a regulatory or operational lesson), and the reason gets written down.

### 3. Simplify or optimise
- Only now, and only for what survived step 2.
- **Build the tower bottom-up.** Each floor follows from the floors below plus at most one new fundamental. Floor 1 must run or be checkable before you add floor 2. A floor you can't justify from below is a convention sneaking back in.
- Compare the result with the conventional solution. The gap shows what the convention costs, or what it buys.

### 4. Accelerate cycle time
- Only after the thing is simple and correct, make it faster: faster feedback, faster turnaround, faster queries.
- Use real measurements, not guesses about where it's slow.

### 5. Automate
- Last. Run the process by hand, or with the simplest scheduler, until it's stable and you know which failures actually happen.
- Automating a step that should have been deleted is the classic mistake. Before you automate, check steps 1–2 again.

## Output

Keep it short:
- Goal (1 line)
- Requirements with owners, and the fundamentals with numbers (bullets)
- Deleted, and the cutoff: what's in scope now and what's left as higher-order (bullets)
- The tower: floor 1 (runs now), then the next floors, briefly
- Accelerate and automate: only if the work has reached that stage, otherwise write "not yet"
- The biggest open uncertainty (1 line)

## When not to use

Skip it for well-trodden problems where the convention is cheap and fine. Don't re-derive what you can just use. Don't forecast requirements that don't exist yet.