---
description: Use when making product decisions more rigorous by surfacing every implicit assumption, prioritizing by risk and cost, and tracking validation status on a shared board
---

# Hypothesis Board

A Kanban-style board that turns hidden product assumptions into visible, trackable cards. Each card states a hypothesis in the form "We believe that doing X will lead to Y because Z," with a risk level, validation method, success metric, and deadline. Cards flow through columns from Backlog to Prioritized to Testing to Validated or Invalidated. The board forces teams to replace "I think" with "we believe and here is how we will know," making strategy explicit, debate productive, and learning compounding over time.

## Steps

1. **Surface All Hidden Assumptions** — Run a 30-minute workshop where every team member writes the assumptions baked into the current strategy on sticky notes. A single feature usually hides 5 to 10 unspoken hypotheses that no one had named.

2. **Rewrite Each Card in Standard Form** — Convert every note to "We believe that X will lead to Y because Z." Hypotheses that resist this format usually reveal that the team does not actually know why the work is on the roadmap.

3. **Score Risk and Validation Cost** — Rate each hypothesis on two 1-to-5 scales: how painful if wrong, and how expensive to validate. Prioritize the high-risk, low-cost cards first — they offer the most learning per dollar.

4. **Design the Smallest Possible Experiment** — Match the cheapest valid method to each hypothesis. Use interviews when interviews suffice, a fake-door test before a full A/B test, and a Wizard of Oz before building any code.

5. **Define Success Before Running** — Lock the success threshold and metric on the card before the experiment starts. Defining "what counts as validated" only after seeing data invites confirmation bias.

6. **Review Weekly and Keep the Archive** — Hold a 15-minute weekly board review to advance cards through columns. Never delete invalidated cards — they form the team's institutional memory of "what we tried and why we stopped."

## Output Format

A structured report containing:

- **Hypothesis Inventory**: Every assumption surfaced, written in standard "We believe... because..." form.
- **Risk and Cost Matrix**: Each hypothesis scored on impact-if-wrong and cost-to-validate, with the prioritized top tier highlighted.
- **Active Experiment List**: Hypotheses currently in Testing with method, owner, success metric, and deadline.
- **Validated and Invalidated Archive**: Resolved cards with outcome, evidence, and lessons learned.
- **Board Snapshot**: Current count of cards in each column and the trend over the last sprint.
- **Next Sprint Pick List**: The next set of hypotheses queued for validation with rationale.
