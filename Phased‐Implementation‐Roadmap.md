# Phased Implementation Roadmap

> **Delivery principle:** strengthen the existing Tidelight platform in evidence-backed increments. This is not a rebuild or a wholesale redesign.

Phases are dependency-aware. Estimates are planning ranges, not commitments; independent work may run in parallel. A phase is complete only when its exit evidence passes—not when time elapses or a pull request merges.

**Priority key:** **P0** foundation and release-critical · **P1** core differentiation · **P2** integrated polish and scale.

## At a glance

| Phase | Focus | Priority | Planning range | Exit gate |
| --- | --- | --- | --- | --- |
| **0** | Audit and architecture baseline | P0 | 3–5 working days | Inventory and test baseline approved |
| **1** | Research reliability | P0 | 1–2 weeks | Independent, quality-gated evaluation |
| **2** | Evidence and provenance | P0 | 1–2 weeks | Claims trace to dated source passages |
| **3** | Instrument identity and exposure | P0 | 1–2 weeks | Mappings and limits verified |
| **4** | Strategy experiment rigor | P1 | 2–3 weeks | Reproducible holdout and baseline results |
| **5** | Liquidity and deterministic risk | P1 | 2–3 weeks | Cost and policy gates pass adversarial review |
| **6** | Nightwatch reliability | P1 | 2–3 weeks | Monitoring and delivery evidenced end to end |
| **7** | Decision Capsules | P1 | 2–3 weeks | Frozen judgment and append-only outcomes work |
| **8** | Developer ecosystem and scale | P2 | 2–4 weeks | Consumer-tested contracts and operational readiness |

> Effort assumes focused engineering capacity and may change after the Phase 0 audit.

<details>
<summary><strong>Phase 0 — Audit and architecture baseline</strong></summary>

**Work:** Audit Research, Market Research, Strategy Lab, Nightwatch, market feeds, Supabase, SDK/MCP interfaces, security, and operations. Establish reproducible test baselines, map current modules and contracts, and define migration and rollback paths. Verify production journeys rather than relying on historical smoke tests.

**Exit evidence:** Reviewed system map; feature-status inventory; baseline results; prioritized risks; approved schemas and ownership; rollback plan for each change.

</details>

<details>
<summary><strong>Phase 1 — Research reliability</strong></summary>

**Work:** Provider health, timeouts, bounded retries, durable states, cancellation, schema checks, safe error reporting, and freshness-aware caching. Add a frozen benchmark with independent labels for claim support, source alignment, omissions, contradiction handling, timestamps, instrument identity, calibration, and safe failure.

**Exit evidence:** Repeatable benchmark with rubric, versions, sample size, failures, and adjudication; clear provider outage states; no fabricated or unsupported claims counted as success.

</details>

<details>
<summary><strong>Phase 2 — Evidence and provenance</strong></summary>

**Work:** Normalized source and passage records; claim-to-evidence links; publication and retrieval timestamps; counterevidence and coverage states; integrity and rights metadata; inspectable answer-to-source lineage.

**Exit evidence:** Critical claims inspectable at cited passages; stale or unavailable evidence labeled; corrections traceable; access and redistribution policy respected.

</details>

<details>
<summary><strong>Phase 3 — Instrument identity and exposure</strong></summary>

**Work:** Canonical issuer and product mapping across ordinary shares, tokenized spot instruments, and perpetual contracts; venue-specific identifiers and terms; source-backed exposure edges and effective intervals.

**Exit evidence:** Precise instrument behind each quote or scenario is identifiable; ambiguous mappings visible; issuer facts never silently applied to another product.

</details>

<details>
<summary><strong>Phase 4 — Strategy experiment rigor</strong></summary>

**Work:** Freeze methodology before evaluation; separate training, validation, and untouched holdout; add walk-forward, benchmark, placebo, and sensitivity checks; report full metrics, trade logs, data boundaries, and costs. Preserve reproducible saved-run identity and clear publish, copy, and revoke behavior.

**Exit evidence:** Independent run reproduction; demonstrated holdout discipline; comparison with credible baselines; reported limitations and failed checks.

</details>

<details>
<summary><strong>Phase 5 — Liquidity and deterministic risk</strong></summary>

**Work:** Instrument-specific spread, depth, funding, fees, slippage, and exit assumptions; stress scenarios; deterministic account, leverage, exposure, stale-data, mode, and data-rights checks. Keep policy outside model judgment.

**Exit evidence:** Paper proposals show assumptions and risk results; missing or stale inputs block or limit feasibility claims; adversarial tests confirm model output cannot bypass risk vetoes.

</details>

<details>
<summary><strong>Phase 6 — Nightwatch reliability</strong></summary>

**Work:** Scoped watcher configuration; bounded scheduling; deduplication and idempotency; missed-check accounting; evidence timelines; pause controls; resilient notifications; paper-only event boundaries; replay and export.

**Exit evidence:** Trace one complete scheduled run from trigger through evidence, policy, result, notification, and replay; distinguish outages from quiet markets; imply no live-order authority.

</details>

<details>
<summary><strong>Phase 7 — Decision Capsules</strong></summary>

**Work:** Versioned Capsule schema; freeze and append lifecycle; explicit scope and outcome horizon; privacy-safe publication; access control; source-linked evaluation; adapters to research, experiments, Nightwatch, REST, MCP, and SDKs.

**Exit evidence:** Original judgment cannot be silently rewritten; later evidence and outcomes append with provenance; private fields remain private; reviewer can reproduce the declared evaluation.

</details>

<details>
<summary><strong>Phase 8 — Developer ecosystem and scale</strong></summary>

**Work:** Consistent API/MCP/SDK contracts; versioning and migration policy; authentication and quotas; package consumer tests; documented errors and rate limits; operational monitoring, recovery, and service ownership.

**Exit evidence:** Released clients work in fresh consumer environments; compatibility and limitations documented; operational evidence supports stated service levels.

</details>

## Cross-phase release discipline

Every phase includes security and privacy review, accessibility and mobile checks for user-facing changes, localization where supported, observability, migration safety, rollback steps, and updated documentation.

> [!CAUTION]
> A green build or merged pull request is not enough. Count a feature complete only when it is implemented, tested, deployed, and supported by the evidence in [Verification & Success Metrics](Verification-and-Success-Metrics).

---

← [Home](Home) · [Engineering Standards](Engineering-Standards) · [Governance](Contributing-and-Governance)