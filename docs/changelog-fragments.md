# Changelog Fragments

Every PR that makes a user-facing change must include a changelog fragment. The
fragment is a TOML file in `changelog/fragments/`. The `make changelog-generate`
target assembles all fragments into `CHANGELOG.md` before a release.

---

## When to write a fragment

Write a fragment when your PR:

- Adds, renames, or removes a CLI flag or subcommand.
- Changes the shape of any JSON output field.
- Changes the session file format or schema.
- Adds, changes, or removes a public Go symbol in a tracked package.
- Changes exit codes or error codes.
- Fixes a bug that was visible to users.
- Improves performance in a user-observable way.
- Introduces a security fix.

You do not need a fragment for:

- Pure documentation changes.
- Internal refactors with no user-visible effect.
- Test-only changes.
- CI configuration changes.

---

## Fragment format

Create a file at `changelog/fragments/<pr-number>-<slug>.toml`.

```toml
# category: one of cli, schema, security, breaking, fix, performance
category = "cli"

# pr: your GitHub PR number (must be unique across all pending fragments)
pr = 612

# summary: one sentence, present-tense, user-facing, ≤ 120 characters
summary = "added --progress-json flag to debug for structured NDJSON progress events"

# details: optional prose that appears beneath the summary in the changelog
# Leave empty ("") to use summary only
details = "Scripts and CI pipelines can parse events to correlate failures to phases. See docs/progress-events.md for the event schema."

# breaking: true only when users must change their invocation or scripts
breaking = false

# migration_note: required when breaking = true
# Describe what users must do; link to MIGRATION_GUIDE.md if applicable
migration_note = ""

# affects: which compatibility-matrix surfaces this change touches
# Valid values: cli-flags, json-output, session-format, go-api, schema,
#               exit-codes, protocol, extension
affects = ["cli-flags"]

# compatibility: stability level of the affected surface after this change.
# Valid values: stable, beta, experimental, deprecated, removed
# Optional — omit when no stability-level change is intended.
# compatibility = "stable"
```

---

## Categories

| Category | Use for |
|----------|---------|
| `breaking` | Any change that requires users to update scripts or code |
| `security` | Security fixes and security-related improvements |
| `cli` | New or changed CLI flags, commands, output text |
| `schema` | JSON output field changes, schema version bumps, session format changes |
| `fix` | Bug fixes visible to users |
| `performance` | User-observable speed or memory improvements |

A fragment always has exactly one category. If a change spans multiple
categories (e.g. a CLI flag change that is also a breaking change), use
`breaking`.

---

## Example fragment

The file below is a minimal valid fragment that passes all validation rules.
Use it as a copy-paste starting point. The PR number `9999` and all content
are fictional.

**File:** `changelog/fragments/9999-add-export-timeout-flag.toml`

```toml
category = "cli"
pr = 9999
summary = "added --export-timeout flag to debug for capping trace export duration"
details = "Prevents debug from hanging indefinitely when an RPC export endpoint is unresponsive. Defaults to 30 s; set to 0 to disable. See docs/trace-export-annotations.md."
breaking = false
migration_note = ""
affects = ["cli-flags"]
```

**Validation command:**

```bash
# Validate a single fragment (from the repo root)
bash scripts/validate-fragments.sh changelog/fragments/9999-add-export-timeout-flag.toml

# Validate the full pending set
make changelog-check
```

Expected output for a valid fragment:

```
[OK]  9999-add-export-timeout-flag.toml

All fragments valid.
```

**Why this example passes:**

| Rule | Value in example | Result |
|------|-----------------|--------|
| Required fields present | all five present | pass |
| `category` | `cli` | pass — in allowed set |
| `pr` | `9999` | pass — positive integer, no duplicate |
| `summary` length | 69 chars | pass — under 120 |
| `breaking = true` → `migration_note` | `breaking = false` | not applicable |
| `affects` values | `cli-flags` | pass — recognised surface |

---

## Validation rules

`make changelog-check` (and CI on every PR) enforces:

1. All required fields are present: `category`, `pr`, `summary`, `breaking`, `affects`.
2. `category` is one of the valid values above.
3. `pr` is a positive integer.
4. No two pending fragments share the same `pr` value.
5. `summary` is ≤ 120 characters.
6. `breaking = true` fragments must have a non-empty `migration_note`.
7. Every value in `affects` is a recognised surface name.
8. If `compatibility` is present, it must be one of: `stable`, `beta`, `experimental`, `deprecated`, `removed`.

### CI enforcement

The `.github/workflows/changelog-fragment-check.yml` workflow runs on
`pull_request` events (`opened`, `synchronize`, `reopened`, `labeled`,
`unlabeled`) targeting `main` or `develop` on `ubuntu-latest`. It executes two
checks in order:

1. **Format validation (always runs):** `bash scripts/validate-fragments.sh`
   validates every pending `.toml` file in `changelog/fragments/` (excluding
   `example-cli-flag.toml` and `README*`). A malformed fragment fails the PR
   even if no new fragment was required.
2. **Requirement check:** `bash scripts/check-fragment-required.sh /tmp/changed-files.txt`
   compares `git diff --name-only origin/<base_ref>...HEAD` against the
   tracked-surface and exemption rules below. Adding a new `.toml` file under
   `changelog/fragments/` (other than `example-cli-flag.toml`) satisfies the
   requirement immediately.

**Fragment required** when any changed file touches a user-visible surface:
- `cmd/glassbox/**`, `internal/cmd/**` — CLI commands and flags
- `internal/errors/**` — stable error codes
- `src/**` — TypeScript/JS public API
- `docs/schema/**` — JSON schema files
- `.api-snapshots/**` — API compatibility snapshots
- `internal/apicompat/**` — API compatibility checks
- `integration/**` — integration test contracts
- `internal/audit/**`, `internal/signer/**` — audit/signing protocols
- `internal/bindings/**` — bindings contract
- `internal/session/**` — session format
- `internal/manifest/**`, `internal/sbom/**` — release artifact formats
- `internal/depcompat/**` — dependency compatibility checks
- `vscode-extension/src/**` — VS Code extension API
- **Unclassified paths** — any path that matches neither the tracked list nor
  the exempt list below (for example, `simulator/**` or a new top-level
  directory) defaults to requiring a fragment.

**Fragment not required** (automatically exempt):
- `*_test.go`, `*_fuzz.go`, `testdata/`, `*/testdata/`, `test/`, `tests/` — test-only changes
- `docs/**` (except `docs/schema/`), root-level `*.md`, `changelog/**` — pure documentation and fragments
- `scripts/**`, `.github/**`, `Makefile`, `go.mod`, `go.sum`, `.golangci.yml`, `.pre-commit-config.yaml`, `rust-toolchain.toml`, `.cargo/**`, `Dockerfile`, `docker-compose*.yml`, root-level non-lock `*.toml` — CI, build, and tooling
- `internal/` packages not on a user-visible surface — internal refactors

**Override mechanisms** (when a change is truly internal but touches a tracked
or unclassified path; requires reviewer approval):
- Add the label `no-fragment` to the PR in GitHub (CI sets `CHANGELOG_SKIP=1`
  and re-runs on the `labeled` event)
- Commit a `.changelog-override` file in the repository root containing only
  `no-fragment`

### Replicating the CI check locally

Assumptions: **Bash 4+** (`scripts/validate-fragments.sh` and
`scripts/generate-changelog.sh` use `declare -A`; `scripts/check-fragment-required.sh`
uses `mapfile -t`), `git`, and a local clone with `origin/main` fetched. No
network access or GitHub credentials are required once `origin/main` is fetched.
On macOS (which ships Bash 3.2 at `/bin/bash`), install Bash 4+ (for example,
`brew install bash`) and invoke it via `PATH` or `/opt/homebrew/bin/bash`.

#### Example 1: Preview how CI classifies your branch's changed files

```bash
# Run both CI steps locally against origin/main with per-file classification logs
make changelog-check
BASE_BRANCH=origin/main DEBUG=1 bash scripts/check-fragment-required.sh
```

To test against an explicit list of paths (matching the workflow's file-list
invocation):

```bash
git diff --name-only origin/main...HEAD > /tmp/changed-files.txt
DEBUG=1 bash scripts/check-fragment-required.sh /tmp/changed-files.txt
```

Exit code is `0` if exempt, waived, or a fragment is present; `1` if a fragment
is required and missing.

#### Example 2: Common validation failures and fixes

| Error output from `scripts/validate-fragments.sh` | Cause & fix |
|---|---|
| `[FAIL] <file>: missing required field '<field>'` | Add all five required keys (`category`, `pr`, `summary`, `breaking`, `affects`) as top-level `key = value` lines |
| `[FAIL] <file>: duplicate pr=597 already used in 597-api-compat-checks.toml` | Set `pr` to your unique GitHub PR number (positive integer) |
| `[FAIL] <file>: summary is 134 chars (max 120): ...` | Shorten `summary` to 120 characters or fewer; move extra context to `details` |
| `[FAIL] <file>: breaking=true requires a non-empty migration_note` | Add a concrete `migration_note` (and update `MIGRATION_GUIDE.md` + `docs/compatibility-matrix.md`) |
| `[FAIL] <file>: unknown surface '<name>' in affects` | Use only recognised values: `cli-flags`, `json-output`, `session-format`, `go-api`, `schema`, `exit-codes`, `protocol`, `extension` |

---

## Generating the changelog

Before a release:

```bash
# 1. Validate all fragments
make changelog-check

# 2. Preview what will be generated
make changelog-dry-run

# 3. Generate and prepend to CHANGELOG.md
make changelog-generate VERSION=v1.3.0

# 4. Archive the consumed fragments
git mv changelog/fragments/*.toml changelog/released/v1.3.0/

# 5. Commit CHANGELOG.md and the archived fragments together
git add CHANGELOG.md changelog/
git commit -m "release: prepare v1.3.0 changelog"
```

The generation is deterministic: the same set of fragments always produces the
same output, so the changelog can be reproduced from a clean checkout.

### Expected dry-run output

`make changelog-dry-run` prints the generated release section to stdout and
exits 0. No files are written. A successful run looks like:

```
── dry-run: generated release section ──

## [v1.3.0] — 2026-11-21

### Breaking Changes

- Remove --legacy-output flag ([#900](https://github.com/dotandev/glassbox/pull/900))
  **Migration:** Replace --legacy-output with --json. See MIGRATION_GUIDE.md.

---

> **⚠ Breaking changes in this release.** Review the entries marked
> **Migration:** above and consult [MIGRATION_GUIDE.md](MIGRATION_GUIDE.md).

### CLI

- Add --progress-json flag to debug for structured NDJSON progress events ([#612](https://github.com/dotandev/glassbox/pull/612))

── end dry-run ──

[INFO] 2 fragment(s) consumed (dry-run, no files written)
```

The version shown comes from `git describe --tags --abbrev=0`; override it with
`make changelog-dry-run VERSION=v1.3.0` to preview a specific tag. The section
structure and category order (breaking → security → cli → schema → fix →
performance) are always the same regardless of fragment insertion order.

If no fragments are pending the script prints:

```
[INFO] No fragments found — nothing to generate
```

and exits 0.

### Writing dry-run output to a file

The underlying script accepts `--output FILE` to write the generated section to
a file instead of CHANGELOG.md. This is useful for diffing or archiving a
preview without touching the live changelog:

```bash
bash scripts/generate-changelog.sh --dry-run --version v1.3.0 --output /tmp/preview.md
```

`make changelog-dry-run` does not expose `--output` directly; call the script
directly when you need file output from a dry run.

---

## Breaking changes

When `breaking = true`:

1. The fragment is placed in the **Breaking Changes** section of the changelog,
   ahead of all other categories.
2. A highlighted warning block is appended to the release section pointing to
   `MIGRATION_GUIDE.md`.
3. `migration_note` is printed inline below the summary.

Every breaking change also requires:

- An entry in `docs/compatibility-matrix.md` (update the stability level to
  `deprecated` or `removed` as appropriate).
- An entry in `MIGRATION_GUIDE.md` with before/after examples. Breaking changes
  go in the **Deprecated surfaces** section at the top of that file; each entry
  must include the flag or env var name, the replacement, the deprecated-since
  version, and the removal target version.
- Regenerated API snapshot files (the CI snapshot check will fail until they
  are updated).

---

## Released fragments

Once fragments are consumed into a release they are moved to
`changelog/released/<version>/` and are no longer processed by the generation
script. This keeps the pending set small and makes it easy to audit what went
into each release.

---

## Related documentation

- [changelog/fragments/README.md](../changelog/fragments/README.md) — filename conventions and quick examples inside the fragments directory
- [Local CI Replication](./local-ci-replication.md) — replicating all CI workflow families locally
- [Compatibility Matrix](./compatibility-matrix.md) — surface names and stability levels referenced by `affects` and `compatibility`
- [Navigation Map](./navigation-map.md) — full documentation index
