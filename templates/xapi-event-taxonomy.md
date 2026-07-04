# xAPI Event Taxonomy

A consistent event vocabulary for instrumenting learning experiences. Inconsistent verbs and ad-hoc object IDs are why most LRS data is unanalyzable a year later.

Pair with the worked examples in [`examples/sample-xapi-events.json`](../examples/sample-xapi-events.json).

---

## Design Principles

1. **Instrument decisions, not just progress.** `completed` events are the least interesting statements in your LRS. The choices learners make — scenario responses, tool selections, retry decisions — carry the diagnostic signal.
2. **One verb, one meaning.** Pick a single verb per behavior and never improvise synonyms. `answered` and `responded` in the same store means every query needs an OR clause forever.
3. **Stable, hierarchical object IDs.** `https://org.example/courses/{course}/scenario/{n}/question/{n}` — so analysts can aggregate at any level of the hierarchy.
4. **Put analyst-relevant context in `context`, not in the activity name.** Cohort, program, version, and delivery mode belong in `context.extensions` and `contextActivities`.

## Core Verb Set

| Behavior | Verb IRI | Use when |
|----------|----------|----------|
| Started an experience | `http://adlnet.gov/expapi/verbs/launched` | Course/module/simulation opened |
| Finished an experience | `http://adlnet.gov/expapi/verbs/completed` | Defined completion criteria met |
| Made a choice | `http://adlnet.gov/expapi/verbs/responded` | Scenario choices, decision points, polls |
| Answered an assessment item | `http://adlnet.gov/expapi/verbs/answered` | Graded questions only |
| Practiced a skill | `https://w3id.org/xapi/dod-isd/verbs/practiced` | Rehearsal reps, simulator runs |
| Reflected | `https://w3id.org/xapi/dod-isd/verbs/reflected` | Journal entries, debrief responses |
| Applied in work | `https://w3id.org/xapi/dod-isd/verbs/applied` | Self- or system-reported real-work use |
| Asked for help | `http://adlnet.gov/expapi/verbs/asked` | Help requests, hint usage |

Keep the set under ~12 verbs. Every verb you add is a query someone must remember to write.

## Statement Shapes

### Choice event (the workhorse)

```
actor:    the learner (mbox or account)
verb:     responded
object:   .../scenario/{n}/question/{n}
          definition.type: cmi.interaction, interactionType: choice
result:   response: the selected option (full text, not an index)
context:  registration, program + cohort in contextActivities/extensions
```

Record the **full text** of the chosen option, not `"option_3"`. Option order changes; indexes rot; text survives.

### Application event (the one worth the most)

```
actor:    the learner
verb:     applied
object:   .../skills/{skill-id}
result:   success (optional), response: brief description
context:  extensions: { source: "self-report" | "system-observed" }
```

Label self-report vs. system-observed in every application statement. Mixing them unlabeled poisons the analysis.

## Governance

- **Registry file:** keep this taxonomy in version control; changes by pull request, with a named owner.
- **Version your extensions:** custom extension IRIs include a version path segment.
- **Query test:** before adding any event, write the question it answers and the query that would answer it. Can't write the query? Don't emit the event.
