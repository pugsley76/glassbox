# RPC Fixtures

Minimal JSON files that stand in for Stellar RPC responses in unit and
regression tests.  No live network calls are made when these fixtures are used.

## File naming

Follow the repository-wide convention defined in
[`test/regression/FIXTURES.md`](../../FIXTURES.md):

```
<layer>_<scenario-slug>_<issue-or-pr-slug>.json
```

The `<layer>` prefix must be `rpc`.  The `<issue-or-pr-slug>` must end in
digits with no separator (`issue150`, `pr319`, not `issue-150` or `pr_offline`).

Examples:
- `rpc_gettransaction_notfound_issue150.json`
- `rpc_gethealth_truncated_missing_status_issue1531.json`
- `rpc_getledgerentries_entry_empty_xdr_issue1531.json`
- `rpc_sendtransaction_internal_error_offline_pr1531.json`

## Format

Each file is a single JSON object matching the shape of the relevant RPC
response struct in `internal/rpc`.  Only the fields required to exercise the
specific failure class need to be populated; all other fields may be omitted
or zero-valued.

Fixture files that target a named regression or issue include four metadata
keys at the top of the object:

| Key | Type | Purpose |
|-----|------|---------|
| `_comment` | string | Human-readable description of the failure class and what the fixture proves |
| `_failure_class` | string | Machine-readable label used to group related fixtures (see [Failure classes](#failure-classes)) |
| `_issue` | string | Issue or PR number that introduced the fixture, or `"offline"` for fixtures with no linked ticket |
| `_test` | string | Exact Go test function name that consumes this fixture |

These keys begin with `_` and are ignored by the production JSON decoder.

## Rules

- No real transaction hashes from mainnet or testnet.  Use the canonical stub:
  `5c0a1234567890abcdef1234567890abcdef1234567890abcdef1234567890ab`
- No authentication tokens, private keys, or bearer headers.
- Envelope XDR should be a minimal valid base64 string, or the constant
  `AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=` for "empty envelope" stubs.

## Failure classes

| `_failure_class` value | Description |
|------------------------|-------------|
| `rpc-not-found-masquerade` | Server returns a not-found error that was previously misclassified as a connectivity failure |
| `rpc-error-normalization` | Verifies the error normalizer maps a raw JSON-RPC code to the correct internal category and safe user-facing message |
| `rpc-protocol-malformed` | Response violates the JSON-RPC 2.0 spec (wrong version string, both `result` and `error` present, etc.) |
| `rpc-truncated-response` | Response is syntactically valid JSON but is missing required fields that the decoder must handle gracefully |
| `rpc-forward-compat` | Response contains unknown fields that must be ignored without breaking the decoder |
| `rpc-empty-field` | A required string or array field is present but empty; covers `""`, `[]`, and `{}` variants |

## Fixture inventory

Each fixture below lists its **trigger** (what input or server behavior causes
this response to be returned), its **expected result** (what `internal/rpc`
must do when it sees this fixture), and its **required coverage** (the specific
code path or error type that must be exercised).

---

### `error_object_empty_message.json`

**Trigger**: The RPC server returns a JSON-RPC error object where the `message`
field is an empty string instead of a human-readable description.

**Expected result**: The error normalizer must not propagate the empty string
as the user-facing message. It must substitute a safe default message derived
from the numeric `code` field (`-32603` → internal error).

**Required coverage**: `_failure_class: rpc-error-normalization`. Covers the
branch in the error normalizer that handles `message == ""`.

---

### `gethealth_both_result_and_error.json`

**Trigger**: The RPC server returns a response that contains both a `result`
object and an `error` object simultaneously, violating the JSON-RPC 2.0 spec
(§5.1: a response must contain either `result` or `error`, not both).

**Expected result**: The decoder must reject the response and return a
`rpc-protocol-malformed` error. It must not silently use the `result` value.

**Required coverage**: `_failure_class: rpc-protocol-malformed`. Covers the
mutual-exclusion check between `result` and `error` in the response parser.

---

### `gethealth_malformed_jsonrpc_version.json`

**Trigger**: The RPC server returns a `"jsonrpc": "1.0"` version field instead
of the required `"2.0"`.

**Expected result**: The decoder must reject the response with a
`rpc-protocol-malformed` error. Version strings other than `"2.0"` are not
accepted.

**Required coverage**: `_failure_class: rpc-protocol-malformed`. Covers the
version-string validation at the top of the response parser.

---

### `gethealth_truncated_missing_status.json`

**Trigger**: The RPC server returns a `getHealth` response whose `result`
object contains `latestLedger` but omits the required `status` field.

**Expected result**: The decoder must surface a `rpc-truncated-response` error
rather than returning a zero-value `HealthResult` with an empty status string.

**Required coverage**: `_failure_class: rpc-truncated-response`. Covers the
presence check for `result.status` in the `getHealth` decoder.

---

### `gethealth_unknown_field_forward_compat.json`

**Trigger**: The RPC server returns a `getHealth` response that includes one or
more fields not present in the current `HealthResult` struct (simulating a
newer server version).

**Expected result**: The decoder must succeed, ignore the unknown fields, and
return a fully populated `HealthResult` from the fields it does recognise.

**Required coverage**: `_failure_class: rpc-forward-compat`. Confirms that
`json.Decoder` strict-mode is not enabled on the `getHealth` path.

---

### `getlatestledger_truncated_zero_sequence.json`

**Trigger**: The RPC server returns a `getLatestLedger` response where
`sequence` is `0`, indicating a truncated or uninitialised ledger state.

**Expected result**: The decoder must return the value as-is; zero is a valid
sequence number for a freshly-initialised network. Callers that require a
non-zero sequence must perform that check themselves.

**Required coverage**: `_failure_class: rpc-truncated-response`. Verifies that
the decoder does not silently discard a zero-valued numeric field.

---

### `getlatestledger_unknown_field_forward_compat.json`

**Trigger**: The RPC server returns a `getLatestLedger` response with
additional unknown fields beyond `sequence`, `hash`, and `protocolVersion`.

**Expected result**: The decoder must succeed and return the known fields
without error.

**Required coverage**: `_failure_class: rpc-forward-compat`. Mirrors the
`gethealth` forward-compatibility test for the `getLatestLedger` path.

---

### `getledgerentries_entry_empty_key.json`

**Trigger**: The RPC server returns a `getLedgerEntries` response where one
entry has `"key": ""` (an empty string rather than a valid base64-encoded
ledger key).

**Expected result**: The decoder must surface a `rpc-empty-field` error or
return the entry with an empty key so that the caller can detect and reject it.
It must not silently treat an empty key as valid.

**Required coverage**: `_failure_class: rpc-empty-field`. Covers the
per-entry key validation in the `getLedgerEntries` decoder.

---

### `getledgerentries_entry_empty_xdr.json`

**Trigger**: The RPC server returns a `getLedgerEntries` response where one
entry has `"xdr": ""` (an empty string rather than a valid base64-encoded XDR
blob).

**Expected result**: Same contract as `getledgerentries_entry_empty_key.json`:
the empty value must be surfaced, not silently accepted as valid XDR.

**Required coverage**: `_failure_class: rpc-empty-field`. Covers the
per-entry XDR validation in the `getLedgerEntries` decoder.

---

### `getledgerentries_truncated_missing_entries.json`

**Trigger**: The RPC server returns a `getLedgerEntries` response whose
`result` object is missing the `entries` array entirely.

**Expected result**: The decoder must surface a `rpc-truncated-response` error
rather than returning an empty slice, to prevent callers from silently
concluding that all requested keys were absent.

**Required coverage**: `_failure_class: rpc-truncated-response`. Covers the
presence check for `result.entries` in the `getLedgerEntries` decoder.

---

### `getledgerentries_unknown_field_forward_compat.json`

**Trigger**: The RPC server returns a `getLedgerEntries` response with extra
fields at both the top-level `result` and per-entry levels.

**Expected result**: The decoder must succeed and return the known fields
without error.

**Required coverage**: `_failure_class: rpc-forward-compat`. Covers the
`getLedgerEntries` decoder's forward-compatibility posture.

---

### `rpc_gettransaction_notfound_issue150.json`

**Trigger**: The RPC server returns a JSON-RPC error with code `-32600` and
message `"Transaction not found"` in response to a `getTransaction` call.

**Expected result**: The CLI must surface `"transaction not found"` to the
user, not `"connection refused"` (the pre-fix behaviour tracked by issue #150).

**Required coverage**: `_failure_class: rpc-not-found-masquerade`. Regression
guard for issue #150. Test: `TestRegression_Guide_RPC_NotFound_MasqueradesAsConnectivity`.

---

### `rpc_sendtransaction_internal_error_pr_offline.json`

**Trigger**: The RPC server returns a JSON-RPC internal error (code `-32603`,
message `"Internal error"`) in response to a `sendTransaction` call.

**Expected result**: The error normalizer must map code `-32603` to the
`rpc_protocol` internal category and produce a safe user-facing message that
does not echo raw server content.

**Required coverage**: `_failure_class: rpc-error-normalization`. Offline
deterministic fixture (no linked issue). Test:
`TestRegression_RPC_SendTransaction_InternalError_NormalizedOffline`.

---

### `simulatetransaction_truncated_empty_result.json`

**Trigger**: The RPC server returns a `simulateTransaction` response whose
`result` object is an empty JSON object (`{}`), with no `error`, `events`,
`minResourceFee`, or `transactionData` fields.

**Expected result**: The decoder must surface a `rpc-truncated-response` error
rather than returning a zero-value `SimulateResult`. An empty result object
indicates the server did not complete simulation and must not be treated as a
successful no-op.

**Required coverage**: `_failure_class: rpc-truncated-response`. Covers the
completeness check in the `simulateTransaction` decoder.

---

### `simulatetransaction_unknown_field_forward_compat.json`

**Trigger**: The RPC server returns a `simulateTransaction` response with
additional fields not present in the current `SimulateResult` struct.

**Expected result**: The decoder must succeed and return the known fields
without error.

**Required coverage**: `_failure_class: rpc-forward-compat`. Covers the
`simulateTransaction` decoder's forward-compatibility posture.

---

## Adding a new fixture

1. Choose a file name following the `<layer>_<slug>_<variant>.json` convention.
2. Populate only the fields needed to trigger the failure class.
3. Add `_comment`, `_failure_class`, `_issue`, and `_test` metadata keys.
4. Add a row to the [Fixture inventory](#fixture-inventory) above with the
   trigger, expected result, and required coverage.
5. Write or extend a Go test in `internal/rpc` (or the relevant package) that
   loads the fixture with `testdata.Load` and asserts the expected outcome.
6. Run the focused test to confirm:
   ```bash
   go test ./internal/rpc/... -run <TestFunctionName> -v
   ```
