---
description: Use when validating a product change with statistical evidence by comparing a control version against a treatment version on live users
---

# A/B Testing

A controlled experiment that randomly splits users into a control group seeing the current version and a treatment group seeing a variant, holding all other conditions constant. By comparing the resulting metrics with statistical significance testing, teams move beyond opinion and gut feel to decide which version truly performs better. A/B testing is the workhorse of conversion optimization, pricing trials, copy choices, and gradual feature rollouts wherever traffic volume is high enough to detect a meaningful effect within a reasonable window.

## Steps

1. **Write a Clear Hypothesis** — State the change, the expected metric movement, and the reasoning in the form "If we change X, then metric Y will move by Z, because reason R." No hypothesis means you are gambling, not testing.

2. **Calculate the Required Sample Size** — Use a sample size calculator with current baseline conversion rate, minimum detectable effect, and the 95% confidence level. Confirm your traffic can deliver that volume within the planned run window before launching.

3. **Design a Single-Variable Experiment** — Change one variable at a time. If you alter both button color and copy simultaneously, a positive result will not tell you which element actually drove the lift.

4. **Run for a Full Business Cycle** — Let the experiment run at least one to two complete weeks to absorb weekday and weekend variation. Resist the temptation to peek early and stop on a transient lead, which inflates false-positive risk.

5. **Analyze Primary and Guardrail Metrics** — Check statistical significance on the primary metric, then inspect guardrail metrics like refunds, churn, or long-term retention to make sure a short-term win is not hiding a long-term loss.

6. **Decide and Ship** — Significant positive result rolls out to 100%. Significant negative result kills the variant. Inconclusive result means the effect is too small to matter or you need more traffic — document and move on.

## Output Format

A structured report containing:

- **Hypothesis Statement**: The change, predicted metric movement, and underlying reasoning.
- **Experiment Design**: Variants, traffic split, target audience, and the single variable under test.
- **Sample Size and Duration**: Required users per arm, expected runtime, and confidence level.
- **Primary Result**: Conversion rates for control and treatment with lift, p-value, and confidence interval.
- **Guardrail Metrics**: Secondary metrics checked for negative side effects.
- **Decision and Rollout Plan**: Ship, kill, or iterate, with the next step and learnings logged to the experiment library.
