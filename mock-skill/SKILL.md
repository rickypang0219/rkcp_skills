---
name: "mock-skill"
description: "Learn a doc, system, book chapter, or paper one small layer at a time via big picture, actor's-shoes analogies, tagged mocks, and tiny runnable PoCs. Do not use for direct production coding."
---

# Mock Skill

Learn abstract material bottom-up in small circles via actor's-shoes reverse engineering + runnable probes. Apply `minimal-effort` (throwaway probes, no frameworks, no forecasting later layers).

## Loop (strictly 1 layer per turn; stop after Close)
0. **Circle:** List layers cornerstone-outward (+1 idea/layer; Layer 1 = see something real happen). Mark current layer; don't explain later ones.
1. **Big picture:** Plain words before math/mechanisms: what problem, who has it, what breaks without it (+ small diagram/timeline if flow).
2. **Actor's shoes:**
   - Restate "X did Y -> Z" as "I'm Ricky as X: my problem is…, why Y, how Y -> Z."
   - Swap object to concrete analogy (Gunpla, flight ticket, RAM/GPU, stock) to test structural understanding.
   - Flip to counterparty: why do they agree?
3. **Mocks:** 2–5 mocks (easy -> hard), ≥1 failure case, exact shape:
   ```text
   Mock N: <name>
   Me as:     <actor>
   Situation: <state / prices / connection>
   I do:      <action>
   I expect:  <result + why; real payload/numbers> [source|assumed|unknown]
   Check:     <tiny Python or hand arithmetic>
   Teaches:   <one idea locked in>
   ```
   Tags: `[source]` (cite section/page), `[assumed]` (never present as source), `[unknown]` (needs probe/vendor).
4. **MVP probe:** Smallest runnable check (~20-line Python script or numeric P&L/math table). Any diff vs mock = the lesson.
5. **Close:**
   - **Now I can predict:** 2–4 "if… then…" bullets
   - **Open questions:** all `[unknown]` phrased ready-to-ask
   - **Next layer:** offer next layer + user-driven branches; let user pick.

## Reverse (after cornerstone layers)
Turn understanding into design: what I want -> use vs ignore -> requirements traced to mocks -> minimal build.

## Domain Lenses (only when relevant)
- **Systems/protocols:** connection = state machine; inbound = data | control | obligation (e.g. pong); silence != info—name independent liveness signal (heartbeat, seqno, server ts, calendar, 2nd source) else `[unknown]`.
- **Finance:** end in a concrete trade + numeric P&L; arbitrage = both legs, dated cash flows, locked-in P&L.
- **Papers:** ask "if I were the author, what problem forced this step?" + toy reproduction of 1 number/figure.
