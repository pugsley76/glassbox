# Replay Fixtures

Snapshot registry files (`*.registry.json`) and plain ledger-state JSON files
(`*.ledger.json`) used by `glassbox debug --load-snapshots` and replay unit
tests.

## File naming

Follow the repository-wide convention defined in
[`test/regression/FIXTURES.md`](../../FIXTURES.md):

```
replay_<scenario>_<issue-or-pr-slug>.registry.json   # full snapshot registry
replay_<scenario>_<issue-or-pr-slug>.ledger.json     # flat ledger-entries map
```

The `<issue-or-pr-slug>` must end in digits with no separator (`issue234`,
`pr319`, not `issue-234`).

Examples:
- `replay_budget_exhaustion_cpu_issue234.registry.json`
- `replay_empty_footprint_edge_case_issue319.ledger.json`

## Rules

- Ledger entries must use base64-encoded XDR values — use `AAAA...=` stubs
  when real XDR is not needed to trigger the failure class.
- Registry files must pass `replay.VerifyIntegrity()` (integrity hash must
  match content) or they will cause spurious test failures.
- Do not include real contract bytecode or production ledger state.

---

## Budget limits and budget exhaustion

The Stellar smart-contract VM enforces two independent resource budgets per
transaction:

| Budget | What it tracks | Error code when exceeded |
|--------|---------------|--------------------------|
| CPU instructions | Total virtual CPU instructions executed | `ExceededInstructions` |
| Memory bytes | Total heap allocations by the contract | `ExceededMemoryLimit` |

Both limits apply inside the simulator used by `glassbox debug
--load-snapshots`.  When either limit is reached the simulator returns an
error result — it does **not** silently succeed.

### How to trigger budget exhaustion in a fixture

A registry fixture does not encode the budget limit itself; the simulator
reads those limits from the network configuration.  To target a specific budget
failure class, record the simulator response in a companion
`*.sim-response.json` fixture and use `testhelpers.NewSimResponseFixture()` to
inject it:

```go
// Failure class: budget-exhaustion-silent
simResp := testhelpers.NewSimResponseFixture().
    WithError("ExceededInstructions").
    WithBudgetExhausted().
    Build()
```

The registry fixture captures the ledger state at the point of failure — not
the budget limit itself.  Use the minimum set of `ledger_entries` needed to
reach the code path under test.

### Reading the budget fields in a registry file

The existing `replay_budget_exhausted_issue319.registry.json` fixture
documents the shape:

```json
{
  "schema_version": 1,
  "tx_hash": "5c0a1234...",
  "network": "testnet",
  "entries": [
    {
      "timestamp":    "2026-01-01T00:00:00Z",
      "content_hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
      "snapshot": {
        "ledger_entries":   {},
        "ledger_sequence":  1000
      }
    }
  ]
}
```

| Field | Purpose |
|-------|---------|
| `content_hash` | SHA-256 of the snapshot payload. Must match for `replay.VerifyIntegrity()` to pass. Use the hash of the actual `snapshot` value you commit. |
| `ledger_entries` | Map of base64-encoded XDR key → base64-encoded XDR value. Use `{}` when the budget failure does not depend on specific ledger state. |
| `ledger_sequence` | The ledger height at which the snapshot was taken. Use `1000` for test fixtures unless the test targets sequence-dependent logic. |

### Interpreting a budget exhaustion failure during replay

When `glassbox debug --load-snapshots` replays a transaction and the budget is
exhausted, the command must exit non-zero with a structured error.  If it exits
0 instead, that is the `budget-exhaustion-silent` failure class (see
[regression-test-guide.md](../../../../docs/regression-test-guide.md)).

```bash
# Reproduce locally (requires a built binary and a testnet-compatible RPC URL)
glassbox debug --load-snapshots \
    test/regression/fixtures/replay/replay_budget_exhausted_issue319.registry.json \
    --network testnet \
    5c0a1234567890abcdef1234567890abcdef1234567890abcdef1234567890ab
# Expected: non-zero exit with an error mentioning 'budget' or 'instructions'
```

Assumptions: `bash`, `glassbox` binary on `$PATH`, no live network access
required when `--load-snapshots` is used with a complete registry file.

### Adding a new budget-exhaustion fixture

1. Name the file `replay_budget_<variant>_issue<N>.registry.json`.
2. Set `ledger_entries` to the minimum state needed to reach the exhaustion
   path; leave it `{}` if the contract fails before reading any state.
3. Compute `content_hash` as the SHA-256 hex of the UTF-8-encoded JSON value
   of the `snapshot` object (compact, no trailing newline).
4. Add a `_comment` key describing which budget (CPU or memory) is exhausted
   and why the fixture is minimal:
   ```json
   {
     "_comment": "Reproduces issue #NNN: CPU budget exhaustion on empty footprint returns exit 0 instead of error.",
     "_failure_class": "budget-exhaustion-silent",
     "_issue": "NNN"
   }
   ```
5. Run `./scripts/index_regression_fixtures.sh --check-only` from the
   repository root and confirm your new file adds no new `[WARN]` or `[FAIL]`
   lines beyond the pre-existing 45.
