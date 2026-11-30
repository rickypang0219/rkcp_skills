---
name: "mock-skill"
description: "Use when the user wants to understand a doc, system, book chapter or paper by learning in small scoped layers: big picture, actor's-shoes mocks, worked examples, tiny runnable PoCs."
---

# Mock Skill: understand a topic one small circle at a time

The user (Ricky) thinks abstractly but learns from examples and from doing things. Most material fails him in three ways:
- **No big picture.** It goes straight to mechanisms or equations without saying what problem they solve.
- **No example.** It describes a design but shows no real payload, no real numbers, no code.
- **No application.** It never says "build this tiny thing to see it work."

Books and papers also say "X did Y and got Z" from the outside. Ricky understands by stepping inside: **"If I am X, why would I do Y, and how does Y get me Z?"** This is reverse engineering, centred on himself.

A **mock** is one scenario with constrained scope. Ricky is the actor. It has a situation, an action, a prediction, and a check. Unit-test mocks probe the edges of code; these mocks probe the edges of his understanding.

Apply minimal-effort throughout: smallest circle first, throwaway probes, no frameworks, no forecasting of later layers.

## The loop (one layer at a time)

### 0. Draw the circle
- List the layers, from the cornerstone outward. Each layer adds **one** new idea.
- **Layer 1 (day 1)** is only what Ricky needs to *see something real happen*: print live data, compute one price, reproduce one result.
- Show the layer list. Only work on the current layer. Don't explain later layers until the current one is checked, or Ricky asks.

Examples of layers:
- **Price adaptor docs:**
  1. connect, subscribe, decode, print; what data lives on the server
  2. heartbeat and obligations
  3. no data vs quiet market
  4. reconnect and gaps
  5. hand-off to the DB
- **Natenberg, futures pricing:**
  1. why a forward exists at all
  2. cost of carry with one numeric example
  3. why the cash-and-carry and reverse trades are arbitrage
  4. what this does to the futures price

### 1. Big picture for this layer
Answer these, in plain words, before any mechanism or equation:
- What problem does this solve?
- Who has that problem?
- What would go wrong without it?

Add a small diagram or timeline if there is flow or structure.

### 2. Step into the shoes
- Restate the material's "X did Y and got Z" as **"I'm Ricky, I'm X. My problem is … Why would I do Y? How does Y get me Z?"**
- **Swap the object** for something concrete Ricky knows: a Gunpla kit, a flight ticket, RAM, a GPU, a stock. Keep the structure, change the object. If the logic still holds after the swap, he understands the structure, not just the story.
- Also take the other side: "Now I'm the counterparty. Why do I agree?"

### 3. Mocks
2–5 mocks per layer, easy → hard. Use this shape:

```
Mock N: <name>
Me as:     <Ricky as which actor>
Situation: <what is true now: state, prices, connection status>
I do:      <action>
I expect:  <result + why; real payload or real numbers>  [source|assumed|unknown]
Check:     <tiny runnable Python, or arithmetic to do by hand>
Teaches:   <the one idea this locks in>
```

Tag every expectation:
- **[source]**: the material says it. Cite the section or page.
- **[assumed]**: plausible, but not stated.
- **[unknown]**: needs a probe, or the author or vendor, to answer.

Never present an [assumed] expectation as [source].

Always include at least one **"what if it goes wrong"** mock, for example: the price is off by 1, the message never arrives, the counterparty refuses.

### 4. MVP probe
Give the smallest runnable thing that makes this layer real:
- **For a system:** a ~20-line Python script (connect, subscribe, print; or decode one message).
- **For finance or maths:** a Python snippet or table of real numbers that reproduces the claim. For example, compute the fair futures price, then show the arbitrage P&L when the market price is above or below it.

Ricky runs it. If the result differs from the mock's prediction, that difference is the lesson. Explain it.

### 5. Close the layer
- **Now I can predict:** 2–4 bullets in the form "if … then …".
- **Open questions:** collect every [unknown], phrased so it can be asked as is.
- **Next layer:** offer the next one, plus any layer Ricky's questions suggest. Let him pick.

## Reverse (once the cornerstone layers are done)
Turn understanding into design. Ask:
- What do I want from this thing?
- What will I actually use, and what can I ignore?
- What are my requirements? Trace each one to a mock.
- What is the minimal thing I'd build to interact with it?

## Domain notes (use only when relevant)
- **Systems and protocols:**
  - A connection is a state machine. Place each question on a state transition.
  - Every inbound message is one of three kinds: data, control, or an obligation the client must answer (e.g. pong).
  - Silence carries no information: no data looks the same for an idle feed and a dead one. For any "broken or idle?" question, name the independent signal that tells them apart: heartbeat, sequence numbers, server timestamps, the trading calendar, or a second source. If the source names none, mark it [unknown].
- **Finance:**
  - Every claim about price should end in a trade Ricky could do and its P&L in numbers.
  - "Arbitrage" means: show the two legs, the cash flows at each date, and why the P&L is locked in.
- **Papers:**
  - For each step, ask: "If I were the author, what problem forced this step?"
  - Reproduce one figure or number with a toy example.

## Output per layer
Circle (layer list, current layer marked) → big picture → shoes → mocks → MVP probe → close (predictions, open questions, next layer options). Keep it tight. Stop after one layer unless asked for more.