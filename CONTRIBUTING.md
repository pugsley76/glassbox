# Contributing to Glassbox

Welcome! This guide helps new contributors pick, scope, and validate low-code
contributions — documentation, examples, fixtures, metadata, and validation
checks — without accidentally changing runtime behavior or missing repository
conventions.

For prerequisites, tool versions, build output locations, and full codebase
navigation, see [README.md — How to Contribute](README.md#how-to-contribute).

---

## Low-code contribution categories

| Category | Typical paths | Changelog fragment required? |
|---|---|---|
| Documentation | `docs/**` (except `docs/schema/`), root-level `*.md` | No (automatically exempt) |
| Examples & fixtures | `examples/**`, `testdata/**`, `*/testdata/**`, `test/**`, `tests/**` | No for test-only fixtures |
| Metadata & CI / build tooling | `scripts/**`, `.github/**`, `Makefile`, `.golangci.yml`, `.pre-commit-config.yaml` | No (automatically exempt) |
| Schema & public contracts | `docs/schema/**`, `.api-snapshots/**`, `cmd/glassbox/**`, `internal/cmd/**`, `src/**` | **Yes** — see [docs/changelog-fragments.md](docs/changelog-fragments.md) |

---

## Issue grooming checklist for low-code tasks

Before claiming or starting an issue, verify each item below:

1. **Scope is clear and bounded:** The issue names one primary target file or
   surface and describes a concrete contributor- or operator-facing outcome.
2. **Backed by the repository:** Terminology, flags, rule IDs, error codes, and
   paths exist in the current codebase (do not invent unimplemented behavior).
3. **No overlapping PR or duplicate issue:** Check open issues and PRs so work
   is not duplicated.
4. **Low-code vs. code change is explicit:** Confirm the task does not require
   modifying production behavior in `cmd/`, `internal/`, `simulator/`, or `src/`.
5. **Cross-links preferred over duplication:** Link adjacent guides from
   [docs/navigation-map.md](docs/navigation-map.md) or
   [docs/troubleshooting-index.md](docs/troubleshooting-index.md) instead of
   copying procedures across files.
6. **Example assumptions stated:** Every command example notes assumptions such
   as OS/shell, required local binaries, network access, or credentials.

---

## Local verification commands

Run the narrowest check that covers your change before opening a PR.

Assumptions: local repository clone, GNU `make`, and a POSIX shell (Bash 4+ is
required for changelog fragment scripts; on macOS, install Bash 4+ via Homebrew).
No network access or GitHub credentials are required once `origin/main` is fetched.

```bash
# Documentation validation suite (Makefile targets)
make validate-docs
make validate-docs-links
make validate-docs-flags

# Changelog fragment validation and classification preview
make changelog-check
BASE_BRANCH=origin/main DEBUG=1 bash scripts/check-fragment-required.sh
```

For targeted package checks when touching tests or bindings:

```bash
# Focused Go package test (example: SARIF rule catalog)
go test ./internal/sarif/...

# TypeScript bindings drift check
make check-bindings-drift
```

See [docs/local-ci-replication.md](docs/local-ci-replication.md) for replicating
other CI workflows locally.

---

## Pull request checklist

- [ ] Branch created from the latest `main` with a focused, reviewable diff.
- [ ] PR description states the scope, exact files changed, and links the issue
      (for example, `Closes #<number>`).
- [ ] Pure docs/fixture/tooling PRs omit unnecessary changelog fragments;
      user-visible surface changes include a valid fragment under
      `changelog/fragments/`.
- [ ] No secrets, private keys, credentials, generated archives, or
      machine-specific paths are committed.
- [ ] Relevant local validation checks pass and no broken relative links are
      introduced.

---

## Related guides

- [README.md — How to Contribute](README.md#how-to-contribute) — prerequisites, build commands, and repository maintenance policy
- [docs/navigation-map.md](docs/navigation-map.md) — goal-oriented documentation index
- [docs/troubleshooting-index.md](docs/troubleshooting-index.md) — symptom-oriented troubleshooting index
- [docs/command-development-guide.md](docs/command-development-guide.md) — conventions for CLI commands and flags
- [docs/changelog-fragments.md](docs/changelog-fragments.md) — fragment format, CI exemptions, and validation rules
- [docs/local-ci-replication.md](docs/local-ci-replication.md) — replicating CI workflow checks locally
