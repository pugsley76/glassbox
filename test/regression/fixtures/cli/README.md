# CLI Fixtures

Input files and expected-output snapshots for CLI-level regression tests that
drive the binary through `integration.runErst()`.

## File naming

Follow the repository-wide convention defined in
[`test/regression/FIXTURES.md`](../../FIXTURES.md):

```
cli_<command>_<scenario>_<issue-or-pr-slug>_env.json      # environment variable overrides
cli_<command>_<scenario>_<issue-or-pr-slug>_input.txt     # stdin / flag value input
cli_<command>_<scenario>_<issue-or-pr-slug>_expected.txt  # expected stdout/stderr fragment
```

**Companion files** (env + expected for the same scenario) must have
**distinct stems** after all extensions are stripped.  The index script strips
every extension, so `foo_issue1.env.json` and `foo_issue1.expected.txt` both
become `foo_issue1` and collide.  Append a role suffix (`_env`, `_expected`,
`_input`) before the extension to keep stems unique:

```
cli_format_yaml_rejected_issue230_env.json      ← stem: cli_format_yaml_rejected_issue230_env
cli_format_yaml_rejected_issue230_expected.txt  ← stem: cli_format_yaml_rejected_issue230_expected
```

Companion files for the same scenario (input plus expected output, or env
overrides plus expected output) need **distinct stems**: the fixture ID is
the filename with every extension removed, and two files that reduce to the
same ID in this layer fail the index check. Suffix the stems, for example
`cli_format_yaml_rejected_issue230_env.json` and
`cli_format_yaml_rejected_issue230_expected.txt`.

Examples:
- `cli_format_yaml_rejected_issue230_env.json`
- `cli_format_yaml_rejected_issue230_expected.txt`
- `cli_debug_invalid_hash_error_message_issue99_expected.txt`

## Rules

- Expected output files contain plain-text fragments that must appear in the
  actual command output (substring match, not exact).
- Do not hard-code version numbers or timestamps in expected output; use
  `<VERSION>` and `<TIMESTAMP>` as placeholders and strip them before matching.
- `_env.json` files are flat `{"KEY": "VALUE"}` objects.  Never include real
  tokens or credentials.
- Every fixture filename must contain `issue<N>` or `pr<N>` (digits only,
  no separator) to pass `scripts/index_regression_fixtures.sh --check-only`.
