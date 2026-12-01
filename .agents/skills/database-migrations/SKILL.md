---
name: database-migrations
description: >-
  Build and review Torque PostgreSQL migrations, storage contracts, migration
  ordering and hash validation across services. Keep business validation in
  applications and use explicit processing state with non-null collections.
---

# Database Migrations

## Core Rules

- Use `../i-migration-service/migrations` as the canonical home for shared
  schema and seed changes. Do not create repo-local copies.
- Never edit an applied migration. Add a forward migration so stored hashes
  remain valid across deployed databases.
- Keep each migration focused on the requested schema transition.
- Before cross-repository SQL work, read the destination repository's
  `AGENTS.md`, this skill, and its migration runner contract. Do not let an
  older caller-repository copy override the destination's current guidance.
- This package is maintained in `i-migration-service/.agents/skills/database-migrations`.

## Golden Rule: Application Owns Logic

Keep business rules and validation in application code. Use PostgreSQL for the
minimum storage shape and relational integrity the application requires.

Do not add a constraint unless it is necessary. A request to "ensure",
"validate", or "reject" a value does not imply database enforcement.

Keep these in application code by default:

- formats, regexes, casing, normalization, ranges, and positivity;
- conditional column combinations, calculations, and rounding;
- workflow transitions, timestamps, counters, and retry state;
- blockchain data validation;
- security evidence, approvals, allowlists, compliance, provider, and policy
  rules.

Limit normal database constraints to required structural integrity: primary
keys, real foreign keys, database-wide uniqueness/idempotency, universally
required `NOT NULL`, and small stable enums. Existing checks are not precedent.
Do not move application logic into triggers, functions, generated columns, or
domains to bypass this rule.

Before adding any constraint:

1. Inspect every known writer and its application validation.
2. Identify the concrete corruption possible without the constraint.
3. Confirm the invariant applies to every row regardless of workflow,
   provider, policy, or application version.
4. Use the smallest structural mechanism that solves the problem.

Treat every new `CHECK` as an exception. Unless the user explicitly requested
the exact check, pause and ask for approval before writing it. Show the exact
expression, why application validation is insufficient, affected writers,
backfill/locking impact, and rollback.

## Privilege Changes

Do not add or change roles, ownership, memberships, `GRANT`, `REVOKE`, or
default privileges without explicit approval for the exact change. For such a
task, read [references/database-privileges.md](references/database-privileges.md)
completely before acting.

## Workflow

1. Locate the owning directory and sort its files:

   ```sh
   find ../i-migration-service/migrations/10_evm_wallets \
     -maxdepth 1 -type f | sort
   ```

2. Pick the next existing-style numeric prefix. It must sort after current
   files and exceed the version recorded in target databases when that state is
   available.
3. Inspect the affected schema, every writer, i-models, views, and deployment
   path before writing SQL.
4. Write the expected transition plainly. Use `ADD COLUMN`, `CREATE TABLE`,
   `CREATE INDEX`, or `ALTER TYPE` without rerun guards. Use `ADD CONSTRAINT`
   only after the constraint gate above.
5. Do not use `IF EXISTS`, `IF NOT EXISTS`, catalog-driven `DO` blocks, or added validation as
   preflight inside migration SQL. Let ordinary DDL fail naturally when its normal PostgreSQL
   preconditions are unmet. For historical repair planning, consult
   [references/advanced-migrations.md](references/advanced-migrations.md).
6. Backfill or remove incompatible rows before adding `NOT NULL`, changing a
   type, or introducing another stricter storage contract.
7. For a breaking replacement, expand first, migrate code and data second, and
   contract only in a later migration after old readers/writers are gone.
8. Update the repository that owns generated models. Keep dependent views
   compatible until their consumers move.

## Types and Enums

- Inspect existing schema and model semantics before choosing a numeric type;
  do not apply a global precision/scale default. Raw units, display amounts,
  and fiat snapshots have different contracts.
- Use an enum only for a small, controlled, stable, closed vocabulary. Keep
  open, provider-defined, or temporary values as text and validate them in the
  application. Do not use a `CHECK` as a lightweight enum.
- Name enum types with the smallest unambiguous singular `snake_case_t` name.
  Reuse a type only for the same semantic domain.
- When converting text to an enum, verify stored values, drop the old default,
  cast explicitly with `USING column::text::enum_type`, then restore the
  default. Remove superseded checks.

## Nullability and Defaults

Default required fields to `NOT NULL`. Use a valid default only when it has
that meaning for every omitted write. Never invent zero IDs, empty strings,
or sentinel timestamps solely to avoid nullability.

Collection columns must use an empty default of the correct shape when no
entries exist: `jsonb NOT NULL DEFAULT '[]'::jsonb` for a list, or
`jsonb NOT NULL DEFAULT '{}'::jsonb` for an object. Keep list/object shape
validation in application code.

Represent processing state explicitly. Do not use a nullable collection to
encode pending versus processed-empty; use a non-null boolean or a stable
status alongside it. Write state and data atomically. For example, claim
allocations use an array plus `claim_business_allocations_recorded`: false
permits reconstruction, while true includes consumed group members with no
allocations stored on that effect.

Allow `NULL` only for a distinct optional domain value, or a documented
transitional migration that cannot populate existing rows yet. A transitional
exception must include the backfill, compatible-reader/writer rollout, and
final `SET NOT NULL` step. Inspect existing empty and null values before
converting them so processing/idempotency semantics survive.

## Conditional References

- For `${MIGRATION_*}` placeholders, read
  [references/migration-variables.md](references/migration-variables.md)
  completely before writing SQL or deployment configuration.
- For in-file options, enum-value additions, historical repairs, dependent
  views, or cleanup migrations, read
  [references/advanced-migrations.md](references/advanced-migrations.md)
  completely before acting.

## Apply and Validate

Use only a known local or disposable test database. Do not blindly source an
environment file that may point to shared or live infrastructure.

### Dependent-Service Docker Tests

A dependent service that requires shared database schema must expose one
containerized validation command:

```sh
./make.sh test docker
```

The command must not require callers to build images manually or provide
`POSTGRES_TEST_IMAGE`, `MIGRATION_IMAGE`, schema-dump, or schema-file variables.

The dependent service's Docker Compose stack must:

1. Declare the canonical `cr.webdevelop.pro/global-torque/postgres` test image
   directly.
2. Build `../i-migration-service` directly as a Compose migration service. This
   includes clean, dirty, modified, and untracked migration files from the
   current worktree.
3. Start the disposable PostgreSQL service and wait until it is ready.
4. Run the locally built migration service against that PostgreSQL service.
5. Run both migration application and migration hash verification.
6. Verify the schema required by the dependent service.
7. Run the dependent service's lint and tests against the same database.
8. Clean up the Compose stack on success, failure, or interruption.

The migration service and dependent tests must use the same Compose database.
Do not apply migrations to one database and test another. Do not copy schema
into dependent repositories or create schema dumps, checked-in SQL snapshots,
temporary schema-transfer scripts, or wrapper scripts.

If `../i-migration-service` is unavailable, fail with a clear message instead
of silently testing against an older published schema. Do not use a shared
`.local.env` database, and do not mutate a shared, staging, or production
database without explicit authorization for that database.

```sh
# Initialize tracking tables only on a fresh database.
./app --init

# Apply unapplied migrations.
MIGRATION_DIR=./migrations/ ./app --apply-only=true

# Check stored hashes; optional paths narrow the check.
./app --check [migration paths...]
```

`./make.sh test` runs the focused Python checks and, through
`.make.override.sh`, the complete disposable PostgreSQL replay in
`scripts/test-all-migrations-docker.sh`. The replay bootstraps Django, applies
the current worktree's migrations, and verifies migration hashes.

Before finishing:

- run `git diff --check` and confirm migration ordering;
- apply changed migrations to a disposable canonical database;
- verify the resulting columns, types, constraints, and data postconditions;
- run focused tests in affected services/models only after their database uses
  the current migration worktree; migration and validation must target the same
  host, port, and database;
- report any unrelated pre-existing hash drift separately.
