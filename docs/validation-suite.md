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

Build the binary and run the suite locally:

```bash
go build -o bin/glassbox ./cmd/glassbox
npm ci --prefer-offline
npm run build --if-present
chmod +x scripts/run-validation-suite.sh
GLASSBOX_BINARY=./bin/glassbox scripts/run-validation-suite.sh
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

- **`summary.json` schema** — each file is a JSON object with a `journeys` array.
  Every journey entry has the following fields:

  | Field | Type | Description |
  |-------|------|-------------|
  | `name` | string | Journey identifier (e.g. `debug-trace`, `replay-deterministic`) |
  | `exitcode` | int | Exit code of the journey script (0 = pass) |
  | `fingerprint` | string | 12-char hex derived from name + exitcode + fixture hash |
  | `output` | string | Tail of journey log (last 50 lines, redacted) |

  Example:
  ```json
  {
    "journeys": [
      { "name": "debug-trace",          "exitcode": 0, "fingerprint": "a3f8c12d4e5b", "output": "..." },
      { "name": "replay-deterministic", "exitcode": 0, "fingerprint": "b7e1d09f3c2a", "output": "..." }
    ]
  }
  ```

- A helper script `scripts/generate-compat-report.sh` aggregates multiple
  `summary.json` files into `compatibility_report.md` to support quarterly
  compatibility reviews and follow-up issue tracking. **Note:** this script
  is not yet present in the repository; until it is added, aggregate the
  `summary.json` files manually using `jq '.journeys[]' summary.json`.

- Long-term retention of specific failing-run artifacts should be performed by
  maintainers downloading the artifact and storing it in an internal archive
  if required for extended investigations. By default, the CI retention policy
  is intentionally short to limit exposure of debugging data.

Mutation testing subsystem selection

The mutation testing targets in the `Makefile` support running a single
subsystem or all subsystems. Subsystem selection is driven by environment
variables so the same targets work locally and in CI.

- `MUTATION_SUBSYSTEMS` is a space-separated list of subsystem names. Each
  name selects a group of packages and a mutation score threshold.
- For each subsystem `<name>` in `MUTATION_SUBSYSTEMS`, the following variables
  are read:
  - `MUTATION_SUBSYSTEM_<name>_PACKAGES`: the Go package pattern(s) to mutate.
  - `MUTATION_SUBSYSTEM_<name>_THRESHOLD`: the minimum mutation score (percent)
    required for that subsystem.
  - `MUTATION_SUBSYSTEM_<name>_EXCLUDE`: optional comma-separated list of
    packages or files to exclude from mutation.
- `MUTATION_SUBSYSTEM` selects a single subsystem for
  `make mutation-test-ci-subsystems` and must be set to one of the names in
  `MUTATION_SUBSYSTEMS`. If it is unset or not a known subsystem, the target
  prints an error and exits non-zero.
- `MUTATION_REPORT_DIR` sets the directory where per-subsystem reports are
  written. Reports are laid out as
  `$MUTATION_REPORT_DIR/<subsystem>/mutation-report.json` (plus any summary
  files produced by the mutation tool).

Run all subsystems (success path):

```bash
make mutation-test-subsystems
```

This iterates over `MUTATION_SUBSYSTEMS`, runs mutation testing for each
subsystem's packages, and writes reports under `MUTATION_REPORT_DIR`. The
target exits `0` only when every subsystem meets its threshold.

Run a single subsystem in CI (failure path when the selection is invalid):

```bash
# Valid: runs the subsystem named in MUTATION_SUBSYSTEM
MUTATION_SUBSYSTEM=core make mutation-test-ci-subsystems

# Invalid: unknown subsystem name
MUTATION_SUBSYSTEM=does-not-exist make mutation-test-ci-subsystems
```

The invalid invocation prints an error identifying the unknown subsystem and
exits non-zero (the same happens when `MUTATION_SUBSYSTEM` is unset). Record
the exact error text and exit code from the current `Makefile` when updating
this section.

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
