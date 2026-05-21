---
description: Use when evaluating whether marketing spend, a channel, or a business model is economically sustainable by comparing lifetime value to acquisition cost
---

# LTV / CAC Ratio

A unit-economics framework popularized by David Skok that turns the vague question "is our marketing worth it" into a single computable ratio: customer lifetime value divided by customer acquisition cost. A ratio above 3 is the SaaS rule of thumb for healthy economics, and the companion CAC payback period tells you how long until that customer pays back the cost of acquiring them. Together they decide which channels to scale, which to kill, and how aggressively to invest.

## Steps

1. **Define Scope and Time Window** — Agree on a consistent LTV horizon (commonly 12 or 24 months) and on which costs belong in CAC (paid media, agency fees, sales salaries, tools). Without aligned definitions, every channel comparison is meaningless.

2. **Calculate LTV by Segment** — Compute LTV = ARPU × gross margin × customer lifetime, or ARPU × gross margin / monthly churn for subscription models. Calculate separately for each channel and customer segment, because blended averages hide drastically different economics.

3. **Calculate CAC by Channel** — Divide total acquisition cost in a period by paying customers acquired in the same period, channel by channel. Include hidden costs like discounts, free trials, and onboarding labor.

4. **Compute the Ratio and Payback Period** — LTV/CAC under 1 is bleeding, 1-2 is breakeven, 3 is the healthy floor, 3-5 is the sweet spot, and above 5 likely signals underinvestment. CAC payback under 12 months is healthy for SaaS; beyond 18 months cash flow gets dangerous.

5. **Identify the Lever** — Bad ratios stem from low LTV (a retention or pricing problem), high CAC (a marketing or conversion problem), or both (a product-market fit problem). Match the fix to the diagnosis.

6. **Set Thresholds and Recalibrate Quarterly** — Encode the ratio into channel decisions, for example "any new channel must hit LTV/CAC 2.0 within 90 days." Re-run the model each quarter, because privacy changes and channel saturation move CAC fast.

## Output Format

A structured report containing:

- **Definition Sheet**: LTV window, CAC scope, and segmentation rules used for the analysis
- **Per-Channel Economics Table**: LTV, CAC, ratio, and payback period for each channel and segment
- **Diagnosis**: Which channels are healthy, breaking even, or losing money, with the underlying driver
- **Lever Recommendations**: Specific actions to raise LTV or lower CAC, prioritized by impact
- **Investment Decision**: How to reallocate budget across channels based on the ratios
- **Tracking Dashboard**: Monthly LTV/CAC and payback trends with alert thresholds for each channel
