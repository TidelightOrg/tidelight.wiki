# Research Intelligence

> **Purpose:** turn financial questions into source-bounded understanding—not confident prose at any cost.

Tidelight’s repository and project materials identify server-side model and data integrations, including Qwen, Gemini, AgentKey, and market or research providers. Integrations are part of the foundation; provider configuration alone does not prove that each request succeeds or uses a given source.

## A reliable research path

| Step | Research discipline |
| --- | --- |
| **Scope** | Set entity, instrument, horizon, user scope, and as-of time. |
| **Retrieve** | Identify sources and preserve publication and retrieval times. |
| **Assess** | Separate source wording from interpretation; inspect support and contradiction. |
| **Compare** | Show alternatives, coverage gaps, and assumptions. |
| **Conclude** | State confidence basis, limitations, and what could change the view. |

## Evidence-centered answer

A strong response distinguishes:

- **Question and scope:** entity, instrument, horizon, and as-of time.
- **Observed facts:** source-backed statements with publication and retrieval times.
- **Interpretation:** reasoning kept separate from source wording.
- **Supporting and opposing evidence:** material considerations on both sides.
- **Coverage and gaps:** relevant perspectives not found or unavailable.
- **Scenarios:** plausible alternatives and invalidation conditions.
- **Instrument context:** issuer, tokenized representation, or derivative.
- **Limitations:** stale, missing, low-quality, inaccessible, or non-independent inputs.

Citations should sit next to the statements they support. Citing an article does not independently verify every claim in it.

<details>
<summary><strong>Reliability controls for providers</strong></summary>

The target architecture strengthens current model and data integrations with provider-specific health status, bounded retries, request deadlines, cancellation, durable job state where supported, schema validation, circuit breaking, and useful degraded behavior. Cache entries retain retrieval time and are never presented as current when stale. Users see when a provider is unavailable or a capability is limited.

Health checks should verify that the selected provider completes a representative request; a configured provider is not evidence of a successful request path.

</details>

## Time integrity

| Clock | Meaning |
| --- | --- |
| **Event time** | When the market or company event occurred |
| **Publication time** | When the source made the information available |
| **Retrieval time** | When Tidelight obtained the source |
| **Observation time** | Completion time of a candle or quote observation |
| **Decision time** | When the research or strategy judgment was recorded |
| **As-of time** | The knowledge boundary used for an analysis |

Historical evaluation must not use sources or observations published later. Preserve timezone and granularity; label estimates and delayed feeds. Do not treat ordinary shares as interchangeable with a venue-specific tokenized or derivative instrument.

## Model governance

> **Models may summarize, compare, and propose hypotheses. They do not verify their own claims or grant application permissions.**

Where practical, record model identity and workflow version, validate structured output, and keep a human-readable path to underlying evidence. Application policy—not model output—controls permissions and risk rules.

<details>
<summary><strong>Evaluation program</strong></summary>

Use a frozen question set with independently reviewed labels. Measure claim support, citation entailment, important omissions, contradiction handling, timestamp correctness, issuer/instrument identity, uncertainty calibration, and safe failure behavior.

Report the scoring rubric, sample size, adjudication, provider versions, and failures. A successful request or capture is not equivalent to research quality.

</details>

## Example: earnings outlook

For “Could this company be among the strongest earners next quarter?”, a useful response would present dated earnings and guidance evidence, analyst expectations with source and coverage limits, catalysts and counter-catalysts, the instrument in scope, uncertainty, alternatives, and observations that could change the view. It should not assert a ranking without a defined universe, metric, and evidence.

> [!NOTE]
> **Current foundation:** repository evidence includes financial research flows and AI/data-provider integrations. **Planned target capabilities:** a richer claim-level evidence graph, standardized contradiction scoring, frozen quality evaluation, and a complete audit contract. Treat these as planned until directly demonstrated and verified.

---

← [Home](Home) · [Evidence Graph](Evidence-Graph) · [Verification](Verification-and-Success-Metrics)