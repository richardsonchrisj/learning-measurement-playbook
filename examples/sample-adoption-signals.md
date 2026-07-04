# Worked Example: Adoption Signal Map

**Scenario:** an enterprise rollout of an AI assistant for document drafting to a 400-person function. Training delivered; leadership wants to know if adoption is "working." This is the filled-in [Adoption Signal Map](../templates/adoption-signal-map.md).

---

## Layer 1 — Behavioral signals

| Signal | Source | Hypothesis | Frequency |
|--------|--------|------------|-----------|
| % of eligible drafts started in the assistant | Document metadata + telemetry | If adoption is real, AI-first drafting grows toward default | Weekly |
| Repeat use within 7 days of first session | Assistant telemetry | Survived first contact — the week-2 cliff | Weekly |
| Median session turns (single-shot vs. iterative) | Assistant telemetry | Iteration indicates steering skill, not just habit | Monthly |
| % of users beyond the default template | Assistant telemetry | Depth beyond the trained path | Monthly |

## Layer 2 — Self-report signals

| Signal | Source | Hypothesis | Frequency |
|--------|--------|------------|-----------|
| "How disappointed if it disappeared?" (very / somewhat / not) | 2-question pulse | "Very" % tracks real indispensability | Monthly |
| Named use case, open text | Same pulse | Specific answers = integration; vague answers = compliance | Monthly |

## Layer 3 — Outcome proxies

| Signal | Source | Hypothesis | Frequency |
|--------|--------|------------|-----------|
| Median first-draft turnaround | Workflow timestamps | Drafting time drops for assistant users | Monthly |
| Revision-cycle count on assistant-drafted docs | Review tool | Quality guardrail — cycles shouldn't rise | Quarterly |

## Decision rules (written before launch)

| If we see... | By... | We will... |
|---------------|-------|------------|
| < 50% of first-time users return in week 2 | Week 4 | Friction interviews with 8 lapsed users |
| "Very disappointed" < 20% while usage climbs | Month 2 | Investigate mandated-use resentment before reporting adoption as healthy |
| Turnaround flat after 1 quarter | Quarter end | Revisit the use case; stop buying more training |

## What actually happened (illustrative)

Week 6 readout: behavioral usage at 61% weekly-active, but "very disappointed" stuck at 15% and open-text answers vague. The layers disagreed — which was the finding. Interviews showed people used the assistant because managers watched the dashboard, then rewrote everything manually. The fix wasn't training; it was killing the visible usage dashboard and re-anchoring managers on turnaround time. Behavioral *and* sentiment signals converged two months later.

The lesson this example exists to carry: **any single layer would have reported a false story.** Layer 1 alone: success. Layer 2 alone: failure. Together: a specific, fixable problem.
