# Learning Measurement Playbook

Templates and models for measuring learning transfer, AI adoption, and behavior change.

---

## I. Overview

Completion data tells you that something happened. It cannot tell you whether capability changed, whether behavior transferred to real work, or whether the work improved.

This playbook is a set of lightweight, reusable templates for measuring what matters: behavior, transfer, and performance signal. Every template is designed to be used by a working L&D or people-science team this quarter — not by a research department with a year and a budget.

**Who this is for:** L&D leaders, people scientists, learning engineers, and anyone accountable for proving that a learning or AI-adoption program did something.

## II. Why It Exists

Three beliefs run through every template here:

1. **Learning should be measured by behavior, not attendance.** The unit of success is a change in how work gets done.
2. **Signals beat scores.** You will rarely get a clean experiment inside an organization. You can almost always get converging signals — behavioral events, self-report, and outcome proxies that point the same direction.
3. **Lightweight and used beats rigorous and shelved.** Each template fits on a page or two, and each one has been shaped by the constraint of real programs: limited data access, limited time, real privacy obligations.

## III. The Templates

| Template | Use it when |
|----------|-------------|
| [Behavior-Change Rubric](templates/behavior-change-rubric.md) | You need to define, before launch, what changed behavior will look like |
| [Adoption Signal Map](templates/adoption-signal-map.md) | You're rolling out AI tools or new ways of working and need to see real adoption, not license counts |
| [Experiment Card](templates/experiment-card.md) | You want to test a learning intervention with product-team discipline |
| [AI Fluency Scorecard](templates/ai-fluency-scorecard.md) | You need to assess AI capability at individual or cohort level beyond "took the training" |
| [Learning Transfer Interview Guide](templates/learning-transfer-interview-guide.md) | You want qualitative evidence of transfer 4–6 weeks after a program |
| [xAPI Event Taxonomy](templates/xapi-event-taxonomy.md) | You're instrumenting learning experiences and need a consistent event vocabulary |

Worked examples live in [`examples/`](examples/):

- [Sample adoption signals](examples/sample-adoption-signals.md) — a filled-in signal map for an enterprise AI assistant rollout
- [Sample xAPI events](examples/sample-xapi-events.json) — real statement shapes matching the taxonomy

## IV. How to Use It

1. **Before designing the program**, fill in the Behavior-Change Rubric. If you can't describe the target behavior, you're not ready to design content.
2. **At design time**, build the Adoption Signal Map and pick your xAPI events. Instrumentation added after launch is instrumentation you don't have.
3. **At launch**, frame the program as an Experiment Card — hypothesis, signal, decision rule.
4. **At weeks 4–6**, run transfer interviews on a sample. Behavioral data tells you *what*; interviews tell you *why*.

## V. Roadmap

- [ ] Add a measurement maturity model (where to start when you have nothing)
- [ ] Add a signal-quality checklist (when a metric is safe to act on)
- [ ] Add worked examples from a second domain (manager development)

## VI. License

MIT. Use, adapt, and ship these inside your organization freely.

---

Chris Richardson — [chrisrichardson.dev](https://chrisrichardson.dev) · [LinkedIn](https://linkedin.com/in/richardsonchrisj)
