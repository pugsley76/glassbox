# Trace Fixtures

Serialised `ExecutionTrace` JSON files used by trace-layer regression tests.

## File naming

```
trace_<scenario-slug>_<issue-or-pr-slug>.trace.json
```

Examples:
- `trace_empty_steps_pr319.trace.json`
- `trace_deprecated_host_fn_issue444.trace.json`
- `trace_inlined_chain_missing_source_issue512.trace.json`

## Format

Each file is a JSON object matching the shape produced by
`trace.ExecutionTrace.ExportJSON()` with `schema_version` present.  Only the
fields required to exercise the specific failure class need to be populated.

Required top-level fields:

```json
{
  "schema_version": "2.0.0",
  "transaction_hash": "5c0a1234567890abcdef1234567890abcdef1234567890abcdef1234567890ab",
  "start_time": "2026-01-01T00:00:00Z",
  "end_time": "2026-01-01T00:00:00Z",
  "states": []
}
```

## Canonical stub values

| Field             | Value                                                                |
|-------------------|----------------------------------------------------------------------|
| transaction_hash  | `5c0a1234567890abcdef1234567890abcdef1234567890abcdef1234567890ab`   |
| start_time        | `2026-01-01T00:00:00Z`                                               |
| contract_id       | `CTEST00000000000000000000000000000000000000000000000000000001`       |
| schema_version    | `2.0.0`                                                              |

## Rules

- Zero-state traces are valid fixtures for the "empty trace silently exported"
  failure class — keep `states: []` and add a `_comment` key.
- No real transaction hashes, contract IDs, or WASM bytecode from production.
- Generated-path frames must use build-directory patterns
  (`target/wasm32-unknown-unknown/release/`) so origin-classification tests
  can distinguish them from user-authored source.

---

## Fixture metadata keys

Every trace fixture carries four metadata keys at the top of the JSON object.
The keys begin with `_` and are ignored by the production trace decoder:

| Key | Type | Purpose |
|-----|------|---------|
| `_comment` | string | Human-readable description of the failure class and what the fixture proves |
| `_failure_class` | string | Machine-readable label used to group related fixtures (see [Failure classes](#failure-classes-trace)) |
| `_issue` | string | Issue or PR number that introduced the fixture, as digits (e.g. `"319"`) |
| `_test` | string | Exact Go test function name that consumes this fixture |

## Failure classes (trace)

| `_failure_class` value | Failure class reproduced | Expected outcome |
|------------------------|--------------------------|-------------------|
| `empty-trace-silent-export` | Zero-state trace handed to the exporter | `ValidateTraceExportParams` fails with `trace has no execution states — empty trace cannot be exported`; no file is written |
| `trace-temporal-order-invalid` | `end_time` earlier than `start_time` | Export validation fails with the temporal-ordering error naming both timestamps |
| `trace-step-order-mismatch` | Step indices not sequential or not matching array position | JSON-format compatibility check fails with `trace step mismatch at position <n>`; the trace is reported as possibly corrupted |
| `trace-truncated-missing-fields` | Missing `transaction_hash`, zero timestamps, or absent required header fields | Export validation surfaces the missing field by name instead of writing a partial export |
| `trace-schema-version-unsupported` | `schema_version` not in the trace package's supported-version list | Load fails with the unsupported-schema error and its `Fix:` upgrade hint; older minor versions load with a deprecation warning |

## Ordering, truncation, and empty-result assumptions

These are the assumptions every fixture in this layer encodes, and the tests
that consume them assert against:

- **Ordering** — the `states` array position defines step order. JSON exports
  additionally require sequential step indices that match array position, and
  `.meta.json` step-count integrity is checked for JSON exports only.
- **Truncation** — truncation is detected, not repaired silently: a step-count
  mismatch between the trace file and its `.meta.json` companion is reported
  as a possible truncation, and recovery is a JSON-only best-effort path.
- **Empty results** — an empty `states: []` array is syntactically valid JSON
  but must never be exported; the empty-result failure class above is the
  required outcome.
- **Timestamps** — `start_time` and `end_time` both use the canonical stub
  unless the fixture deliberately exercises temporal ordering, in which case
  the `_comment` must say so.

The validation errors, format compatibility limits, and schema-version rules
are specified in
[Trace Export Validation](../../../../docs/trace-export-validation.md); this
README does not restate them.

## Fixture inventory

Each fixture below lists its **trigger**, its **expected result**, and its
**required coverage**.

---

### `trace_empty_steps_pr319.trace.json`

**Trigger**: A trace header whose `schema_version`, `transaction_hash`,
`start_time`, and `end_time` are all populated with canonical stub values, but
whose `states` array is empty (`"states": []`). The input is valid JSON that
reaches the export path with nothing to export.

**Expected result**: Export validation returns the empty-trace error
(`trace has no execution states`) with its `Fix:` remediation hint. No output
file is created, and the command exits non-zero.

**Required coverage**: `_failure_class: empty-trace-silent-export`,
`_issue: "319"` (filename slug `pr319`). Test:
`TestRegression_Trace_EmptyExport_ReturnsError` in
`internal/cmd/regression_example_test.go`.

---

## Adding a new fixture

1. Name the file `trace_<scenario-slug>_issue<N>.trace.json` (digits only
   after `issue`/`pr`; the compound `.trace.json` extension is allowed).
2. Populate only the header fields and `states` entries the failure class
   needs; zero-value everything else.
3. Add the `_comment`, `_failure_class`, `_issue`, and `_test` metadata keys.
4. Add a row to [Failure classes](#failure-classes-trace) if the class is
   new, and an entry to the [Fixture inventory](#fixture-inventory) above with
   trigger, expected result, and required coverage.
5. Extend or add the consuming `TestRegression_Trace_*` test in
   `internal/cmd/regression_example_test.go`.
6. Run `./scripts/index_regression_fixtures.sh` to regenerate
   `test/regression/fixture_index.json` and commit it with the fixture.

## Validation and assumptions

Run from the repository root:

```bash
# The test that consumes the checked-in fixture's failure class
go test -run TestRegression_Trace_EmptyExport ./internal/cmd/...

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
`bash`, `python3`, and a Go toolchain available; no network access or built
binary is required for the Go tests above. See
[Regression Test Guide](../../../../docs/regression-test-guide.md) for the
full contributor workflow.
