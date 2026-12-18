# CLI Fixtures

Input files and expected-output snapshots for CLI-level regression tests that
drive the binary through `integration.runErst()`.

## File naming

```
<command>_<scenario>_<issue-or-pr-slug>.input.txt    # stdin / flag value input
<command>_<scenario>_<issue-or-pr-slug>.expected.txt # expected stdout/stderr fragment
<command>_<scenario>_<issue-or-pr-slug>.env.json     # environment variable overrides
```

Companion files for the same scenario (input plus expected output, or env
overrides plus expected output) need **distinct stems**: the fixture ID is
the filename with every extension removed, and two files that reduce to the
same ID in this layer fail the index check. Suffix the stems, for example
`cli_format_yaml_rejected_issue230_env.json` and
`cli_format_yaml_rejected_issue230_expected.txt`.

Examples:
- `debug_invalid_hash_error_message.expected.txt`
- `session_list_empty_store.expected.txt`
- `audit_sign_missing_payload_rejected.expected.txt`

## Rules

- Expected output files contain plain-text fragments that must appear in the
  actual command output (substring match, not exact).
- Do not hard-code version numbers or timestamps in expected output; use
  `<VERSION>` and `<TIMESTAMP>` as placeholders and strip them before matching.
- env.json files are flat `{"KEY": "VALUE"}` objects.  Never include real tokens
  or credentials.

---

## Fixture metadata keys

Every `.env.json` fixture carries four metadata keys alongside the environment
overrides. The keys begin with `_` and are never exported into the child
process's environment:

| Key | Type | Purpose |
|-----|------|---------|
| `_comment` | string | Human-readable description of the failure class and what the fixture proves |
| `_failure_class` | string | Machine-readable label used to group related fixtures (see [Failure classes](#failure-classes-cli)) |
| `_issue` | string | Issue or PR number that introduced the fixture, as digits (e.g. `"230"`) |
| `_test` | string | Exact Go test function name that consumes this fixture |

Expected-text (`.expected.txt`) fixtures are plain text: `#` lines are
documentation of the matching rule, and the final non-comment line is the
substring the command output must contain.

## Failure classes (CLI)

| `_failure_class` value | Failure class reproduced | Expected outcome |
|------------------------|---------------------------|------------------|
| `late-validation` | A flag value (`--format yaml`) reaches an expensive operation before being validated | The command rejects the flag at startup (`PreRunE`) with a message naming the flag and its accepted values; no RPC connection or simulation runs first |
| `missing-remediation-hint` | An error path prints a raw error with no guidance | Output includes a `Fix:`/usage hint and exits non-zero without exposing a Go panic |
| `stale-command-reference` | Expected-output text or docs reference a removed flag or command | The snapshot/docs are corrected to the current command surface |

## Fixture inventory

Each fixture below lists its **environment setup**, its **arguments**, its
**expected text**, and its **required coverage**.

---

### `cli_format_yaml_rejected_issue230.env.json` + `cli_format_yaml_rejected_issue230.expected.txt`

**Environment setup** (from the `.env.json` file): `GLASSBOX_NETWORK=testnet`
and `GLASSBOX_NON_INTERACTIVE=1`, applied as flat `{"KEY": "VALUE"}` overrides
to the child process. No RPC URL is set — the failure class asserts that no
connection is attempted. Values contain no tokens or credentials.

**Arguments** (from the worked example in the
[Regression Test Guide](../../../../docs/regression-test-guide.md)):

```sh
glassbox debug --format yaml <canonical-tx-hash>
```

`--format` accepts `text`, `json`, `html`, and `markdown` (or `md`); `yaml` is
the rejected value under test. The canonical stub transaction hash from
`testhelpers.CanonicalTxHash` stands in for the positional argument.

**Expected text** (from the `.expected.txt` file): the substring `format`
must appear in the combined stdout+stderr (case-insensitive substring match),
and the output must **not** contain `Connecting` or `Simulating`, proving the
check fires before simulation. `<VERSION>`/`<TIMESTAMP>` placeholders are
stripped before matching; no version numbers or timestamps are hard-coded.

**Required coverage**: `_failure_class: late-validation`, `_issue: "230"`.
Test: `TestRegression_Guide_CLI_InvalidFormat_RejectedAtStartup` in
`internal/cmd/regression_example_test.go`, driven through the CLI harness with
`testhelpers.NewCLIFixture(...)`.

**Baseline note**: the two companion files share the fixture ID
`cli_format_yaml_rejected_issue230` (every extension removed), so the index
script counts the duplicate among the pre-existing baseline failures listed
in
[test/regression/FIXTURES.md — Known baseline](../../FIXTURES.md#known-baseline).
New companion pairs must use distinct stems as described under
[File naming](#file-naming) above.

---

## Adding a new fixture

1. Name the file(s) `<command>_<scenario>_issue<N>.<ext>` with digits only
   after `issue`/`pr`, and give companions distinct stems
   (`..._issue<N>_env.json`, `..._issue<N>_expected.txt`).
2. Keep `.env.json` files flat `{"KEY": "VALUE"}` objects plus the four
   metadata keys; never include real tokens or credentials.
3. Keep `.expected.txt` files to plain-text fragments with `<VERSION>` and
   `<TIMESTAMP>` placeholders, and document negative matches (`must not
   contain`) as `#` comments when ordering matters.
4. Add a row to [Failure classes](#failure-classes-cli) if the class is new,
   and an entry to the [Fixture inventory](#fixture-inventory) above with
   environment setup, arguments, expected text, and required coverage.
5. Extend or add the consuming `TestRegression_*` test in
   `internal/cmd/regression_example_test.go` (binary-driving tests live under
   `integration/`).
6. Run `./scripts/index_regression_fixtures.sh` to regenerate
   `test/regression/fixture_index.json` and commit it with the fixture.

## Validation and assumptions

Run from the repository root:

```bash
# The worked example that consumes this fixture pair's failure class
go test -run TestRegression_Guide_CLI_InvalidFormat ./internal/cmd/...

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
`bash`, `python3`, and a Go toolchain available; building the `glassbox`
binary (`testhelpers.RequireBinary`) is only needed for integration tests.
See [Regression Test Guide](../../../../docs/regression-test-guide.md) for the
full contributor workflow.
