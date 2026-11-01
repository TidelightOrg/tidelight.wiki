# Liquidity & Risk Intelligence

> **A strong thesis is not an executable decision.** Ask whether this specific instrument can realistically be entered, held, and exited under stated conditions.

## Feasibility checklist

| Lens | Questions to resolve |
| --- | --- |
| **Instrument identity** | Is this an issuer share, tokenized spot product, or perpetual contract? Which venue and terms apply? |
| **Market conditions** | What timestamped spread, depth, mark/last price, and session context are available? |
| **Execution assumptions** | What order type, size, latency, slippage, and partial-fill behavior are assumed? |
| **Carrying costs** | What funding or borrow costs apply, over which window, and how are future costs estimated? |
| **Exit feasibility** | What depth is available on exit? How do stressed liquidity and price gaps affect impact? |
| **Portfolio exposure** | What issuer, sector, instrument, and directional concentration can be measured? |

## Cost disclosure

For every proposed paper scenario, separate the assumptions:

| Component | Disclose |
| --- | --- |
| Spread | Observed bid/ask and timestamp |
| Fees | Venue/product assumption and source |
| Slippage | Model, depth snapshot, size, uncertainty |
| Funding | Rate, interval, realized history or projection method |
| Borrow/carry | Whether applicable and how estimated |
| Exit impact | Estimated cost under ordinary and stressed depth |
| Data limits | Missing levels, stale snapshot, rate limits, instrument uncertainty |

> A single expected-cost estimate needs its assumptions and a plausible range. A visible order-book snapshot does not guarantee a future fill.

## Deterministic risk gates

The target policy layer checks position limits, leverage bounds, concentration, stale data, instrument identity, account mode, and applicable data restrictions. Controls should be deterministic, testable, versioned, and independently observable. A model may explain a risk finding; it must not override a policy veto.

Before a paper rehearsal, surface quote depth, estimated round-trip cost, adverse exit scenarios, funding assumptions, relevant exposure, and the risk result. If depth is stale or instrument identity uncertain, block a feasibility conclusion or label the analysis research-only.

<details>
<summary><strong>Failure and uncertainty states</strong></summary>

- A missing or delayed feed is **unknown**, not zero risk.
- A shallow visible book is not guaranteed executable liquidity.
- Issuer price history is not automatically a valid proxy for a tokenized or perpetual product.
- Funding history does not guarantee future funding.
- Market impact estimates are model outputs, not fill guarantees.
- Failed or partial observations remain visible in the decision record.

</details>

> [!WARNING]
> **Status:** repository evidence includes market and stock-perpetual paper workflows. A full venue-specific depth model, execution cost distribution, stressed exit analysis, and deterministic cross-tool exposure vetoes are planned target capabilities unless demonstrated in a verified journey. This page describes research and paper analysis, not live order execution.

---

← [Home](Home) · [Strategy Lab](Strategy-Lab) · [Nightwatch](Nightwatch) · [Architecture](Decision-Intelligence-Architecture)