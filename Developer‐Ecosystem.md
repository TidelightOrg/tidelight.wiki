Tidelight’s developer ecosystem lets external applications work with permitted research and market information through documented interfaces. Integrations should preserve data provenance, authorization, and versioned behavior.

## Current foundation and target

The repository contains REST, MCP, and SDK/package work. Their precise capabilities and maturity vary by release; the presence of an interface does not establish that every product feature is supported in every client. The goal is coherent contracts across the ecosystem, not incompatible shadow APIs.

## Design principles

- Stable, versioned schemas for research jobs, evidence references, decisions, and experiments.
- Explicit account and project scopes, authentication, quotas, and data-visibility boundaries.
- Typed responses and bounded, documented error states; never return false success for partial work.
- Idempotency and safe polling for asynchronous research where the API supports it.
- Clear distinction between market lookups and full company-research jobs.
- Backward compatibility or a deliberate, documented migration path.
- No implicit exchange-order capability through a research endpoint.

## Intended interface roles

| Interface | Intended role | Release verification |
| --- | --- | --- |
| **REST API** | Authenticated access to supported research or market operations | Verify endpoints, scopes, quotas, response schemas, and error handling against the current API contract |
| **MCP** | Let compatible agent clients discover and invoke supported tools | Confirm the exact published server transport, tool list, authentication model, and execution path |
| **TypeScript SDK** | Typed client for supported REST operations | Install the published version in a clean environment and run documented examples |
| **Python SDK** | Python client for supported research workflows | Verify installation, authentication, polling, and error behavior using the released package |
| **React package** | Reusable UI integration where provided | Check its exported components, peer dependencies, and browser behavior |
| **CLI** | Command-line access to supported workflows where provided | Test installation, help output, authentication boundaries, and representative commands |

Route names and methods must be checked against current API contracts before being advertised. Document exact package versions and unsupported paths.

## Package and documentation quality

A capability is not “supported across the ecosystem” until current released clients can execute it, or their limitations are stated. Test published packages from fresh consumer environments, not only from the monorepo. Keep package mirrors synchronized with the authoritative repository. Examples should be minimal, secure, versioned, and runnable; never include real credentials.

Document rate limits, data freshness, asynchronous job semantics, retries, privacy, data rights, and compatibility. Avoid suggesting that a market quote tool is the same as a research-job execution tool. Distinguish direct authenticated HTTP/MCP paths from any third-party connector’s tool exposure.

## Proposed Decision Intelligence extensions

Research requests, evidence references, claim assessments, instrument mappings, experiments, and Decision Capsules may become shared versioned contracts. Their addition requires an API design, permissions and quota review, migration guidance, and package consumer tests. Do not promise a method or response field until it exists in a supported release.

## Developer resources

- [Developer documentation](https://docs.tidelight.app)
- [Main repository](https://github.com/TidelightOrg/tidelight)
- [API ecosystem](https://api.tidelight.app)
- [Package verification approach](Verification-and-Success-Metrics)

---

← [Home](Home) · [Architecture](Decision-Intelligence-Architecture) · [Engineering Standards](Engineering-Standards)