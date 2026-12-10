# Repository guide

## Ownership

This repository owns the generic Python aiohttp framework used by several services, including configuration, class-based views, authentication integration, PostgreSQL access, and request transactions. Service-specific models, providers, financial policy, and workflows remain in each consuming API.

## Source map and contracts

`aiohttp_boilerplate/` is the framework package, `tests/` covers framework behavior, `examples/` shows supported use, and `docs/` records its contracts. Keep request parsing, schema hooks, SQL parameter binding, and transaction behavior compatible with consumers. Inspect the project's pinned framework revision in a consumer before diagnosing version differences.

## Verification

The assigned check role is `python-check`. The repository metadata defines pytest configuration and Ruff settings but no verified root test script. Read `pyproject.toml` and the relevant test instructions before selecting an existing command; report BLOCKED rather than inventing a command or installing dependencies.
