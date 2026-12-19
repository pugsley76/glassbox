# Audit Fixtures

Audit payload files, signed log stubs, and TEST-ONLY keys for audit-layer
regression tests.

## File naming

Follow the repository-wide convention defined in
[`test/regression/FIXTURES.md`](../../FIXTURES.md):

```
audit_<scenario-slug>_<issue-or-pr-slug>.payload.json    # unsigned payload
audit_<scenario-slug>_<issue-or-pr-slug>.signed.json     # signed audit log
testonly_<key-type>.key.pem                              # test-only private key
testonly_<key-type>.pub.pem                              # test-only public key
```

Examples:
- `audit_empty_payload_rejected_issue1531.payload.json`
- `audit_canonical_hash_deterministic_issue99.payload.json`
- `testonly_ed25519.key.pem`

## Rules

1. **Every key file must be prefixed `testonly_`** in both the filename and a
   comment at the top of the file.  These keys must never be used to sign
   production audit logs.

2. **Empty payload test**: the canonical empty-payload fixture is
   `audit_empty_payload_rejected_issue1531.payload.json`.  It contains `{}` (a
   valid but semantically empty JSON object).  A completely blank string is
   tested in-memory and does not need a file fixture.

3. **Signed log stubs** contain synthetic (all-zero) signature bytes and are
   used only to verify structural parsing, not cryptographic correctness.

4. **Regeneration**: when the canonicalization algorithm or schema version
   changes, regenerate signed fixtures with the `_regenerate` key command:
   ```json
   { "_regenerate": "glassbox audit:sign --payload-file <path> --software-private-key testonly_ed25519.key.pem" }
   ```

5. **Issue reference required**: every fixture filename must contain `issue<N>`
   or `pr<N>` (digits only, no separator) to pass
   `scripts/index_regression_fixtures.sh --check-only`.  Key files (`testonly_*`)
   are exempt from this rule.

## Canonical test payload

```json
{
  "_comment": "Canonical audit payload stub. No real data.",
  "event": "test_event",
  "timestamp": "2026-01-01T00:00:00Z",
  "tx_hash": "5c0a1234567890abcdef1234567890abcdef1234567890abcdef1234567890ab",
  "network": "testnet"
}
```

---

## Fixture metadata keys

Every audit payload fixture carries four metadata keys at the top of the JSON
object. The keys begin with `_` and are ignored by the payload decoder and by
canonical serialization (they never reach the signed bytes):

| Key | Type | Purpose |
|-----|------|---------|
| `_comment` | string | Human-readable description of the canonicalization or validation failure being reproduced |
| `_failure_class` | string | Machine-readable label used to group related fixtures (see [Failure classes](#failure-classes-audit)) |
| `_issue` | string | Issue or PR number that introduced the fixture, as digits (e.g. `"230"`); the same digits must also appear in the filename (`issue<N>`), or the fixture fails the index check |
| `_test` | string | Exact Go test function name that consumes this fixture |

## Failure classes (audit)

| `_failure_class` value | Failure class reproduced | Expected outcome |
|------------------------|--------------------------|------------------|
| `empty-payload-signed` | Empty or blank payload handed to `audit:sign` | Signing-args validation rejects the payload with a user-facing error before any signature is produced |
| `audit-payload-schema-invalid` | Payload violating the strict `AuditPayload` schema — missing or empty `timestamp`, non-object `input`/`state`, missing `events`, or `NaN`/`Infinity` values | Validation rejects the payload listing all violations in one error, before canonicalization runs |
| `audit-canonicalization-nondeterministic` | Logically equal payloads serialized in different key orders or whitespace | The canonical encoder emits byte-identical output (sorted keys, no whitespace, array insertion order preserved) and therefore identical SHA-256 hashes |
| `audit-signature-tamper` | Signed log whose payload, hash, or attestation is modified after signing | Verification fails on the tampered component instead of reporting the log as valid |

The canonicalization rules themselves — key ordering, number round-tripping,
escaping, and the conformance tests that pin them — are specified in
[Audit Canonicalization](../../../../docs/audit-canonicalization.md) and are
not restated here.

## Fixture inventory

Each fixture below lists its **trigger**, its **expected result**, and its
**required coverage**.

---

### `audit_empty_payload_rejected.payload.json`

**Trigger**: A syntactically valid JSON object whose payload fields are
semantically empty — `"event": ""` with only the canonical timestamp
populated. It represents the non-blank-but-empty payload path of the
`empty-payload-signed` failure class; the completely blank string input is
constructed in-memory by the test and needs no file fixture.

**Expected result**: `validateAuditSignArgs` rejects the payload with an
error naming the empty payload before any signing provider is invoked. The
signed output is never produced.

**Required coverage**: `_failure_class: empty-payload-signed`. Test:
`TestRegression_Audit_EmptyPayload_Rejected` in
`internal/cmd/regression_example_test.go`.

**Baseline note**: this file predates the naming policy — its filename carries
no `issue<N>`/`pr<N>` reference and its JSON carries no `_issue`/`_test` keys,
so the index script counts it among the pre-existing baseline failures listed
in
[test/regression/FIXTURES.md — Known baseline](../../FIXTURES.md#known-baseline).
Do not copy this omission into new fixtures; every new audit fixture must
include the reference in both its filename and its `_issue` key.

---

## Adding a new fixture

1. Name the file `audit_<scenario-slug>_issue<N>.payload.json` (digits only
   after `issue`/`pr`); use `.signed.json` for signed-log stubs and
   `testonly_<key-type>.key.pem` / `.pub.pem` for test-only keys.
2. Populate only the fields the failure class depends on, using the canonical
   payload stub above as the starting point.
3. Add the `_comment`, `_failure_class`, `_issue`, and `_test` metadata keys.
4. Add a row to [Failure classes](#failure-classes-audit) if the class is new,
   and an entry to the [Fixture inventory](#fixture-inventory) above with
   trigger, expected result, and required coverage.
5. Extend or add the consuming `TestRegression_Audit_*` test in
   `internal/cmd/regression_example_test.go`, and pin canonicalization
   behaviour in `internal/cmd/canonical_test.go` where the class is a
   canonicalization rule.
6. Run `./scripts/index_regression_fixtures.sh` to regenerate
   `test/regression/fixture_index.json` and commit it with the fixture.

## Validation and assumptions

Run from the repository root:

```bash
# The regression test plus the canonicalization conformance suite
go test -run 'TestRegression_Audit|TestCanonicalJSON' ./internal/cmd/...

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
`bash`, `python3`, and a Go toolchain available; no KMS, HSM, or network
access is required, and only `testonly_` keys are ever referenced. See
[Regression Test Guide](../../../../docs/regression-test-guide.md) for the
full contributor workflow.
