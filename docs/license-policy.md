# Dependency License and Vulnerability Policy

This document describes how Glassbox evaluates the licenses and security posture
of its Go, Rust, and Node dependencies. The machine-readable policy lives in
[`license-policy.json`](../license-policy.json) and the Rust-specific
configuration in [`.cargo/deny.toml`](../.cargo/deny.toml).

## Rationale

Glassbox is distributed under Apache-2.0. To maintain license compatibility
for users who redistribute it — as part of an enterprise toolchain, a container
image, or a managed service — every dependency must carry a license that is
compatible with permissive distribution. Copyleft licenses (GPL, AGPL, LGPL)
in transitive dependencies can create obligations that conflict with this goal.

Vulnerability scanning catches published CVEs and RustSec advisories before
they reach a published release. The policy defines clear severity thresholds so
every finding produces a named component and a remediation path rather than a
blanket scan failure with no context.

## Allowed licenses

The following SPDX identifiers are allowed without exception:

| License | Notes |
|---------|-------|
| Apache-2.0 | Project's own license |
| MIT | Most common permissive license |
| BSD-2-Clause | Two-clause BSD |
| BSD-3-Clause | Three-clause BSD |
| ISC | Functionally equivalent to MIT |
| MPL-2.0 | Mozilla Public License — file-level copyleft only; compatible |
| CC0-1.0 | Public domain dedication |
| Unlicense | Public domain dedication |
| 0BSD | Zero-clause BSD |
| BlueOak-1.0.0 | Modern permissive license |
| Unicode-DFS-2016 | Unicode Data Files and Software License — used by Unicode data tables |
| Zlib | Permissive; short notice requirement |
| OpenSSL | OpenSSL License — historically paired with Apache-2.0 |
| Python-2.0 | Historic Python license (PSF predecessor) |
| PSF-2.0 | Python Software Foundation License |
| Apache-2.0 WITH LLVM-exception | Apache-2.0 with LLVM exception — used by codegen runtimes |

## Disallowed licenses

These licenses are blocked at the build level:

| License | Reason |
|---------|--------|
| GPL-2.0 / GPL-3.0 (and variants) | Strong copyleft — incompatible with permissive distribution |
| AGPL-1.0 / AGPL-3.0 (and variants) | Network copyleft — triggered by SaaS deployment |
| LGPL-2.0 / LGPL-2.1 / LGPL-3.0 (and variants) | Weak copyleft — acceptable only for dynamic linking, which is not our model |
| SSPL-1.0 | Server Side Public License — designed to restrict SaaS |
| BUSL-1.1 | Business Source License — delayed open source, non-permissive during delay period |
| Commons-Clause | Restricts commercial use; not an OSI-approved open-source license |
| OSL-3.0 | Open Software License — strong copyleft with a network-use trigger |
| CPAL-1.0 | Common Public Attribution License — network copyleft with attribution requirement |
| Proprietary | No redistribution rights |

## Ambiguous licenses

These licenses require manual review before use. A scan finding for any of
these identifiers fails the build and requires an explicit exception:

- CC-BY-4.0, CC-BY-SA-4.0 (ShareAlike may be copyleft depending on use)
- OFL-1.1 (Open Font License — allowed for fonts only; not for software)
- EPL-1.0, EPL-2.0 (Eclipse Public License — weak copyleft)
- CDDL-1.0 (Common Development and Distribution License — incompatible with GPL dependencies)
- CPOL-1.02, SISSL

## Vulnerability severity thresholds

| Severity | Action |
|----------|--------|
| CRITICAL | Build fails; blocks release |
| HIGH | Build fails; blocks release |
| MEDIUM | Warning in CI summary; uploaded as scan artifact; does not block |
| LOW | Ignored in scan output |

A CRITICAL or HIGH finding with no upstream fix may be temporarily accepted
via a time-limited exception (maximum 90 days). The exception must document
why the attack surface is not reachable in production and who approved it.

## Scope of scanning

| Ecosystem | Tool | What is scanned |
|-----------|------|-----------------|
| Go | `go-licenses` | All direct and transitive dependencies (`./...`) |
| Rust | `cargo-deny` | All crates in `simulator/Cargo.toml` including dev-dependencies |
| Node | `license-checker` | Production dependencies only (`--production`; no `devDependencies`) |

Test-only Go dependencies are scanned but violations produce warnings, not
failures, because they are never compiled into release binaries.

## How the scan works

1. **CI triggers** (`.github/workflows/license-scan.yml`):
   - Every PR touching `go.mod`, `go.sum`, `simulator/Cargo.toml`, `simulator/Cargo.lock`, `package.json`, `package-lock.json`, `license-policy.json`, `.cargo/deny.toml`, or `.github/workflows/license-scan.yml`.
   - Weekly on Sunday at `03:00 UTC`.
   - Manually via `workflow_dispatch` with optional `ecosystem` input (`go`, `rust`, `node`, or `all`).
2. **Three parallel jobs** — `scan-go`, `scan-rust`, and `scan-node` — run the appropriate scanner on `ubuntu-latest`.
   - `scan-go` and `scan-node` invoke `bash scripts/check-licenses.sh --go` / `--node` against `license-policy.json`.
   - `scan-rust` invokes `cargo deny` with `--manifest-path simulator/Cargo.toml --config .cargo/deny.toml` for `check licenses`, `check advisories`, and `check bans sources`. Failures in `licenses` or `advisories` fail the job; `bans`/`sources` output is still captured in `rust-deny-bans.txt` and uploaded.
3. Violations print a `[FAIL]` line identifying the package, its license, and
   the policy rule it violates (`VIOLATION:` for disallowed licenses, `AMBIGUOUS:` for ambiguous licenses, `UNKNOWN:` for unrecognized identifiers).
4. Reports are always uploaded as artifacts (retained 30 days) even on pass:
   - `go-license-report-<run-id>` (`license-reports/` including `go-licenses.csv`, `go-violations.txt`, `summary.txt`)
   - `rust-license-report-<run-id>` (`license-reports/rust-deny-licenses.txt`, `rust-deny-advisories.txt`, `rust-deny-bans.txt`)
   - `node-license-report-<run-id>` (`license-reports/node-licenses.json`; violations are also posted to the job summary from `node-violations.txt`)
5. The `license-gate` job aggregates results; a single failing ecosystem blocks
   merge when branch protection requires this check.

Example output for a disallowed license (the failure path that blocks merge):

```
=== Go Dependencies ===
  [FAIL] Go: github.com/example/gpl-dep uses disallowed license: GPL-3.0
  Go: 3 packages scanned, 1 violation(s), 0 warning(s)
  [FAIL] Go license policy violated — see license-reports/go-violations.txt
```

A clean scan reports no violations:

```
=== Go Dependencies ===
  Go: 3 packages scanned, 0 violation(s), 0 warning(s)
  [PASS] Go license policy satisfied
```

## Responding to a license-scan finding on a PR

When `license-gate` fails on your pull request, remediate findings in the
following order before requesting re-review:

### 1. Identify the failing ecosystem and finding type

Open the failing `scan-go`, `scan-rust`, or `scan-node` job summary or download
its artifact (`*-license-report-<run-id>`). Classify each entry:

| Finding | Script / CI behavior | First action |
|---------|----------------------|--------------|
| `VIOLATION:` (disallowed license) | Fails `check-licenses.sh` (`exit 1`) and `license-gate` | Trace why the dependency entered the graph and replace or remove it |
| `AMBIGUOUS:` (ambiguous license) | Fails `check-licenses.sh` (`exit 1`) and `license-gate` | Replace if possible; otherwise request manual review and a time-limited exception |
| `UNKNOWN:` (unparsed SPDX ID) | Warning only in Go/Node (`check-licenses.sh` still exits `0`); fails Rust `cargo-deny` below `confidence-threshold = 0.8` | Verify the upstream `LICENSE` file and record a false positive if the actual license is allowed |
| RustSec advisory / yanked crate | Fails `scan-rust` (`cargo deny check advisories`) | Upgrade the affected crate or its parent; add a 90-day exception only if no upstream fix exists |

### 2. Trace why the dependency is in the graph

Run the ecosystem-native reverse-dependency lookup from the repository root
(no credentials required; offline once dependencies are downloaded locally):

```bash
# Go (requires go on PATH and populated module cache)
go mod why -m github.com/example/offending-module

# Rust (requires cargo on PATH and simulator/Cargo.lock)
cargo tree --manifest-path simulator/Cargo.toml -i offending-crate

# Node (requires npm on PATH and node_modules installed via `npm ci --prefer-offline`)
npm explain offending-package
```

### 3. Apply the preferred remediation

1. **Remove, replace, or upgrade (preferred):**
   - Swap a newly added direct dependency for an alternative under an allowed
     SPDX license (Apache-2.0, MIT, BSD, ISC, etc.).
   - If the finding is transitive, upgrade the parent dependency or disable
     unused Cargo features that pull in the offending crate, then regenerate
     lockfiles (`go mod tidy`, `cargo update`, or `npm install`).
2. **Document a false positive (only when the upstream `LICENSE` is actually allowed):**
   - Add an entry to `false_positive_policy.entries` in `license-policy.json`
     (see [Documenting false positives](#documenting-false-positives)).
   - For Rust crates where `cargo-deny` cannot infer the license with
     `confidence-threshold = 0.8`, add a crate-specific entry under
     `[licenses].exceptions` in `.cargo/deny.toml` rather than lowering
     `confidence-threshold` globally, and mirror it in `license-policy.json`.
3. **Add a time-limited exception (last resort):**
   - Follow [Adding an exception](#adding-an-exception) and obtain owner
     approval.
   - For Rust findings, update **both** `.cargo/deny.toml` and
     `license-policy.json` so `cargo-deny` and cross-ecosystem auditing stay in
     sync.

### 4. Re-verify locally before pushing

#### Example: Reproducing a Go or Node finding locally

Assumptions: Linux or macOS shell with `bash` and `python3` installed, plus
`go-licenses` (Go) or `license-checker` + `node_modules/` (Node) on `PATH`.
No network access is required once tools and dependencies are installed
(`AUTO_INSTALL=1` requires network access to install missing scanners).

```bash
# Scan only Go dependencies and inspect the violation file
bash scripts/check-licenses.sh --go
cat license-reports/go-violations.txt

# Or scan only Node production dependencies (run `npm ci --prefer-offline` first)
bash scripts/check-licenses.sh --node
cat license-reports/node-violations.txt
```

> **Note:** If a scanner binary (`go-licenses`, `cargo-deny`, or
> `license-checker`) is not installed and `AUTO_INSTALL=1` is not set,
> `scripts/check-licenses.sh` logs `[SKIP] <tool> not installed` and exits `0`.
> Confirm the output prints `[PASS]` rather than `[SKIP]` before assuming a
> local check passed.

#### Example: Reproducing a Rust `cargo-deny` finding locally

Assumptions: Rust toolchain matching `rust-toolchain.toml` (`1.86.0` in CI) and
`cargo-deny` installed (`cargo install cargo-deny --locked`). The first run of
`check advisories` requires network access to clone the RustSec advisory DB
into `~/.cargo/advisory-db`; subsequent runs can pass `--offline` if cached.

```bash
# Mirrors the two blocking checks in .github/workflows/license-scan.yml
cargo deny --manifest-path simulator/Cargo.toml --config .cargo/deny.toml check licenses
cargo deny --manifest-path simulator/Cargo.toml --config .cargo/deny.toml check advisories

# Non-blocking audit check (also logged in CI as rust-deny-bans.txt)
cargo deny --manifest-path simulator/Cargo.toml --config .cargo/deny.toml check bans sources
```

## Adding an exception

Use exceptions only when:
- The dependency cannot be replaced with an allowed alternative.
- The license or vulnerability has been reviewed and the risk is accepted.
- A time limit is set for re-evaluation.

**Process:**

1. Open a PR that adds the exception to `license-policy.json` under `exceptions`.
2. Required fields:

   ```json
   {
     "id": "EX-NNN",
     "package": "module/path@version",
     "ecosystem": "go|rust|node",
     "license": "SPDX-ID",
     "reason": "One paragraph explaining why this is acceptable.",
     "scope": "direct|transitive|test-only",
     "approved_by": "github-username",
     "approved_date": "YYYY-MM-DD",
     "expires": "YYYY-MM-DD",
     "review_url": "https://github.com/dotandev/glassbox/pull/NNN"
   }
   ```

3. `expires` must be no more than **12 months** from `approved_date` for
   license exceptions, and no more than **90 days** for vulnerability exceptions.
4. At least one project owner must approve the PR.
5. An automated reminder is sent 30 days before expiry (see renewal section).

### Rust advisory exceptions

For Rust, add the exception to `.cargo/deny.toml` under `[advisories].ignore`:

```toml
ignore = [
  { id = "RUSTSEC-2024-0001",
    reason = "No upstream fix; the affected API is not reachable via our simulator surface.",
    expires = "2026-10-27" },
]
```

The same entry must also appear in `license-policy.json` for unified auditing.

## Renewal procedure

Exceptions with an upcoming `expires` date are surfaced in the weekly license
scan CI job summary. When an exception expires:

1. The weekly scan will fail with an explicit message: `EX-NNN has expired`.
2. The owner listed in the exception must either:
   - **Remove the dependency** (preferred), or
   - **Renew the exception** by opening a new PR with an updated `expires` date
     and a fresh justification, or
   - **Escalate** if the dependency cannot be replaced and the risk cannot be
     accepted — escalation requires a project-lead sign-off.
3. A lapsed exception that is not renewed within 14 days will be removed
   automatically (the weekly scan enforces this).

## Documenting false positives

A false positive is a finding where the scanner reports a wrong license (e.g.
it cannot parse a custom `LICENSE` file and falls back to `UNKNOWN`). Do not
suppress the scan or add the incorrect identifier to the allowed list.

Instead, add an entry under `false_positive_policy.entries` in
`license-policy.json`:

```json
{
  "package": "some-crate",
  "ecosystem": "rust",
  "reported_license": "UNKNOWN",
  "actual_license": "MIT",
  "evidence_url": "https://github.com/example/some-crate/blob/main/LICENSE",
  "noted_by": "dotandev",
  "noted_date": "2026-07-27"
}
```

The `check-licenses.sh` script currently emits warnings (not failures) for
`UNKNOWN` Go and Node licenses, while `license-policy.json`'s
`false_positive_policy.entries` records the verified SPDX license and upstream
evidence URL for reviewers and future policy audits. For Rust crates where
`cargo-deny` fails license detection, also add a crate-specific entry under
`[licenses].exceptions` in `.cargo/deny.toml`.

## Running scans locally

Assumptions: `bash` and `python3` on `PATH`, plus the ecosystem scanner(s)
listed in [Tool versions](#tool-versions). Override `REPORT_DIR` (default:
`license-reports`) or `POLICY_FILE` (default: `license-policy.json`) if needed.
`AUTO_INSTALL=1` requires network access.

```bash
# All ecosystems
make license-scan

# Individual ecosystems
bash scripts/check-licenses.sh --go
bash scripts/check-licenses.sh --rust
bash scripts/check-licenses.sh --node

# With automatic tool installation
AUTO_INSTALL=1 bash scripts/check-licenses.sh --all
```

Reports are written to `license-reports/` (gitignored). Open
`license-reports/summary.txt` for the human-readable summary.

## Tool versions

| Tool | Version | Install |
|------|---------|---------|
| go-licenses | latest | `go install github.com/google/go-licenses@latest` |
| cargo-deny | latest | `cargo install cargo-deny --locked` |
| license-checker | latest | `npm install -g license-checker` |

These tools are installed at their latest version in CI because they are
scanning tools rather than build inputs. Pinning them separately from the
project dependencies avoids false breakage when the scanner itself receives
updates.

## Related documentation

- [CI Artifacts Guide](./ci-artifacts.md) — downloading CI scan reports and SBOM diffs
- [Vulnerability Scanner](./vulnerability-scanner.md) — SBOM vulnerability scanning thresholds and exceptions
- [Local CI Replication](./local-ci-replication.md) — running CI workflow families locally
- [Navigation Map](./navigation-map.md) — full documentation index
