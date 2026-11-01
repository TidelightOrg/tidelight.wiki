A list of citations does not guarantee that a conclusion is justified. Decisions may depend on competing interpretations, indirect issuer exposure, instruments with different terms, and facts published at different times.

The **Financial Evidence Graph** is a target architecture for preserving those relationships so a researcher can inspect why a claim matters, where it originated, what contradicts it, and which scenarios or decisions depend on it.

## Core graph model

```text
Event ──occurs_at──> Time
  ├──reported_by──> Source ──contains──> Passage
  ├──supports / contradicts──> Claim
  ├──affects──> Issuer ──represented_by──> Instrument
  └──informs──> Scenario ──tested_by──> Experiment ──captured_in──> Decision Capsule
```

Edges must be typed, sourced, time-bounded where appropriate, and accompanied by a rationale. The graph should distinguish direct facts from model-generated interpretations.

## Node types

| Node | Required information |
| --- | --- |
| **Source** | Canonical URL or identifier, publisher, title, publication time, retrieval time, rights and integrity metadata |
| **Passage** | Source reference, precise location or excerpt bounds, language, and extraction method |
| **Claim** | Clear proposition, scope, entity, effective time, review state, and confidence basis |
| **Evidence relation** | Supports, contradicts, qualifies, or contextualizes; linked passage and rationale |
| **Event** | What occurred, affected entities, event time, and source provenance |
| **Issuer** | Canonical company identity and relevant identifiers |
| **Instrument** | Venue, product type, issuer relationship, trading terms, and effective interval |
| **Scenario** | Hypothesis, horizon, assumptions, alternatives, and invalidation conditions |
| **Experiment** | Method version, data snapshot, costs, baselines, metrics, and run result |
| **Decision Capsule** | Frozen judgment, authorization boundary, and append-only outcome review |

## Evidence quality dimensions

- **Relevance:** Does the passage bear directly on this claim?
- **Authority:** Is the source in a position to know, and is it primary or independent?
- **Freshness:** Is the information current for the stated question?
- **Specificity:** Does it address the precise issuer, period, metric, and instrument?
- **Independence:** Are apparently separate sources repeating the same origin?
- **Contradiction:** What evidence weakens the claim or supports another explanation?
- **Coverage:** What important source classes or perspectives are missing?
- **Integrity:** Can the referenced source and extracted passage be checked later?

These dimensions should be inspectable. Avoid compressing them into an opaque score that suggests more precision than the evidence supports.

## Temporal and provenance rules

1. Preserve source publication and retrieval timestamps separately.
2. Keep source revisions or snapshots where legally and technically permitted.
3. Record the extraction/model version for derived claims.
4. Do not make a claim appear contemporaneous if its source was published later.
5. Maintain issuer-to-instrument mappings with effective intervals and sources.
6. Keep corrections and superseding evidence visible rather than rewriting history.
7. Respect licensing, access control, retention, and redistribution restrictions.

## Researcher experience

The proposed interface should make the graph useful without overwhelming the reader: begin with a concise claim and its strongest evidence, show counterevidence beside it, and offer a traceable path through passages and exposure links. Freshness, missing coverage, and uncertain mappings should be visible. A diagram should be a navigation aid, not decoration that implies certainty.

## Current status

Tidelight already presents source-aware research as a product direction and foundation. A durable graph with normalized claim nodes, typed evidence edges, temporal exposure mappings, and systematic contradiction coverage is a **planned capability** unless a specific production journey and its persisted data are demonstrated.

---

← [Home](Home) · [Architecture](Decision-Intelligence-Architecture) · [Research](Research-Intelligence) · [Decision Capsules](Decision-Capsules)