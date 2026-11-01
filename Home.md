# Tidelight Intelligence Cloud

> **See the signal between sessions.** Turn market events into traceable evidence, considered decisions, and measurable outcomes.

[**Explore the product →**](https://tidelight.app) · [Source repository](https://github.com/TidelightOrg/tidelight) · [Developer docs](https://docs.tidelight.app) · [Service status](https://status.tidelight.app)

---

> [!IMPORTANT]
> **Project maturity:** Tidelight is in early development and is not ready for production use. This Wiki combines product direction, architecture proposals, and implementation plans; it does not mean each described capability is currently shipped. See the [repository](https://github.com/TidelightOrg/tidelight) and [Verification & Success Metrics](Verification%E2%80%90and%E2%80%90Success%E2%80%90Metrics) for evidence and current limits.

## The idea

Tidelight is a financial research and decision-intelligence platform focused on US equities, tokenized representations, stock perpetuals, and market activity beyond traditional trading sessions.

The goal is not to produce more trading signals. It is to make financial judgments **understandable before a decision, testable before exposure, and accountable after the outcome**. The long-term direction is a **Decision Intelligence OS** that connects research, market context, strategy validation, supervised paper workflows, and developer tools without losing provenance between steps.

## North star

> **Every financial decision should be explainable before it happens, testable before money is committed, and accountable afterward.**

A researcher should be able to answer:

| Decision question | What good looks like |
| --- | --- |
| What happened? | Identify the event, source, and timestamp. |
| What supports the claim? | Trace material assertions to dated, inspectable evidence. |
| What could prove it wrong? | Surface conflicting evidence, alternative scenarios, and invalidation conditions. |
| What is exposed? | Distinguish issuers, shares, tokenized spot products, and perpetual contracts. |
| What would a decision cost? | Account for liquidity, fees, slippage, and risk constraints. |
| What happened afterward? | Compare the recorded thesis with observed outcomes and learn from the difference. |

## The decision loop

1. **Observe** an event or frame a question.
2. **Research** sources and verify material claims.
3. **Map** affected issuers, instruments, catalysts, and risks.
4. **Compare** competing hypotheses and historical analogs.
5. **Validate** strategies and assess costs, liquidity, and risk.
6. **Rehearse** a decision in a controlled paper workflow.
7. **Review** outcomes and preserve the learning record.

> Human authorization remains explicit. Research must never silently submit orders, start automated trading, or change account permissions.

<details>
<summary><strong>How to read this Wiki</strong></summary>

Pages describe a combination of current foundations and future direction. Treat a capability as shipped only when implementation and verification evidence are linked. The roadmap defines sequence and release gates; the verification page defines what counts as proof.

</details>

## Explore the Wiki

### Product and intelligence

| Page | Purpose |
| --- | --- |
| [Mission & Vision](Mission%E2%80%90and%E2%80%90Vision) | Why Tidelight exists, who it serves, and the principles that guide it |
| [Platform Overview](Platform%E2%80%90Overview) | Product surfaces and how they fit together |
| [Decision Intelligence Architecture](Decision%E2%80%90Intelligence%E2%80%90Architecture) | Workflow, records, boundaries, and information flow |
| [Research Intelligence](Research%E2%80%90Intelligence) | Source acquisition, reasoning, reliability, and evaluation |
| [Financial Evidence Graph](Evidence%E2%80%90Graph) | Claims, evidence, entities, scenarios, and provenance |
| [Liquidity & Risk Intelligence](Liquidity%E2%80%90and%E2%80%90Risk) | Feasibility, costs, exposure, and risk controls |
| [Strategy Lab](Strategy%E2%80%90Lab) | Backtesting, holdouts, and robustness checks |
| [Nightwatch](Nightwatch) | Supervised monitoring and decision review |
| [Decision Capsules](Decision%E2%80%90Capsules) | Timestamped theses and measured outcomes |

### Build and verify

| Page | Purpose |
| --- | --- |
| [Phased Implementation Roadmap](Phased%E2%80%90Implementation%E2%80%90Roadmap) | Phases 0–8, dependencies, milestones, and exit gates |
| [Engineering Standards](Engineering%E2%80%90Standards) | Architecture, security, operations, and release quality |
| [Verification & Success Metrics](Verification%E2%80%90and%E2%80%90Success%E2%80%90Metrics) | Evidence and measures used to assess progress |
| [Design & Experience](Design%E2%80%90and%E2%80%90Experience) | Interaction principles and product experience direction |
| [Developer Ecosystem](Developer%E2%80%90Ecosystem) | APIs, MCP, SDKs, packages, and integration principles |
| [Contributing & Governance](Contributing%E2%80%90and%E2%80%90Governance) | Proposal, review, release, and maintenance practices |

## What success means

A user can investigate a real financial question, inspect evidence and counter-evidence, compare scenarios, assess realistic costs and risk, rehearse a controlled paper decision, and later evaluate the result. An independent reviewer can reproduce critical calculations and follow the decision record back to its sources.

**Start with the [roadmap](Phased%E2%80%90Implementation%E2%80%90Roadmap) for delivery order and the [verification plan](Verification%E2%80%90and%E2%80%90Success%E2%80%90Metrics) for release evidence.**

---

[Product](https://tidelight.app) · [Research](https://tidelight.app/research) · [Judge evidence](https://tidelight.app/judge) · [Developer docs](https://docs.tidelight.app) · [GitHub](https://github.com/TidelightOrg/tidelight)