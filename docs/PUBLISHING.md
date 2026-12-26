# PyPI publishing (maintainer setup)

RunbookQuill v0.3.0 is now available at [PyPI](https://pypi.org/project/runbookquill/0.3.0/) as a wheel and source distribution as of December 26, 2026. The public PyPI listing identifies owner `harsh-h4x` and Trusted Publishing provenance. The published README still reflects the pre-publication state; the GitHub README is updated. PyPI release artifacts are immutable.

The existing manual publish workflow supports Trusted Publishing. This documentation update does not alter it or authorize a new release.

For a future version, the authorized project owner should review the release, including test results, artifact metadata, release tag and organization-approved publishing settings. Use PyPI's existing project publishing settings and GitHub's reviewed release workflow only if still appropriately configured; no change to account permissions is proposed here. See [PyPI's Trusted Publishers guide](https://docs.pypi.org/trusted-publishers/adding-a-publisher/) and [Python Packaging guidance](https://packaging.python.org/en/latest/guides/publishing-package-distribution-releases-using-github-actions-ci-cd-workflows/).

For the official MCP Registry, the verified v0.3.0 PyPI artifact does not contain the required `mcp-name:` ownership marker. This marker is now in the GitHub README for a future reviewed version, but a new package release must be built, tested and published before declaring it as an installable PyPI package in the MCP Registry. See [MCP Registry readiness](MCP_REGISTRY.md).

## Release candidate verification gates

The current [Tests and package workflow](../.github/workflows/ci.yml) runs unit tests, builds a wheel/source distribution and uploads build artifacts across Ubuntu, Windows and macOS with Python 3.10 and 3.12. It uses read-only repository access. Before any new public release, review the whole matrix and identify the exact candidate commit; documentation status is not a substitute for tests.

The last reviewed [CI run #52020519568](https://github.com/harsh-h4x/RunbookQuill/actions/runs/52020519568) for commit `08e0ce2f6bcf29750d6bbcc309ca5bf789dde6f3` completed with five successful jobs; the macOS/Python 3.10 job was cancelled. GitHub's overall conclusion is failure, so this run is not an all-platform pass. No functional test failure was reported among the completed successful jobs. The reason for cancellation was not established in this documentation review.

For the future candidate:

1. Review a full passing CI matrix and the exact release tag, without changing repository permissions or adding publishing credentials.
2. Build wheel and sdist, inspect their metadata and package contents, including bundled synthetic Markdown data. Confirm the description includes the exact registry ownership marker and the expected version; do not change an existing immutable PyPI release.
3. In a fresh environment, install the candidate wheel and run the version check, the bundled synthetic stdio client and test suite. Test Windows bundled mode separately from the POSIX-only custom-directory mode. Keep private runbooks out of build artifacts.
4. Generate and independently verify artifact SHA-256 digests. Confirm the license, dependency ranges and known limits in the release note.
5. The owner reviews and initiates only the already-authorized publication workflow if appropriate. Verify the immutable public metadata and matching artifact version before preparing any automated registry declaration. The MCP Registry remains subject to its own verification and owner authorization.

Never put tokens or device codes into issues, source files or chats.
