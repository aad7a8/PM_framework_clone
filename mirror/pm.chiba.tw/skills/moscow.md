---
description: Use when a cross-functional group needs to reach quick consensus on which requirements ship, which slip, and which are explicitly out of scope
---

# MoSCoW Method

A consensus-building prioritization technique that sorts requirements into four buckets: Must have (without it the release fails), Should have (important but not fatal), Could have (nice extras), and Won't have (deliberately deferred). Originating in Dai Clegg's DSDM agile framework, MoSCoW is faster than RICE and more structured than an Impact-Effort matrix, making it the default tool for release scoping, MVP definition, and stakeholder alignment when a deadline is closing in.

## Steps

1. **List Every Candidate Requirement** — Collect features, bug fixes, and stakeholder requests into one unfiltered list. Avoid judging items at this stage; the goal is to make sure nothing is forgotten before scoring begins.

2. **Define What "Must" Means** — Before classifying, the team aligns on the acid test: would the absence of this item block launch, break a contract, or cause regulatory failure? Without a shared definition, every requester defaults to calling their item a Must.

3. **Tag the Extremes First** — Start with Must (cannot ship without) and Won't (explicitly out this round), since they are easiest to agree on. Then work inward, sorting the remaining items into Should and Could based on user impact.

4. **Check the Must Ratio** — If Must items exceed roughly 60% of total effort, push back on the list. A release where everything is a Must has no prioritization at all and will almost certainly slip.

5. **Validate with Stakeholders** — Share the four-bucket view with sponsors and customers, paying special attention to the Won't list. People accept "explicitly deferred" much better than "silently forgotten."

## Output Format

A structured report containing:

- **Requirement Inventory**: The full list of candidates with a one-line description for each.
- **MoSCoW Classification**: Every item assigned to Must, Should, Could, or Won't with the rationale.
- **Effort Ratio Check**: Percentage of total effort sitting in each bucket, flagging any imbalance.
- **Must-Have Acid Test**: The shared criteria the team used to qualify Must items in this cycle.
- **Won't-Have Register**: Items explicitly deferred this round, with a note on when they might be revisited.
- **Stakeholder Sign-off Log**: Who reviewed the classification and any outstanding objections.
