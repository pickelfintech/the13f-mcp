# Changelog

All notable changes to the `the13f-mcp` MCP server are documented here.

This project follows [Semantic Versioning](https://semver.org/). Before
`1.0.0`, minor-version bumps may include breaking changes; patch versions
are always backward-compatible.

## [0.1.2] - 2026-04-23

Metadata fix so Glama.ai and other license scanners can identify the
license of the package. No behaviour change; feature surface identical
to 0.1.1.

### Changed

- `pyproject.toml`: migrated from the legacy
  `license = { text = "MIT" }` + `License :: OSI Approved :: MIT License`
  classifier combo to the PEP 639 form: bare SPDX identifier
  `license = "MIT"` plus an explicit `license-files = ["LICENSE"]` glob.
  Dropped the legacy classifier per PEP 639's "do not mix the two forms"
  guidance. Bumped the build-system requirement to `setuptools>=77` so
  the new SPDX field is understood.
- Glama's safety-scan scored the 0.1.1 listing "License: F - not found"
  because it only parses PEP 639 metadata; after this fix Glama is
  expected to score License A on its next rescan.

## [0.1.1] - 2026-04-23

First public release. Identical feature surface to the 0.1.0 tag below,
with one CI-only fix: the monorepo integration test
`test_smoke_against_flask.py` now guards its imports with
`pytest.importorskip("flask")` so it skips cleanly when only the
`mcp_server[dev]` extras are installed (the environment the PyPI
publish pipeline runs in). Before this fix, CI's `pytest` collection
errored on 11 smoke-test setups with `ModuleNotFoundError: flask`,
which blocked the publish job via `needs: [sdk-mcp-test]`.

### Changed

- `mcp_server/tests/test_smoke_against_flask.py`: module-level
  `pytest.importorskip("flask")` + `importorskip("gui.routes.*")` +
  `importorskip("utils.api_data_provider")`. Local developers with the
  full the13f project venv still run the smoke test and validate the
  cross-package contract; package-only environments skip it.

## [0.1.0] - 2026-04-23 (tagged, never published)

Tagged on GitLab but CI's `sdk-mcp-test` job failed with
`ModuleNotFoundError: flask` at collection time (see 0.1.1 note above),
which blocked `sdk-mcp-publish`. No `the13f-mcp==0.1.0` artifact
reached PyPI. The tag is retained on GitLab as a forensic record; use
0.1.1.

Feature surface below describes what both 0.1.0 (tagged) and 0.1.1
(first public) ship, since they are functionally identical.

### Added

- MCP server over stdio compatible with Claude Desktop, Cursor, VS Code +
  Continue, and any other MCP host.
- 9 Read-tier tools (free tier, no payment required): `list_quarters`,
  `search_managers`, `get_manager_holdings`, `get_manager_holdings_bulk`,
  `list_all_managers`, `find_similar_managers`, `get_consensus_portfolio`,
  `get_market_regime`, `get_sector_flows`.
- 5 resources the LLM can pull as read-only context:
  `the13f://docs/agents`, `the13f://docs/signal-glossary`,
  `the13f://catalog/quarters`, `the13f://catalog/sectors`,
  `the13f://docs/disclaimer`.
- 5 named prompt templates: `quarterly_attribution`, `find_my_peers`,
  `sector_brief`, `manager_change_summary`, `family_office_quarterly`.
- Compliance plumbing: every tool description carries the canonical
  "Research data only..." prefix; every tool result carries a `disclaimer`
  field; every prompt seed message includes the same preamble.
- Points at `https://api.the13f.com` by default (override with
  `THE13F_API_BASE_URL`). Signup CTA points at `https://the13f.com/developers/`.
- Structured exception translation via `http_client` — distinct
  `FreeSignupRequiredError`, `TierUpgradeRequiredError`,
  `PaymentRequiredError`, and generic `The13FApiError` classes. Retries
  on HTTP 429 honoring `Retry-After`.
- 18 unit tests: 9 for tool catalog shape, 9 for resources + prompts (1s
  runtime).

### Deferred

Signal and Report tools (originally sketched in `the13f_2_0/mcp_server/`)
are intentionally not registered in v0.1.0. They will land in:

- **v0.2.0** — Signal tools (`get_security_signals`,
  `get_security_signals_bulk`, `get_portfolio_signals`), requires
  Standard tier subscription.
- **v0.3.0** — Report tools (`generate_manager_report`,
  `generate_security_report`, `generate_sector_report`,
  `check_report_status`, `wait_and_download_report`), requires Standard
  tier + stored card + two-step confirm.

Both are gated on the paid-tier billing infrastructure being extracted
from `the13f_2_0/api_gateway/`.
