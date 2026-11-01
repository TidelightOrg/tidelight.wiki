# Platform Overview

> **Tidelight is an integrated decision-intelligence ecosystem.** Its product areas connect market context, evidence-led research, controlled experimentation, risk awareness, and reviewable decisions.

This overview separates the repository’s current foundation from its intended evolution. A feature visible in code is not, by itself, proof of production availability or quality.

## Product map

| Product area | Current foundation | Intended evolution |
| --- | --- | --- |
| **Research** | Financial research and AI-assisted event analysis | Source-linked claims, contradiction handling, and durable evidence relationships |
| **Markets** | Market context, quotes, watchlists, and instrument discovery | Clear as-of times, robust identity mapping, liquidity context, and cross-instrument scenarios |
| **Strategy Lab** | Historical strategy experiments and risk/performance measures | Baselines, walk-forward controls, venue costs, and stronger robustness checks |
| **Nightwatch** | Monitoring, alerts, supervised decisions, and paper workflows | Bounded continuous research, evaluated hypotheses, and measured outcomes |
| **Stock-perpetual paper desk** | A simulated space for studying stock-perpetual ideas | Contract-aware cost and risk analysis; no live execution is implied |
| **Developer ecosystem** | Repository evidence of REST, MCP, and SDK/package work | Stable contracts, permissions, examples, and consumer-tested releases |
| **Accounts & operations** | Supabase-backed authentication and data-policy foundations | Auditable controls, retention, recovery, and service-level evidence |

## The intended decision loop

1. **Frame** a question about an event, issuer, or instrument.
2. **Gather** dated sources and market context, retaining coverage and freshness limits.
3. **Interpret** evidence while exposing assumptions, disagreement, and uncertainty.
4. **Test** a hypothesis against appropriate historical or scenario baselines.
5. **Assess** instrument-specific liquidity, costs, and risk under stated conditions.
6. **Record** the rationale and what would change the decision.
7. **Review** the outcome against what was knowable at the time.

The [Decision Intelligence OS](Decision-Intelligence-Architecture) describes the proposed connective architecture. [Decision Capsules](Decision-Capsules) describe the proposed durable record.

## Product boundaries

> [!IMPORTANT]
> Tidelight is an informational research product. Research is not financial advice, an order instruction, or a guarantee of correctness. Paper workflows are simulations: they do not hold assets, manage customer funds, or place exchange orders.

- Issuers, listed shares, tokenized representations, and derivatives are distinct instruments with different terms and risks.
- External data may be delayed, unavailable, incomplete, or restricted by source terms.
- Planned architecture must not be represented as shipped until implementation and verification support the claim.

<details>
<summary><strong>How to interpret capability status</strong></summary>

| Status | Evidence expected |
| --- | --- |
| Planned | Documented intent or roadmap entry. |
| Implemented | Present in a named code path or service. |
| Tested | A repeatable test demonstrates defined behavior. |
| Deployed | Available in a named environment at a dated point in time. |
| Verified | Independent or production evidence supports the stated user outcome. |

These labels apply to a specific capability and version; they do not imply the status of the whole product.

</details>

## Source of truth

The [main repository](https://github.com/TidelightOrg/tidelight) is the product-code source of truth. Its documentation provides technical context, but implementation and production claims should be checked against dated code, tests, and deployment evidence. The project currently describes itself as early development and not ready for use. See [Verification & Success Metrics](Verification-and-Success-Metrics).

---

**Explore:** [Mission & Vision](Mission-and-Vision) · [Product architecture](Decision-Intelligence-Architecture) · [Roadmap](Phased-Implementation-Roadmap) · [Home](Home)