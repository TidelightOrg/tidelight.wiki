# Financial Evidence Graph

> **A citation points to a source. A graph explains how evidence, claims, instruments, and decisions relate.**

The Financial Evidence Graph is a **target architecture** for inspecting why a claim matters, where it came from, what challenges it, and which scenarios or decisions depend on it.

## Relationship model

| From | Relationship | To | Why it matters |
| --- | --- | --- | --- |
| Event | reported by | Source | Identify origin and timing |
| Source | contains | Passage | Anchor a claim to a reviewable location |
| Passage | supports / contradicts / qualifies | Claim | Make the evidence stance explicit |
| Event or claim | affects | Issuer | Record the entity relationship |
| Issuer | represented by | Instrument | Preserve product-specific distinctions |
| Claim and exposure | inform | Scenario | Connect evidence to alternatives |
| Scenario | tested by | Experiment | Preserve methodology and result |
| Judgment | captured in | Decision Capsule | Keep the contemporaneous decision and outcome together |

Edges should be typed, sourced, time-bounded where relevant, and accompanied by a rationale. Direct facts must remain distinct from model-generated interpretations.

## Evidence quality

| Dimension | Review question |
| --- | --- |
| **Relevance** | Does the passage bear directly on the claim? |
| **Authority** | Is the source positioned to know; is it primary or independent? |
| **Freshness** | Is it current for the stated question? |
| **Specificity** | Does it cover the precise issuer, period, metric, and instrument? |
| **Independence** | Are apparently separate sources repeating the same origin? |
| **Contradiction** | What weakens the claim or supports another explanation? |
| **Coverage** | Which important source classes or perspectives are missing? |
| **Integrity** | Can the source and extracted passage be checked later? |

> Keep these dimensions inspectable. An opaque composite score can imply more precision than the evidence supports.

<details>
<summary><strong>Target node contracts</strong></summary>

| Node | Minimum information |
| --- | --- |
| **Source** | Canonical ID, publisher, title, publication and retrieval times, rights, integrity metadata |
| **Passage** | Source reference, precise location or excerpt bounds, language, extraction method |
| **Claim** | Proposition, scope, entity, effective time, review state, confidence basis |
| **Evidence relation** | Support, contradiction, qualification, or context; passage and rationale |
| **Event** | What occurred, affected entities, event time, provenance |
| **Issuer** | Canonical company identity and relevant identifiers |
| **Instrument** | Venue, product type, issuer relationship, terms, effective interval |
| **Scenario** | Hypothesis, horizon, assumptions, alternatives, invalidation conditions |
| **Experiment** | Method version, data snapshot, costs, baselines, metrics, result |
| **Decision Capsule** | Frozen judgment, authorization boundary, append-only outcome review |

</details>

## Temporal and provenance rules

1. Preserve publication and retrieval timestamps separately.
2. Retain source revisions or snapshots only where permitted and technically appropriate.
3. Record extraction or model version for derived claims.
4. Do not make a claim appear contemporaneous if its source was published later.
5. Maintain issuer-to-instrument mappings with effective intervals and supporting sources.
6. Keep corrections and superseding evidence visible; do not rewrite history.
7. Respect licensing, access control, retention, and redistribution restrictions.

## Researcher experience

Start with a concise claim and its strongest evidence. Place counterevidence beside it, then provide a traceable route through source passages and exposure links. Make freshness, missing coverage, and uncertain mappings visible. The graph should help navigate evidence, not decorate a conclusion with false certainty.

> [!NOTE]
> **Status:** source-aware research is part of Tidelight’s foundation. A durable graph with normalized claim nodes, typed evidence edges, temporal exposure mappings, and systematic contradiction coverage is planned until a production workflow and persisted records are demonstrated.

---

← [Home](Home) · [Architecture](Decision-Intelligence-Architecture) · [Research](Research-Intelligence) · [Decision Capsules](Decision-Capsules)