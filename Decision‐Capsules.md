Financial forecasts are often persuasive before an event and conveniently forgotten afterward. A **Decision Capsule** is a proposed record that preserves exactly what a researcher believed at a particular time and later records what happened without silently rewriting the original.

The goal is auditable, falsifiable, accountable research—not unwarranted certainty in predictions.

## Capsule lifecycle

```text
Draft → Freeze the original judgment → Optional explicit paper authorization
  → Monitor evidence and outcomes → Review at the declared horizon
  → Append a result, explanation, and limitations
```

Freezing preserves the contemporaneous record. A later correction, changed thesis, or additional source creates a visible append or new version; it does not erase what was known earlier.

## Required record

| Field | Purpose |
| --- | --- |
| Capsule ID and schema version | Stable identity and migration context |
| Created/frozen time | Establish what was known at the time |
| Question, entity, instrument, horizon | Define scope and prevent ambiguous scoring |
| Thesis and alternative scenarios | Preserve the forecast and competing explanations |
| Claims and evidence references | Make support and contradiction inspectable |
| Assumptions and invalidation conditions | State what could change the view |
| Confidence basis | Explain uncertainty without false precision |
| Strategy or paper reference | Link a separate experiment or simulated action when applicable |
| Owner, permissions, visibility | Enforce private/public data boundaries |
| Outcome window and evaluation method | Define a fair later review |
| Result, source, and review time | Append observed outcome with provenance |
| Limitations and reviewer notes | Preserve context and disagreement |

## Evaluation discipline

Define measurable outcomes before the observation window ends. Separate forecast calibration from whether a trade made money. A sound process can lose money and a lucky process can profit. Choose appropriate reference classes and baselines, account for uncertainty and missing observations, and record unresolved outcomes rather than forcing a binary score.

Evaluation should report the original forecast, realized observation, horizon, method, source, missing data, and any adjudication. When multiple outcomes or interpretations are possible, show the rubric and reviewer disagreement.

## Privacy and publication

A public Capsule may reveal research ideas. Publish only explicitly selected fields and source references that may legally be shared. Never expose private account identifiers, balances, positions, credentials, or personal notes through a public replay. Provide access revocation for future views while preserving the integrity of the original audit record under the applicable retention policy.

## Relationship to the product

Capsules should connect through stable, versioned identifiers to research replays, Strategy Lab, Nightwatch, REST, MCP, and SDK capabilities. Implement compatibility adapters rather than creating a separate source of duplicated truth. A research result should never implicitly create a paper action; any such association requires explicit authorization and a clear distinction between proposal and recorded simulation.

## Current status

Decision Capsules are a **proposed signature capability** in the Decision Intelligence OS vision. They are not described here as implemented. Their schemas, immutable or append-only guarantees, access policies, evaluation workflows, and consumer interfaces require design, implementation, security review, and end-to-end evidence.

---

← [Home](Home) · [Architecture](Decision-Intelligence-Architecture) · [Nightwatch](Nightwatch) · [Verification](Verification-and-Success-Metrics)