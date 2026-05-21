---
description: Use when a small team needs to ship meaningful work in a fixed six-week cycle without being trapped by an ever-growing backlog
---

# Shape Up

A product development method created at Basecamp that runs on six-week cycles followed by a two-week cool-down. Instead of fixed scope and variable time, Shape Up fixes the time (the "appetite") and lets scope flex. Senior people first shape rough but bounded pitches, leadership bets on which pitches enter the next cycle, and small autonomous teams build them. Unfinished work is killed by a circuit breaker rather than rolled over, which forces honesty about shaping and keeps the backlog from becoming a graveyard.

## Steps

1. **Set the Appetite** — Before designing a solution, decide how much time the problem is worth. Small Batch equals about two weeks, Big Batch equals six weeks. The appetite is a budget, not an estimate, and it constrains the shaping that follows.

2. **Shape the Pitch** — A senior PM or designer turns a raw idea into a bounded pitch using fat marker sketches and breadboards. The pitch names the problem, sketches a rough solution, lists rabbit holes to avoid, and explicitly draws a "no-go zone" of things this cycle will not do.

3. **Hold the Betting Table** — Once per cycle, leadership reviews pitches and bets on which ones to fund. Selected pitches enter the cycle; unselected ones are dropped entirely, not parked in a backlog. If an idea matters, it will surface again.

4. **Hand Off to a Small Team** — A team of one designer and one or two engineers takes the pitch and decides how to build it. They split work into scopes, sequence them, and own technical decisions. Managers do not write tickets or chase progress.

5. **Track Progress on a Hill Chart** — Each scope is a dot on a hill: uphill means still figuring out how, the summit means the unknowns are resolved, downhill means execution. Hill Charts replace percent-done reporting and surface stuck scopes earlier.

6. **Ship or Kill at Week Six, Then Cool Down** — At the deadline, finished work ships and unfinished work is killed by the circuit breaker. The team then takes a two-week cool-down to fix bugs, explore, and pay down tech debt before the next cycle begins.

## Output Format

A structured report containing:

- **Appetite**: The chosen budget (Small Batch or Big Batch) and the rationale
- **Shaped Pitch**: Problem, solution sketch, rabbit holes, and explicit no-go zone
- **Bet Decision**: Which pitches were funded for the cycle and which were dropped
- **Team and Scopes**: Assigned builders and the scopes they intend to ship
- **Hill Chart Status**: Current position of each scope on the uphill or downhill side
- **Cycle Outcome**: What shipped, what was killed by the circuit breaker, and why
- **Cool-down Plan**: Bug fixes, explorations, and tech-debt work for the two-week break
