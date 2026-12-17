# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [2.3.0] - 2026-12-17

### Added

- Cursor plugin for the hosted GrowthBook MCP server
- Optional OpenAI domain verification in HTTP mode via `OPENAI_APPS_CHALLENGE_TOKEN`
- Bundled `growthbook-docs` skill

### Changed

- Clarified tool annotations for read-only API calls and local skill lookups
- Updated dependencies and the Node.js version in the Docker image

## [2.2.0] - 2026-10-05

### Added

- `GB_MCP_KEEP_ALIVE_TIMEOUT_MS` sets the HTTP-mode idle keep-alive timeout (default `90000`, above typical load balancer idle timeouts) to prevent intermittent 502s
- REST calls from `growthbook_api_read` / `growthbook_api_write` send `X-GB-MCP-Tool`, `X-GB-MCP-Version`, `X-GB-MCP-Transport`, and `X-GB-MCP-Client` headers so GrowthBook can record MCP usage through its existing telemetry (disabled on self-hosted instances by `DISABLE_TELEMETRY`). The server itself sends no telemetry.

### Changed

- Skill bundling preserves each top-level skill tree (`<skill>/SKILL.md` + optional `<skill>/references/*.md`) instead of flattening entry points to `server/skills/<name>.md`
- `growthbook_list_skills` lists top-level skill entry points; `growthbook_read_skill` accepts a listed name or qualified child path (e.g. `feature-flags/references/flag-create`)
- At bundle time, in-skill `` `references/foo.md` `` links are rewritten to qualified paths (e.g. `` `feature-flags/references/foo` ``) so the runtime can serve files as-is
- Bundled skills are pinned to a reviewed `growthbook/skills` revision via `agent-skills.lock.json`, now bumped to `7a84f33`. This adds the learnings, metric-create, sql-query, dashboard-create and dashboard-edit references. **dashboard-create uses `/api/v2/dashboards`, which requires GrowthBook ≥ 5.2 when self-hosted.**

### Fixed

- `growthbook_read_skill` no longer gives `flag-create` as an example top-level skill name, since that name never resolves
- Dependency updates for security advisories in `fast-uri`, `hono` and `qs`, among others

## [2.1.0] - 2026-08-10

### Breaking

- Replaced `growthbook_call_api` with separate tools so clients can honor read vs write annotations (required for Anthropic Connectors Directory review):
  - `growthbook_api_read` — GET only (`readOnlyHint: true`)
  - `growthbook_api_write` — POST/PUT/PATCH/DELETE (`destructiveHint: true`)
- Removed soft “confirm mutating methods with the user” guidance from tool descriptions and server instructions; confirmation is left to client annotation handling

### Changed

- Skill bridge note and server instructions map `gb-call GET` → `growthbook_api_read` and mutating methods → `growthbook_api_write`
- Freeform API tool descriptions link to the [GrowthBook REST API docs](https://docs.growthbook.io/api)

### Migration

1. Replace `growthbook_call_api` with `growthbook_api_read` (GET) or `growthbook_api_write` (POST/PUT/PATCH/DELETE).
2. Point clients at `@growthbook/mcp@2.1.0`.

## [2.0.0] - 2026-07-30

### Breaking

- Replaced the 1.x per-endpoint tool surface (feature flags, experiments, metrics, explorations, docs search, etc.) with a thin three-tool server:
  - `growthbook_list_skills` — discover bundled GrowthBook agent skills
  - `growthbook_read_skill` — load a skill's full workflow and guardrails
  - `growthbook_call_api` — authenticated REST passthrough to the GrowthBook API
- Competence now lives in the [growthbook/skills](https://github.com/growthbook/skills) repo and is **bundled at build time**. There are no per-endpoint formatters in this package.
- Removed vitest coverage of the old tools (replaced with unit tests for passthrough helpers and skill frontmatter parsing).

### Added

- HTTP + OAuth resource-server transport (`GB_MCP_TRANSPORT=http`) with RFC 9728 protected-resource metadata
- Capability-only mode: `POST /mcp/api` (or `GB_SKILLS_ENABLED=false`) exposes only `growthbook_call_api`
- Skill bundling via `scripts/bundle-skills.mjs` (`SKILLS_SRC` or sibling `../skills`)

### Changed

- HTTP mode now requires `GB_MCP_URL` and refuses to start without it; the public base — stamped into the OAuth resource (audience) and protected-resource metadata — is never derived from request headers
- HTTP mode probes GrowthBook REST with the bearer before handling MCP and now fails closed: `2xx`/`403` accept (`403` = valid token lacking permission on the probe path), `401` rejects with `error="invalid_token"` so clients refresh, and when GrowthBook can't answer (`429`/`5xx`/network) the request gets `503 temporarily_unavailable` instead of being let through
- Renamed all three tools with a `growthbook_` prefix so they stay unambiguous when a client loads multiple MCP servers
- `growthbook_call_api` tool description and server instructions ask agents to confirm POST/PUT/PATCH/DELETE with the user unless already instructed (soft guidance; MCP annotation hints proved unreliable in clients)

### Migration

1. Point clients at `@growthbook/mcp@2.0.0` — do not install via `@growthbook/mcp-thin`.
2. Prefer `growthbook_list_skills` → `growthbook_read_skill` → `growthbook_call_api` over the removed 1.x tools.
3. For remote/OAuth clients, use `GB_MCP_TRANSPORT=http` and connect to `/mcp` or `/mcp/api`.

## [1.8.1] - 2026-03-09

Re-publish of 1.8.0 to include `list_feature_keys` tool in npm package.

## [1.8.0] - 2026-03-09

### Added

- `list_feature_keys` tool — returns all feature flag IDs (keys only, no details) with no pagination limit, useful for large orgs before calling `get_stale_feature_flags`
- `customFields` parameter for `create_feature_flag` and `create_experiment` tools — pass custom field values as key-value pairs
- `CLAUDE.md` — codebase guide for AI agents with build commands, architecture, and contribution patterns

### Changed

- `get_stale_feature_flags` now references `list_feature_keys` for flag ID discovery instead of SDK-specific grep patterns
- Tool descriptions are now language-agnostic — removed JS-specific SDK method references (e.g. `isOn`, `getFeatureValue`)
- `get_feature_flags` description now mentions 100-item limit and references `list_feature_keys` for larger orgs

## [1.7.0] - 2026-03-06

### Added

- `get_stale_feature_flags` tool — checks whether feature flags are stale and returns cleanup guidance including replacement values and SDK search patterns
- Agent-friendly response formatting for all tools following Anthropic's "Writing tools for agents" guidance
- Rich detail views for feature flags (full rule details, prerequisites, schedules) and experiments (phases, metrics, linked features, result summaries)
- Metric resolution in experiment full mode — shows metric names, types, and inverse status
- Multi-block MCP responses for experiment full mode (curated summary + raw results)

### Changed

- Replaced raw JSON responses with curated, agent-optimized formatting across all tools
- Tiered response detail: list views are scannable summaries, detail views include full configuration

### Removed

- `get_stale_safe_rollouts` tool — superseded by `get_stale_feature_flags` which covers all stale flag scenarios

## [1.6.0] - 2026-02-26

### Added

- Custom HTTP headers support via `GB_HTTP_HEADER_*` environment variables (#32). Useful for multi-tenant deployments and proxy authentication (e.g. Cloudflare Access)

## [1.5.1] - 2026-02-03

### Changed

- Made URL environment variables slash (/) agnostic for better configuration flexibility
- Improved flag type generation tool
- Update deps

## [1.5.0] - 2026-01-21

### Added

- Unit tests for core functionality (#27)
- Support for Rust SDK code generation
- `valueType` parameter to experiment tools

### Changed

- Refined tool descriptions in manifest.json for clarity
- Improved instructions in index.ts
- Experiments and force feature rules now additively update flags
- Added `fetchWithPagination` utility for better API data handling
- Refactored tool registration to use `registerTool` method

### Fixed

- Logic for parsing defaultValues

## [1.4.2] - 2025-12-30

### Changed

- Updated server configuration and TypeScript settings (#24)
- Added GitHub MCP registry publish action
- Updated npm authentication workflow

### Fixed

- URL in workflow configuration

## [1.4.0] - 2025-12-24

### Added

- Rate limit protection for API calls
- Summary mode for experiments
- Wrapped prompt improvements

### Changed

- Refined experiment fetching logic (#23)
- Updated search functionality
- Improved prompts and tool behavior

### Fixed

- Potential bugs with JSON stringify and experiment fetching

## [1.3.0] - 2025-11-01

### Added

- Tools to update, toggle, and delete feature flags (#16)
- Project filtering support for tools
- Dev script for development workflow
- Analyze mode for tools

### Changed

- Tool annotations and hints updated
- Made tool behavior more consistent
- Reconfigured flag defaults
- Updated regex to match actual feature flag name conditions

### Documentation

- Fixed example command for MCP Inspector in CONTRIBUTING
- Updated build directory and command references

## [1.2.0] - 2025-09-19

### Added

- Metric tools for working with GrowthBook metrics (#15)
- `server.json` for publishing to GitHub's MCP repo (#14)

### Changed

- Refined resource fetching to accommodate most recent items
- Updated package.json version and formatting

## [1.1.0] - 2025-07-03

### Added

- `create_experiment` tool for creating experiments (#10)
- MCP server badge (#7)
- `get_defaults` tool
- New documentation stubs for features

### Changed

- Generate flags command now runs in background
- Refactored for consistency across tools
- Updated dependencies

## [1.0.0] - 2025-05-15

### Added

- Initial npm release (#2)
- Core feature flag management tools:
  - `get_feature` - Get a single feature flag
  - `search` - Search for feature flags
  - `create_force_rule` - Create force rules for features
  - `get_stale_safe_rollouts` - Get stale safe rollout rules (removed in 1.7.0, replaced by `get_stale_feature_flags`)
  - `generate_types` - Generate TypeScript types for feature flags
- Experiment tools:
  - `get_experiment` - Get experiment details
  - `create_experiment` - Create new experiments
- SDK and environment tools:
  - `get_environments` - List available environments
  - `get_sdk_connections` - Get SDK connection details
  - `create_sdk_connection` - Create new SDK connections
- Documentation generation for multiple frameworks
- Attribute management tools
- Safe rollout rule creation

### Documentation

- Added README with usage instructions
- Added CONTRIBUTING guide
- Added LICENSE (MIT)

## [0.1.0] - 2025-05-14

### Added

- Initial commit with basic MCP server structure
- GrowthBook API integration
- Basic tool implementations for feature flags
