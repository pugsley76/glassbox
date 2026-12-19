# Validation Baseline

This document helps reviewers distinguish **baseline drift** from **meaningful test weakness** when evaluating changes to tests, fixtures, or validation scripts. Use this as a checklist when reviewing pull requests that modify validation behavior.

> **Purpose**: The tests described here validate that the documentation, configuration, and fixture sets are internally consistent. They do not verify production behavior. A test that "passes but shouldn't" indicates baseline drift; a test that "fails but shouldn't" indicates test weakness (missing coverage or incorrect assumptions).

---

## How to interpret failures

### Baseline drift

A test shows **baseline drift** when:

- The fixture set has changed (new files added, stub values updated)
- The expected behavior of a validation script has changed
- Documentation references removed or renamed fixtures

**What to do**:

1. Verify the fixture change is intentional and documented
2. Check that all affected tests have been updated
3. Update golden files or snapshots with `go test -update` (see [Printer Golden Tests](./printer-golden-tests.md))
4. Record the change in the PR description

### Test weakness

A test shows **test weakness** when:

- The test doesn't cover the failure class it's supposed to catch
- The test passes with incorrect stub values
- The test asserts only `error != nil` instead of the specific failure class
- The test doesn't run in CI or is skipped locally

**What to do**:

1. Add or strengthen assertions to verify the expected failure class
2. Use canonical stub values from `internal/testhelpers` (see [Regression Test Guide](./regression-test-guide.md))
3. Name the failure class in a `// Failure class:` comment
4. Ensure the test runs in the `go-regression` CI job

---

## Pre-existing constraint: Go not installed in this environment

The machine's PATH lists `C:\Program Files\Go\bin` but the directory does not
exist on disk — Go is not installed. All `go test` commands below are therefore
documented as **expected commands** with their expected outcomes; they cannot
be run from this shell environment.

This constraint is pre-existing and not introduced by this change set.
To verify on a machine with Go installed:

```sh
# From the repository root
go version  # expected: go1.26.x or later (see README.md — Prerequisites)
```

---

## Area 1 — Provider isolation (`internal/signer`)

### Command

```sh
go test ./internal/signer/... -v -run .
```

### Expected outcome

All existing tests pass. No new test files were added for this area; the fix
was documentation only (ADR-006, README.md).

### Validation checklist

- [ ] Tests run to completion without timing out
- [ ] No network calls are made (KMS/PKCS#11 tests use stubs)
- [ ] No real credentials appear in test output

### Pre-existing failures

None known. The signer tests do not require a real PKCS#11 token or AWS
credentials; the KMS and PKCS#11 tests are stubbed/mocked.

---

## Area 2 — Data classification and audit retention (`internal/audit`)

### Command

```sh
go test ./internal/audit/... -v -run .
```

### Expected new tests to pass

| Test | File | Failure class | What it verifies |
|------|------|---------------|-----------------|
| `TestRetention_MultiConstraintAdditive` | `rotation_test.go` | `multi-constraint-additive` | MaxAge + MaxSizeBytes are additive; a segment removed by either constraint is in the Remove list |
| `TestRetention_ZeroConfigKeepsAll` | `rotation_test.go` | `zero-config-keeps-all` | Zero `RetentionConfig` removes nothing |
| `TestRetention_ActiveSegmentNotEligible` | `rotation_test.go` | `active-segment-not-eligible` | `current.jsonl` never appears in Keep or Remove |

### Validation checklist

- [ ] Tests assert on the specific failure class, not just `error != nil`
- [ ] Test names follow `TestRetention_<FailureClass>` pattern
- [ ] No test calls real filesystem or network endpoints

### Pre-existing failures

None known. All three new tests use only the existing internal `planRetention`
function and `OpenWriter`/`PlanRetention` APIs; no new production code was
added.

---

## Area 3 — Offline guarantees (`internal/offline`)

### Command

```sh
go test ./internal/offline/... -v -run .
```

### Expected new tests to pass

| Test | File | Failure class | What it verifies |
|------|------|---------------|-----------------|
| `TestAirGapped_ValidateChecksBothLoadSites` | `offline_test.go` | `air-gapped-validation` | `LoadEnvelopeFile` rejects tampered XDR at both stage-2 and stage-3 load sites |
| `TestAirGapped_SubmitDoesNotVerifySignatures` | `offline_test.go` | `submit-no-verify` | `SubmitSignedEnvelope` input validation hits the URL check, not a signature check — confirming it does not call `VerifySignatures` |

### Validation checklist

- [ ] Tests run without network access (no `http.Client` calls)
- [ ] Tampered XDR is rejected in both load stages
- [ ] Empty URL triggers early validation, not signature verification

### Pre-existing failures

None known. The new tests do not make real network calls; `SubmitSignedEnvelope`
is exercised with an empty URL which triggers early input validation.

---

## Area 4 — Narrow terminal help (`internal/terminal`, `internal/clioutput`)

### Commands

```sh
go test ./internal/terminal/... -v -run .
go test ./internal/clioutput/... -v -run .
```

### Expected new tests to pass — `internal/terminal`

| Test | File | Failure class | What it verifies |
|------|------|---------------|-----------------|
| `TestANSIRenderer_NOColorOverridesFORCECOLOR` | `ansi_test.go` | `no-color-overrides-force-color` | `IsTTY()` returns false and `Colorize` returns plain text when both `NO_COLOR` and `FORCE_COLOR` are set |
| `TestANSIRenderer_Symbol_CrossDivergence/TTY_mode_returns_[FAIL]` | `ansi_test.go` | `symbol-cross-tty` | `Symbol("cross")` returns `"[FAIL]"` in TTY mode |
| `TestANSIRenderer_Symbol_CrossDivergence/non-TTY_mode_returns_[X]` | `ansi_test.go` | `symbol-cross-nontty` | `Symbol("cross")` returns `"[X]"` in non-TTY mode |
| `TestANSIRenderer_Symbol_ConsistentForNonCross/*` | `ansi_test.go` | `symbol-consistent-non-cross` | check / warn / arrow_r / arrow_l / pin return the same string in both TTY and non-TTY modes |

### Expected new tests to pass — `internal/clioutput`

| Test | File | Failure class | What it verifies |
|------|------|---------------|-----------------|
| `TestWantsJSON_CaseInsensitive` | `output_test.go` | `wants-json-case-insensitive` | `"JSON"`, `"Json"`, `"jSoN"` all return true; `"TEXT"` returns false |
| `TestWantsJSON_WhitespaceTrimmed` | `output_test.go` | `wants-json-whitespace` | `"  json  "`, `"  JSON  "` all return true |
| `TestWantsJSON_FlagTakesPrecedence` | `output_test.go` | `wants-json-flag-precedence` | `jsonFlag=true` returns true regardless of format string |

### Validation checklist

- [ ] All tests exercise only pure functions with no external state
- [ ] ANSI symbol tests verify both TTY and non-TTY paths
- [ ] JSON parsing tests cover case insensitivity and whitespace trimming

### Pre-existing failures

None known. All new tests exercise only pure functions (`WantsJSON`,
`ANSIRenderer`) with no external dependencies.

---

## Documentation-only changes (no test command)

The following files were updated with documentation fixes only. No automated
validator exists for markdown correctness beyond link checking; the content was
verified by cross-referencing each claim against the source files listed in the
Implementation tables.

| File | Key corrections | Validation command |
|------|----------------|-------------------|
| `docs/adr/006-provider-isolation.md` | Signer interface: 3→4 methods (added `KeyOrigin`); mock provider path via registry documented; concrete shell examples added | `bash scripts/validate-docs.sh --links` |
| `docs/adr/004-data-classification.md` | Boundary E: SegmentManifest structure, chain-hash, RetentionConfig, and retention example added; Implementation table updated | `bash scripts/validate-docs.sh --links` |
| `docs/adr/007-offline-guarantees.md` | §3: EnvelopeFile structure corrected (XDR not canonical JSON, checksum of XDR not payload); submission stage no-reverify note added; RPC failover table updated to match config file | `bash scripts/validate-docs.sh --links` |
| `docs/adr/README.md` | Broken links to non-existent ADR-001 and ADR-002 removed; Related Documentation section corrected | `bash scripts/validate-docs.sh --links` |
| `docs/no-color.md` | Removed false `GLASSBOX_NO_COLOR` env-var claim; corrected 5-step precedence order to match `checkTTY()`; added `TERM=dumb` to table; documented `NO_COLOR` overrides `FORCE_COLOR`; added Symbol cross divergence section | `bash scripts/validate-docs.sh --determinism` |
| `docs/json-output.md` | Added error envelope section with JSON example, field table, stable error codes, and jq automation example | `bash scripts/validate-docs.sh --links` |

### Run documentation validation

```sh
# Run all checks
make validate-docs

# Individual checks
make validate-docs-determinism  # byte-identical across builds
make validate-docs-links        # no broken internal links
make validate-docs-flags        # all --flags match CLI snapshots
```

See [docs-validation.md](./docs-validation.md) for the full procedure.

---

## Markdown link check (manual)

```sh
# Check for broken internal links in docs/adr/
grep -r '\[.*\](.*\.md)' docs/adr/ | grep -v 'http' | awk -F'(' '{print $2}' | tr -d ')' \
  | while read f; do
      dir=$(dirname "$f")
      [ -f "docs/adr/$f" ] || echo "BROKEN: $f"
    done
```

Expected: no output (no broken links). The previously broken `001-snapshot-caching-strategy.md`
and `002-hsm-integration.md` references have been removed from `docs/adr/README.md`.

---

## Related documentation

| Document | Purpose |
|----------|---------|
| [docs/regression-test-guide.md](./regression-test-guide.md) | How to add regression tests when fixing bugs |
| [docs/printer-golden-tests.md](./printer-golden-tests.md) | Golden tests for trace printer consistency |
| [test/regression/FIXTURES.md](../../test/regression/FIXTURES.md) | Fixture naming and structure rules |
| [docs/docs-validation.md](./docs-validation.md) | Documentation validation suite (determinism, links, flags) |

---

## Changelog guidance

This change touches only documentation and test fixtures. No runtime behavior
changes, CLI flag modifications, or exit code updates are included.

If a future change adds new test files, updates fixture schemas, or modifies
validation scripts, follow the changelog fragment procedure in
[docs/changelog-fragments.md](./changelog-fragments.md).
