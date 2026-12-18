# Regression Test Fixture Guide

This document defines the naming conventions, directory layout, minimal
reproduction rules, and secret-avoidance requirements for all regression test
fixtures in `test/regression/fixtures/`.

---

## Directory layout

```
test/regression/
├── FIXTURES.md              ← you are here
├── fixture_index.json       ← auto-generated index (see scripts/index_regression_fixtures.sh)
├── fixtures/
│   ├── rpc/                 ← Stellar RPC response stubs (JSON)
│   ├── replay/              ← Snapshot registries and ledger-state files
│   ├── trace/               ← Serialised ExecutionTrace JSON files
│   ├── sourcemap/           ← Minimal WASM binaries and alias JSON files
│   ├── session/             ← Session record JSON and SQLite dumps
│   ├── audit/               ← Audit payloads, signed logs, and TEST-ONLY keys
│   └── cli/                 ← Expected CLI output fragments and env overrides
```

Each subdirectory has its own `README.md` with layer-specific rules.

Text fixtures must use LF line endings; see [Line endings](#line-endings) for
the rule and the check command.

### Fixture index

`fixture_index.json` is a deterministic, auto-generated catalogue of every
fixture file.  Regenerate it after adding or removing fixtures:

```bash
./scripts/index_regression_fixtures.sh
```

Run validation without regenerating (e.g. in CI):

```bash
./scripts/index_regression_fixtures.sh --check-only
```

The index records each fixture's `path`, `layer`, `failure_class`, `issue_ref`,
`schema_version`, and `test_name`.  The script exits non-zero if any fixture
lacks a valid layer, lacks an issue/PR reference in its filename, or shares a
fixture ID with another file in its layer. See
[Naming convention](#naming-convention) for the exact rules and
[Known baseline](#known-baseline) for the current state of `main`.

---

## Canonical stub values

These values are used consistently across all fixtures to prevent accidental
use of real network data.

| Field              | Stub value                                                         |
|--------------------|--------------------------------------------------------------------|
| Transaction hash   | `5c0a1234567890abcdef1234567890abcdef1234567890abcdef1234567890ab` |
| Envelope XDR       | `AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=`                     |
| Network            | `testnet`                                                          |
| Timestamp          | `2026-01-01T00:00:00Z`                                             |
| Session ID prefix  | `sess_test_`                                                       |
| Contract ID prefix | `CTEST`                                                            |

---

## Naming convention

Every fixture file follows:

```
<layer>_<scenario-slug>_<issue-or-pr-slug>.<ext>
```

Where:

- `<layer>` — one of: `rpc`, `replay`, `trace`, `sourcemap`, `session`,
  `audit`, `cli`. It must match the subdirectory the file lives in.
- `<scenario-slug>` — short snake_case description of the failure class being
  reproduced (e.g. `budget_exhaustion`, `missing_footprint`, `empty_events`)
- `<issue-or-pr-slug>` — **required**. Write it as `issue<N>` or `pr<N>`, where
  `<N>` is the GitHub number in digits with no separator (e.g. `issue234`,
  `pr401`).
- `<ext>` — file extension appropriate for the content type. Compound
  extensions such as `.trace.json` or `.expected.txt` are allowed.

Line endings are not part of the name, but they are checked: text fixtures use
LF only. See [Line endings](#line-endings).

### How the index script applies these rules

`scripts/index_regression_fixtures.sh` is the only automated check on fixture
names. This is what it actually enforces:

| Rule | Enforced? | Detail |
|------|-----------|--------|
| File lives in a valid layer directory | Yes (fail) | Other directories are skipped with a `[WARN]` |
| Issue/PR reference present | Yes (fail) | Matched by the regex `(?:issue\|pr)(\d+)`, case-insensitive. A missing reference prints `[WARN]` but **counts as a failure** |
| Unique fixture ID per layer | Yes (fail) | The ID is the filename with **every** extension removed. `foo_issue1_env.json` and `foo_issue1_expected.txt` produce distinct IDs; `foo_issue1.env.json` and `foo_issue1.expected.txt` both become `foo_issue1` and collide |
| `<layer>_` filename prefix | No | Not checked. Use the prefix anyway |
| `README.md` | Exempt | Ignored in every layer directory |

Things this implies:

- `pr_401`, `pr_offline`, and `issue-234` do **not** match the regex. Leave
  out the separator: `pr401`, `issue234`.
- A fixture with no GitHub number cannot pass the check. Use the number of the
  issue or PR that adds the fixture.
- Companion files for the same scenario (input plus expected output) need
  distinct stems. Append a role suffix (`_env`, `_expected`, `_input`) **before
  the extension** so each stem is unique after extension stripping:
  `cli_format_yaml_rejected_issue230_env.json` and
  `cli_format_yaml_rejected_issue230_expected.txt`.

Examples:

| Filename | Result | Reason |
|----------|--------|--------|
| `rpc_gettransaction_notfound_issue150.json` | pass | Layer prefix, slug, `issue150` |
| `trace_empty_steps_pr319.trace.json` | pass | `pr319` matches; compound extension is fine |
| `rpc_gethealth_truncated_missing_status_issue1531.json` | pass | Layer prefix, slug, `issue1531` |
| `cli_format_yaml_rejected_issue230_env.json` + `cli_format_yaml_rejected_issue230_expected.txt` | pass | Distinct stems after extension stripping (`_env` vs `_expected` suffix) |
| `audit_empty_payload_rejected.payload.json` | **fail** | No issue/PR reference — superseded by `audit_empty_payload_rejected_issue1531.payload.json` |
| `rpc_sendtransaction_internal_error_pr_offline.json` | **fail** | `pr_offline` has no digits — superseded by `rpc_sendtransaction_internal_error_offline_pr1531.json` |
| `cli_format_yaml_rejected_issue230.env.json` + `cli_format_yaml_rejected_issue230.expected.txt` | **fail** | Both reduce to the ID `cli_format_yaml_rejected_issue230` — superseded by the `_env` / `_expected` variants above |
| `gethealth_truncated_missing_status.json` | **fail** | No issue reference and no `rpc_` prefix — superseded by `rpc_gethealth_truncated_missing_status_issue1531.json` |

The **fail** rows above are legacy files kept for reference; each has a
conforming replacement. See [Known baseline](#known-baseline).

### Checking names

From the repository root (requires `bash` and `python3`):

```bash
./scripts/index_regression_fixtures.sh --check-only
```

This prints `[OK]   All fixture index checks passed.` and exits 0 when
everything passes. When anything fails it prints one
`[WARN]`/`[FAIL]` line per problem and a summary such as `[FAIL] 45 check(s) failed.`,
then exits 1.

### Known baseline

After the naming-convention cleanup in issue #1531, `--check-only` should exit
0 on the **new** conforming files. The legacy non-conforming files remain in
the repository for reference but are superseded by their `_issue1531`
replacements:

**Legacy files (non-conforming, superseded)**

| Legacy filename | Problem | Replacement |
|----------------|---------|-------------|
| `gethealth_truncated_missing_status.json` | No issue ref, no `rpc_` prefix | `rpc_gethealth_truncated_missing_status_issue1531.json` |
| `gethealth_malformed_jsonrpc_version.json` | No issue ref, no `rpc_` prefix | `rpc_gethealth_malformed_jsonrpc_version_issue1531.json` |
| `gethealth_both_result_and_error.json` | No issue ref, no `rpc_` prefix | `rpc_gethealth_both_result_and_error_issue1531.json` |
| `gethealth_unknown_field_forward_compat.json` | No issue ref, no `rpc_` prefix | `rpc_gethealth_unknown_field_forward_compat_issue1531.json` |
| `getlatestledger_truncated_zero_sequence.json` | No issue ref, no `rpc_` prefix | `rpc_getlatestledger_truncated_zero_sequence_issue1531.json` |
| `getlatestledger_unknown_field_forward_compat.json` | No issue ref, no `rpc_` prefix | `rpc_getlatestledger_unknown_field_forward_compat_issue1531.json` |
| `getledgerentries_truncated_missing_entries.json` | No issue ref, no `rpc_` prefix | `rpc_getledgerentries_truncated_missing_entries_issue1531.json` |
| `getledgerentries_entry_empty_key.json` | No issue ref, no `rpc_` prefix | `rpc_getledgerentries_entry_empty_key_issue1531.json` |
| `getledgerentries_entry_empty_xdr.json` | No issue ref, no `rpc_` prefix | `rpc_getledgerentries_entry_empty_xdr_issue1531.json` |
| `getledgerentries_unknown_field_forward_compat.json` | No issue ref, no `rpc_` prefix | `rpc_getledgerentries_unknown_field_forward_compat_issue1531.json` |
| `simulatetransaction_truncated_empty_result.json` | No issue ref, no `rpc_` prefix | `rpc_simulatetransaction_truncated_empty_result_issue1531.json` |
| `simulatetransaction_unknown_field_forward_compat.json` | No issue ref, no `rpc_` prefix | `rpc_simulatetransaction_unknown_field_forward_compat_issue1531.json` |
| `error_object_empty_message.json` | No issue ref, no `rpc_` prefix | `rpc_error_object_empty_message_issue1531.json` |
| `rpc_sendtransaction_internal_error_pr_offline.json` | `pr_offline` has no digits | `rpc_sendtransaction_internal_error_offline_pr1531.json` |
| `audit_empty_payload_rejected.payload.json` | No issue ref | `audit_empty_payload_rejected_issue1531.payload.json` |
| `cli_format_yaml_rejected_issue230.env.json` | Duplicate ID with `.expected.txt` sibling | `cli_format_yaml_rejected_issue230_env.json` |
| `cli_format_yaml_rejected_issue230.expected.txt` | Duplicate ID with `.env.json` sibling | `cli_format_yaml_rejected_issue230_expected.txt` |

The `fixture_index.json` has also been regenerated to use
`test/regression/fixtures/...` relative paths, filename stems as `test_name`,
and to include all 21 conforming fixtures.

When you add a fixture, compare the failure count before and after your
change. Your fixture should add no new `[WARN]` or `[FAIL]` lines.

---

## Line endings

Fixtures are committed and checked out on Linux, macOS, and Windows, so line
endings are part of the fixture contract:

- **Text fixtures use LF only.** This covers every `.json`, `.txt`, `.env`,
  `.md`, and shell (`.sh`) fixture under `test/regression/fixtures/`. A CRLF
  byte pair in a text fixture changes the fixture's byte content and can make
  golden-output comparisons fail on Linux CI.
- **CRLF is only permitted for fixtures that are explicitly Windows or
  binary.** Such a fixture must say so in its filename or in its layer
  `README.md` (for example a `.crlf.txt` fixture that exercises Windows line
  handling). Binary fixtures (e.g. `.wasm`) are not line-ending checked.

Do not rely on `core.autocrlf` or `.gitattributes` to normalise fixtures after
the fact; write the fixture with LF from the start.

### Checking line endings

From the repository root (requires `bash`):

```bash
./scripts/validate-docs.sh --fixtures
```

This runs the focused CRLF check over `test/regression/fixtures/`. On success
it prints:

```
[OK]   Fixture line endings are LF-only.
```

and exits 0. When a text fixture contains CRLF it prints one line per file and
exits 1, for example:

```
[FAIL] CRLF line endings in test/regression/fixtures/cli/cli_format_yaml_issue230_expected.txt
[FAIL] 1 fixture(s) with CRLF line endings.
```

Fix the reported file by rewriting it with LF endings (for example
`sed -i 's/\r$//' <file>` on Linux/macOS) and re-run the check.

---

## Minimal reproduction rules

A fixture must demonstrate **the smallest possible input that triggers the
specific failure class** being tested.  Specifically:

1. **Include only the fields required to hit the code path under test.**
   Leave all other fields as zero-values or omit them.

2. **Use the canonical stub values above** unless the test explicitly exercises
   field validation (e.g. testing that an empty transaction hash is rejected).

3. **One fixture per failure class.**  If two bugs share an input shape but
   differ in which code path fails, create two separate fixtures with distinct
   scenario slugs.

4. **Document the original failure** in a comment at the top of the fixture
   file (JSON `_comment` key, shell `#` comment, or a companion `.md` file):

   ```json
   {
     "_comment": "Reproduces issue #234: GetTransaction returns NOT_FOUND but the CLI printed 'success'",
     "status": "NOT_FOUND",
     ...
   }
   ```

---

## Secret avoidance

Fixtures must **never** contain:

- Real private keys, PKCS#8 PEM blobs, HSM PINs, or AWS KMS key ARNs
- Real Stellar transaction hashes from mainnet or testnet
- Real contract IDs from deployed production contracts
- Bearer tokens, API keys, or RPC authentication credentials
- Personal data or internal infrastructure hostnames

Keys placed in `test/regression/fixtures/audit/` are **test-only** and must be
labeled `testonly_` in both the filename and the file content.

If a fixture accidentally contains sensitive data, rotate the affected
credential immediately and remove the fixture from git history before the
branch is merged.

---

## Linking a fixture to the issue workflow

When filing a GitHub issue that requires a regression test, include the
following section in the issue body:

```markdown
## Regression fixture

- **Fixture directory**: `test/regression/fixtures/<layer>/`
- **Suggested filename**: `<layer>_<scenario>_issue<N>.<ext>` (digits only after `issue`/`pr`, no separator)
- **Failure class**: <one-line description of the class>
- **Canonical input**: paste a minimal JSON / shell snippet here
```

The fix PR must include both the fixture file and a test that loads it via the
helpers in `internal/testhelpers/`.  See
[docs/regression-test-guide.md](../../docs/regression-test-guide.md) for the
full contributor workflow.

---

## Regenerating fixtures

Some fixtures (particularly signed audit logs) must be regenerated when the
canonicalization algorithm or schema version changes.  A `# regenerate:`
comment in the fixture file records the exact command used:

```json
{
  "_regenerate": "glassbox audit:sign --payload-file fixtures/audit/canonical_hash_deterministic.payload.json --software-private-key fixtures/audit/testonly_ed25519.key.pem"
}
```

Run that command and replace the fixture with the new output.  Commit both
files together so the fixture and its generator stay in sync.

---

## Retiring obsolete fixtures

A fixture is obsolete when the failure class it covers is no longer reachable
in the codebase — for example because the code path was deleted, the API was
removed, or the scenario is now prevented at a higher layer so a regression
test at this layer is redundant.

Retiring a fixture incorrectly can silently remove coverage. Follow this
procedure to retire one safely.

### Decision checklist

Before retiring a fixture, confirm **all** of the following:

- [ ] The failure class the fixture covers is no longer reachable. Grep for
  the `_failure_class` value and the scenario slug across `internal/` and
  `integration/` to confirm no test still loads the file.
- [ ] No `TestRegression_*` function references the fixture filename or its
  derived test-helper call.
- [ ] The PR that introduced the fixture (the `_issue` or `pr` number in the
  filename) has a comment or closing note explaining why the scenario no longer
  applies.
- [ ] The fixture is not listed in an external run-book, operator guide, or
  `docs/` page as a concrete example. If it is, update that page first.

If any box is unchecked, do not retire the fixture yet. Open a follow-up issue
to track the prerequisite work.

### Retirement steps

1. **Confirm coverage is not lost.** Run the regression suite before touching
   any file:

   ```bash
   go test -run TestRegression ./...
   ```

   Record the passing test count. After removal it must stay the same (or
   increase if you are replacing the fixture with a better one).

2. **Remove the fixture file.** Delete the file from its layer directory.
   For fixtures with companion files (e.g. `.env.json` + `.expected.txt`),
   remove all companions together in the same commit.

3. **Remove or update the consuming test.** If a `TestRegression_*` function
   loads the retired fixture, delete the function or replace it with a fixture
   that covers an active failure class. Never leave a test that references a
   deleted file — it will fail in CI.

4. **Regenerate the fixture index.**

   ```bash
   ./scripts/index_regression_fixtures.sh
   ```

   Commit the updated `fixture_index.json` in the same PR as the deletion.
   See [Regenerating the fixture index](#regenerating-the-fixture-index) for
   the full regeneration procedure.

5. **Re-run the check.** Confirm the retirement did not introduce new index
   failures beyond the pre-existing baseline:

   ```bash
   ./scripts/index_regression_fixtures.sh --check-only
   ```

   The failure count must not increase from the pre-existing 45.

6. **Update the PR description.** List the exact files removed, the reason the
   scenario is no longer reachable, and the test whose `go test` output
   confirms no coverage was lost. Reference the original issue or PR that added
   the fixture.

### What to do with fixtures that are wrong but still used

If a fixture is incorrect (wrong stub values, stale field names, broken
`content_hash`) but a live test still loads it, do not silently fix it in
place — the test may be masking a real failure. Instead:

1. File an issue describing the incorrectness.
2. Write a replacement fixture with the correct content and a new scenario slug
   referencing the new issue number.
3. Update the test to load the replacement.
4. Retire the original fixture using the procedure above.

This keeps the git history auditable: the old fixture and the new one exist
side-by-side in the same PR, making the intent clear to reviewers.

### Fixtures that must not be retired

The following fixture types have additional constraints before retirement:

| Type | Constraint |
|------|-----------|
| Signed audit fixtures (`audit/`) | The key pair used to sign must also be rotated or documented as revoked before the fixture is removed. |
| Fixtures referenced in `docs/` examples | Update the docs page and any navigation-map entry in the same PR. |
| Fixtures listed in `fixture_index.json` by hand | Remove the entry from `fixture_index.json` **and** regenerate with the script so the auto-generated version is consistent. |

---

## Regenerating the fixture index

`fixture_index.json` is the authoritative catalogue of every fixture file.
It is generated by `scripts/index_regression_fixtures.sh` and must be kept in
sync with the files in `test/regression/fixtures/`.

### When to regenerate

Regenerate any time you:

- Add a new fixture file to any layer directory.
- Delete or rename a fixture file.
- Change a fixture's `_failure_class`, `_issue`, or `schema_version` metadata.

If you skip regeneration, CI will detect the mismatch when
`--check-only` runs in the `ci-gate` job and block the PR.

### How to regenerate

From the repository root (requires `bash` and `python3`):

```bash
./scripts/index_regression_fixtures.sh
```

The script rewrites `test/regression/fixture_index.json` in place and prints
a summary such as:

```
[OK]   Wrote fixture_index.json: 9 fixtures across 7 layers.
```

Commit `fixture_index.json` together with any fixture additions or deletions
in the same PR — reviewers must be able to see both the fixture change and the
resulting index update in a single diff.

### What the script writes

Each entry in the generated index contains:

| Field | Source |
|-------|--------|
| `path` | Repo-relative path from the repository root, e.g. `test/regression/fixtures/rpc/rpc_gettransaction_notfound_issue150.json` |
| `layer` | The subdirectory name immediately under `fixtures/` (e.g. `rpc`, `replay`) |
| `failure_class` | The `_failure_class` value from the fixture file, or `""` if absent |
| `issue_ref` | The numeric digits matched by `(?:issue\|pr)(\d+)` in the filename, or `""` if absent |
| `schema_version` | The `schema_version` value from the fixture file, or `""` if absent |
| `test_name` | The filename stem with all extensions removed (e.g. `rpc_gettransaction_notfound_issue150`) |

> **Note:** The committed `fixture_index.json` as of current `main` was
> hand-written and differs from what the script produces. It uses short
> `fixtures/...` paths instead of the full `test/regression/fixtures/...`
> paths the script emits, stores Go function names in `test_name` instead of
> filename stems, and has no `schema_version` field. When you regenerate for
> the first time those values will change. That is expected — record it in your
> PR description so reviewers understand the diff.

### Verifying without regenerating

To check whether the index is current without overwriting it (for example in
CI or before submitting a PR):

```bash
./scripts/index_regression_fixtures.sh --check-only
```

Exit codes:

| Code | Meaning |
|------|---------|
| `0` | Index is current and all naming checks pass |
| `1` | One or more checks failed; see `[WARN]`/`[FAIL]` lines for details |

A clean run prints:

```
[OK]   All fixture index checks passed.
```

### Known baseline and what counts as a new failure

On current `main`, `--check-only` exits 1 with `45 check(s) failed.` That
count is pre-existing and comes from hand-written fixtures and the out-of-sync
`fixture_index.json` described in [Known baseline](#known-baseline).

When you add or remove fixtures, the failure count must not increase. Compare
the count before and after your change:

```bash
# Before your change (on main)
./scripts/index_regression_fixtures.sh --check-only 2>&1 | tail -1
# 45 check(s) failed.

# After your change (on your branch)
./scripts/index_regression_fixtures.sh --check-only 2>&1 | tail -1
# Should still read: 45 check(s) failed.  (or fewer if you fixed some)
```

If your change increases the count, fix the new failures before opening a PR.
The most common causes are a missing issue/PR reference in the filename and a
duplicate fixture ID within a layer.
