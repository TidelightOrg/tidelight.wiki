Research is Tidelight’s primary sense-making engine. Its objective is **defensible, source-bounded financial understanding**, not confident prose at any cost.

## Reliability-first research

Tidelight’s repository and project materials identify server-side model and data integrations, including Qwen, Gemini, AgentKey, and market or research providers. The target architecture strengthens them with health-aware adapters and explicit boundaries:

- Provider-specific status and bounded retries.
- Request deadlines, cancellation, and durable job state where supported.
- Schema validation for model and data-provider responses.
- Circuit breaking and useful degraded behavior.
- Caching that preserves retrieval time and never presents stale data as current.
- Clear disclosure when a provider is unavailable or a capability is limited.

Provider presence in configuration does not prove that every request uses it successfully. Health checks should establish that the selected provider actually completes a representative request.

## Evidence-centered answer structure

A strong research response should distinguish:

1. **Question and scope** — entity, instrument, horizon, and as-of time.
2. **Observed facts** — source-backed statements with publication and retrieval times.
3. **Interpretation** — causal reasoning kept separate from source wording.
4. **Supporting and opposing evidence** — evidence that bears on each material claim.
5. **Coverage and gaps** — sources or relevant perspectives not found.
6. **Scenarios** — plausible alternatives, assumptions, and conditions that would change the conclusion.
7. **Instrument context** — issuer, tokenized representation, or derivative, with the distinction stated.
8. **Limitations** — stale, missing, low-quality, inaccessible, or non-independent inputs.

Citations should point as close as possible to the statements they support. An article citation does not independently verify every claim in that article.

## Time integrity

Record the relevant clocks separately:

- Event time.
- Source publication time.
- Provider retrieval time.
- Market candle completion or quote-observation time.
- Strategy or research decision time.
- Current as-of time.

Historical evaluation must not import sources or observations that became available later. Preserve timezone and granularity; label estimates and delayed feeds. Do not treat an issuer’s ordinary shares as interchangeable with a venue-specific tokenized or derivative instrument.

## Model governance

Language models may summarize, compare, and propose hypotheses. They must not decide application permissions, invent source records, silently override risk policy, or turn an uncertain statement into a verified fact. Record model identity and prompt or workflow version where practical, validate structured output, and retain a human-readable path to the underlying evidence.

## Evaluation program

Evaluate research with a frozen question set and independently reviewed labels. Measure claim support, citation entailment, important omissions, contradiction handling, timestamp correctness, issuer/instrument identity, uncertainty calibration, and safe failure behavior. Report sample size, scoring rubric, adjudication, provider versions, and failures. Capture success is not equivalent to research quality.

## Example target response

For a question such as “Could this company be among the strongest earners next quarter?”, a useful answer would show dated earnings and guidance evidence; analyst expectations with source and coverage limits; relevant catalysts and counter-catalysts; consensus or market expectations where available; the exact instrument under discussion; uncertainty and alternative scenarios; and the observations that would change the assessment. It should not assert a ranking without a defined universe, metric, and evidence.

## Current and planned status

The repository evidences financial research flows and AI/data-provider integrations as part of the current product foundation. The richer claim-level evidence graph, standardized contradiction scoring, frozen quality evaluation, and full audit contract described here are **target capabilities** and must be treated as planned until directly demonstrated and verified.

---

← [Home](Home) · [Evidence Graph](Evidence-Graph) · [Verification](Verification-and-Success-Metrics)