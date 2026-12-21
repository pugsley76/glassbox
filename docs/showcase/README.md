# Glassbox Trace Showcase

This is an interactive, web-based showcase for "glassbox" traces. It allows users to visualize transaction execution traces with a sleek, modern interface.

## Features

- **Trace Visualization**: Step-through contract execution with host state and memory views.
- **Premium Design**: Dark mode aesthetic with glassmorphism and smooth animations.
- **Interactive**: Try it out with sample hashes or any input to see the tracer in action.

## Prerequisites

- **Node.js**: A version compatible with Next.js 16 and React 19 (Node.js 20.9 or newer is recommended).
- **npm**: Installed alongside Node.js.

## Getting Started

All commands below are run from the `docs/showcase` directory.

1. Install dependencies:
   ```bash
   npm install
   ```
   Expected output: npm resolves and installs the packages listed in `package.json` and exits with status `0`. If a lockfile is present, `npm ci` may be used instead for a reproducible install.

2. Run the development server:
   ```bash
   npm run dev
   ```
   Expected output: Next.js starts and prints a local URL such as `http://localhost:3000`. The default port is `3000`.

3. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Build and Lint

- Build the production bundle:
  ```bash
  npm run build
  ```
  Expected output: Next.js compiles the application and reports a successful build, exiting with status `0`.

- Run the linter:
  ```bash
  npm run lint
  ```
  Expected output: the configured linter runs over the project and exits with status `0` when there are no findings.

## Sample Hash

Use this hash to see a full execution trace:
`sample-tx-hash-12345`

## Troubleshooting

- **Running the dev server before installing dependencies**: If you run `npm run dev` before `npm install`, the command fails because the required packages (including Next.js) are not present. Install dependencies first, then re-run `npm run dev`.

  Successful path:
  ```bash
  npm install
  npm run dev
  ```
  The dev server starts and prints a local URL.

  Failure path:
  ```bash
  npm run dev
  ```
  The command exits with a non-zero status and an error indicating that the `next` binary or required modules could not be found. Run `npm install` and try again.

## Scope and Implementation Notes

The showcase (`docs/showcase/src/app/page.tsx`) is a standalone Next.js 16 /
React 19 demo that renders an embedded `SAMPLE_TRACE` payload with a simulated
client-side fetch (`setTimeout`). It does **not** connect to a live Stellar RPC
endpoint or the local Glassbox daemon.

- `sample-tx-hash-12345` is a demo sentinel that displays the full 5-step
  `SAMPLE_TRACE` (any other non-empty input renders the first 3 steps with the
  entered string as `transaction_hash`).
- Real Stellar transaction hashes are 64-character hexadecimal strings, and
  Soroban contract IDs are `C`-prefixed 56-character Strkey identifiers. Do not
  present simulated outputs as live network responses.

## Contribution Checklist

Use this checklist before opening a pull request that updates `docs/showcase/`:

- [ ] **No invented features or fields**: Every trace field, status, and error
  code shown in sample data matches an implemented surface in
  `vscode-extension/src/glassboxClient.ts`, `docs/json-output-automation.md`,
  or `internal/trace/export_versioned.go`. Clearly label simulated/mock behavior.
- [ ] **Reproducible dependencies**: Install with `npm ci` when
  `package-lock.json` is unchanged (Node.js `>= 20.9.0`, matching Next.js 16
  requirements). Avoid upgrading unrelated packages in a showcase-only PR.
- [ ] **Clean build and lint**: `npm run build` exits `0` from
  `docs/showcase/`. Note that `docs/showcase/package.json` currently declares
  `"lint": "next lint"` with `"next": "16.2.7"`, and Next.js 16 removed the
  `next lint` CLI command (official Next.js 16 migration uses ESLint CLI
  directly). Until `package.json` is migrated, do not assume `npm run lint`
  succeeds under Next.js 16.
- [ ] **Explicit assumptions**: Document OS, Node.js version, network access
  (needed only for `npm ci` / `npm install`), credentials (none required), and
  expected exit codes or output for any new command example.
- [ ] **No sensitive or generated files**: Confirm no secrets, Stellar secret
  keys (`S...`), tokens, machine-specific absolute paths, `node_modules/`, or
  `.next/` build outputs are committed.
- [ ] **Valid links and repo conventions**: Keep relative links valid and verify
  from the repository root with `bash scripts/validate-docs.sh --links` (on
  environments with GNU `grep -P` and `realpath -m`).

### Quick verification command

Assumptions: POSIX shell; Node.js `>= 20.9.0` and `npm` installed; network
access required only if `node_modules/` is not already populated; no Stellar
credentials or running daemon required.

```bash
cd docs/showcase
npm ci && npm run build
```

Expected result: both commands exit with status `0` and Next.js compiles the
production bundle cleanly. (Verify linting separately once `"lint"` in
`docs/showcase/package.json` is migrated away from the removed `next lint`
command.)

## Related Documentation

- [JSON Output for Automation](../json-output-automation.md) — trace and envelope schemas
- [Editor Integration](../editor-integration.md) — VS Code extension and deep-link navigation
- [Navigation Map](../navigation-map.md) — full documentation index
- [Troubleshooting Index](../troubleshooting-index.md) — common CLI and environment issues
- [README](../../README.md) — repository overview and setup
