---
description: Use when a team keeps treating symptoms of a recurring problem and you need to drill from the visible incident to its underlying root cause
---

# Five Whys

A root-cause analysis technique born inside the Toyota Production System that asks "why?" repeatedly, using each answer as the basis for the next question, until the chain reaches a structural or process-level cause that can actually be changed. The "five" is a heuristic, not a rule: sometimes three iterations are enough, sometimes seven are needed. The point is to stop the team from reacting at the first plausible explanation and to expose system-level fixes rather than blame-the-person fixes.

## Steps

1. **State the Problem Concretely** — Write the issue in one objective sentence with numbers and context. "Conversion is bad" is too vague; "checkout conversion dropped from 3.2% to 2.1% this week" is usable.

2. **Assemble the Right People** — Bring everyone connected to the problem into the same room. Doing five whys alone tends to confirm pre-existing assumptions and miss the cross-functional links.

3. **Ask Why, One Layer at a Time** — For each layer, require an answer grounded in evidence, logs, or data, not speculation. If the answer is "I think maybe…", pause and look up the real number before continuing down.

4. **Verify the Root Cause** — Once you reach a candidate root cause, test it by asking: "If we fix this, would the original symptom still occur?" If the honest answer is "probably yes", you have not reached the real cause yet.

5. **Define Corrective Action and Tracking** — Design a fix that addresses the root cause rather than the surface symptom, attach a metric and a review date, and come back to confirm the problem has actually disappeared.

## Output Format

A structured report containing:

- **Problem Statement**: The observable symptom described with specifics and numbers
- **Why Chain**: Each question and its evidence-backed answer, layer by layer
- **Root Cause**: The structural or process-level cause where intervention is possible
- **Verification Check**: The reasoning showing that resolving the root cause eliminates the symptom
- **Corrective Actions**: Concrete fixes targeted at the root cause, with owners
- **Follow-Up Plan**: Metrics to watch and the date when the team will reconvene to confirm resolution
