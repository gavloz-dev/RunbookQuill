# Official MCP Registry readiness

**Status: manual-installation metadata ready for owner review; not listed.** The [server.json](../server.json) describes RunbookQuill v0.3.0, a local, read-only Markdown reference server. The proposed personal namespace is `io.github.harsh-h4x/runbookquill`.

## Verified public status (December 26, 2026)

- Official MCP Registry [read-only search](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.harsh-h4x%2Frunbookquill) returned HTTP 200 with zero records. This is not a name reservation.
- [PyPI 0.3.0](https://pypi.org/project/runbookquill/0.3.0/) is published with wheel, source distribution, owner `harsh-h4x`, and Trusted Publishing provenance. Its published description is stale and does not contain the required MCP ownership marker (see [PyPI JSON metadata](https://pypi.org/pypi/runbookquill/0.3.0/json)).
- The GitHub README now contains the ownership marker for future package builds. The already published artifact is unchanged.
- The present metadata intentionally uses a published installation guide as its HTTPS `websiteUrl` and declares no package or remote endpoint. This manual-installation form is permitted by the official registry's requirements; it does not imply automatic package setup.

## Owner-only next step

Read the [terms of service](https://modelcontextprotocol.io/registry/terms-of-service) before proceeding. The registry publishes metadata under CC0; a listing is not certification or endorsement. The owner's personal GitHub authorization is required.

1. Install the official publisher tool using the [quickstart](https://modelcontextprotocol.io/registry/quickstart). Review its source and verified release.
2. From the repository root, review and validate `server.json` with `mcp-publisher validate server.json`.
3. If the owner agrees to the terms and approves this public submission, personally authenticate using `mcp-publisher login github`; use the account controlling the personal namespace. Keep device codes and tokens private.
4. For this manual-installation record only, the authorized owner may submit using `mcp-publisher publish`. Verify the matching version and URL through the public search before reporting success, then log out using `mcp-publisher logout`.

An automated PyPI install record should wait until a future reviewed version is built, tested and published containing the exact `mcp-name: io.github.harsh-h4x/runbookquill` line in its package description. Confirm that marker in the new public PyPI JSON, use the matching version in the MCP record, and follow the package-specific verification rules. Do not overwrite an existing PyPI version or add a package declaration for 0.3.0 without the required marker.

No authentication, terms acceptance or registry publication was performed during this readiness update.

## Official guidance

- [Registry requirements](https://github.com/modelcontextprotocol/registry/blob/main/docs/reference/server-json/official-registry-requirements.md)
- [Pinned JSON schema](https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json)
- [Quickstart and package verification](https://modelcontextprotocol.io/registry/quickstart)
- [Authentication](https://modelcontextprotocol.io/registry/authentication)
