# Official MCP Registry readiness

**Status: version 0.3.1 package declaration prepared for owner review; not listed.** The [server.json](../server.json) describes the 0.3.1 candidate, a local, read-only Markdown reference server. Do not submit this declaration until the matching immutable PyPI artifact is public and its description marker independently verified. The proposed personal namespace is `io.github.harsh-h4x/runbookquill`.

## Verified public status (December 26, 2026)

- Official MCP Registry [read-only search](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.harsh-h4x%2Frunbookquill) returned HTTP 200 with zero records. This is not a name reservation.
- [PyPI 0.3.0](https://pypi.org/project/runbookquill/0.3.0/) is published with wheel, source distribution, owner `harsh-h4x`, and Trusted Publishing provenance. Its published description is stale and does not contain the required MCP ownership marker (see [PyPI JSON metadata](https://pypi.org/pypi/runbookquill/0.3.0/json)).
- The candidate README contains the exact ownership marker for the v0.3.1 build. The v0.3.0 public artifact is unchanged.
- The candidate metadata describes only the matching `runbookquill` v0.3.1 PyPI package via stdio; it declares no remote endpoint. This declaration is not yet eligible for submission until the public package and description marker have been verified.

## Owner-only next step

Read the [terms of service](https://modelcontextprotocol.io/registry/terms-of-service) before proceeding. The registry publishes metadata under CC0; a listing is not certification or endorsement. The owner's personal GitHub authorization is required.

1. Install the official publisher tool using the [quickstart](https://modelcontextprotocol.io/registry/quickstart). Review its source and verified release.
2. From the repository root, review and validate `server.json` with `mcp-publisher validate server.json`.
3. If the owner agrees to the terms and approves this public submission, personally authenticate using `mcp-publisher login github`; use the account controlling the personal namespace. Keep device codes and tokens private.
4. Only after independently verifying the public PyPI v0.3.1 package and exact ownership marker, the authorized owner may submit the matching metadata using `mcp-publisher publish`. Verify the matching version and URL through the public search before reporting success, then log out using `mcp-publisher logout`.

The automated PyPI install record must wait until the reviewed v0.3.1 candidate is built, tested and published containing the exact `mcp-name: io.github.harsh-h4x/runbookquill` line in its package description. Confirm that marker in the new public PyPI JSON, use the matching version in the MCP record, and follow the package-specific verification rules. Do not overwrite an existing PyPI version or add a package declaration for 0.3.0 without the required marker.

No authentication, terms acceptance or registry publication was performed during this readiness update.

## Official guidance

- [Registry requirements](https://github.com/modelcontextprotocol/registry/blob/main/docs/reference/server-json/official-registry-requirements.md)
- [Pinned JSON schema](https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json)
- [Quickstart and package verification](https://modelcontextprotocol.io/registry/quickstart)
- [Authentication](https://modelcontextprotocol.io/registry/authentication)
