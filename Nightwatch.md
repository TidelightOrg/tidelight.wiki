Nightwatch is Tidelight’s persistent research and monitoring companion: it revisits relevant markets and prior hypotheses, checks what changed, and reports findings while the user is away. Its design goal is **supervised autonomy with strong boundaries**, not permissionless trading.

## Operating loop

1. Wake only on an approved schedule or configured material event trigger.
2. Read fresh instrument snapshots and monitored hypotheses within the user’s permitted scope.
3. Retrieve relevant updates and preserve source and observation times.
4. Compare new information with the previous thesis, counterevidence, and invalidation conditions.
5. Apply deterministic account, risk, and mode policy before proposing any action.
6. Record an auditable timeline entry and notify the user when configured.
7. Pause, request review, or produce a clearly labeled paper proposal.
8. Reconcile later observations with the original rationale without rewriting it.

## Trigger and permission model

Each watcher should state its target, data permissions, schedule, thresholds, notification preference, expiration, and pause control. Users should be able to inspect exactly what will be monitored. Quiet hours and delivery settings must be respected. A provider outage should produce a visible degraded or missed-check state, never a false “all clear.”

Monitoring permission is not trading permission. A simulated paper event must be labeled as simulated and use a distinct ledger. No background process should create a live exchange order based on a research result.

## Timeline and evidence

A useful event timeline includes:

- Trigger reason and execution time.
- Source updates and their publication/retrieval timestamps.
- Previous and current thesis versions.
- Supporting and opposing evidence changes.
- Market observations and their exact instrument identity.
- Risk and policy checks, including blocked proposals.
- Notification delivery or failure state.
- User approvals, edits, pauses, and paper-only records.

Every timeline item should link to its evidence and state whether it is observed, model-generated, or simulated.

## Reliability controls

Use bounded schedules, deduplication, idempotent jobs, retry limits, provider timeouts, and explicit cancellation. Apply per-user quotas and prevent one user’s state from appearing in another account. Maintain an append-only audit trail that excludes secrets. Track expected versus completed checks so a quiet system can be distinguished from a broken one.

## Daily summaries and alerts

Summaries should prioritize changes to active hypotheses, stale or missing data, risk conditions, and upcoming events. Alerts should be specific and actionable in the informational sense: explain what changed, why it matched the watcher, what evidence supports it, and where uncertainty remains. Avoid alarmist language and duplicate notifications.

## Current and planned status

Repository materials and the live product surface identify Nightwatch monitoring, alerts, and paper workflows as existing foundations. Durable evidence timelines, resilient scheduling and delivery, explicit missed-run accounting, and broad replay/export coverage are targets that require direct implementation and verification. A working background job or email alone does not establish that the end-to-end monitoring experience is complete.

---

← [Home](Home) · [Strategy Lab](Strategy-Lab) · [Decision Capsules](Decision-Capsules) · [Verification](Verification-and-Success-Metrics)