**English** · [Русский](ru/compatibility.md)

# Compatibility

**See also:** [index.md](index.md) (index) · [developer-guide.md](developer-guide.md) (quickstart,
key issuance, request examples) · [versioning-and-deprecation.md](versioning-and-deprecation.md)
(what counts as a breaking change).

Three version numbers move independently here: the product you installed, the API contract it
serves, and the MCP server binaries you downloaded. This page maps them onto each other.

## Traffic access tightening (ZP-7518)

`traffic_request_get` (`GET /instances/{id}/traffic/{requestId}`) now requires
`instance:interact` and has risk tier T1. Keys with only `instance:read` can still call
`traffic_list` (T0), but can no longer read individual request headers and bodies.
Clients that read bodies must use a key explicitly granted `instance:interact`.

Known credential query parameters, JSON/form fields and sensitive header names are
masked before responses are paged. Other content, including unsupported or malformed
bodies, may still contain secrets: review it before sending it to an external service.
This is an intentional tightening of access for existing clients.

Bodies are capped at 50 MiB per side. Larger bodies report `bodyAvailable=false` and
`bodyUnavailableReason=body_exceeds_50_MiB_limit`. With a known Content-Length,
oversized bodies and binary bodies omitted by `includeBinary=false` are never fetched
from the browser. If no size is available, or decompression increases it, the limit
can only be checked after the browser transport returns the entire body.

## Supported combinations

Contract version: **1.7.0**.

An installation serves the newest contract version its build shipped with; `/capabilities` reports
which one (see below).

| Contract | ZennoPoster | ZennoDroid | What it adds |
|---|---|---|---|
| 1.7.0 | 7.9.5.0 and newer | 2.6.4.0 and newer | Start of a run: `starting` in `GET /projects/current/debug/status` |
| 1.6.0 | 7.9.3.0 and newer | 2.6.2.0 and newer | Task name: optional `name` in `POST /tasks`, rename with `PUT /tasks/{id}/name` |
| 1.5.0 | 7.9.3.0 and newer | 2.6.2.0 and newer | Network log of a browser tab `GET /instances/{id}/traffic`, `GET /instances/{id}/traffic/{requestId}` |
| 1.4.0 | — | 2.6.2.0 | Task execution log `GET /tasks/{id}/logs`; tab screenshot `GET /instances/{id}/tabs/{tabId}/screenshot` |
| 1.3.0 | — | 2.6.1.0 | Good End / Bad End chains in `GET /projects/current/structure` |
| 1.2.0 | 7.9.2.0 | — | |

Every server release states the minimum product version it works with; a dash means the server does
not apply to that product. Take the newest row your installed version satisfies — archives of every
release stay on the
[releases page](https://github.com/ZennoLab/zennoposter-mcp/releases).

### MCP.ProjectMaker

| Version | ZennoPoster | ZennoDroid |
|---|---|---|
| 0.7.1 | 7.9.5.0 and newer | 2.6.4.0 and newer |
| 0.7.0 | 7.9.3.0 and newer | 2.6.2.0 and newer |
| 0.6.0 | 7.9.3.0 and newer | 2.6.2.0 and newer |
| 0.5.0 | 7.9.3.0 and newer | 2.6.2.0 and newer |
| 0.4.0 | 7.9.2.0 and newer | 2.6.1.0 and newer |
| 0.3.0 | 7.9.2.0 and newer | 2.6.1.0 and newer |
| 0.2.0 | 7.9.2.0 and newer | 2.6.1.0 and newer |

### MCP.ZennoPoster

| Version | ZennoPoster | ZennoDroid |
|---|---|---|
| 0.7.0 | 7.9.3.0 and newer | 2.6.2.0 and newer |
| 0.6.0 | 7.9.3.0 and newer | 2.6.2.0 and newer |
| 0.5.0 | 7.9.3.0 and newer | 2.6.2.0 and newer |
| 0.4.0 | 7.9.2.0 and newer | 2.6.1.0 and newer |
| 0.3.0 | 7.9.2.0 and newer | 2.6.1.0 and newer |
| 0.2.0 | 7.9.2.0 and newer | 2.6.1.0 and newer |

### MCP.Instance

| Version | ZennoPoster | ZennoDroid |
|---|---|---|
| 0.4.0 | 7.9.3.0 and newer | — |
| 0.3.0 | 7.9.3.0 and newer | — |
| 0.2.0 | 7.9.2.0 and newer | — |

### MCP.Android

| Version | ZennoPoster | ZennoDroid |
|---|---|---|
| 0.6.0 | — | 2.6.1.0 and newer |
| 0.5.0 | — | 2.6.1.0 and newer |
| 0.4.0 | — | 2.6.1.0 and newer |
| 0.2.0 | — | 2.6.1.0 and newer |

## API ports

| Application | ZennoPoster | ZennoDroid |
|---|---|---|
| ProjectMaker | 5299 | 5309 |
| ZennoPoster | 5300 | 5310 |

## Reading the versions off a live installation

One call gives the contract version and the product build behind it. 5299 below is ProjectMaker on
ZennoPoster; any other combination takes its port from the table above.

```bash
curl -H "Authorization: Bearer <api-key>" http://localhost:5299/api/v1/capabilities
```

- `version` is the contract version this host serves.
- `productVersion` is the product build behind it. An empty or absent value means the host does not
  report one — read that as unknown, not as old.
- `operations` is the authoritative list for that installation: an operation missing from it, or
  carrying `isAvailable: false`, cannot be called there.

The MCP server version is the one in the release tag and in the archive name, for example
`mcp-projectmaker-v0.5.0` and `MCP.ProjectMaker-v0.5.0-win-x64.zip`.

## When the numbers disagree

If `version` from `/capabilities` is below the contract version above, your installation is older
than this documentation — update the product, or work against the operation list it actually
reports.
