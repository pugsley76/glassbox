# Session Fixtures

Session record JSON files and SQLite schema dumps for session-layer regression
tests.

## File naming

```
session_<scenario-slug>_<issue-or-pr-slug>.session.json
session_<scenario-slug>_<issue-or-pr-slug>.db.sql      # schema + seed SQL
```

Examples:
- `session_missing_txhash_issue230.session.json`
- `session_legacy_schema_v1_migration.session.json`
- `session_lock_conflict_issue813.db.sql`

## Format

A `.session.json` file is a single JSON object matching `session.Data`.
Required fields:

```json
{
  "id": "sess_test_5c0a1234",
  "tx_hash": "5c0a1234567890abcdef1234567890abcdef1234567890abcdef1234567890ab",
  "network": "testnet",
  "status": "active",
  "created_at": "2026-01-01T00:00:00Z",
  "last_access_at": "2026-01-01T00:00:00Z",
  "envelope_xdr": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
  "result_meta_xdr": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
  "schema_version": 3
}
```

## Rules

- Use `sess_test_` as the session ID prefix.
- `schema_version` must match `session.SchemaVersion` unless the test
  explicitly exercises schema migration (use `session.MinSupportedSchemaVersion`
  for the oldest supported version).
- No real transaction hashes, wallet keys, or HorizonURL credentials.
- Timestamps must use `2026-01-01T00:00:00Z` unless the test exercises
  timestamp ordering (e.g. the `session_timestamps_out_of_order` class).

---

## Fixture metadata keys

Every session fixture carries four metadata keys at the top of the JSON
object. The keys begin with `_` and are ignored by the production session
decoder:

| Key | Type | Purpose |
|-----|------|---------|
| `_comment` | string | Human-readable description of the corruption being reproduced and what the fixture proves |
| `_failure_class` | string | Machine-readable label used to group related fixtures (see [Failure classes](#failure-classes-session-corruption)) |
| `_issue` | string | Issue or PR number that introduced the fixture, as digits (e.g. `"230"`) |
| `_test` | string | Exact Go test function name that consumes this fixture |

## Failure classes (session corruption)

| `_failure_class` value | Corruption reproduced | Expected outcome |
|------------------------|----------------------|-------------------|
| `missing-field-raw-error` | A required field is blank or absent (`tx_hash: ""`) | `session.ValidateIntegrity` rejects the record with a human-readable error naming the field, before the store writes it; never a raw SQL constraint or marshal error |
| `session-schema-too-new` | `schema_version` above the version this binary supports | Load fails with upgrade guidance (`upgrade Glassbox, then session resume`), not a decode panic |
| `session-schema-legacy-migration` | `schema_version` older than `session.SchemaVersion` | Record loads through the migration path, or is rejected with a migration hint — never silently dropped |
| `session-timestamps-out-of-order` | `last_access_at` earlier than `created_at` | Integrity validation fails with a temporal-ordering message; only these fixtures may deviate from the canonical timestamp stub |
| `session-integrity-mismatch` | Stored session fails the integrity check on resume | `session resume` reports `Session integrity check FAILED` with remediation instead of loading corrupt state |
| `session-lock-conflict` | Concurrent-writer or stale-lock conditions (SQLite `.db.sql` fixtures) | Save exits with `SESSION_WRITE_CONFLICT` / `SESSION_LOCK_HELD`, and stale locks are cleared by `session recover` |

The operator-facing remediation for each symptom is **not** duplicated here —
it lives in
[Session Recovery Decision](../../../../docs/session-recovery-decision.md),
[Session Locking](../../../../docs/session-locking.md), and
[Session doctor examples](../../../../docs/session-doctor-examples.md).

## Fixture inventory

Each fixture below lists its **trigger** (the corrupt input the file encodes),
its **expected result** (what the session layer must do when it sees the
fixture), and its **required coverage** (the test that must exercise it).

---

### `session_missing_txhash_issue230.session.json`

**Trigger**: A well-formed session record whose `tx_hash` field is present but
blank (`"tx_hash": ""`). Every other required field — `id`, `network`,
`status`, `created_at`, `last_access_at`, `envelope_xdr`, `result_meta_xdr`,
`schema_version` — is populated with canonical stub values, so the blank
`tx_hash` is the only field that can fail validation.

**Expected result**: `session.ValidateIntegrity` returns an error that names
the missing transaction hash before `SaveWithValidation` touches the database.
The user sees a field-level validation message, not a raw SQL constraint
violation.

**Required coverage**: `_failure_class: missing-field-raw-error`,
`_issue: "230"`. Test:
`TestRegression_Session_MissingTxHash_ValidationFails` in
`internal/cmd/regression_example_test.go`, which loads the equivalent builder
`testhelpers.NewSessionFixture().MissingTxHash().Build()`.

---

## Adding a new corruption fixture

1. Name the file
   `session_<corruption-slug>_issue<N>.session.json` (or `.db.sql` for
   schema-level corruption), with digits only after `issue`/`pr`.
2. Populate only the fields the corruption depends on; keep every other field
   at the canonical stub values above.
3. Add the `_comment`, `_failure_class`, `_issue`, and `_test` metadata keys.
4. Add a row to [Failure classes](#failure-classes-session-corruption) if the
   corruption class is new, and an entry to the
   [Fixture inventory](#fixture-inventory) above with trigger, expected
   result, and required coverage.
5. Extend or add the consuming `TestRegression_Session_*` test in
   `internal/cmd/regression_example_test.go`.
6. Run `./scripts/index_regression_fixtures.sh` to regenerate
   `test/regression/fixture_index.json` and commit it with the fixture.

## Validation and assumptions

Run from the repository root:

```bash
# The test that consumes the checked-in fixture's failure class
go test -run TestRegression_Session_MissingTxHash ./internal/cmd/...

# Naming and index consistency (requires bash and python3)
./scripts/index_regression_fixtures.sh --check-only
```

The index check exits 1 with the pre-existing baseline failure count
described in
[test/regression/FIXTURES.md — Known baseline](../../FIXTURES.md#known-baseline);
a new fixture must add no `[WARN]` or `[FAIL]` lines beyond that baseline.
Text fixtures must use LF line endings — see
[test/regression/FIXTURES.md — Line endings](../../FIXTURES.md#line-endings)
for the rule and the check command.

Assumptions: commands are run from the repository root on Linux or macOS with
`bash`, `python3`, and a Go toolchain available; no network access, RPC URL,
or credentials are required. See
[Regression Test Guide](../../../../docs/regression-test-guide.md) for the full
contributor workflow.
