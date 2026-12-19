# Local CI Replication

This document explains how to replicate CI checks on your machine before
pushing, what each check does, and how to interpret failures.

The entry point is `scripts/test-ci-locally.sh`. It runs the same Go and Rust
checks that the CI pipeline runs, in the same order, so a clean local run is a
strong signal that CI will pass.

---

## Prerequisites

The following tools must be on your `PATH`:

| Tool | Purpose |
|---|---|
| `go` | Go compiler and toolchain |
| `gofmt` | Go source formatter (bundled with Go) |
| `cargo` | Rust toolchain (checked unconditionally at script startup; Rust steps execute when `simulator/` is present) |

The script checks for each tool at startup and exits with an error if any are
missing.

---

## Running the full check suite

From the repository root:

```bash
bash scripts/test-ci-locally.sh
```

A passing run ends with:

```
[OK] All CI checks passed! Safe to push.
```

Exit code is `0` on success, `1` on any failure.

---

## What the script checks

### Go checks (always run)

| Step | Command | What it validates |
|---|---|---|
| Dependency verification | `go mod verify` | Module download checksums match `go.sum` |
| Formatting | `gofmt -l` over `*.go` (excluding `simulator/target/`, `.gocache/`, `vendor/`) | No unformatted Go source files |
| Static analysis | `go vet ./...` | Common correctness issues |
| Build | `go build -v ./...` | All packages compile |
| Binary build | `go build -o Glassbox ./cmd/glassbox` | Integration-test binary builds |
| Unit tests | `go test -v -race ./...` | All Go tests pass with the race detector |

### Rust checks (run only when `simulator/` exists)

| Step | Command | What it validates |
|---|---|---|
| Formatting | `cargo fmt --check` | No unformatted Rust source files |
| Linting | `cargo clippy --all-targets --all-features -- -D warnings` | No Clippy warnings |
| Tests | `cargo test --verbose` | All Rust tests pass |
| Build | `cargo build --verbose` | Simulator compiles |

---

## Fixing common failures

### Formatting failure (Go)

```
[FAIL] The following Go files are not formatted:
./internal/session/session.go
Run 'go fmt ./...' to fix.
```

Run:

```bash
go fmt ./...
```

Then re-run the script. The check excludes `simulator/target/`, `.gocache/`,
and `vendor/` automatically.

### Formatting failure (Rust)

```
[FAIL] Rust files are not formatted. Run 'cargo fmt' to fix.
```

Run:

```bash
cd simulator && cargo fmt
```

### Dependency verification failure

```
verifying github.com/some/module@v1.2.3: checksum mismatch
```

Your local module cache may be stale or corrupted. Try:

```bash
go clean -modcache
go mod download
go mod verify
```

### Build failure

Compilation errors appear inline from `go build` or `cargo build`. Fix the
errors, then re-run the script.

### Test failure

Failed tests print directly to stdout from `go test -v`. Note the test name
and package, then run that test in isolation for a tighter feedback loop:

```bash
go test -v -run TestYourTestName ./internal/your/package/...
```

For Rust:

```bash
cd simulator && cargo test your_test_name -- --nocapture
```

---

## Relationship to CI

The local script (`scripts/test-ci-locally.sh`) mirrors the core Go and Rust
steps in `.github/workflows/ci-test.yml`. Other CI workflow families have
their own existing scripts and Make targets indexed below. For CI artifact
retrieval and failure reproduction from a downloaded artifact, see
[CI Artifacts Guide](ci-artifacts.md).

---

## Workflow-family replication index

Use this index to reproduce any GitHub Actions workflow family in
`.github/workflows/` using existing repository scripts and `Makefile` targets.
All commands run from the repository root; no GitHub credentials are required
unless noted.

| Workflow family | Workflow file(s) | Local command / script | Key assumptions (OS, tools, network) | Guide |
|---|---|---|---|---|
| **Core Go & Rust CI** | `ci-test.yml`, `platform-matrix.yml` | `bash scripts/test-ci-locally.sh` | Linux/macOS; `go`, `gofmt`, `cargo` on `PATH`; offline once deps are cached | (this page) |
| **TypeScript tests & build** | `ci-test.yml` (`ts-test`), `release.yml` (`build-ts`) | `npm ci --prefer-offline && npm run build && npm test` | Node 20 (`npm`); network only if npm cache is cold | [README](../README.md) |
| **Strict linting & CI config** | `ci-test.yml` | `make lint-all-strict` and `make validate-ci` (`scripts/validate-ci.sh`) | `golangci-lint`, `go`, `cargo` (`clippy`); `yamllint` optional for `validate-ci` | [README](../README.md) |
| **Documentation validation** | `doc-validation.yml` | `make validate-docs` (`bash scripts/validate-docs.sh`) | Linux/GNU tools for `--links` (`grep -P`, `realpath -m`); `--flags` uses `.api-snapshots/cli-*.txt` (offline) | [Documentation Validation](./docs-validation.md) |
| **Observability docs validation** | `obs-doc-validation.yml` | `go test -v -count=1 -timeout=2m ./internal/obsvalidate/...` and `bash scripts/validate-docs.sh --manifest` | `go`, `jq` (for `--manifest`); offline, `GLASSBOX_TELEMETRY=false` | [Documentation Validation](./docs-validation.md) |
| **Changelog fragments** | `changelog-fragment-check.yml` | `make changelog-check` and `BASE_BRANCH=origin/main bash scripts/check-fragment-required.sh` | **Bash 4+** (`declare -A`, `mapfile`), `git` with `origin/main` fetched; offline | [Changelog Fragments](./changelog-fragments.md) |
| **License & advisory scan** | `license-scan.yml` | `make license-scan` (`bash scripts/check-licenses.sh`) | `bash`, `python3`, plus `go-licenses`, `cargo-deny`, `license-checker` (`AUTO_INSTALL=1` or first RustSec DB sync needs network) | [License Policy](./license-policy.md) |
| **Scheduled validation suite** | `validation-suite.yml` | `go build -o bin/glassbox ./cmd/glassbox && GLASSBOX_BINARY=./bin/glassbox bash scripts/run-validation-suite.sh` | `go`, `bash`, `python3`, `sha256sum`/`shasum`; testnet RPC network only for `debug` journey | [Validation Suite](./validation-suite.md) |
| **Mutation testing** | `mutation-test.yml` | `make mutation-test` or `make mutation-test-ci-subsystems MUTATION_SUBSYSTEM=security` | `go`, `gremlins` `v0.5.1` (auto-installed via `go install`, needs network if absent) | [Validation Suite](./validation-suite.md) |
| **Dependency compatibility** | `dep-compat.yml` | `make dep-compat-test` and `make dep-compat` (`scripts/dep-compat-capture.sh`, `scripts/dep-compat-compare.sh`) | Built `glassbox` and simulator binaries for full capture/compare; `dep-compat-test` needs only `go` (offline) | [Makefile](../Makefile) |
| **Performance regression & budgets** | `perf-regression.yml` | `make bench-budget` and `make bench-perf-regression` | `go`; offline, no credentials | [CI Artifacts Guide](./ci-artifacts.md) |
| **Binary size thresholds** | `size-check.yml` | `make build && make rust-build && make size-check` (`scripts/check_binary_size.sh`) | `go`, `cargo`; reads thresholds from `size_thresholds.conf`; offline | [Makefile](../Makefile) |
| **Fuzz testing** | `fuzz.yml` | `go test -fuzz=FuzzDecodeEnvelope -fuzztime=10s ./internal/simulator/` | `go`; offline; replace target/package from `.github/workflows/fuzz.yml` | [CI Artifacts Guide](./ci-artifacts.md) |
| **Release packaging & verification** | `release.yml` | `make package`, `make verify-release`, `make reproducibility-check`, `make manifest-verify` | `go`, `tar`, `zip`, `python3` (`cryptography` for Ed25519 verify); `make manifest-sign` requires `GLASSBOX_MANIFEST_SIGNING_KEY` | [Reproducible Builds](./reproducible-builds.md), [Release Manifest](./release-manifest.md) |
| **Bindings, errors & interfaces** | PR hygiene checks | `make check-bindings-drift`, `make validate-errors`, `make validate-interface` | `go`, `bash`; offline | [Binding Validation](./binding-validation.md) |

---

## Focused local replication examples

### Example 1: Pre-push check for a documentation or workflow PR

Assumptions: Linux or macOS shell with `go` and `bash` on `PATH` (use Bash 4+
for `make changelog-check`; GNU `grep`/`realpath` for `--links`). Offline, no
credentials required.

```bash
# Validate CI config files and docs determinism
make validate-ci
make validate-docs-determinism

# Validate observability manifest tests (offline)
GLASSBOX_TELEMETRY=false go test -v -count=1 -timeout=2m ./internal/obsvalidate/...
```

### Example 2: Reproduce performance budget and binary size checks locally

Assumptions: `go` (and `cargo` for `size-check`) installed locally. Offline, no
credentials required.

```bash
# Replicate perf-regression.yml budget tests
make bench-budget

# Replicate size-check.yml against size_thresholds.conf
make build && make rust-build && make size-check
```

---

## Make targets

The Makefile provides convenience wrappers for individual CI steps if you want
to run them without the full script:

```bash
make lint          # golangci-lint run
make lint-strict   # golangci-lint with zero-issue tolerance + go vet
make test          # go test ./...
make build         # go build ./cmd/glassbox
make rust-test     # cargo test
make rust-lint     # cargo clippy
```

---

## Related documentation

- [CI Artifacts Guide](./ci-artifacts.md) — retrieving and inspecting CI failure artifacts
- [Documentation Validation](./docs-validation.md) — `scripts/validate-docs.sh` checks and flags
- [Changelog Fragments](./changelog-fragments.md) — fragment authoring and CI enforcement
- [License Policy](./license-policy.md) — license-scan remediation and exceptions
- [Validation Suite](./validation-suite.md) — interpreting validation-suite and mutation-test results
- [Scripts README](../scripts/README.md) — release and utility script reference
- [Navigation Map](./navigation-map.md) — full documentation index
