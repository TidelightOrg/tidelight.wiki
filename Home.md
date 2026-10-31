# Tidelight — Intelligence Cloud

**See the signal between sessions.**  
*From market events to evidence, from evidence to decisions, and from decisions to measurable outcomes.*

[Website](https://tidelight.app) · [Source](https://github.com/TidelightOrg/tidelight) · [Developer docs](https://docs.tidelight.app) · [Status](https://status.tidelight.app)

---

## Welcome

Tidelight is a financial research and decision-intelligence platform focused on US equities, tokenized representations, stock perpetuals, and the market activity that continues beyond traditional trading sessions.

Our ambition is not to generate more trading signals. It is to make important financial judgments **understandable before a decision, testable before exposure, and accountable after the outcome**.

The platform connects research, market context, strategy testing, supervised paper workflows, and a developer ecosystem. This Wiki documents both the existing platform and the direction of **Tidelight Decision Intelligence OS**—the evolution toward a reproducible, evidence-first decision system.

> **Project status:** This Wiki is a product vision and engineering roadmap, not a claim that every proposed capability is already shipped. Consult the [source repository](https://github.com/TidelightOrg/tidelight), [production application](https://tidelight.app), and [verification criteria](Verification-and-Success-Metrics) to determine current behavior. Each newly implemented milestone must be verified on its own merits.

## Our north star

> **Every financial decision should be explainable before it happens, testable before money is committed, and accountable afterward.**

We are building a system that helps a researcher answer six questions:

1. **What happened?** Identify the original event and its timing.
2. **What supports it?** Trace each material assertion to a credible, dated source.
3. **What could prove it wrong?** Show conflicting evidence, alternative scenarios, and explicit invalidation conditions.
4. **Which instruments are affected?** Preserve distinctions among issuer shares, tokenized spot products, and perpetual contracts.
5. **What would this decision cost?** Model realistic market conditions, risk, and paper-execution constraints.
6. **What happened afterward?** Record the observed outcome and evaluate the quality of the original judgment.

## The Tidelight decision loop

```text
Event or question
       ↓
Evidence discovery → Source and claim verification
       ↓
Issuer and instrument exposure mapping
       ↓
Competing hypotheses and historical analogs
       ↓
Strategy validation + liquidity and risk assessment
       ↓
Human-authorized paper decision
       ↓
Monitoring, outcome evaluation, and learning
       ↺
```

**The workflow is connected, but user actions are not implicit.** Following a research link must never silently submit orders, start automated trading, or change permissions.

## Explore the Wiki

| Start here | What you will find |
| --- | --- |
| [[Mission & Vision|Mission-and-Vision]] | Purpose, long-term ambition, principles and users |
| [[Platform Overview|Platform-Overview]] | Existing product surfaces and how they fit together |
| [[Decision Intelligence Architecture|Decision-Intelligence-Architecture]] | End-to-end workflow, records, service boundaries and information flow |
| [[Research Intelligence|Research-Intelligence]] | Source acquisition, reasoning, reliability and evaluation |
| [[Financial Evidence Graph|Evidence-Graph]] | How facts, claims, issuers and scenarios become auditable |
| [[Liquidity & Risk Intelligence|Liquidity-and-Risk]] | Market microstructure, execution feasibility and risk vetoes |
| [[Strategy Lab|Strategy-Lab]] | Backtesting, walk-forward evaluation and placebo baselines |
| [[Nightwatch|Nightwatch]] | Supervised agents, monitoring, paper decisions and audit |
| [[Decision Capsules|Decision-Capsules]] | Timestamped, verifiable hypotheses and measured outcomes |
| [[Phased Implementation Roadmap|Phased-Implementation-Roadmap]] | Phases 0–8, dependencies, milestones and exit gates |
| [[Engineering Standards|Engineering-Standards]] | Architecture, security, operations and release quality |
| [[Verification & Success Metrics|Verification-and-Success-Metrics]] | What evidence proves progress and how results are measured |
| [[Design & Experience|Design-and-Experience]] | Preserve the brand while improving the workstation |
| [[Developer Ecosystem|Developer-Ecosystem]] | APIs, MCP, SDKs, packages and integration principles |
| [[Contributing & Governance|Contributing-and-Governance]] | How changes are proposed, reviewed, shipped and maintained |

## What we will preserve

Tidelight's visual identity, established layouts and navigation philosophy, production systems, user accounts, existing strategy and paper workflows, and developer integrations are **assets to strengthen—not foundations to discard**. Product polish is progressive, not a full redesign.

## What success looks like

A new user can ask a real financial question, inspect evidence and counter-evidence, explore historical scenarios, assess realistic costs and risk, conduct a controlled paper rehearsal, and later evaluate the result—without losing provenance between steps. An independent reviewer can reproduce the critical calculations and verify the decision record.

**For the implementation order and proof required at every release, begin with the [[Phased Implementation Roadmap|Phased-Implementation-Roadmap]].**

---

**Official links:** [Product](https://tidelight.app) · [Research](https://tidelight.app/research) · [Judge evidence](https://tidelight.app/judge) · [Developer docs](https://docs.tidelight.app) · [GitHub](https://github.com/TidelightOrg/tidelight)