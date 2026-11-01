# Decision Intelligence Architecture

> **Target state:** a closed-loop, auditable research-to-outcome system. Existing product surfaces provide a foundation; the integrated contracts and controls below are planned and require implementation evidence.

The architecture coordinates research, market context, strategy evaluation, supervised paper workflows, and outcome review. A research query is never trading authorization.

## Decision flow

| Stage | Key inputs | Decision record |
| --- | --- | --- |
| **1 · Observe** | User question, event, scope, as-of time | Intent and permitted context |
| **2 · Research** | Primary sources, provider responses, market observations | Source records with publication and retrieval times |
| **3 · Assess** | Claims, support, contradiction, freshness, coverage | Uncertainty and review state |
| **4 · Map exposure** | Issuers, instruments, venues, catalysts | Product-specific exposure and rationale |
| **5 · Compare** | Scenarios, alternatives, historical analogs | Assumptions, base rates, invalidation conditions |
| **6 · Validate** | Strategy tests, costs, liquidity, risk constraints | Reproducible metrics and deterministic vetoes |
| **7 · Rehearse** | Human-reviewed decision, paper workflow | Explicit authorization and rationale |
| **8 · Learn** | Monitoring observations and outcomes | Append-only outcome review linked to the original thesis |

## System boundaries

| Layer | Responsibility | Boundary |
| --- | --- | --- |
| **Experience** | Research, markets, experiments, monitoring, review | Label simulated, historical, cached, live, and missing data |
| **Orchestration** | Coordinate bounded work and typed results | Durable state, timeouts, cancellation, idempotency, retries |
| **Evidence** | Normalize sources and link claims to passages | Preserve identity, timestamps, integrity, and rights metadata |
| **Instrument & market** | Resolve issuer, product, venue, quote, and liquidity context | Never conflate issuer exposure with product-specific contract terms |
| **Research models** | Propose hypotheses and structured interpretations | Application code validates types, policy, and permissions |
| **Experiments** | Compare historical, holdout, and paper outcomes | As-of data rules, disclosed costs, reproducible results |
| **Decision record** | Connect evidence, assumptions, authorization, and outcomes | Append-only history; corrections remain visible |
| **Developer interfaces** | Expose documented capabilities | Authentication, scope, quotas, versioning, safe errors |

These are responsibility boundaries, not claims that each layer already exists as a separate deployed service.

<details>
<summary><strong>Target record contracts</strong></summary>

| Record | Minimum contents |
| --- | --- |
| **Research request** | Question, scope, user, permitted sources, locale, request time, policy context |
| **Evidence item** | Canonical source, publisher, author when known, publication and retrieval times, fingerprint, rights, excerpt location |
| **Claim** | Proposition, evidence links, support/contradiction, scope, confidence basis, review state |
| **Exposure edge** | Issuer/product relationship, direction, rationale, source, effective interval, uncertainty |
| **Scenario** | Hypothesis, horizon, assumptions, alternatives, defensible probabilities, invalidation criteria |
| **Experiment** | Strategy version, data snapshot, split method, costs, baseline, metrics, run identity |
| **Decision Capsule** | Frozen contemporaneous judgment, optional authorized paper action, appended outcome review |
| **Audit event** | Actor, action, resource, policy result, event time, correlation ID; no secrets |

</details>

## Decision policy

> **Models propose; deterministic controls decide what the system may do.**

1. Models do not grant permissions.
2. Application code enforces authentication, ownership, trading mode, exposure limits, data rights, and allowed actions.
3. Missing, stale, or ambiguous market inputs stay visible and may block a feasibility result.
4. Any order-like or simulated action requires clear, separate user authorization.
5. Paper records remain distinct from exchange orders and live balances.
6. Corrections never erase the original contemporaneous judgment.

## Reliability, security, and privacy

The target system records bounded job states, source/provider health, model versions, event-time timestamps, latency, quota and retry outcomes, and safe error categories. A failed stage should be diagnosable and retryable without duplicating side effects. Secrets and private report bodies stay out of logs and public decision records.

Private records require account-scoped authorization. Provider credentials remain server-side. Collection, retention, deletion, export, and cross-tenant access must have explicit controls; guessed identifiers or cached responses must never cross account boundaries.

## Related pages

[Research Intelligence](Research-Intelligence) · [Financial Evidence Graph](Evidence-Graph) · [Liquidity & Risk](Liquidity-and-Risk) · [Decision Capsules](Decision-Capsules) · [Engineering Standards](Engineering-Standards) · [Implementation Roadmap](Phased-Implementation-Roadmap)

---

← [Home](Home) · [Platform Overview](Platform-Overview) · [Research Intelligence](Research-Intelligence)