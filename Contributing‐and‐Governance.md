# Contributing & Governance

> Tidelight advances through small, reviewable changes that solve real user or research problems while protecting working behavior and clear boundaries.

## Proposal brief

Before implementation, describe the problem, current behavior and evidence, smallest credible change, affected data/accounts/permissions/instruments, observable acceptance criteria, validation plan, migration and rollback, and current maturity status.

## Contribution path

1. Inspect the implementation and identify the smallest credible change.
2. Agree on contracts, acceptance criteria, and affected boundaries.
3. Build incrementally; keep the change isolated and reviewable.
4. Add checks for intended behavior, edge cases, authorization, and failure modes.
5. Update documentation, localization, examples, and affected package mirrors.
6. Review correctness, security, privacy, accessibility, and product clarity.
7. Deploy through the normal release path and identify the artifact and environment.
8. Reproduce the user journey; record evidence, limitations, and rollback readiness.

## Review lens

| Review area | Questions to resolve |
| --- | --- |
| Product fit | Does the change solve the stated problem without duplicating an existing capability? |
| Policy | Can model output bypass deterministic policy, permissions, or user control? |
| Data integrity | Are source/retrieval times, instrument identity, and simulation boundaries accurate? |
| Privacy | Is access owner-scoped? Could secrets or private reports leak? |
| Reliability | Are failures explicit, recoverable, and free of fabricated success? |
| Evidence | Do tests and docs match implementation and maturity? Can the release be recovered? |

<details>
<summary><strong>How project claims are governed</strong></summary>

Keep planned design separate from shipped functionality. Support milestone status with implementation references, relevant tests, a named deployed artifact, and observable verification. A successful build or merged pull request alone is not completion. Publish limitations and failed checks with the same care as successes.

</details>

## Maintain this Wiki

When roadmap status changes, link to the source change, checks, deployed artifact, and observed result. Update maturity only when evidence exists. Keep internal links, page titles, API descriptions, and package details aligned with the current repository and releases.

## Security reports

Use the repository’s published security policy and contact channel for responsible vulnerability reports. Do not post credentials, private account data, or exploitable details in public Wiki discussions.

---

**Related:** [Roadmap](Phased-Implementation-Roadmap) · [Engineering Standards](Engineering-Standards) · [Verification & Success Metrics](Verification-and-Success-Metrics) · [Home](Home)