# Adoption Signal Map

License counts and login rates are not adoption. This template maps the signals that show a tool or way of working is actually changing how work gets done.

Use it at design time for any rollout — AI tools especially — so instrumentation exists before launch.

---

## The Map

For the thing being adopted, define signals in three layers. One layer alone will mislead you; the layers together triangulate.

### Layer 1 — Behavioral signals (what people do)

| Signal | Source | What it indicates | Frequency |
|--------|--------|-------------------|-----------|
| e.g., % of eligible tasks where tool was used | Product telemetry | Real workflow penetration | Weekly |
| e.g., repeat use within 7 days of first use | Product telemetry | Survived first contact | Weekly |
| e.g., depth of use (features beyond the default) | Product telemetry | Moving past novice usage | Monthly |

### Layer 2 — Self-report signals (what people say)

| Signal | Source | What it indicates | Frequency |
|--------|--------|-------------------|-----------|
| e.g., "I'd be annoyed if this went away" % | 2-question pulse | Perceived indispensability | Monthly |
| e.g., named use case in learner's own words | Pulse open text | Genuine integration vs. compliance | Monthly |

### Layer 3 — Outcome proxies (what the work shows)

| Signal | Source | What it indicates | Frequency |
|--------|--------|-------------------|-----------|
| e.g., cycle time on tasks the tool targets | Business system | Value materializing | Monthly/quarterly |
| e.g., quality metric on affected outputs | Review data | Adoption isn't degrading quality | Quarterly |

## The Adoption Curve Worth Watching

Track the *distribution*, not the average. A healthy rollout shows a moving distribution:

```
Aware → Tried once → Survived week 2 → Weekly habit → Default behavior → Advocate
```

The two cliffs where adoption dies:

- **Tried once → week 2.** Novelty ends, friction remains. Most "failed" rollouts fail here, silently.
- **Weekly habit → default.** The old way is still available and still comfortable. This cliff is about environment (workflow fit, manager modeling), not training.

## Rules

- **Every signal needs a hypothesis.** "We track X because if adoption is real, X moves." No hypothesis, no dashboard slot.
- **De-identify by default.** Adoption measurement one manager-click away from individual surveillance stops producing honest behavior. Report cohorts.
- **Disagreement between layers is the finding.** High self-report + flat behavior = social desirability. High behavior + negative self-report = mandated use breeding resentment. Both are actionable; averages hide both.

## Decision Rules

Write these before launch:

| If we see... | By... | We will... |
|---------------|-------|------------|
| < X% survived week 2 | Week 4 | Run friction interviews with lapsed users |
| Layers 1 and 2 disagree by > Y | Month 2 | Investigate before reporting either number upward |
| No outcome-proxy movement | Quarter end | Treat as adoption-without-value; revisit the use case, not the training |
