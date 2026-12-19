# Audit verification policy levels

`glassbox audit:verify-dir` verifies that an audit log **directory** is
tamper-evident as a whole, not just that each file is internally valid.

## The problem

Per-file signature verification answers "is this file valid on its own?". An
adversary with write access to the audit log directory does not need to forge
anything: they can delete an entry, reorder two, or splice an unsigned file
between two legitimate ones. Every remaining file still verifies individually.
Only the **sequence** reveals the tampering, via the hash chain that links each
segment to its predecessor.

Directory verification is structural: it checks manifests, SHA-256 digests,
sequence numbers and `previous_segment_hash` links. It performs **no
cryptographic signature verification** — that stays with
[`audit:verify`](./audit-verify-command.md), one file at a time.

## Policy levels

A chain irregularity is not always equally serious, so the response is a policy
decision:

| Level | Chain irregularities | Signature failure |
| ----- | -------------------- | ----------------- |
| `strict` (default) | fatal | fatal |
| `warn` | reported, exit 0 | fatal |
| `permissive` | reported, exit 0 | fatal |

Signature verification is fatal at every level because a bad signature means a
file is not authentic, which is a different and more serious problem than a file
being out of place.

The levels are implemented by `PolicyEnforcer` in
`internal/audit/policy_level.go`. **Today they are a library surface**, not a
CLI switch: `glassbox audit:verify-dir` always applies strict behaviour — any
structural issue or policy violation exits non-zero with the stable error code
`AUDIT_DIR_POLICY_VIOLATION` (exit code `3`, see
[Stable Error Codes](./stable-error-codes.md) and
[Exit Codes](./exit-codes.md)). To get `warn` or `permissive` exit semantics,
call the library as shown in [Library](#library) below.

The default is `strict` because failing loudly is the safe behaviour for an
audit tool, and because an unrecognised level must not silently downgrade an
audit to advisory-only: `ParsePolicyLevel` rejects unknown values, and
`NewPolicyEnforcer` falls back to `strict` for an invalid `PolicyLevel`.

## Usage

Flags on `glassbox audit:verify-dir` (there is no `--policy` flag; the level is
selected through the Go API or recorded in a policy file):

| Flag | Description |
| ---- | ----------- |
| `--dir` | Path to the audit log directory. **Required.** |
| `--json` | Emit the `DirPolicyResult` as machine-readable JSON, including per-segment detail. |
| `--fail-fast` | Stop after the first structural or policy violation; results are marked `truncated`. |
| `--policy-config <file>` | Load a full `DirPolicy` JSON file; CLI flags override individual fields. |
| `--expected-schema-version <ver>` | Pin the manifest `schema_version` for all segments. |
| `--max-retention-days <n>` | Flag segments older than `n` days (0 disables the check). |
| `--expected-signers <csv>` | Note when signer identity cannot be verified from manifest metadata alone. |
| `--require-chain` | Record `require_hash_chain` in the active `DirPolicy`. |

```bash
# Verify a directory; any irregularity exits non-zero (strict behaviour)
glassbox audit:verify-dir --dir ~/.glassbox/audit

# Pin a schema version and a retention window in one pass
glassbox audit:verify-dir --dir ./audit-logs \
  --expected-schema-version 1 \
  --max-retention-days 90

# Machine-readable result with per-segment detail
glassbox audit:verify-dir --dir ./audit-logs --json
```

Assumptions for every example above: a POSIX shell (`~` expansion), the
`glassbox` binary on `PATH` (build it with `make build` from the repository
root), a local directory of rotated audit segments, and no network access or
credentials — the command reads only the directory given with `--dir`.

A policy file loaded with `--policy-config` accepts the `DirPolicy` JSON fields,
including `"level"`. The level is echoed in the JSON output inside the `policy`
object, but it does not change the command's exit status today; the exit
decision remains strict.

### `--require-chain`

The hash chain is **always** verified: a missing sequence number or a
`previous_segment_hash` that does not match the predecessor is a structural
issue that fails verification. `--require-chain` records
`require_hash_chain: true` in the active `DirPolicy` (and in `--json` output),
but it does not currently change the outcome — every chain irregularity is
already fatal for `result.valid`.

## Mixed-bundle behavior

A directory that mixes kinds of segments is verified by the same rules; the
table lists what each mix produces:

| Mix in the directory | Outcome |
| ------------------- | ------- |
| Closed segments plus the active `current.jsonl` | Valid. Active-segment presence is reported as `active_present` and is informational only. |
| Segment bodies with differing `schema_version` | A pinned `--expected-schema-version` turns any divergence into a policy violation; an unknown version (pinned or not) is a structural issue. |
| Segment body without its manifest | Structural issue ("possible interrupted rotation"); `chain_valid` becomes `false`. |
| Manifest without its segment body | Structural issue ("references missing segment"). |
| Two segments with identical body hashes | Policy violation ("identical to previously seen segment"). |
| Logs signed by different keys | Not detectable here. Directory verification reads manifests only; signer identity cannot be resolved from manifest metadata. Use per-file [`audit:verify`](./audit-verify-command.md#verifying-a-directory-of-logs), pinning the matching key per file, including across a [key rotation](./audit-signing.md#key-rotation). |

Traversal is deterministic regardless of filesystem ordering: segments are
sorted by sequence number ascending, ties broken by filename, so a mixed bundle
always yields the same result for the same directory contents.

## Issue kinds

`PolicyEnforcer` classifies each irregularity so the levels can be applied to
kinds rather than to a single pass/fail boolean:

| Kind | Meaning | Produced today |
| ---- | ------- | -------------- |
| `sequence_gap` | a segment is missing from the ordered sequence | as an `aggregate_issues` message ("missing segment in chain") |
| `broken_chain_link` | `previous_segment_hash` does not match the previous segment | as a `ChainIssue` kind and as an `aggregate_issues` message |
| `missing_manifest` | a segment file is present but its manifest is absent or unparseable | as an `aggregate_issues` message ("missing its immutable manifest") |
| `unsigned_file` | a file in the directory has no manifest | reserved kind; the missing-manifest message covers this case |
| `structural` | a segment body is missing, empty or corrupt | as a `ChainIssue` kind and as `aggregate_issues` messages |
| `policy_violation` | a configured `DirPolicy` constraint was violated | as a `ChainIssue` kind and as `aggregate_issues` messages |
| `signature_failure` | cryptographic signature verification failed | reserved kind; directory verification performs no signature checks |

A `signature_failure` kind is fatal at every policy level for library callers
that feed one into `Enforce`. `audit:verify-dir` never produces it; per-file
signature results come from `audit:verify`.

## Library

```go
policy := &audit.DirPolicy{Level: audit.PolicyWarn}
result, err := audit.VerifyDirectoryWithPolicy(dir, policy)
if err != nil {
    return err
}

enforcer := audit.NewPolicyEnforcer(audit.PolicyWarn)
outcome := enforcer.EnforceResult(result)
for _, issue := range outcome.Issues {
    fmt.Printf("%s: %s\n", issue.Kind, issue.Detail)
}
if outcome.Fatal {
    os.Exit(1)
}
```

`VerifyDirectoryWithPolicy` runs the structural and policy checks and returns a
`DirPolicyResult`; `EnforceResult` adapts that result into the ordered issue
list the policy level is applied to, so no existing verification code changes
behaviour. `PolicyOutcome.Level` echoes the level that produced the decision, so
a report records how it was reached. Parse levels from configuration strings
with `audit.ParsePolicyLevel`, which accepts `strict`, `warn` and `permissive`
(case-insensitive) and rejects anything else.

## See Also

- [`glassbox audit:verify`](./audit-verify-command.md) — per-file signature and trust-policy verification
- [Audit signing](./audit-signing.md) — producing signed logs and rotating keys
- [Audit bundle contents](./audit-bundle-contents.md) — debug, session and diagnostics artifacts
- [Stable error codes](./stable-error-codes.md) — `AUDIT_DIR_POLICY_VIOLATION` row
- [Exit codes](./exit-codes.md) — exit-code registry
- [Navigation map](./navigation-map.md) — sign-and-verify journey index
