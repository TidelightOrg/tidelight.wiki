## How to read this plan

This roadmap upgrades the existing platform. It is **not a rebuild or a wholesale UI redesign**. Phases are dependency-aware; estimates are planning ranges, not promises. Independent tasks may run in parallel, but a dependent milestone is complete only after its acceptance criteria pass.

**Priority:** P0 = foundational and release-critical; P1 = core differentiation; P2 = integrated polish and scale. Preserve working product journeys throughout delivery.

| Phase | Focus | Priority | Indicative effort | Main gate |
| --- | --- | --- | --- | --- |
| **0** | Audit and architecture baseline | P0 | 3–5 working days | Inventory and test baseline approved |
| **1** | Research reliability | P0 | 1–2 weeks | Independent quality-gated evaluation |
| **2** | Evidence and provenance | P0 | 1–2 weeks | Claims trace to dated source passages |
| **3** | Instrument identity and exposure | P0 | 1–2 weeks | Mappings and limitations are verified |
| **4** | Strategy experiment rigor | P1 | 2–3 weeks | Reproducible holdout and baseline results |
| **5** | Liquidity and deterministic risk | P1 | 2–3 weeks | Cost and policy gates pass adversarial review |
| **6** | Nightwatch reliability | P1 | 2–3 weeks | Scheduled monitoring and delivery are evidenced end to end |
| **7** | Decision Capsules | P1 | 2–3 weeks | Frozen judgment and append-only outcome lifecycle works |
| **8** | Developer ecosystem and scale | P2 | 2–4 weeks | Consumer-tested contracts and operational readiness |

Effort assumes focused engineering capacity and may change after the Phase 0 audit. Phase completion is determined by evidence, not elapsed time.

## Phase 0 — Audit and architecture baseline

**Work:** audit Research, Market Research, Strategy Lab, Nightwatch, market feeds, Supabase, SDK/MCP interfaces, security, and operations. Establish reproducible test baselines, map existing modules and contracts, and define migration and rollback paths. Verify production journeys rather than relying on historical smoke tests.

**Exit:** reviewed system map; feature status inventory; baseline results; prioritized risks; approved schemas and ownership; rollback plan for each change.

## Phase 1 — Research reliability

**Work:** provider health, timeouts, bounded retries, durable states, cancellation, schema checks, safe error reporting, and freshness-aware cache behavior. Add a frozen benchmark with independent labels for claim support, source alignment, omissions, contradiction handling, timestamps, instrument identity, calibration, and safe failure.

**Exit:** the benchmark is repeatable; results report the rubric, versions, sample size, failures, and adjudication; provider outage states are clear; no fabricated or unsupported claims are counted as success.

## Phase 2 — Evidence and provenance

**Work:** normalized source and passage records; claim-to-evidence links; publication and retrieval timestamps; counterevidence and coverage states; integrity and rights metadata; inspectable lineage from answer to source.

**Exit:** critical claims can be inspected at their cited passages; stale or unavailable evidence is labeled; corrections remain traceable; access and redistribution policy is respected.

## Phase 3 — Instrument identity and exposure

**Work:** canonical issuer and product mapping across ordinary shares, tokenized spot instruments, and perpetual contracts; venue-specific identifiers and terms; source-backed exposure edges and effective intervals.

**Exit:** users can identify the precise instrument behind a quote or scenario; ambiguous mappings are visible; issuer facts are not silently applied to a different product.

## Phase 4 — Strategy experiment rigor

**Work:** freeze methodology before evaluation; separate training, validation, and untouched holdout; include walk-forward, benchmark, placebo, and sensitivity checks; report full metrics, trade logs, data boundaries, and costs. Preserve reproducible saved-run identity and clear publish, copy, and revoke behavior.

**Exit:** an independent reviewer can reproduce a run; holdout discipline is demonstrated; the strategy is compared with credible baselines; limitations and failed checks are reported.

## Phase 5 — Liquidity and deterministic risk

**Work:** instrument-specific spread, depth, funding, fees, slippage, and exit assumptions; stress scenarios; deterministic account, leverage, exposure, stale-data, mode, and data-rights checks. Keep policy outside model judgment.

**Exit:** paper proposals show their assumptions and risk result; missing or stale inputs block or limit feasibility claims; adversarial tests confirm risk vetoes cannot be bypassed through model output.

## Phase 6 — Nightwatch reliability

**Work:** scoped watcher configuration; bounded scheduling; deduplication and idempotency; missed-check accounting; evidence timelines; pause controls; resilient notifications; paper-only event boundaries; replay and export.

**Exit:** a complete scheduled run can be traced from trigger through evidence, policy, result, notification, and replay; outages are distinguished from quiet markets; no live-order authority is implied.

## Phase 7 — Decision Capsules

**Work:** versioned capsule schema; freeze and append lifecycle; explicit scope and outcome horizon; privacy-safe publication; access control; source-linked evaluation; adapters to research, experiments, Nightwatch, REST, MCP, and SDKs.

**Exit:** the original judgment cannot be silently rewritten; later evidence and outcomes are appended with provenance; private fields remain private; a reviewer can reproduce the declared evaluation.

## Phase 8 — Developer ecosystem and scale

**Work:** consistent API/MCP/SDK contracts; versioning and migration policy; authentication and quotas; package consumer tests; documented errors and rate limits; operational monitoring, recovery, and service ownership.

**Exit:** current released clients work in fresh consumer environments; compatibility and limitations are documented; production operational evidence supports the stated service level.

## Cross-phase release discipline

Every phase must include security and privacy review, accessibility and mobile checks for user-facing changes, localization where supported, observability, migration safety, rollback steps, and updated documentation. A merged PR alone does not complete a milestone.

**No green status on build success alone.** Count a feature as complete only when it is implemented, tested, deployed, and supported by the evidence defined in [Verification & Success Metrics](Verification-and-Success-Metrics).

---

← [Home](Home) · [Engineering Standards](Engineering-Standards) · [Governance](Contributing-and-Governance)