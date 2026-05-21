---
description: Use when you need a fast, lightweight way to rank a backlog of features or growth experiments on a single comparable score
---

# ICE Scoring

A lightweight prioritization model that scores each candidate on three 1-10 dimensions — Impact (how much will it move the goal metric), Confidence (how sure are we), and Ease (how cheap is it to ship) — and multiplies them into a single number from 1 to 1,000. Popularized by Sean Ellis for growth experiment ranking, ICE trades RICE's precision for speed: any teammate can score an item in seconds, making it ideal when the backlog is long and the decision needs to happen this week.

## Steps

1. **List All Candidates** — Pull every backlog item, experiment idea, and feature request onto a single sheet without filtering. Keep one row per candidate with a short description so scorers know exactly what they are rating.

2. **Score Independently** — Have each team member rate Impact, Confidence, and Ease from 1 to 10 in private before any group discussion. Independent scoring prevents the loudest voice from anchoring the room.

3. **Calibrate the Outliers** — Surface items where individual scores diverge most (e.g., one person gave Impact 9, another gave 3). Discuss the assumption gap behind the difference rather than averaging blindly; usually one side has information the other lacks.

4. **Compute and Rank** — Multiply I × C × E for each item and sort descending. Draw a cut line based on team capacity; items above it enter the current cycle, items below stay in the backlog.

5. **Recalibrate After Execution** — When an experiment finishes, compare predicted Impact and Confidence against the actual result. Adjust the team's internal 1-10 rubric so future scores get sharper over time.

## Output Format

A structured report containing:

- **Candidate List**: Every item under consideration with a one-line description and primary goal metric.
- **Scoring Table**: Impact, Confidence, Ease, and ICE score for each candidate, with the scorer noted.
- **Ranked Shortlist**: Items sorted by ICE score with a cut line marking what enters the current cycle.
- **Calibration Notes**: Items where scores diverged most and the assumption gaps surfaced in discussion.
- **Rubric Definitions**: The team's working definition of what a 1, 4, 7, and 10 mean on each dimension.
- **Review Trigger**: Conditions (new data, completed experiments) that would justify rescoring the list.
