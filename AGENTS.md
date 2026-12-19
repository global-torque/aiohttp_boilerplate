# Repository guide

## Ownership

This repository owns the generic Python aiohttp framework used by several services, including configuration, class-based views, authentication integration, PostgreSQL access, and request transactions. Service-specific models, providers, financial policy, and workflows remain in each consuming API.

Before planning, implementing, testing, or reviewing Python work, every agent must load and apply the shared `python-pro` skill in its own session. For framework-dependent work, verify the version pinned by this repository or its consumer and check the relevant documentation before relying on framework behavior.

## Source map and contracts

`aiohttp_boilerplate/` is the framework package, `tests/` covers framework behavior, `examples/` shows supported use, and `docs/` records its contracts. Keep request parsing, schema hooks, SQL parameter binding, and transaction behavior compatible with consumers. Inspect the project's pinned framework revision in a consumer before diagnosing version differences.

For public framework API, example-service, or framework-behavior work, every agent must also load and apply the `aiohttp-boilerplate-pro` skill in its own session. Read this repository's [README](README.md), the relevant files in [docs](docs/), and source under `aiohttp_boilerplate/` at the version in `pyproject.toml`. For consumer investigations, inspect the consumer's manifest and framework source at its exact pinned revision instead of assuming this checkout matches. For tests using framework test utilities, load and apply the `aiohttp-boilerplate-testing` skill and read its `references/aiohttp_boilerplate_test_utils.md` reference. Do not require framework-specific skills for unrelated Python work or generic tests.

## Verification

The assigned check role is `python-check`. The repository metadata defines pytest configuration and Ruff settings but no verified root test script. Read `pyproject.toml` and the relevant test instructions before selecting an existing command; report BLOCKED rather than inventing a command or installing dependencies.

## Agent responsibilities

Resolve agents and skills by ID through OpenCode discovery. Read references relative to the loaded skill's base directory.

| Step or responsibility | Agent source |
| --- | --- |
| Primary-owned steps and decisions | `primary`: [AGENTS.md](./AGENTS.md) |
| Research report required before complexity assessment | `scout` |
| Approved review remediation | `fixer` |
| Specialist review (optional) | `review` |
| Independent report synthesis | `review-consensus` |
| Repository verifications | `python-check` |
| Execute required checks | `python-check` |
| Review-fix verification only | `verify` |
| Test-value review | `test-value-review` |
