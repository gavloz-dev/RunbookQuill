# PyPI publishing (maintainer setup)

RunbookQuill v0.3.0 is now available at [PyPI](https://pypi.org/project/runbookquill/0.3.0/) as a wheel and source distribution as of December 26, 2026. The public PyPI listing identifies owner `harsh-h4x` and Trusted Publishing provenance. The published README still reflects the pre-publication state; the GitHub README is updated. PyPI release artifacts are immutable.

The existing manual publish workflow supports Trusted Publishing. This documentation update does not alter it or authorize a new release.

For a future version, the authorized project owner should review the release, including test results, artifact metadata, release tag and organization-approved publishing settings. Use PyPI's existing project publishing settings and GitHub's reviewed release workflow only if still appropriately configured; no change to account permissions is proposed here. See [PyPI's Trusted Publishers guide](https://docs.pypi.org/trusted-publishers/adding-a-publisher/) and [Python Packaging guidance](https://packaging.python.org/en/latest/guides/publishing-package-distribution-releases-using-github-actions-ci-cd-workflows/).

For the official MCP Registry, the verified v0.3.0 PyPI artifact does not contain the required `mcp-name:` ownership marker. This marker is now in the GitHub README for a future reviewed version, but a new package release must be built, tested and published before declaring it as an installable PyPI package in the MCP Registry. See [MCP Registry readiness](MCP_REGISTRY.md).

Never put tokens or device codes into issues, source files or chats.
