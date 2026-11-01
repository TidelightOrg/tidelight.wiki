Strategy Lab should help researchers **disprove weak trading ideas before risking capital**, not merely produce attractive equity curves. Existing Tidelight strategy and paper workflows are the foundation; rigorous, reusable evaluation is the intended advancement.

## Research workflow

```text
Hypothesis → Permitted signals → Frozen methodology
  → Training period → Validation → Untouched holdout
  → Costs and risk → Baseline comparison → Decision
```

## Experiment design

Every run should define and preserve:

- The hypothesis, instrument, timeframe, and permitted information set.
- Strategy code or configuration version and parameter-selection process.
- Data source, snapshot identity, missingness, and timestamp conventions.
- Training, validation, and holdout boundaries, including the reason for each split.
- Fees, spread, slippage, funding, and other venue-specific assumptions.
- Benchmark and placebo strategies, including a cash or buy-and-hold baseline where appropriate.
- Metrics, trade log, drawdown path, and known limitations.

Never tune against the holdout set. If a result causes another iteration, the holdout is no longer untouched and should be replaced or relabeled.

## Metrics to report

Report total and annualized return with the exact convention; volatility and drawdown; risk-adjusted measures with their calculation; trade count, turnover, win/loss distribution, and exposure; costs and funding; and comparison with stated baselines. Small samples and overlapping observations should be called out. A Sharpe ratio without its return frequency, risk-free assumption, and sample is not a complete result.

## Robustness checks

Use walk-forward evaluation, multiple market regimes, parameter sensitivity, fee and slippage stress, alternative baselines, and placebo or randomized-signal tests where appropriate. Check survivorship and look-ahead bias, corporate actions, missing candles, and venue-specific history. Record tests that fail as well as those that pass.

## Saved and shared runs

A saved experiment should be reproducible from its method, data provenance, assumptions, and run identifier. Publishing should expose only the selected public artifacts and disclose limitations. Copying a public strategy creates a distinct user-owned experiment; it must not copy private portfolio state. Revocation should disable future access while preserving the audit history required by policy.

## Current and planned status

The repository and product surfaces identify strategy experiments and paper workflows as existing foundations. Walk-forward controls, untouched holdout governance, broad baseline suites, robust cost modeling, and complete publish/copy/revoke lifecycle should be treated as planned or limited until their exact production paths are independently verified.

---

← [Home](Home) · [Liquidity & Risk](Liquidity-and-Risk) · [Verification](Verification-and-Success-Metrics)