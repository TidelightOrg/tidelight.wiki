Tidelight’s advancement program favors carefully scoped, reviewable delivery over sweeping rewrites. Each change should address a real user or research problem, show how the solution improves it, and preserve functioning product behavior.

## Proposal template

Describe a proposed change with:

- **Problem:** What real user or financial question is unsolved?
- **Existing behavior:** Where is it implemented, and what production or benchmark evidence was observed?
- **Proposed change:** What is the smallest credible improvement?
- **Risks and boundaries:** What data, accounts, permissions, instruments, or user decisions are affected?
- **Acceptance criteria:** What observable result demonstrates success?
- **Validation:** Which tests, independent review, deployment checks, or user journey will be reproduced?
- **Migration and rollback:** How will existing users and data be protected?
- **Status:** Is the work proposed, planned, in development, implemented, tested, or deployed?

## Contribution workflow

1. Inspect the current implementation and identify the smallest credible change.
2. Agree on contracts, acceptance criteria, and affected boundaries before broad implementation.
3. Build incrementally and keep changes isolated and reviewable.
4. Add tests for intended behavior, edge cases, access control, and relevant failure modes.
5. Update documentation, localization, examples, and package mirrors affected by the change.
6. Obtain review for correctness, security, privacy, accessibility, and product clarity.
7. Deploy through the normal release path and capture the exact artifact and environment.
8. Verify the actual user journey and record evidence, limitations, and rollback readiness.

## Review standards

Reviewers should check that:

- The solution addresses the stated problem without duplicating an existing capability.
- Model output cannot bypass deterministic policy or authorization.
- Source time, retrieval time, instrument identity, and simulation boundaries are represented correctly.
- Data access is owner-scoped and secrets or private reports are not exposed.
- Failure behavior is explicit and does not fabricate success.
- Tests and documentation match the implementation and declared maturity.
- A release can be rolled back or safely recovered.

## Governance of project claims

Keep planned design separate from shipped functionality. A milestone status should be supported by implementation references, passing relevant tests, deployed artifact, and observable verification. A successful build or merged PR alone is not completion. Publish limitations and failed checks with the same care as successes.

## Wiki maintenance

This Wiki is living documentation. When a roadmap milestone changes, link to the actual source commit, tests, deployed artifact, and observed results. Update status only when that evidence is available. Keep internal links, page titles, API descriptions, and package details aligned with the current repository and releases.

## Security reports

Use the repository’s published security policy and contact channel for responsible vulnerability reports. Do not place credentials, private account data, or exploitable details in public Wiki discussions.

---

← [Home](Home) · [Roadmap](Phased-Implementation-Roadmap) · [Engineering Standards](Engineering-Standards) · [Verification](Verification-and-Success-Metrics)