# Session Locking and Concurrent-Writer Handling

Closes #813.

Two Glassbox processes saving the same session simultaneously can produce lost
annotations or corrupt metadata. This document describes the two-layer
concurrency policy that prevents silent overwrites.

---

## Overview

Glassbox protects session saves with:

1. **Advisory lock file** — a per-session `.lock` file in
   `~/.Glassbox/locks/<session-id>.lock` serialises concurrent writers.
2. **Optimistic revision check** — every session row carries a monotonically
   increasing `revision` counter. A writer that reads revision *N* and then
   saves is rejected if the on-disk revision is no longer *N*, which means
   another process saved in the meantime.

Read-only operations (`session list`, `session resume`) never acquire the
advisory lock and are never blocked.

---

## Advisory lock lifecycle

| Event | Action |
|-------|--------|
| Writer begins a save | `AcquireLock(sessionID)` — writes `~/.Glassbox/locks/<id>.lock` with `{pid, session_id, acquired_at}` |
| Write completes (success or error) | `LockHandle.Release()` — removes the lock file |
| Process crashes before release | Lock file remains on disk |
| Next writer finds the lock file | Checks whether the PID in the file is still alive |
| PID is alive | Returns `ErrLockHeld` — do not steal the lock |
| PID is dead **and** file is ≥ 5 minutes old | Removes the stale lock and proceeds |

Lock files are written atomically (`writeFileAtomic`) so a crash during lock
acquisition never leaves a truncated file.

### Stale-lock cleanup

`session doctor` calls `CleanStaleLocks()` which scans the locks directory and
removes any file whose owning PID is dead and whose age exceeds
`StaleLockAge` (5 minutes). The same cleanup runs automatically the next time
a writer tries to acquire the lock for a stale session.

---

## Optimistic revision check

Every `Data` record contains a `Revision int64` field (persisted in the
`sessions` table as a `NOT NULL DEFAULT 0` column for backwards compatibility).

| Scenario | Behaviour |
|----------|-----------|
| `data.Revision == 0` | No check — "new session or force" semantics |
| `data.Revision > 0` and disk revision equals `data.Revision` | Write proceeds; revision is incremented to `data.Revision + 1` |
| `data.Revision > 0` and disk revision **differs** | `Save` returns `*ConflictError` wrapping `ErrSessionConflict` |

### ConflictError

```go
type ConflictError struct {
    SessionID        string
    ExpectedRevision int64
    ActualRevision   int64
}
```

`errors.Is(err, session.ErrSessionConflict)` returns `true`.

The CLI surfaces this as:

```
Error: SESSION_WRITE_CONFLICT: session "abc123" write conflict: expected revision 2 but disk has revision 3
Hint:  Run 'glassbox session resume abc123' to reload the latest version and re-apply
       your changes, or re-run with --force to overwrite it.
```

Exit code: **1** (`ExitUserError`) — the user can recover without reinstalling.

---

## Force save

```bash
glassbox session save --force
```

`--force` calls `Store.SaveForce` which resets `data.Revision` to 0 before
calling `Save`, bypassing the optimistic check while still holding the
advisory lock.

Use `--force` only when you have inspected the conflict and consciously want
to overwrite the newer version.

---

## Stable error codes

| Code | Meaning | Exit |
|------|---------|------|
| `SESSION_WRITE_CONFLICT` | Concurrent writer saved a newer revision | 1 |
| `SESSION_LOCK_HELD` | Advisory lock held by a live process | 1 |

Both codes are registered in `internal/errors/glassbox_error_code.go` and map
to `ExitUserError` in `internal/cmd/exitcode.go`.

---

## Network filesystems (NFS, SMB, CIFS)

Advisory file locks are **not reliably enforced** by the kernel on network
filesystems. In such environments:

- The lock-file mechanism may not prevent concurrent access.
- The **optimistic revision check** at the SQLite layer is still effective,
  because SQLite WAL mode serialises concurrent writers at the database level.
- If two processes write to the same SQLite file over NFS simultaneously,
  SQLite may return a `SQLITE_BUSY` or `SQLITE_LOCKED` error; Glassbox will
  surface this as a generic "failed to save session" message rather than
  `SESSION_WRITE_CONFLICT`.

**Recommendation:** for shared team workflows, use a single Glassbox instance
per database file, or place the database on a local filesystem and synchronise
sessions via `glassbox session share` / `glassbox session import`.

---

## Troubleshooting lock symptoms

Closes #1172.

### Symptom: `SESSION_LOCK_HELD` error on save

```
Error: SESSION_LOCK_HELD: session "abc123" is locked by another process
Hint:  Another Glassbox instance is saving this session. Wait a moment and retry.
       If the other process has crashed, the lock clears automatically after 5 minutes.
```

**Safe first step — inspect without touching the lock:**

```bash
glassbox session lock:status <session-id>
```

Sample output when the holder is still alive:

```
Session "abc123": locked
  PID              : 18432
  Hostname         : worker-01
  Acquired at      : 2026-06-15T14:02:30Z
  Glassbox version : 1.4.0
  Status           : LIVE (process 18432 is running)
```

Sample output when the holder has crashed:

```
Session "abc123": locked
  PID              : 18432
  Hostname         : worker-01
  Acquired at      : 2026-06-15T14:02:30Z
  Glassbox version : 1.4.0
  Status           : STALE (process 18432 is no longer running)

Hint: run 'glassbox session recover' to remove the stale lock.
```

> **Warning:** do not manually delete a lock file in `~/.Glassbox/locks/` while
> the holder PID shown by `lock:status` is still alive. Doing so will break the
> advisory-lock protocol and can allow two writers to modify the session
> simultaneously, risking data loss or silent corruption. Only proceed to
> recovery steps when `lock:status` confirms `STALE`.

---

### Decision flow for a `SESSION_LOCK_HELD` error

```
SESSION_LOCK_HELD received
        │
        ▼
glassbox session lock:status <id>
        │
        ├─ LIVE  ──► Wait for the other process to finish, then retry.
        │             If it is stuck, stop that process normally first.
        │
        └─ STALE ──► glassbox session recover
                      (removes stale lock and restores the session)
```

---

### Symptom: `SESSION_WRITE_CONFLICT` error

```
Error: SESSION_WRITE_CONFLICT: session "abc123" write conflict: expected revision 2 but disk has revision 3
Hint:  Run 'glassbox session resume abc123' to reload the latest version and re-apply
       your changes, or re-run with --force to overwrite it.
```

Another process wrote a newer revision between your last load and this save.

| Option | Command | Effect |
|--------|---------|--------|
| Reload and re-apply | `glassbox session resume <id>` | Read-only load of newest version |
| Force-overwrite | `glassbox session save --force` | Discards the concurrent revision — destructive |

Prefer `session resume` unless you have inspected the conflict and are certain
the concurrent revision can be discarded.

---

### Symptom: stale lock found by `session doctor`

```
Removed 1 stale advisory lock file(s) from ~/.Glassbox/locks/
```

`session doctor` automatically removes locks whose owning PID is dead and whose
age exceeds 5 minutes (`StaleLockAge`). No manual action is required.

See [session recovery guidance](session-recovery-decision.md) for a full
symptom-to-command reference.

---

## Worked examples

### Example: recovering from a stale lock

Assumptions: a local `glassbox` binary on `PATH`, a Linux or macOS shell, and
no network access required. Replace `<session-id>` with the session reported by
the `SESSION_LOCK_HELD` error.

1. Confirm the lock is stale before touching anything:

```bash
glassbox session lock:status <session-id>
```

Expected output (the holder PID is no longer running):

```
Session "abc123": locked
  PID              : 18432
  Hostname         : worker-01
  Acquired at      : 2026-06-15T14:02:30Z
  Glassbox version : 1.4.0
  Status           : STALE (process 18432 is no longer running)

Hint: run 'glassbox session recover' to remove the stale lock.
```

2. Remove the stale lock and restore the session:

```bash
glassbox session recover <session-id>
```

Expected output:

```
Removed stale lock for session "abc123"
Session "abc123" recovered
```

If `lock:status` reports `LIVE`, do not run `session recover`; wait for the
holder to finish and retry the save instead.

### Example: resolving a concurrent-writer conflict

Assumptions: two Glassbox processes loaded revision 2 of the same session; the
second process saved first, so the on-disk revision is now 3.

The lagging writer's save fails with:

```
Error: SESSION_WRITE_CONFLICT: session "abc123" write conflict: expected revision 2 but disk has revision 3
Hint:  Run 'glassbox session resume abc123' to reload the latest version and re-apply
       your changes, or re-run with --force to overwrite it.
```

Choose one recovery path:

```bash
# Preferred: reload the newest revision (read-only) and re-apply your changes
glassbox session resume abc123

# Destructive: discard the concurrent revision and overwrite it
glassbox session save --force
```

`session resume` never acquires the advisory lock; `session save --force`
still holds the lock and bypasses only the optimistic revision check.

---

## Related guides

- [Session doctor examples](session-doctor-examples.md) — `session doctor`
  output and stale-lock cleanup checks.
- [Session portability](session-portability.md) — moving sessions between
  machines and databases, including network-filesystem caveats.
- [Session recovery guidance](session-recovery-decision.md) — full
  symptom-to-command reference.

---

## Implementation reference

| Symbol | File | Description |
|--------|------|-------------|
| `AcquireLock` | `internal/session/lock.go` | Acquire advisory lock |
| `LockHandle.Release` | `internal/session/lock.go` | Release advisory lock |
| `CleanStaleLocks` | `internal/session/lock.go` | Remove dead-process locks |
| `ErrSessionConflict` | `internal/session/lock.go` | Conflict sentinel |
| `ConflictError` | `internal/session/lock.go` | Structured conflict error |
| `ErrLockHeld` | `internal/session/lock.go` | Lock-held sentinel |
| `LockHeldError` | `internal/session/lock.go` | Structured lock-held error |
| `Store.Save` | `internal/session/store.go` | Acquire lock + revision check + save |
| `Store.SaveForce` | `internal/session/store.go` | Force-overwrite (bypass revision check) |
| `Data.Revision` | `internal/session/store.go` | Monotonic revision counter |
| `ErstSessionConflict` | `internal/errors/glassbox_error_code.go` | Stable error code |
| `ErstSessionLockHeld` | `internal/errors/glassbox_error_code.go` | Stable error code |
