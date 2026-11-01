# Engineering Standards

> These standards define how Tidelight should earn trust in code: preserve working behavior, enforce safety in deterministic systems, retain evidence, and make failures visible.

## Design principles

| Principle | Engineering application |
| --- | --- |
| Extend carefully | Prefer a small, tested change over duplicated services or a broad rewrite. |
| Keep a source of truth | Keep product code in the main repository; synchronize generated clients and package mirrors deliberately. |
| Version contracts | Version APIs, events, schemas, and SDKs; document compatibility and migrations. |
| Enforce policy in code | Models may propose hypotheses. Audited application code owns identity, authorization, limits, and vetoes. |
| Preserve the as-of view | Separate event/source time from processing time and prevent future information from entering historical analysis. |
| Label data honestly | Distinguish provider observations, cache, fixtures, replay, paper fills, and missing data. |
| Fail explicitly | Return useful incomplete or unavailable states instead of implying certainty. |

## Security and privacy

- Enforce authorization at every server boundary; scope private records to their owner or approved workspace.
- Keep provider credentials server-side. Never expose secrets in client bundles, logs, examples, or public artifacts.
- Validate inputs and outputs at provider boundaries. Treat retrieved content as untrusted data.
- Apply quotas, timeouts, rate limits, idempotency, and replay protection where appropriate.
- Review URL, file, and prompt-ingestion paths for injection, SSRF, and unsafe rendering.
- Minimize telemetry; redact tokens, account details, and private report content.
- Make the paper-first product boundary enforceable in code and review any live-order path against a global mode policy.

## Data changes

1. Define data ownership, visibility, retention, and migration behavior before adding persistent fields.
2. Use constraints and indexes for real invariants and access patterns.
3. Make authorization policies explicit; test allowed and denied paths.
4. Preserve existing data with forward-compatible migrations and documented rollback steps.
5. Record source/event time separately from processing time.
6. Never silently reinterpret historical records.

<details>
<summary><strong>Reliability, tests, and operational readiness</strong></summary>

For each background or provider workflow, define bounded timeouts, retries, terminal states, cancellation, and duplicate-work handling. Structure logs with correlation identifiers while excluding secrets and unnecessary personal data. Track outcomes by stage so provider failure, policy block, quota exhaustion, and user cancellation are distinguishable.

Test business rules and boundaries, including stale, empty, duplicated, malformed, and partial data. Test authorization isolation, migrations, concurrency, idempotency, and recovery. Fixtures must be clearly labeled and never mistaken for live observations. Interface changes should be checked on narrow screens and with accessible navigation.

Operational readiness requires a named owner, alert thresholds, incident notes, recovery procedures, and evidence for service claims. A successful deployment or HTTP 200 does not alone establish reliability.

</details>

## Release evidence

A release note should identify the user problem, changed behavior, migration/configuration needs, tests, deployed artifact, verification evidence, and rollback path. A merged pull request proves a source-control event; it does not prove production behavior. Update capability status when new evidence changes it.

---

**Related:** [Roadmap](Phased-Implementation-Roadmap) · [Verification & Success Metrics](Verification-and-Success-Metrics) · [Contributing & Governance](Contributing-and-Governance) · [Home](Home)