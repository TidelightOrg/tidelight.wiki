## Architecture principles

1. **Preserve the working platform.** Prefer a small, well-tested extension over duplicated services or a broad rewrite.
2. **Keep a source of truth.** The main repository owns product code; package mirrors, generated clients, and documentation should synchronize with it.
3. **Version typed contracts.** Version APIs, events, schemas, and SDK clients. Preserve compatibility unless an explicit migration is planned.
4. **Enforce policy deterministically.** Models can formulate hypotheses; audited application code owns authentication, permissions, limits, and vetoes.
5. **Preserve as-of reproducibility.** Capture source and market observations at decision time; prevent future information from entering historical judgments.
6. **Distinguish observed from simulated.** Label provider data, cache, fixtures, historical replay, paper fills, and missing observations clearly.
7. **Prefer explicit failure.** Missing evidence or provider outages should return meaningful limited states, not fabricated completeness.

## Secure engineering

- Enforce authorization at every server-side boundary and scope private data to its owner or approved workspace.
- Keep provider credentials on the server; never include them in client bundles, logs, examples, or public artifacts.
- Validate input and output at external-provider boundaries; treat retrieved content as untrusted data.
- Apply quotas, timeouts, rate limits, replay protection, and idempotency where appropriate.
- Review file, URL, and prompt-ingestion paths for injection, SSRF, and unsafe rendering.
- Minimize sensitive data in telemetry and redact tokens, private report bodies, and account details.
- Review any existing live-order route against a global trading-mode policy; the product’s paper-first boundary must be enforceable in code.

## Data and schema changes

1. Document ownership, retention, visibility, and migration behavior before adding a persistent field.
2. Add indexes and constraints that reflect actual access patterns and invariants.
3. Make database policies explicit and test both authorized and unauthorized access paths.
4. Preserve existing user data through forward-compatible migrations and documented rollback steps.
5. Record event and source time separately from processing time.
6. Avoid migrations that silently reinterpret historical records.

## Reliability and observability

For every background or provider-driven workflow, define a bounded timeout, retry policy, terminal states, cancellation behavior, and duplicate-work handling. Emit structured logs with correlation identifiers while excluding secrets and unnecessary personal data. Track outcomes by stage so operators can distinguish provider failure, policy block, quota exhaustion, and user cancellation.

Operational readiness requires ownership, alert thresholds, incident notes, recovery procedures, and evidence for the service claims being made. A successful deployment or HTTP 200 alone is not a reliability guarantee.

## Testing and review

- Test business rules and boundary conditions, including stale, empty, duplicated, malformed, and partial data.
- Test authorization and cross-account isolation.
- Use representative fixtures with clear labeling; never confuse a fixture with a live provider observation.
- Review migrations, concurrency, idempotency, and failure recovery for asynchronous work.
- Verify user-facing behavior on mobile and with accessible navigation when changing an interface.
- Record known limitations and reproducible steps for any deferred coverage.

## Release discipline

A release note should identify the user problem, changed behavior, migration or configuration needs, tests, deployed artifact, verification evidence, and rollback path. A PR merge is a source-control event, not proof that production behavior works. Update the Wiki when evidence changes a feature’s status.

---

← [Home](Home) · [Roadmap](Phased-Implementation-Roadmap) · [Governance](Contributing-and-Governance) · [Verification](Verification-and-Success-Metrics)