# Validation Suite

Purpose
- A scheduled, versioned validation suite exercising primary user journeys
  using deterministic, sanitized fixtures.
- A fuzz testing regime that exercises boundary conditions and malformed inputs
  to catch panics, memory violations, and logic errors before they reach users.

Goals
- Exercise transaction debug, replay/trace, profile export, session save, audit
  signing surface, protocol registration, and release metadata verification.
- Run against at least Linux and one additional platform (Windows).
- Produce sanitized artifacts and a machine-readable summary so failures map to
  the broken stage and include fingerprints for regression detection.
- Attribute fuzz findings to the correct subsystem (decoder, WASM parser, session
  archive, etc.) to guide rapid triage and resolution.

Running locally

Assumptions: Linux or macOS shell (`bash`, `python3`, `sha256sum` or `shasum`,
Go matching `go.mod`, Node 20 for optional TypeScript build). No credentials
are required; network access to Stellar testnet RPC
(`https://soroban-testnet.stellar.org`) is only needed for the `debug` dry-run
journey — the remaining 7 journeys are offline.

Build the binary and run the suite locally:

```bash
go build -o bin/glassbox ./cmd/glassbox
npm ci --prefer-offline
npm run build --if-present
chmod +x scripts/run-validation-suite.sh
GLASSBOX_BINARY=./bin/glassbox bash scripts/run-validation-suite.sh
```

CI Integration

- A GitHub Actions workflow `.github/workflows/validation-suite.yml` runs the
  suite quarterly on `ubuntu-latest` and `windows-latest` and uploads artifacts
  under `validation-<os>-<run-id>` with a 30-day retention. Artifacts are
  redacted via `scripts/redact-logs.sh` before upload to remove test-only
  secrets and PEM blocks.

Reporting & Retention

- Per-run artifacts are retained by GitHub Actions for 30 days (configured in
  the workflow). The validation runner writes `ci-artifacts/validation/summary.json`
  and `report.md` which are uploaded as part of the artifact bundle.

- **`summary.json` schema** — `scripts/run-validation-suite.sh` writes a
  top-level JSON array containing one object per executed journey (`debug`,
  `trace`, `profile`, `session_plan`, `audit_verify_dir`, `wasm_replay`,
  `protocol_register`, `version`). Every entry has the following fields:

  | Field | Type | Description |
  |-------|------|-------------|
  | `name` | string | Journey identifier (`debug`, `trace`, `profile`, `session_plan`, `audit_verify_dir`, `wasm_replay`, `protocol_register`, `version`) |
  | `exitcode` | int | Exit code returned by the journey command (`0` = pass; non-zero = failure) |
  | `fingerprint` | string | 64-char SHA-256 hex digest of the per-journey log file (`sha256sum` / `shasum -a 256`) |
  | `output` | string | Path to the per-journey log file (e.g. `ci-artifacts/validation/debug.log`) |

  Example:
  ```json
  [
    {
      "name": "debug",
      "exitcode": 0,
      "fingerprint": "a3f8c12d4e5b901234567890abcdef1234567890abcdef1234567890abcdef12",
      "output": "ci-artifacts/validation/debug.log"
    },
    {
      "name": "version",
      "exitcode": 0,
      "fingerprint": "b7e1d09f3c2a901234567890abcdef1234567890abcdef1234567890abcdef34",
      "output": "ci-artifacts/validation/version.log"
    }
  ]
  ```

- A helper script `scripts/generate-compat-report.sh` exists in the repository
  to aggregate `summary.json` files into `compatibility_report.md`:
  ```bash
  bash scripts/generate-compat-report.sh ci-artifacts/validation ci-artifacts/validation/compatibility_report.md
  ```
  **Note:** the current `scripts/generate-compat-report.sh` invokes
  `python3 - <<PY` without passing the discovered `summary.json` path as
  `sys.argv[1]`, which causes `IndexError: list index out of range` (`exit 1`)
  whenever a `summary.json` file is found. Until that script is patched,
  inspect or aggregate `summary.json` files directly with `jq`:
  ```bash
  jq '.[] | select(.exitcode != 0)' ci-artifacts/validation/summary.json
  ```

- Long-term retention of specific failing-run artifacts should be performed by
  maintainers downloading the artifact and storing it in an internal archive
  if required for extended investigations. By default, the CI retention policy
  is intentionally short to limit exposure of debugging data.

## Interpreting results: setup failures vs. genuine validation failures

> **Important:** `scripts/run-validation-suite.sh` wraps each journey with
> `|| true` and always exits `0` at the end (and `.github/workflows/validation-suite.yml`
> also runs it with `|| true`) so artifacts are always uploaded. A green
> GitHub Actions run does **not** guarantee every journey passed — always
> check `ci-artifacts/validation/report.md` and `summary.json`.

Use the table below to distinguish environment/setup problems from regressions
in `glassbox` itself:

| Observation in `summary.json` / logs | Category | Likely cause | Action |
|---|---|---|---|
| `report.md` missing or `summary.json` has fewer than 8 entries | **Setup failure** | Runner aborted early (`set -euo pipefail`) due to missing `python3`, missing `sha256sum`/`shasum`, or unwritable `OUTDIR` | Verify host tools (`python3`, `sha256sum`/`shasum`) and permissions on `OUTDIR` (default `ci-artifacts/validation`) |
| `exitcode` is `127` or `126` across all 8 journeys | **Setup failure** | `GLASSBOX_BINARY` (default `bin/glassbox`) was not built (`127`), lacks `+x` permission, or is built for a different OS/architecture (`126`, `exec format error`) | Run `go build -o bin/glassbox ./cmd/glassbox` on the host OS/arch and pass `GLASSBOX_BINARY=./bin/glassbox` |
| Log prints `no such file or directory` for a fixture path | **Setup failure** | Required fixture is absent from the checkout (note: `test/validation/fixtures/` currently contains `audit/testonly_key.pem` and `sourcemap/placeholder.wasm`, while `trace/sample.trace.json` is not committed) | Confirm the fixture exists before treating `trace` or `profile` non-zero exits as CLI regressions |
| Only `debug` fails with `exitcode` `3` and `[FAIL] RPC endpoint unreachable` or `[FAIL] Simulator binary not found or incompatible` in `debug.log` | **Setup failure** | Testnet RPC (`https://soroban-testnet.stellar.org`) unreachable from an offline/restricted host, or `glassbox-sim` not built/on `PATH` (`runDebugDryRun` returns a generic error mapped to Go exit code `3`) | Re-run with network access and a built `glassbox-sim`, or check [Troubleshooting Index](./troubleshooting-index.md) |
| `[redact-logs] ERROR: artifact size ... exceeds limit` (`redact-logs.sh` exit `1`) or exit `2` | **Setup failure** | Staging directory exceeded `ARTIFACT_MAX_MB` (default `50`) or staging dir argument missing | Clean stale files from `ci-artifacts/validation/` or raise `ARTIFACT_MAX_MB` |
| Binary runs, fixtures exist, and an offline journey (`version`, `session_plan`, `audit_verify_dir`, `wasm_replay`, `protocol_register`, or fixture-backed `trace`/`profile`) exits `1`, `2`, or `3` | **Genuine validation failure** | CLI flag, command behavior, exit-code mapping, or output regression in `glassbox` | Inspect `<journey>.log`, map the exit code via [Exit Codes](./exit-codes.md), and reproduce the single command directly |
| `exitcode` is `0`, but `fingerprint` changed unexpectedly vs. prior run | **Check log diff** | Note that every `<journey>.log` starts with a UTC timestamp line (`=== RUN: <name> (<timestamp>) ===`), so `fingerprint` (SHA-256 of the log) varies across runs; compare log body lines rather than raw timestamps | Diff log content excluding line 1 to confirm whether behavioral output changed |

### Example 1: Triage failing journeys from `summary.json`

Assumptions: `jq` installed locally; `ci-artifacts/validation/` produced by a
local run or downloaded from a `validation-<os>-<run-id>` CI artifact. Offline,
no credentials required.

```bash
# List only journeys with non-zero exit codes
jq -r '.[] | select(.exitcode != 0) | "\(.name)\texit=\(.exitcode)\tlog=\(.output)"' \
  ci-artifacts/validation/summary.json

# Inspect a specific failing journey log (e.g. trace)
cat ci-artifacts/validation/trace.log
```

If every journey reports `exit=127`, fix `GLASSBOX_BINARY` first. If only
`trace`/`profile` report a missing fixture file, that is a fixture-setup gap
rather than a `glassbox` regression.

### Example 2: Isolate a single offline journey directly

Assumptions: `bin/glassbox` built locally (`go build -o bin/glassbox ./cmd/glassbox`).
Offline, no credentials required.

```bash
# Re-run the version journey directly and inspect the Go binary exit code
./bin/glassbox version --json
echo "exit=$?"

# Re-run the audit directory verification journey against the test-only fixture
./bin/glassbox audit:verify-dir --dir test/validation/fixtures/audit
echo "exit=$?"
```

A non-zero exit here reproduces a genuine CLI failure without the suite wrapper
or redaction step. Cross-reference Go binary exit codes (`0`, `1`, `2`, `3`,
`130`) in [Exit Codes](./exit-codes.md).

Mutation testing subsystem selection

The mutation testing targets in the `Makefile` support running a single
subsystem or all subsystems. Subsystem selection is driven by environment
variables so the same targets work locally and in CI.

- `MUTATION_SUBSYSTEMS` is a space-separated list of subsystem names
  (`security validation replay serialization` in `Makefile`). Each name selects
  a group of packages and a mutation score threshold.
- For each subsystem `<name>` in `MUTATION_SUBSYSTEMS`, the following variables
  are read:
  - `MUTATION_SUBSYSTEM_<name>_PACKAGES`: the Go package pattern(s) to mutate.
  - `MUTATION_SUBSYSTEM_<name>_THRESHOLD`: the minimum mutation score (percent)
    required for that subsystem (`75` for `security`; `70` for `validation`,
    `replay`, `serialization`).
  - `MUTATION_SUBSYSTEM_<name>_EXCLUDE`: optional space-separated list of
    packages or files documented for exclusion from mutation.
- `MUTATION_SUBSYSTEM` selects a single subsystem for
  `make mutation-test-ci-subsystems` and must be set to one of the names in
  `MUTATION_SUBSYSTEMS`.
- `MUTATION_REPORT_DIR` sets the directory where per-subsystem reports are
  written (default: `mutation-report`). Reports are laid out as
  `$MUTATION_REPORT_DIR/<subsystem>/gremlins-report.json` and
  `$MUTATION_REPORT_DIR/<subsystem>/gremlins.log`.

Run all subsystems (success path):

```bash
make mutation-test-subsystems
```

This iterates over `MUTATION_SUBSYSTEMS`, runs mutation testing for each
subsystem's packages, and writes reports under `MUTATION_REPORT_DIR`. The
target exits `0` only when every subsystem meets its threshold.

Run a single subsystem in CI (failure path when the selection is unset or invalid):

```bash
# Valid: runs the subsystem named in MUTATION_SUBSYSTEM
make mutation-test-ci-subsystems MUTATION_SUBSYSTEM=security

# Invalid: MUTATION_SUBSYSTEM unset
make mutation-test-ci-subsystems

# Invalid: unknown subsystem name
make mutation-test-ci-subsystems MUTATION_SUBSYSTEM=does-not-exist
```

When `MUTATION_SUBSYSTEM` is unset, `Makefile` prints:

```
ERROR: MUTATION_SUBSYSTEM is not set.
Usage: make mutation-test-ci-subsystems MUTATION_SUBSYSTEM=security
```

and the recipe exits `1` (`make` returns exit code `2`). When
`MUTATION_SUBSYSTEM` is set to an unknown name, the package and threshold
variables expand to empty strings and `gremlins unleash --threshold=` fails
with a non-zero exit code.

---

## Fuzz testing

### Overview

Fuzz testing exercises boundary conditions and malformed inputs to catch
panics, memory violations, and logic errors before they reach users. The
workflow runs:

- **Every push/PR**: lightweight 30-60 second runs to catch regressions early
- **Weekly**: deeper 300-second runs for broader coverage

Each fuzz job targets a specific subsystem (XDR decoder, WASM parser, session
archive, etc.) and uploads crash artifacts for analysis.

### Fuzz subsystems

| Subsystem | Target package | Fuzz targets | Attribution key |
|-----------|----------------|--------------|-----------------|
| XDR decoder | `internal/simulator/` | `FuzzDecodeEnvelope`, `FuzzXDRSafeUnmarshal`, `FuzzDecodeDiagnosticEvent`, `FuzzFootprintDecode` | `fuzz-xdr` |
| Decoder | `internal/decoder/` | `FuzzDecodeEvents`, `FuzzDecodeDiagnosticEvents`, `FuzzUnmarshalJSON` | `fuzz-decoder` |
| Trace decoder | `internal/trace/` | `FuzzParseContractEvent`, `FuzzParseEventEnvelope` | `fuzz-trace` |
| Session parser | `internal/session/` | `FuzzValidateArchivePath`, `FuzzValidateIntegrity`, `FuzzParseRedactionProfile` | `fuzz-session` |
| WASM parser | `internal/abi/` | `FuzzValidateWasmMagic`, `FuzzExtractCustomSection`, `FuzzAnalyzeWasmSize` | `fuzz-wasm` |
| Certificate parser | `internal/cmd/` | `FuzzParseCertificate`, `FuzzParseTrustPolicyConfig`, `FuzzParsePEMCertificates` | `fuzz-certificate` |
| Demangle | `internal/demangle/` | `FuzzSafeDemangleSymbol`, `FuzzSafeDemangleLegacy`, `FuzzSafeDemangleV0`, `FuzzSafeParseLengthPrefixed`, `FuzzSafeParseV0Path`, `FuzzCreateFallbackLabel`, `FuzzSanitizeForDisplay`, `FuzzEscapeForHTML`, `FuzzEscapeForJSON` | `fuzz-demangle` |
| Deep link URI | `internal/protocolreg/` | `FuzzParseDebugURI` | `fuzz-deeplink` |
| IPC message | `internal/ipc/` | `FuzzUnmarshalSimulationRequest`, `FuzzUnmarshalSimulationResponse`, `FuzzUnmarshalHandshakeRequest`, `FuzzIPCErrorClassification` | `fuzz-ipc` |
| Manifest parser | `internal/manifest/` | `FuzzVerifyManifest`, `FuzzCanonicalJSON`, `FuzzManifestHash` | `fuzz-manifest` |

### Interpreting fuzz failures

A fuzz run that produces a **crash** artifact indicates a genuine bug, not
baseline drift. Distinguish the two:

| Signal | Baseline drift | Genuine bug |
|--------|----------------|-------------|
| No crash file uploaded | Expected - fuzzing ran to completion without hitting a panic | Expected - fuzzing ran to completion without hitting a panic |
| Crash file uploaded with stack trace | Check if the crash stack trace matches a known issue | File a bug with the crash artifact attached |
| `crash_found=true` in workflow output | Verify the workflow log shows the crash location matches expected behavior | Assign to the subsystem owner (see attribution key above) |

### Attributing fuzz findings to subsystems

When a fuzz run uploads a crash artifact:

1. Download the artifact and examine `output.log` for the panic or error message.
2. Identify the subsystem from the job name in the workflow:
   - `fuzz-xdr` → XDR decoder
   - `fuzz-decoder` → JSON/Event decoder
   - `fuzz-trace` → Trace parser
   - `fuzz-session` → Session archive
   - `fuzz-wasm` → WASM binary parser
   - `fuzz-certificate` → Certificate/policy parser
   - `fuzz-demangle` → Symbol demangler
   - `fuzz-deeplink` → Deep link URI parser
   - `fuzz-ipc` → IPC protocol
   - `fuzz-manifest` → Release manifest
3. Create an issue with label `bug/fuzz` and assign to the subsystem owner.
4. Attach the crash artifact and summarize the stack trace.

### Minimizing false positives

Fuzz testing uses bounded execution and memory limits to avoid:

- **Timeouts**: Each fuzz target runs with a time limit (`-fuzztime`) and an
  overall job timeout (`-timeout`).
- **OOM**: Memory is capped at 512 MB per job.
- **Noise crashes**: The workflow continues on failure so a single crash doesn't
  block the entire job. Crashes are flagged and uploaded for triage, but the
  job log shows `exit 0` unless a crash is detected.

### Running fuzz tests locally

```bash
# XDR decoder fuzzing (30 seconds)
go test -fuzz=FuzzDecodeEnvelope -fuzztime=30s -timeout=60s ./internal/simulator/

# WASM parser fuzzing (60 seconds)
go test -fuzz=FuzzValidateWasmMagic -fuzztime=60s -timeout=120s ./internal/abi/

# Session parser fuzzing (30 seconds)
go test -fuzz=FuzzValidateArchivePath -fuzztime=30s -timeout=60s ./internal/session/
```

See [docs/ci-artifacts.md](./ci-artifacts.md) for how to reproduce CI failures
using downloaded artifacts.

---

Fixtures

- Deterministic fixtures live under `test/validation/fixtures/` and must avoid
  any real keys, hashes, or network credentials. Audit fixtures must use the
  `testonly_` filename prefix.

Acceptance checklist

- Every journey has a deterministic fixture and documented prerequisites.
- Failures produce per-journey logs and a consolidated `report.md` describing
  exit codes and fingerprints.
- The workflow runs quarterly and covers Linux + Windows.
- Artifacts are redacted via `scripts/redact-logs.sh` before upload and
  retained per CI policy.

## Related documentation

- [Exit Codes](./exit-codes.md) — Go binary vs. TypeScript wrapper exit-code tables
- [Troubleshooting Index](./troubleshooting-index.md) — setup error codes and `glassbox doctor` checks
- [CI Artifacts Guide](./ci-artifacts.md) — downloading and inspecting GitHub Actions artifacts
- [Local CI Replication](./local-ci-replication.md) — reproducing CI workflow families locally
