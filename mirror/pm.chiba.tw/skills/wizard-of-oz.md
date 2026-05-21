---
description: Use when validating demand for a complex or automated product concept by faking the backend with human operators before investing in real engineering
---

# Wizard of Oz Testing

A validation technique where the user-facing interface looks like a finished automated product, but humans operate the backend in real time. Borrowed from the curtain-hiding wizard in The Wizard of Oz, the method lets teams test whether users actually want a feature before committing months of engineering to build it. It is especially powerful for AI features, chatbots, recommendation engines, and any flow where the underlying technology is expensive, slow to build, or uncertain in value.

## Steps

1. **Define the Core Hypothesis** — Pick the one or two most critical assumptions to validate, such as "users will complete returns through a chatbot" or "personalized picks will lift add-to-cart by 20%." A focused hypothesis keeps the test clean.

2. **Build a Believable Front-End** — Create an interface convincing enough that users feel they are using a real product. A high-fidelity Figma prototype, a simple web form, or a chat window all work — what matters is that users do not suspect human intervention.

3. **Write the Wizard SOP** — Document exactly how the human operator behind the curtain responds: input format, target response time, quality standards, and decision rules. With multiple wizards, a shared playbook ensures consistent output.

4. **Run the Test with Real Target Users** — Recruit 10 to 20 actual target users — not colleagues, who will unconsciously help you. Observe behavior, log every interaction, and track completion rate, satisfaction, and repeat-use intent.

5. **Debrief and Analyze** — After the session, reveal that the backend was human and capture the user's reaction to that fact. Combine quantitative metrics with qualitative observations to answer the original hypothesis.

6. **Decide: Build, Iterate, or Drop** — If demand is validated, you now have real data and interaction logs to feed the engineering spec. If it fails, you have saved months of build cost. Wizard of Oz is a probe, not a production architecture.

## Output Format

A structured report containing:

- **Core Hypothesis**: The specific assumption the test was designed to validate.
- **Prototype Description**: The front-end surface users interacted with and the illusion it created.
- **Wizard Playbook**: Operator workflow, response-time targets, and quality standards used during the test.
- **Participant Behavior Log**: Key actions, completion rates, drop-off points, and unexpected use patterns.
- **Qualitative Insights**: User quotes, satisfaction signals, and reactions when the human backend was revealed.
- **Verdict and Build Recommendation**: Validated, mixed, or invalidated, with a clear next step for engineering investment.
