# Developer Ecosystem

> Tidelight’s developer interfaces are intended to expose supported research and market capabilities with clear permissions, provenance, and versioned behavior.

REST, MCP, and SDK/package work exists in the repository, but maturity varies by release. An interface’s presence does not mean every product capability is available through every client.

## Interface map

| Interface | Intended role | What release verification should establish |
| --- | --- | --- |
| **REST API** | Authenticated access to supported research or market operations | Routes, scopes, quotas, schemas, and error behavior match the current contract. |
| **MCP** | Compatible agent clients discover and invoke supported tools | Published transport, tool list, authentication model, and execution path are confirmed. |
| **TypeScript SDK** | Typed client for supported REST operations | Published package installs cleanly; documented examples run. |
| **Python SDK** | Client for supported research workflows | Install, authentication, polling, and errors match released behavior. |
| **React package** | Reusable UI integration where provided | Exports, peer dependencies, and browser behavior are verified. |
| **CLI** | Command-line access where provided | Install, help output, auth boundaries, and representative commands work. |

Check exact route names, methods, versions, and supported operations against the current contract before advertising them.

## Contract principles

- Use stable, versioned schemas and explicit compatibility rules.
- Define account/project scope, authentication, quotas, and data visibility.
- Return typed results and bounded error states; make partial completion explicit.
- Use idempotency and safe polling for asynchronous workflows where supported.
- Distinguish a market lookup from a full research job.
- Never imply that a research endpoint can place an exchange order.

<details>
<summary><strong>Package and documentation release checks</strong></summary>

Test published packages from clean consumer environments, not only inside the monorepo. Keep mirrors synchronized with the authoritative repository. Examples should be minimal, secure, versioned, and runnable without real credentials. Document limits, freshness, asynchronous job behavior, retries, privacy, data rights, and compatibility.

A capability is not supported across the ecosystem until released clients can execute it, or their limits are explicit. Distinguish direct authenticated HTTP/MCP paths from any third-party connector’s tool exposure.

</details>

## Proposed decision-intelligence contracts

Research requests, evidence references, claim assessments, instrument mappings, experiments, and Decision Capsules may become shared contracts. Each addition needs API design, permissions/quota review, migration guidance, and package consumer tests. Do not promise a method or response field until it exists in a supported release.

## Developer resources

- [Developer documentation](https://docs.tidelight.app)
- [Main repository](https://github.com/TidelightOrg/tidelight)
- [API ecosystem](https://api.tidelight.app)
- [Verification & Success Metrics](Verification-and-Success-Metrics)

---

**Related:** [Decision Intelligence OS](Decision-Intelligence-Architecture) · [Engineering Standards](Engineering-Standards) · [Home](Home)