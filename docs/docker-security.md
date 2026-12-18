# Docker Security and Hardened Runtime Profile

This document describes the security model applied to the Glassbox Docker image
and compose configuration, and explains how to run and test the hardened profile.

## Security properties

### Non-root execution

The final image creates a system user and group named `glassbox` with fixed
UID/GID **10001**. The `USER` directive in the Dockerfile switches to this user
before the `ENTRYPOINT`, so the glassbox process never runs as root inside the
container.

Using a fixed UID/GID means bind-mounted volume permissions are predictable:

```bash
# On the host, create directories with matching ownership
mkdir -p ./cache ./sessions
chown 10001:10001 ./cache ./sessions
```

The `docker-compose.yml` file reinforces this with `user: "10001:10001"` on
every service so the setting cannot be accidentally overridden by an image
rebuild that forgets to set `USER`.

### Read-only filesystem

The root filesystem is mounted read-only. Only three writable paths exist at
runtime:

| Path | Type | Purpose |
|------|------|---------|
| `/app/cache` | Named volume | RPC response cache (persists across restarts) |
| `/app/sessions` | Named volume | Debug session state (persists across restarts) |
| `/tmp` | tmpfs | In-flight scratch space (lost on container stop) |

This prevents an attacker who achieves code execution from modifying binaries,
configuration, or libraries inside the container.

To enable the read-only filesystem in a plain `docker run` invocation:

```bash
docker run --rm \
  --read-only \
  --tmpfs /tmp:size=64m,mode=1777 \
  -v glassbox-cache:/app/cache \
  -v glassbox-sessions:/app/sessions \
  -v "$(pwd)/glassbox.example.toml:/app/glassbox.toml:ro" \
  glassbox:local --help
```

### Capability dropping

All Linux capabilities are dropped with `cap_drop: [ALL]`. Glassbox is a
debugging CLI — it requires no kernel capabilities to operate. Dropping them
removes the ability to bind privileged ports, load kernel modules, or bypass
DAC permissions even if the container is compromised.

### No privilege escalation

`no-new-privileges:true` (via `security_opt`) prevents the glassbox process or
any child it spawns from gaining additional privileges through `setuid` binaries
or `sudo`. This also prevents `seccomp` and `AppArmor` profiles from being
bypassed via `execve` of a privileged binary.

## Health checks

### Default health check

The image includes a `HEALTHCHECK` that runs `/app/glassbox --version`:

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD ["/app/glassbox", "--version"]
```

This confirms:
- The binary exists and is executable.
- All shared libraries and dynamic loader paths are intact (none — the binary
  is statically linked, so this is always true for the default image).
- The container has not been corrupted by a failed partial write.

The container transitions to **unhealthy** if the check fails three consecutive
times. Docker and compose use this signal to restart the container (when
`restart: on-failure` or `restart: unless-stopped` is configured).

### Testing the unhealthy path

The `glassbox-degraded` service in `docker-compose.yml` overrides the
entrypoint with a command that always exits non-zero, causing the health check
to fail immediately. Use it in CI to verify that your orchestration layer
(compose, Kubernetes, ECS) correctly detects and handles unhealthy containers:

```bash
# Start only the degraded service
docker compose --profile test up glassbox-degraded

# In another terminal, poll until unhealthy
until [ "$(docker inspect --format='{{.State.Health.Status}}' glassbox-degraded)" = "unhealthy" ]; do
  sleep 2
done
echo "Container correctly reported unhealthy"
docker compose --profile test down
```

### Custom health check for daemon / metrics mode

When glassbox is used with a metrics endpoint (e.g. `--telemetry` with an
OTLP exporter), override the health check in your compose override file:

```yaml
# docker-compose.override.yml
services:
  glassbox:
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:2112/healthz"]
      interval: 15s
      timeout: 5s
      start_period: 30s
      retries: 3
```

## Compose profiles

| Profile | Purpose |
|---------|---------|
| *(default)* | Runs `glassbox --help` and exits. Safe for testing the image. |
| `debug` | Interactive TTY session for real debug runs. Passes `GLASSBOX_RPC_URL` and `GLASSBOX_NETWORK` from the host environment. |
| `test` | Starts `glassbox-degraded` (always unhealthy) for CI health-check testing. |
| `tracing` | Adds a Jaeger all-in-one container for distributed trace collection. |

```bash
# Default (safe, exits immediately)
docker compose up

# Interactive debug session
docker compose --profile debug run --rm glassbox-debug debug <tx-hash>

# Test unhealthy detection
docker compose --profile test up glassbox-degraded

# With Jaeger tracing
docker compose --profile tracing up
```

## Secret injection

Glassbox reads credentials exclusively from environment variables; it does not
consume Docker-native `secrets:` mounts. The two runtime credentials are:

| Secret | Environment variable | Used by |
|--------|---------------------|---------|
| RPC authentication token | `GLASSBOX_RPC_TOKEN` | All RPC-backed commands (`debug`, `explain`, `dry-run`, `shell`, `compare`, `profile`, `debug bundle create`) |
| Release manifest signing key | `GLASSBOX_MANIFEST_SIGNING_KEY` | CI release pipeline only — **never** pass this to a runtime container |

### Passing the RPC token to a container

Inject the token at runtime so it never touches the image layer or the
repository. The recommended pattern uses `docker compose run --env`:

```bash
# Read the token without echoing it, then pass it to the container.
read -rs GLASSBOX_RPC_TOKEN
export GLASSBOX_RPC_TOKEN

docker compose --profile debug run --rm \
  -e GLASSBOX_RPC_TOKEN \
  glassbox-debug debug --network testnet <tx-hash>
```

In CI, map the token from the platform secret store:

```yaml
# GitHub Actions example
- name: Run debug
  env:
    GLASSBOX_RPC_TOKEN: ${{ secrets.GLASSBOX_RPC_TOKEN }}
  run: |
    docker compose --profile debug run --rm \
      -e GLASSBOX_RPC_TOKEN \
      glassbox-debug debug --network testnet $TX_HASH
```

The `glassbox-debug` service in `docker-compose.yml` already declares
`GLASSBOX_RPC_TOKEN` as a pass-through variable (empty default), so the token
is forwarded when it is set in the calling environment without any further
compose file edits.

Confirm the token was picked up without printing it:

```bash
docker compose --profile debug run --rm \
  -e GLASSBOX_RPC_TOKEN \
  glassbox-debug config show --json | python3 -m json.tool | grep rpc_token
# Expected: "value": "[redacted]"
```

For the full token resolution order and additional safe-handling techniques,
see [RPC Bearer Token Examples](./rpc-token-examples.md).

### What is never baked into the image

- No `ENV` directive in the Dockerfile sets any credential.
- The `GLASSBOX_MANIFEST_SIGNING_KEY` variable is consumed only inside the CI
  `generate-release-manifest` tool and is never forwarded to a container.
- The `glassbox.example.toml` file (bind-mounted read-only as
  `/app/glassbox.toml`) contains no credentials. Any real `rpc_token` or
  `rpc_url` with embedded credentials belongs in an untracked local config
  file, not in `glassbox.example.toml`.

## Running the full hardened stack

```bash
# 1. Build the hardened image
docker compose build

# 2. Verify the image runs as non-root
docker compose run --rm glassbox id
# Expected: uid=10001(glassbox) gid=10001(glassbox)

# 3. Verify read-only filesystem (write attempt must fail)
docker compose run --rm glassbox sh -c "touch /app/test 2>&1 || echo 'read-only filesystem confirmed'"

# 4. Verify writable paths work
docker compose run --rm glassbox sh -c "echo ok > /tmp/probe && echo '/tmp is writable'"

# 5. Run a debug session
GLASSBOX_RPC_URL=https://soroban-testnet.stellar.org \
  docker compose --profile debug run --rm glassbox-debug \
  debug --network testnet <tx-hash>
```

## Verifying the image is not running as root in production

```bash
# Check the running process UID
docker exec <container-name> id

# Check effective capabilities (should be empty)
docker exec <container-name> cat /proc/1/status | grep Cap
# CapInh: 0000000000000000
# CapPrm: 0000000000000000
# CapEff: 0000000000000000

# Attempt a privileged operation (must fail)
docker exec <container-name> chown root /app/glassbox 2>&1
# chown: /app/glassbox: Read-only file system
```

## Image verification workflow

Every release image is built from the same source commit recorded in
`manifest.json`. To verify the image matches the release:

1. Pull the image digest from the release notes or OCI registry.
2. Check the `org.opencontainers.image.revision` label matches the
   `commit` field in `manifest.json`.
3. Optionally rebuild from source and compare layer digests.

```bash
# Inspect OCI labels
docker inspect glassbox:local \
  --format '{{json .Config.Labels}}' | python3 -m json.tool
```

## Troubleshooting

### Mount failures

**Symptom**: `docker compose run` exits immediately with a permission error on `/app/cache` or `/app/sessions`, or the volume appears empty on every restart.

Cause: the named volume was created before the ownership fix landed, so the directory inside the volume is owned by `root` instead of `glassbox` (UID 10001).

```bash
# Confirm the ownership inside the volume
docker run --rm -v glassbox-cache:/app/cache alpine stat -c "%u:%g %n" /app/cache
# Should print: 10001:10001 /app/cache
# If it prints 0:0 the volume needs to be re-created.
```

To fix, remove and re-create the affected volumes. This discards cached data — session data in `/app/sessions` should be backed up first if it contains in-progress debug bundles.

```bash
docker compose down -v        # removes named volumes
docker compose up --build     # recreates volumes with correct ownership
```

For bind mounts, set ownership on the host before starting the container:

```bash
mkdir -p ./cache ./sessions
chown 10001:10001 ./cache ./sessions
```

---

**Symptom**: `--read-only` flag causes the process to crash with `read-only file system` on a path that is not `/app/cache`, `/app/sessions`, or `/tmp`.

Glassbox writes only to those three paths at runtime. If another path is being written to, it is a bug — open an issue with the full path from the error. As a temporary workaround, add a tmpfs for the offending path:

```yaml
# docker-compose.override.yml
services:
  glassbox:
    tmpfs:
      - /path/that/crashed:size=16m,mode=1777
```

---

### Secret injection failures

**Symptom**: `config show --json` shows `"rpc_token": ""` even though `GLASSBOX_RPC_TOKEN` is set in the shell.

The variable must be explicitly forwarded to the container. `docker compose run` does not inherit all host environment variables by default.

```bash
# Wrong — variable is in the shell but not forwarded
docker compose --profile debug run --rm glassbox-debug debug <tx-hash>

# Correct — forward with -e
docker compose --profile debug run --rm \
  -e GLASSBOX_RPC_TOKEN \
  glassbox-debug debug <tx-hash>
```

Confirm without printing the value:

```bash
docker compose --profile debug run --rm \
  -e GLASSBOX_RPC_TOKEN \
  glassbox-debug config show --json | python3 -c \
  "import sys,json; d=json.load(sys.stdin); print('set' if d.get('rpc_token') else 'MISSING')"
```

---

**Symptom**: Container works locally but `GLASSBOX_RPC_TOKEN` is empty in CI.

Check that the CI secret is mapped to the step's environment. For GitHub Actions the secret must be explicitly declared under `env:`:

```yaml
- name: Run debug
  env:
    GLASSBOX_RPC_TOKEN: ${{ secrets.GLASSBOX_RPC_TOKEN }}
  run: |
    docker compose --profile debug run --rm \
      -e GLASSBOX_RPC_TOKEN \
      glassbox-debug debug --network testnet $TX_HASH
```

Secrets not declared under `env:` are not visible to child processes, including Docker.

---

### Architecture mismatches

**Symptom**: `exec format error` when the container starts on an `arm64` host.

The image must be built for the target architecture. The multi-stage Dockerfile cross-compiles both Go and Rust binaries when `TARGETARCH` is passed to `docker buildx build`:

```bash
# Build for arm64 on an amd64 host
docker buildx build \
  --platform linux/arm64 \
  --load \
  -t glassbox:local-arm64 .
```

Verify the architecture before deploying:

```bash
docker inspect glassbox:local-arm64 \
  --format '{{.Architecture}}'
# Expected: arm64
```

**Assumption**: `docker buildx` with the `docker-container` driver is available. Install Docker Buildx 0.9+ if `buildx` is not recognised.

---

**Symptom**: `illegal instruction` or silent crash on startup.

This usually means an `amd64` image is running on `arm64` without QEMU emulation available, or the binary was compiled with CPU flags the host does not support. Rebuild with the explicit `--platform` flag above. If the host is `amd64`, confirm no `GOARCH=arm64` override leaked into the build environment:

```bash
docker inspect glassbox:local --format '{{.Architecture}}'
# Should match the host: amd64
```

---

### Host/container UID mismatch

**Symptom**: Bind-mounted files and directories are owned by an unexpected UID on the host (e.g. `10001` instead of your own user), or the container cannot read a file you created on the host.

The container runs as UID **10001**. When a named volume or bind mount is first created by the container, the host sees those files owned by UID 10001. When a file is created on the host by your own user (e.g. UID 1000) and bind-mounted into the container, the container sees it as owned by a different UID and may lack read or write access.

**Diagnosis**

```bash
# What UID does the container process run as?
docker compose run --rm glassbox id
# uid=10001(glassbox) gid=10001(glassbox)

# What UID owns a bind-mounted file on the host?
ls -ln ./sessions
# If the owner column is not 10001, there is a mismatch.
```

**Resolution — bind mounts**

Set ownership on the host to UID/GID 10001 before starting the container:

```bash
chown -R 10001:10001 ./cache ./sessions
```

If you need to edit those files from your own user account, use `sudo` on the host or change ownership back when the container is not running. Do not change the UID inside the container — it must stay at 10001 for read-only filesystem operation and predictable volume permissions.

**Resolution — named volumes**

Named volumes are managed by Docker and created with root ownership by default. The `Dockerfile` pre-creates `/app/cache` and `/app/sessions` with `chown glassbox:glassbox` before the `VOLUME` declaration, so a fresh volume inherits that ownership automatically. If a volume was created before this fix (older image), re-create it:

```bash
docker compose down -v
docker compose up --build
```

**Resolution — Docker Desktop on macOS/Windows**

Docker Desktop uses a Linux VM, so UIDs on the host filesystem and inside the container are independent. Bind mounts go through a translation layer that remaps ownership. If you see permission errors with bind mounts on Docker Desktop, prefer named volumes (`-v glassbox-cache:/app/cache`) over bind mounts; the ownership inside the volume is set by the container and is not affected by the host UID.

**Identifying the failing path**

When the container exits with a permission error, check the logs for the full path:

```bash
docker compose logs glassbox 2>&1 | grep -i "permission denied"
```

Then compare the UID in `ls -ln <that-path>` on the host against 10001. Any mismatch is the cause.

---

## Security checklist

- [ ] Image runs as UID 10001 (non-root)
- [ ] `--read-only` flag is set (or `read_only: true` in compose)
- [ ] `/tmp` is a tmpfs mount, not a bind mount to the host
- [ ] `/app/cache` and `/app/sessions` are named volumes or explicit bind mounts
- [ ] `cap_drop: [ALL]` is set
- [ ] `no-new-privileges:true` is set
- [ ] Health check is configured and transitions to unhealthy on failure
- [ ] No secrets are baked into the image (inject via `-e`/`--env` at `docker compose run` time, or via CI secret stores)
- [ ] `GLASSBOX_MANIFEST_SIGNING_KEY` is never passed to a runtime container (CI pipeline only)
