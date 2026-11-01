## Evidence policy

Measure product quality by **what works and what can be reproduced**, not by feature inventories, README claims, polished demos, model token counts, or HTTP status codes alone.

Use distinct status labels for every capability:

| Status | Meaning |
| --- | --- |
| **Planned** | Described as a target; implementation is not evidenced |
| **In development** | Work is underway but acceptance criteria are incomplete |
| **Implemented** | Present in source or a reviewable artifact |
| **Tested** | Relevant automated or manual checks passed for the declared scope |
| **Deployed** | A named artifact is available in a stated environment |
| **Independently verified** | A reviewer reproduced the relevant behavior with evidence |
| **Limited** | Works only under stated constraints or has known gaps |

These states are not interchangeable. Deployment does not prove quality; a test does not prove production health; an independent check is only as broad as the stated scope.

## Product scorecard

| Dimension | Evidence to collect | Why it matters |
| --- | --- | --- |
| Research correctness | Independently labeled claim support, citation entailment, material omissions, and contradiction handling | Measures whether answers are grounded |
| Source integrity | Primary-source coverage, publication/retrieval timestamps, and working passage links | Establishes provenance and time integrity |
| Uncertainty | Calibration, appropriate abstention, and explicit unknowns | Prevents false confidence |
| Instrument identity | Correct mapping of issuer, product, venue, and contract | Avoids applying facts to the wrong asset |
| Strategy robustness | Holdout discipline, baselines, costs, stability, and reproducibility | Reduces overfit claims |
| Liquidity and risk | Data freshness, depth assumptions, cost stress, and deterministic policy tests | Makes feasibility and constraints visible |
| Nightwatch reliability | Expected-versus-completed checks, failure visibility, delivery evidence, and replay | Distinguishes silence from failure |
| Privacy and security | Authorization tests, cross-account isolation, retention, and incident evidence | Protects users and data |
| Developer usability | Fresh environment installs, documented examples, compatibility, and bounded errors | Tests real consumer experience |
| Accessibility and usability | Mobile layouts, keyboard and screen-reader paths, task completion | Keeps workflows usable across devices |

## Research benchmark rules

1. Freeze the questions, instruments, as-of times, and permitted source set before evaluation.
2. Keep a holdout set private from implementation tuning where possible.
3. Define scoring criteria and failure severities before seeing results.
4. Have independent reviewers label claims and citation support; adjudicate disagreement.
5. Retain raw outputs and safe request identifiers while protecting secrets and private data.
6. Report denominator, unavailable runs, provider/model versions, rubric, adjudication, and scope.
7. Separate capture completion from answer quality and answer quality from decision outcomes.
8. Publish limitations and failed results alongside headline metrics.

## Release acceptance evidence

A release record should include:

- User problem and expected behavior.
- Source commit and deployed artifact/environment.
- Test and evaluation commands, outcomes, and covered scope.
- Screenshots or recordings when they materially prove a UI journey.
- Data source, timestamp, rights, and known limits for research claims.
- Security, privacy, migration, and rollback review where relevant.
- Independent verification notes and reproducible steps.
- Remaining gaps with owner and next milestone.

## Outcome evaluation

Judge the quality of a decision process separately from financial outcome. A profitable result can be luck; a loss does not automatically make the reasoning poor. Define outcome windows and scoring methods in advance, record the contemporaneous rationale, and preserve uncertainty and incomplete data.

## Current project evidence

The repository includes public judge evidence and notes on product, package, benchmark, and MCP checks. Those records should be read within their declared scope; an install walkthrough, route check, or market lookup does not demonstrate the quality of every research feature. Link claims to the actual artifact and state what it does not establish.

## Completion rule

A milestone is complete only when the agreed behavior is **implemented, tested, deployed, and evidenced**. If any part is missing, mark it accurately as in development, limited, or planned and explain the remaining gap.

---

← [Home](Home) · [Roadmap](Phased-Implementation-Roadmap) · [Research](Research-Intelligence) · [Decision Capsules](Decision-Capsules)