# Nightwatch

> **A persistent research and monitoring companion—designed for supervised autonomy, with clear user control and no permissionless trading.**

Nightwatch revisits relevant markets and prior hypotheses, checks what changed, and reports findings while the user is away.

## Monitoring cycle

| Step | Activity | Record or control |
| --- | --- | --- |
| **1 · Trigger** | Wake on an approved schedule or configured material event | Trigger reason and execution time |
| **2 · Observe** | Read permitted hypotheses and fresh instrument snapshots | Source and observation timestamps |
| **3 · Compare** | Assess new information against prior thesis, counterevidence, invalidation conditions | Versioned change summary |
| **4 · Apply policy** | Check account, risk, and mode before proposing an action | Deterministic result, including blocked proposals |
| **5 · Notify or pause** | Send configured alert, request review, or present a paper proposal | Delivery state and user control |
| **6 · Reconcile** | Compare later observations with original rationale | Append-only outcome record |

## User control and safety

Each watcher should disclose its target, data permissions, schedule, thresholds, notification preference, expiration, and pause control. Users should be able to inspect exactly what is monitored. Respect quiet hours and delivery settings. A provider outage becomes a visible degraded or missed-check state, never a false “all clear.”

> Monitoring permission is not trading permission. Paper events must be labeled simulated and kept in a distinct ledger. No background process should create a live exchange order from research.

## Evidence timeline

A timeline should link every change to its evidence and label whether it is **observed**, **model-generated**, or **simulated**. Capture trigger and execution time, source publication/retrieval times, thesis versions, evidence changes, exact instrument identity, risk checks, notification delivery state, and user approvals or pauses.

<details>
<summary><strong>Reliability and operational controls</strong></summary>

Use bounded schedules, deduplication, idempotent jobs, retry limits, provider timeouts, cancellation, and per-user quotas. Prevent cross-account state access. Keep secrets out of append-only audit records. Track expected versus completed checks so quiet markets can be distinguished from a broken monitor.

Daily summaries prioritize changes to active hypotheses, stale or missing data, risk conditions, and upcoming events. Alerts explain what changed, why it matched, what evidence supports it, and what remains uncertain. Avoid alarmist wording and duplicate notifications.

</details>

> [!NOTE]
> **Current foundation:** repository materials and the product surface identify Nightwatch monitoring, alerts, and paper workflows. **Targets requiring direct verification:** durable evidence timelines, resilient scheduling and delivery, missed-run accounting, and broad replay/export coverage. A background job or email alone does not prove the full monitoring journey works.

---

← [Home](Home) · [Strategy Lab](Strategy-Lab) · [Decision Capsules](Decision-Capsules) · [Verification](Verification-and-Success-Metrics)