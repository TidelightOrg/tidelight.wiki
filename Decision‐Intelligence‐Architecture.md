Tidelight Decision Intelligence OS is a **proposed closed-loop, auditable research-to-outcome architecture**. It coordinates existing Tidelight tools while preserving their individual outputs and ensuring a research query never becomes implicit trading authorization.

## End-to-end decision flow

```text
Event or question
  ↓ intent, user scope, permissions, as-of time
Evidence retrieval
  ↓ primary sources, provider responses, timestamped market observations
Claim and source assessment
  ↓ support, contradiction, freshness, coverage, uncertainty
Issuer and instrument exposure mapping
  ↓ issuer ≠ tokenized spot instrument ≠ perpetual contract
Scenario and historical comparison
  ↓ assumptions, alternatives, base rates, invalidation conditions
Strategy and liquidity/risk assessment
  ↓ reproducible tests, costs, constraints, deterministic vetoes
Human-reviewed decision or paper rehearsal
  ↓ explicit authorization and recorded rationale
Monitoring and outcome review
  ↺ preserve the original record; append measured results
```

The full loop is the target architecture. Existing research, strategy, Nightwatch, and developer surfaces form a foundation, while the connected orchestration, durable records, and verification services described below require milestone-by-milestone implementation and evidence.

## System boundaries

| Layer | Responsibility | Required boundary |
| --- | --- | --- |
| **Experience** | Research, markets, experiments, monitoring, decision review | Clearly label simulated, historical, cached, live, and missing data |
| **Orchestration** | Schedule bounded research tasks and collect typed results | Durable job state, timeout, cancellation, idempotency, and retry policy |
| **Evidence services** | Normalize source records and link claims to passages | Preserve source identity, publication time, retrieval time, and integrity metadata |
| **Instrument and market services** | Resolve issuer, product, venue, quotes, and liquidity context | Never conflate underlying issuer exposure with product-specific contract terms |
| **Research models** | Generate hypotheses and structured interpretations | Models suggest; application code validates policy, types, and permissions |
| **Experiment services** | Run historical, holdout, and paper comparisons | As-of data rules, explicit fees and assumptions, reproducible results |
| **Decision record** | Connect evidence, assumptions, authorization, and outcomes | Append-only history; revisions and corrections remain visible |
| **Developer interfaces** | Expose documented research and market capabilities | Authentication, account scope, quotas, versioning, and safe error behavior |

These are architectural responsibilities, not assertions that each service already exists as a separate deployable component.

## Canonical records (target contracts)

A coherent system should define versioned schemas for:

- **Research request:** question, scope, user, permitted sources, locale, request time, and policy context.
- **Evidence item:** canonical source, publisher, author when known, publication time, retrieval time, content fingerprint, rights, and excerpt location.
- **Claim:** proposition, evidence links, support/contradiction stance, scope, confidence basis, and review state.
- **Exposure edge:** issuer/product relationship, direction, rationale, source, effective interval, and uncertainty.
- **Scenario:** hypothesis, horizon, assumptions, alternative paths, probabilities where defensible, and invalidation criteria.
- **Experiment:** strategy version, data snapshot, split methodology, costs, baseline, metrics, and run identity.
- **Decision Capsule:** frozen contemporaneous judgment, optional human-authorized paper action, and appended outcome review.
- **Audit event:** actor, action, resource, policy result, event time, and correlation identifier without secrets.

## Decision policy

1. Model outputs are proposals; they do not grant permissions.
2. Deterministic code enforces authentication, ownership, trading mode, exposure limits, data rights, and allowed actions.
3. Missing, stale, or identity-ambiguous market inputs must be visible and may block a feasibility result.
4. Any order-like or simulated action must be separately and clearly authorized by the user.
5. Paper records must remain distinct from exchange orders and live balances.
6. Corrections do not erase the contemporaneous original judgment.

## Reliability and observability

The target architecture records bounded job states, source and provider health, model/version information, event-time timestamps, latency, quota and retry outcomes, and safe error categories. Operations should allow a failed stage to be diagnosed and retried without duplicating downstream side effects. Secrets and private report bodies must not appear in logs or public decision records.

## Security and privacy

Use account-scoped authorization on every private record. Keep provider credentials server-side. Minimize collected personal information, define retention and deletion behavior, and validate export and access boundaries. Cross-tenant data must never be reachable through guessed identifiers or cached responses.

## Read more

- [Financial Evidence Graph](Evidence-Graph)
- [Research Intelligence](Research-Intelligence)
- [Liquidity & Risk Intelligence](Liquidity-and-Risk)
- [Decision Capsules](Decision-Capsules)
- [Engineering Standards](Engineering-Standards)
- [Phased Implementation Roadmap](Phased-Implementation-Roadmap)

---

← [Home](Home) · [Platform Overview](Platform-Overview) · [Research Intelligence](Research-Intelligence)