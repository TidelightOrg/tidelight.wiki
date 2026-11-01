# Verification & Success Metrics

> **Measure what can be reproduced.** A feature list, polished demo, model token count, or HTTP status code alone is not evidence of product quality.

## Capability status vocabulary

| Status | What the label means |
| --- | --- |
| **Planned** | A target is documented; implementation is not evidenced. |
| **In development** | Work is underway; acceptance criteria remain incomplete. |
| **Implemented** | Present in a named source path or reviewable artifact. |
| **Tested** | Relevant checks passed for a declared scope. |
| **Deployed** | A named artifact is available in a stated environment. |
| **Independently verified** | A reviewer reproduced the behavior and recorded evidence. |
| **Limited** | It works only under stated constraints or has known gaps. |

These labels are not interchangeable. Deployment does not prove quality, and a test does not prove production health. Every status claim needs scope and a date.

## Product scorecard

| Dimension | Evidence to collect | Quality question |
| --- | --- | --- |
| Research correctness | Independently labeled claim support, citation entailment, omissions, contradictions | Are answers grounded and materially complete? |
| Source integrity | Primary-source coverage, publication/retrieval times, passage links | Can a reviewer inspect provenance and timing? |
| Uncertainty | Calibration, abstention, explicit unknowns | Does confidence match available evidence? |
| Instrument identity | Issuer, product, venue, contract mapping | Are claims attached to the right instrument? |
| Strategy robustness | Holdouts, baselines, costs, stability, reproducibility | Does the result survive reasonable alternatives? |
| Liquidity & risk | Freshness, depth assumptions, cost stress, policy tests | Are constraints and feasibility visible? |
| Nightwatch reliability | Expected/completed checks, failure visibility, delivery evidence, replay | Can silence be distinguished from a healthy check? |
| Privacy & security | Authorization tests, cross-account isolation, retention, incidents | Are data and access boundaries enforced? |
| Developer usability | Clean installs, examples, compatibility, bounded errors | Can an external consumer use the interface? |
| Accessibility & usability | Mobile, keyboard, screen-reader paths, task completion | Can intended users complete the workflow? |

<details>
<summary><strong>Research benchmark protocol</strong></summary>

1. Freeze questions, instruments, as-of times, and allowed sources before evaluation.
2. Keep a holdout set away from tuning where possible.
3. Define scoring criteria and failure severity before seeing results.
4. Use independent labels for claim support; adjudicate disagreements.
5. Retain raw outputs and safe request identifiers while protecting secrets and private data.
6. Report denominators, unavailable runs, provider/model versions, rubric, adjudication, and scope.
7. Separate capture completion, answer quality, and decision outcomes.
8. Publish limitations and failed results with headline metrics.

</details>

## Release acceptance record

A reviewable release record should state the user problem, expected behavior, source commit, deployed artifact and environment, checks and coverage, data source and timing, security/privacy/migration review, independent verification, remaining gaps, owner, and next milestone. Include screenshots or recordings when they prove a material user journey.

## Evaluate decisions fairly

Judge decision process separately from financial outcome. A profitable result can be luck; a loss does not automatically make the reasoning poor. Define outcome windows and scoring methods in advance, preserve the contemporaneous rationale, and record uncertainty and missing data.

## Evidence in the current project

The repository contains public judge evidence and notes for product, package, benchmark, and MCP checks. Treat each artifact within its declared scope: an install walkthrough, route check, or market lookup does not establish the quality of every research feature. Link a status claim to the artifact and state what it cannot prove.

> [!NOTE]
> A milestone is complete only when its agreed behavior is implemented, tested, deployed, and evidenced. Otherwise mark it planned, in development, or limited and describe the remaining gap.

---

**Related:** [Roadmap](Phased-Implementation-Roadmap) · [Engineering Standards](Engineering-Standards) · [Research Intelligence](Research-Intelligence) · [Decision Capsules](Decision-Capsules) · [Home](Home)