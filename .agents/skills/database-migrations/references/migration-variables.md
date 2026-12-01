# Migration Variables

The runner replaces placeholders matching `${MIGRATION_[A-Z0-9_]+}` in one
left-to-right regular-expression pass. Replacement is raw and byte-for-byte in
every SQL context, including quoted strings and identifiers, comments,
dollar-quoted bodies, adjacent text, and SQL fragments. Replacement values are
not recursively expanded.

The caller owns the SQL meaning of each replacement. Provide any required SQL
quotes, casts, escaping, delimiters, identifiers, or fragments explicitly; the
runner does not quote, escape, cast, validate, or otherwise interpret the
replacement as SQL:

```sql
INSERT INTO service_credentials (service_name, api_key, timeout_seconds)
VALUES ('payments', '${MIGRATION_PAYMENTS_API_KEY}', ${MIGRATION_TIMEOUT_SECONDS}::integer);
```

Follow these rules:

- Supply every referenced variable to the migration job. Unset is fatal;
  explicitly empty is valid.
- Values containing NUL are rejected.
- Repeated placeholders use the same environment value; a replacement marker
  introduced by a value is not expanded again.
- A migration skipped by `required_env` does not resolve its variables.
  `allow_error: true` does not suppress resolution failures.

The separate `{{ ENV_NAME }}` identifier renderer runs before migration
variable expansion. It accepts `[a-z][a-z0-9_]*`, rejects unset or unknown
placeholders and generated identifiers longer than 63 bytes, and renders only
`ENV_NAME`; it is not a `${MIGRATION_*}` variable, and migration-variable
values do not trigger a second `ENV_NAME` pass.

Source SQL, canonical hashes, migration logs, and `--final-sql` retain the
unresolved placeholders rather than resolved values. Database query, statement,
audit, or activity logging can still expose resolved values; review database
logging and `pg_stat_activity` access when values are sensitive.
