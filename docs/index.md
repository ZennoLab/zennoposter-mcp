**English** · [Русский](ru/index.md)

# ZennoLab PublicApi — developer documentation

The local HTTP API of ProjectMaker and ZennoPoster: what it exposes, how a key is issued and
scoped, what the errors mean, and how the contract evolves. The API is loopback-only — see the
security model.

This site documents ZennoPoster **7.9.3 and newer** and ZennoDroid **2.6.1 and newer**, contract
version **1.7.0**, MCP servers **0.7.1** (MCP.ProjectMaker), **0.7.0** (MCP.ZennoPoster), **0.6.0**
(MCP.Android) and **0.4.0** (MCP.Instance). Which server goes with which product, and
how to read the versions off your own installation, are in [compatibility.md](compatibility.md).

- **[developer-guide.md](developer-guide.md)** — start here: quickstart, issuing a key,
  scopes/tiers, request examples per domain, `/capabilities`.
- **[api-reference.md](api-reference.md)** — the complete operation reference: every method
  grouped by domain with its verb, path, risk tier, required scope, request-body fields and
  response codes.
- **[versioning-and-deprecation.md](versioning-and-deprecation.md)** — semver policy (what's a
  breaking change), the deprecation window, and the `Deprecation`/`Sunset` header contract.
- **[compatibility.md](compatibility.md)** — which product version, contract version and MCP server
  version go together, and how to read all three off a running installation.
- **[errors.md](errors.md)** — every HTTP status / error code this API returns, and how to handle
  each one.
- **[data-collection.md](data-collection.md)** — what anonymized telemetry is collected for
  PublicApi usage and key issuance, what is not collected, and how it is handled.
- **[security-model.md](security-model.md)** — what an ApiKey does and doesn't protect against,
  localhost-only ingress, and audit.
- **[openapi/openapi.v1.json](openapi/openapi.v1.json)** — the machine-readable OpenAPI 3.0.3
  document. **[openapi/index.html](openapi/index.html)** renders it with Redoc — that's the API
  explorer in the site navigation.

Connecting an LLM client to the MCP servers is documented separately, in the
[repository README](https://github.com/ZennoLab/zennoposter-mcp). Install buttons for Cursor and
VS Code and the Claude Code commands are in **[install.md](install.md)**.

## Русская версия

A Russian translation of the hand-written documents lives in **[ru/](ru/index.md)**. The operation
reference and the OpenAPI document are English-only.
