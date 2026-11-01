# Decision Capsules

> **A Decision Capsule preserves what was believed, what supported it, and what happened next—without rewriting the past.**

Financial forecasts can sound persuasive before an event and disappear from view afterward. A Capsule is a **proposed** record for auditable, falsifiable research, not a promise of predictive certainty.

## Lifecycle

1. **Draft** a scoped thesis and alternatives.
2. **Freeze** the contemporaneous judgment and its evidence.
3. **Authorize separately** any optional paper action.
4. **Observe** new evidence through the declared horizon.
5. **Review** the result and append the method, source, and limitations.

> Freezing protects the original record. Later corrections or new evidence are visible additions, not silent edits.

## Record design

| Record group | Fields to preserve |
| --- | --- |
| **Identity & scope** | Capsule ID, schema version, question, entity, instrument, horizon |
| **Time & thesis** | Created/frozen time, original thesis, alternative scenarios |
| **Evidence** | Claims, source references, support and contradiction |
| **Uncertainty** | Assumptions, invalidation conditions, confidence basis |
| **Access** | Owner, permissions, visibility, publication choices |
| **Evaluation** | Outcome window, method, realized result, source, review time, limitations |
| **Related work** | Strategy run or paper reference when applicable |

<details>
<summary><strong>Evaluation and scoring guidance</strong></summary>

Define measurable outcomes before the observation window ends. Keep forecast calibration separate from whether a trade made money: a sound process can lose money, and a lucky process can profit.

Choose appropriate reference classes and baselines. Account for uncertainty and missing observations; preserve unresolved outcomes instead of forcing a binary score. Report the original forecast, realized observation, horizon, method, source, missing data, and adjudication. If interpretations differ, show the rubric and reviewer disagreement.

</details>

## Privacy and publication

A public Capsule can reveal research ideas. Publish only deliberately selected fields and shareable source references. Never expose private account identifiers, balances, positions, credentials, or personal notes in a public replay. Revoking future public access should not silently alter the integrity of the retained audit record, subject to the applicable retention policy.

## Product integration

The planned design connects Capsules through stable, versioned identifiers to research replays, Strategy Lab, Nightwatch, REST, MCP, and SDK capabilities. Compatibility adapters should avoid a second source of truth. A research result never implicitly creates a paper action; any association requires separate authorization and clear simulation labeling.

> [!NOTE]
> **Status:** Decision Capsules are a proposed signature capability in the Decision Intelligence OS vision. Their schemas, append-only guarantees, access policies, evaluation workflow, and consumer interfaces still require design, implementation, security review, and end-to-end evidence.

---

← [Home](Home) · [Architecture](Decision-Intelligence-Architecture) · [Nightwatch](Nightwatch) · [Verification](Verification-and-Success-Metrics)