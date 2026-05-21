---
description: Use when a team needs to translate user experience quality into trackable metrics across five complementary dimensions
---

# HEART Framework

A user-experience measurement framework created at Google by Kerry Rodden that decomposes "experience quality" into five dimensions: Happiness, Engagement, Adoption, Retention, and Task Success. Each dimension is operationalized through a Goals-Signals-Metrics flow, where every metric traces back to a specific user behavior and a specific goal. HEART moves UX conversations from subjective claims like "it feels better" to defensible numbers, and it makes clear that not every product needs to track all five dimensions at once.

## Steps

1. **Scope the Product Area to Measure** — Pick a concrete feature or flow such as search, checkout, or onboarding. HEART works far better on a bounded surface than on an entire product, where the dimensions become too abstract to act on.

2. **Run Goals-Signals-Metrics for Each Dimension** — For every relevant dimension, write the goal in one sentence, identify the user behavior that signals the goal is being met, and only then define the metric that quantifies that signal. Skipping the signal step is the most common reason HEART programs drift from reality.

3. **Choose Two or Three Priority Dimensions** — Resist tracking all five. Early-stage features usually prioritize Adoption and Task Success; mature features lean on Retention and Happiness. Pick the dimensions that match the product's current question.

4. **Establish Baselines and Instrumentation** — Before any change, record current values for the chosen metrics using analytics platforms such as GA, Mixpanel, or Amplitude. Without a baseline you cannot tell whether a release helped or hurt.

5. **Ship Changes and Compare Across Dimensions** — After each release, compare the new HEART numbers against baseline. Watch for trade-offs: a change can lift Task Success while depressing Engagement if it frustrates users. Reading the dimensions together prevents tunnel vision.

6. **Feed Insights into Roadmap and OKRs** — Convert HEART findings into prioritized improvements and into the next cycle's OKRs. Pair HEART with A/B testing so the framework defines what to measure and experimentation tells you which changes actually move the numbers.

## Output Format

A structured report containing:

- **Scope**: The feature or flow under measurement and why it was chosen
- **GSM Table**: Goal, Signal, and Metric for each relevant HEART dimension
- **Priority Dimensions**: The two or three dimensions the team will actively track and the reasoning
- **Baseline Metrics**: Current values for every priority metric with the data source
- **Release Comparison**: Pre and post values per dimension, including any trade-offs observed
- **Insights and Actions**: What the numbers imply and the prioritized improvements that follow
- **Tracking Plan**: Dashboards, alert thresholds, and review cadence for ongoing measurement
