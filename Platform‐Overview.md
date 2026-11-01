Tidelight is an integrated ecosystem, not a single trading bot. This page distinguishes **existing product areas** from **proposed advancements**. A feature in source code does not by itself prove production health or research quality; verify the precise user journey and its evidence.

## Existing product areas and their evolution

| Area | Current foundation | Planned advancement |
| --- | --- | --- |
| **Research / Market Research** | Source-aware financial research, event analysis, issuer context, and guided AI-assisted workflows | More reliable orchestration, claim validation, contradiction modeling, and durable evidence graphs |
| **Markets / Overview** | Market context, quotes, watchlists, and asset or instrument discovery | As-of snapshots, reliable instrument mapping, liquidity context, and scenario relationships |
| **Strategy Lab** | Historical strategy experiments, risk and performance metrics | Multiple baselines, walk-forward controls, realistic venue costs, and stronger alpha skepticism |
| **Nightwatch** | Monitoring, alerts, supervised decisions, and paper workflows | Continuously evaluated hypotheses, bounded autonomous research, and measured outcomes |
| **Stock perpetual paper desk** | A simulated environment for studying stock-perpetual ideas | Better contract-aware cost and risk analysis; no real exchange execution is implied |
| **Developer ecosystem** | Repository evidence of REST, MCP, and SDK/package work | Consistent versioned contracts, authorization, examples, and consumer-tested releases |
| **Accounts and operations** | Supabase-backed authentication and data policies appear in the implementation | Auditable controls, retention and recovery guarantees, and service-level evidence |

The exact status of each capability can change. The project repository currently labels Tidelight as early development and not ready for use. See the [repository](https://github.com/TidelightOrg/tidelight) and [verification policy](Verification-and-Success-Metrics).

## How the parts connect

1. **Research** frames a question, retrieves relevant information, and presents its sources and uncertainty.
2. **Market context** helps identify relevant issuers and instruments, with each feed’s timestamps and limitations visible.
3. **Strategy Lab** examines whether a hypothesis survives historical testing and suitable comparison baselines.
4. **Liquidity and risk analysis** evaluates whether an instrument and assumed position are feasible under stated conditions.
5. **Nightwatch** revisits approved hypotheses and records changes within explicit permissions and paper boundaries.
6. **Decision records** are the proposed connective layer that preserves what was known, assumed, decided, and later observed.
7. **Developer interfaces** expose supported capabilities through documented, permission-aware contracts.

## Product boundaries

- Tidelight is an informational research product, not financial advice.
- Research output is not an order instruction or a guarantee of correctness.
- Paper workflows are simulations. They do not hold assets, manage customer funds, or place exchange orders.
- Issuer shares, tokenized products, and derivatives are different instruments with different terms and risks.
- Every external data source can be delayed, unavailable, incomplete, or limited by redistribution rights.
- Planned architecture in this Wiki must not be described as shipped until it is implemented and verified.

## Source of truth

The [main repository](https://github.com/TidelightOrg/tidelight) is the product-code source of truth. Its product-evolution documentation may provide useful technical context, but dated claims should be checked against current code and production evidence. This Wiki documents the intended direction and delivery standards.

---

← [Home](Home) · [Mission & Vision](Mission-and-Vision) · [Decision Architecture](Decision-Intelligence-Architecture)