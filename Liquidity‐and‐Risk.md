A compelling thesis can still fail as a trade if the instrument is illiquid, its spread is wide, funding costs are high, or the position cannot be exited near the assumed price.

Tidelight’s target liquidity and risk intelligence should answer: **Can this specific position realistically be entered, held, and exited under stated conditions?**

## Instrument-aware analysis

1. **Canonical product identification:** identify the issuer, underlying stock, tokenized spot product, or perpetual contract and its venue-specific terms.
2. **Market microstructure:** use timestamped order-book levels, spread, depth, mark and last prices, and market-session context where available.
3. **Execution assumptions:** state order type, size, latency assumptions, expected slippage, and partial-fill handling.
4. **Funding and carrying costs:** show funding rates, observation windows, payment timing, and the assumptions used to project future costs.
5. **Exit feasibility:** estimate available depth and potential impact for the exit side; evaluate stressed liquidity and price gaps.
6. **Portfolio exposure:** aggregate correlated issuer, sector, instrument, and direction exposure where the data supports it.

## Cost model

For a proposed paper scenario, report each component separately:

| Component | What to disclose |
| --- | --- |
| Spread | Observed bid/ask and timestamp |
| Fees | Venue or product assumptions and source |
| Slippage | Model, depth snapshot, size, and uncertainty |
| Funding | Rate, interval, realized history or projection method |
| Borrow/carry | Whether applicable and how estimated |
| Exit impact | Estimated cost under ordinary and stressed depth |
| Data limits | Missing levels, stale snapshot, rate limits, or instrument uncertainty |

A single expected-cost number should be accompanied by its assumptions and a plausible range. A visible order book snapshot cannot guarantee a future fill.

## Deterministic risk controls

The target policy layer should check position limits, leverage bounds, concentration, stale data, instrument identity, account mode, and applicable data restrictions. The controls should be deterministic, testable, versioned, and independently observable. A model may explain a risk finding but must not override a policy veto.

Before approving even a paper rehearsal, show available quote depth, estimated round-trip costs, adverse exit scenarios, funding assumptions, relevant portfolio exposure, and the deterministic risk result. If depth is stale or instrument identity is uncertain, block a feasibility conclusion or label the analysis research-only.

## Failure and uncertainty states

- A missing or delayed feed is **unknown**, not zero risk.
- A shallow visible book is not guaranteed executable liquidity.
- Issuer price history is not automatically a valid proxy for a tokenized or perpetual product.
- Funding history does not guarantee future funding.
- Market impact estimates are model outputs, not fill guarantees.
- Failed or partial observations must remain visible in the resulting record.

## Current and planned status

The product repository includes market and stock-perpetual paper workflows. A full venue-specific depth model, execution cost distribution, stressed exit analysis, and deterministic cross-tool exposure vetoes are **planned target capabilities** unless shown in a specific verified journey. This page describes research and paper analysis, not live order execution.

---

← [Home](Home) · [Strategy Lab](Strategy-Lab) · [Nightwatch](Nightwatch) · [Architecture](Decision-Intelligence-Architecture)