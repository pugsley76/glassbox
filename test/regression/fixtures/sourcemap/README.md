# Source-Map Fixtures

Minimal WASM stubs, alias JSON files, and build manifests for source-mapping
regression tests.

## File naming

```
sourcemap_<scenario-slug>_<issue-or-pr-slug>.<ext>
```

Extensions:
- `.wasm`          — minimal WASM binary (may be 8-byte magic+version stub)
- `.alias.json`    — `{"prefix": "/path/to/local"}` alias map
- `.manifest.json` — `glassbox-build-manifest.json` stub

Examples:
- `sourcemap_missing_contract_source_issue117.manifest.json`
- `sourcemap_path_traversal_rejected_issue200.alias.json`
- `sourcemap_generated_path_classified_issue501.wasm`

## Minimal WASM stub

For tests that only need to verify path handling without parsing DWARF:

```
\x00asm\x01\x00\x00\x00
```

That 8-byte sequence is the minimal valid WASM magic + version.  Use it when
the test does not need real WASM content.

## Build manifest stub

```json
{
  "source_root": "/workspace/my-contract",
  "repository_revision": "aabbccddaabbccddaabbccddaabbccddaabbccdd",
  "compiler_version": "rustc 1.77.2 (25ef9e3d8 2024-04-09)",
  "artifact_hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
}
```

## Rules

- WASM stubs must start with the 4-byte magic `\x00asm` or they will be
  rejected with a "not a valid WASM binary" error, which may not be the
  failure class under test.
- Alias targets that do not exist on disk produce a warning (not an error);
  include a `_comment` explaining this is intentional when it matters.
- Build manifests must not contain `..` path traversal in `source_root`.

---

## Platform paths and normalization

DWARF debug symbols embed the absolute path from the build machine. Those
paths are almost always platform-specific (`/home/ci/...` on Linux,
`C:\Users\ci\...` on Windows) and will not exist on the reviewer's machine.
The normalization rules below govern how `glassbox` handles them, and what a
fixture must contain to exercise each case.

### Separator normalization

`AliasResolver.Resolve` converts all backslashes to forward slashes before
comparing an embedded DWARF path against alias keys.  This means:

- A DWARF path of `C:\Users\ci\my-contract\src\lib.rs` is treated as
  `C:/Users/ci/my-contract/src/lib.rs` during resolution.
- Alias keys in `.alias.json` files should use forward slashes on all
  platforms:
  ```json
  { "C:/Users/ci/my-contract/src": "/home/dev/my-contract/src" }
  ```
- Matching is **case-sensitive** after normalization.

### Prefix matching rules

An alias key matches a DWARF path when:

| Condition | Matches? |
|-----------|----------|
| Alias equals the full path | Yes |
| Path starts with `<alias>/` (trailing slash) | Yes |
| Path starts with `<alias>` but no trailing slash (e.g. alias `/foo`, path `/foobar/...`) | **No** |

The `/` guard prevents `/ci/build/my_crate/src` from matching
`/ci/build/my_crate/srcx/lib.rs`.  Write fixtures that exercise the boundary:

```json
{
  "_comment": "Reproduces issue #NNN: alias without trailing-slash guard matches a longer prefix incorrectly.",
  "_failure_class": "sourcemap-alias-prefix-overmatch",
  "_issue": "NNN",
  "/ci/build/my_crate/src": "/home/dev/my_crate/src"
}
```

### `source_root` and path traversal

`source_root` in a build manifest is validated before any filesystem access:

| Violation | Error |
|-----------|-------|
| Contains `..` | `build manifest: 'source_root' contains path traversal sequences (..)` |
| Contains null bytes | `build manifest: 'source_root' contains null bytes` |
| Empty value | `build manifest: missing required field 'source_root'` |

A fixture that exercises path traversal rejection must contain the offending
value directly:

```json
{
  "_comment": "Reproduces issue #NNN: manifest with '..' in source_root is not rejected early.",
  "_failure_class": "path-traversal-not-rejected",
  "_issue": "NNN",
  "source_root": "/workspace/../../etc/passwd",
  "repository_revision": "aabbccddaabbccddaabbccddaabbccddaabbccdd",
  "artifact_hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
}
```

### Null bytes in paths

Any path containing a null byte is rejected before filesystem access:

| Input | Error |
|-------|-------|
| `--contract-source /path\x00bad` | `--contract-source: path contains null bytes` |
| `--source-alias /path\x00bad.json` | `--source-alias: path contains null bytes` |

Fixtures that exercise this must encode the null byte in the JSON string as
`\u0000`.  Example filename:
`sourcemap_null_byte_in_contract_source_issue<N>.alias.json`.

### Cross-platform fixture checklist

Before committing a sourcemap fixture:

1. Verify the file uses LF line endings (`./scripts/validate-docs.sh --fixtures`).
2. For `.alias.json` files, confirm all keys use forward slashes.
3. For `.manifest.json` files, confirm `source_root` does not contain `..` or
   `\x00` unless the fixture is intentionally testing rejection of that input
   (add `_failure_class` and `_comment` when it is).
4. For `.wasm` files, confirm the first 4 bytes are `\x00asm`; use
   `xxd -l 4 <file>` to verify on Linux/macOS.
5. Run `./scripts/index_regression_fixtures.sh --check-only` and confirm no
   new `[WARN]` or `[FAIL]` lines appear beyond the pre-existing 45.

### Companion `.md` files for binary fixtures

Binary `.wasm` fixtures are opaque in code review.  Every `.wasm` fixture must
have a companion `<stem>.md` file that explains:

- What contract behaviour the WASM encodes (or what behaviour it intentionally
  omits).
- Why a minimal 8-byte stub is or is not sufficient for the test.
- The `_size_justification` rationale when the stub is larger than 8 bytes.

Example for a stub that only exercises magic-byte validation:

```markdown
## sourcemap_null_magic_rejected_issue<N>.wasm

**Failure class:** `wasm-magic-bytes-rejected`

This file contains 8 bytes: `\xFF\xFF\xFF\xFF\x01\x00\x00\x00` (invalid magic).
It is intentionally not a valid WASM binary — the first 4 bytes are not `\x00asm`.

The test verifies that `FallbackMapper.Resolve` returns an explicit
`MappingQualityUnknown` result with a descriptive warning instead of silently
falling through all stages.

No DWARF sections or custom sections are present. A real contract binary is
not required to reach this code path.
```
