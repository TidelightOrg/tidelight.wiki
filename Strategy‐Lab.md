# Strategy Lab

> **Purpose:** disprove weak trading ideas before risking capital—not produce attractive equity curves without scrutiny.

Existing strategy experiments and paper workflows are the foundation. Reusable, rigorous evaluation is the intended advancement.

## Experiment lifecycle

| Stage | Required discipline |
| --- | --- |
| **1 · Hypothesis** | State the claim, instrument, timeframe, and permitted information set. |
| **2 · Freeze method** | Version the strategy/configuration and parameter-selection process before evaluation. |
| **3 · Split data** | Separate training, validation, and untouched holdout with documented boundaries. |
| **4 · Model costs** | Include fees, spread, slippage, funding, and venue-specific assumptions. |
| **5 · Compare** | Use credible benchmarks and placebo strategies, including cash or buy-and-hold where appropriate. |
| **6 · Review** | Preserve metrics, trade log, drawdown path, and limitations with the run identity. |

> Never tune against an untouched holdout. Once a result informs another iteration, replace the holdout or relabel it as used.

## Results that can be reviewed

| Measure | Reporting requirement |
| --- | --- |
| Return | Total and annualized values with exact convention |
| Risk | Volatility, drawdown path, and calculation method |
| Risk-adjusted performance | Formula, return frequency, risk-free assumption, and sample size |
| Activity | Trade count, turnover, win/loss distribution, and exposure |
| Friction | Fees, spread, slippage, and funding assumptions |
| Context | Baselines, data boundaries, small samples, and overlapping observations |

## Robustness

Evaluate across market regimes; use walk-forward windows, parameter sensitivity, fee/slippage stress, alternative baselines, and placebo or randomized-signal tests where suitable. Check survivorship and look-ahead bias, corporate actions, missing candles, and venue-specific history. Record failed checks as well as passes.

<details>
<summary><strong>Saved runs, publishing, and reuse</strong></summary>

A saved experiment should be reproducible from its method, data provenance, assumptions, and run identifier. Publishing exposes only selected public artifacts and discloses limitations. Copying a public strategy creates a distinct user-owned experiment and must not copy private portfolio state. Revocation disables future access while preserving audit history required by policy.

</details>

> [!NOTE]
> **Current foundation:** repository and product surfaces identify strategy experiments and paper workflows. **Planned or limited until verified:** walk-forward controls, untouched-holdout governance, broad baseline suites, robust cost modeling, and complete publish/copy/revoke lifecycle.

---

← [Home](Home) · [Liquidity & Risk](Liquidity-and-Risk) · [Verification](Verification-and-Success-Metrics)