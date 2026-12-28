---
name: dev-b4push
description: "Set up before-push validation (b4push): scripts/run-b4push.sh, package.json entry, project b4push skill, optional CI. Use for 'create/set up b4push', 'before push checks', or 'add CI'."
user-invocable: true
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
---

# dev-b4push

Deliverables: `scripts/run-b4push.sh`, a `b4push` package.json script, `.claude/skills/b4push/SKILL.md`, and (optional) `.github/workflows/ci.yml`.

## 1. Pick the steps

Read `package.json` (and `pnpm-workspace.yaml`, any `doc/` / `docs/` / `website/` sub-package, playwright/cypress config, `generate-*` scripts). Use the project's package manager. Include only what exists:

| Step | Typical command | Include when |
| --- | --- | --- |
| Workspace tests | `pnpm --filter "@scope/*" test` | workspace packages have tests |
| App unit tests | `pnpm --filter app-name test:unit` | app has unit tests |
| Code quality | `pnpm check` / `pnpm lint && pnpm format` | always |
| TypeScript | `pnpm typecheck` | TypeScript project |
| Build | `pnpm build` | build script exists |
| Doc quality / build | `cd doc && pnpm check` / `pnpm build` | doc site exists |
| E2E | start production server + playwright | e2e tests exist |

If the full run exceeds ~5 min (e2e), go dual-track: a quick script plus a full one.

## 2. `scripts/run-b4push.sh`

The script must **run every step even after a failure** (collect into `failures`, report at the end, exit 1 if any) and isolate each step in its own process. Cancellation stops the run.

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."
exec python3 - <<'PYTHON'
import ctypes
import os
from pathlib import Path
import signal
import subprocess
import sys
import time

if sys.platform != "linux" or not Path("/proc/self/stat").is_file():
    sys.exit("Unverified: this example requires Linux with procfs and child subreapers")

# Linux: adopt orphaned descendants even if they started a separate session.
def adopt():
    if ctypes.CDLL(None, use_errno=True).prctl(36, 1, 0, 0, 0) != 0:  # PR_SET_CHILD_SUBREAPER
        raise OSError(ctypes.get_errno(), "Cannot supervise descendants")


def cleanup():
    # Each generation becomes our direct children as its parents exit.
    # A live, unreaped child cannot have its PID reused. No group-wide signals.
    start = time.monotonic()
    notified = set()
    while True:
        try:
            pid, _ = os.waitpid(-1, os.WNOHANG)
        except ChildProcessError:
            return
        if pid:
            notified.discard(pid)
            continue
        elapsed = time.monotonic() - start
        if elapsed > 8:
            raise RuntimeError("Could not stop all owned processes")
        for path in Path("/proc").iterdir():
            if not path.name.isdecimal():
                continue
            pid = int(path.name)
            try:
                if os.waitpid(pid, os.WNOHANG) != (0, 0):
                    notified.discard(pid)
                elif elapsed >= 2:
                    os.kill(pid, signal.SIGKILL)
                elif pid not in notified:
                    os.kill(pid, signal.SIGTERM)
                    notified.add(pid)
            except (ChildProcessError, ProcessLookupError):
                continue
        time.sleep(0.05)


def ancestry():
    # pnpm can leave an intermediate shell alive. Observe the entire launch chain.
    pid = os.getppid()
    chain = []
    while pid > 1:
        try:
            fields = Path(f"/proc/{pid}/stat").read_bytes().rsplit(b") ", 1)[1].split()
        except FileNotFoundError:
            return None
        if fields[0] == b"Z":
            return None
        chain.append((pid, fields[19]))
        pid = int(fields[1])
    return chain


cancelled = 0
def cancel(sig, frame):
    global cancelled
    cancelled = cancelled or 128 + sig


signals = (signal.SIGTERM, signal.SIGINT, signal.SIGHUP)
for sig in signals:
    signal.signal(sig, cancel)
adopt()
launch = ancestry()
owner = os.getpid()


def finish(status):
    # A cancellation received during poll, exit or cleanup wins over success.
    for sig in signals:
        signal.signal(sig, signal.SIG_DFL)
    if os.getpid() == owner and (launch is None or ancestry() != launch):
        sys.exit(143)
    sys.exit(cancelled or status)


def supervise(command):
    adopt()
    child = subprocess.Popen(command, stdin=subprocess.DEVNULL, start_new_session=True)
    deadline = time.monotonic() + 1800
    try:
        while child.poll() is None:
            if cancelled or os.getppid() != owner:
                return cancelled or 143
            if time.monotonic() >= deadline:
                print("Heavy step timed out", file=sys.stderr)
                return 124
            time.sleep(0.05)
        if child.returncode < 0:
            cancel(-child.returncode, None)
            return cancelled
        return child.returncode
    finally:
        cleanup()


def step(command):
    # The outer runner can reap the whole tree if the inner supervisor dies.
    # Send the command's unsigned exit byte separately. The supervisor's own
    # wait status is reserved for cancellation or a supervision failure.
    read_fd, write_fd = os.pipe()
    pid = os.fork()
    if not pid:
        os.close(read_fd)
        code = supervise(command)
        os.write(write_fd, bytes([code]))
        os.close(write_fd)
        finish(0)
    os.close(write_fd)
    try:
        while True:
            done, status = os.waitpid(pid, os.WNOHANG)
            if cancelled or launch is None or ancestry() != launch:
                cancel(signal.SIGTERM, None)
                return cancelled
            if done:
                supervisor = os.waitstatus_to_exitcode(status)
                if supervisor:
                    sys.exit(128 - supervisor if supervisor < 0 else supervisor)
                result = os.read(read_fd, 1)
                if not result:
                    sys.exit("Missing step result")
                return result[0]
            time.sleep(0.05)
    finally:
        os.close(read_fd)
        cleanup()


failures = []
for name, command in [
    ("Code quality", ["pnpm", "check"]),
    # Add all other required checks here.
    ("E2E", ["pnpm", "test:e2e"]),
]:
    if cancelled or launch is None or ancestry() != launch:
        finish(cancelled or 143)
    print("▶", name, flush=True)
    code = step(command)
    if cancelled:
        finish(cancelled)
    if code:
        print(f"{name} exited {code}", file=sys.stderr)
        failures.append(f"{name} exited {code}")
if failures:
    print(f"{len(failures)} check(s) failed", *failures)
finish(int(bool(failures)))
PYTHON
```

Use the project's own process-tree supervisor if it already enforces cancellation and a deadline of 30 minutes or less per heavy step. The Linux cloud example above uses Python 3.9+, procfs and child subreapers. On other platforms use a project-native supervisor with equivalent process-tree cleanup, including detached workers. If unavailable, record the check as unverified and arrange verification on a supported runner. Run heavy steps sequentially. Preserve stricter limits, worker counts and browser isolation. Keep lint and unit tests separate.

`chmod +x scripts/run-b4push.sh`, then add `"b4push": "./scripts/run-b4push.sh"` to package.json scripts.

## 3. Project skill `.claude/skills/b4push/SKILL.md`

Uppercase `SKILL.md` is required — lowercase `skill.md` causes git dual-tracking / clone collisions on case-insensitive filesystems.

```markdown
---
name: b4push
description: >-
  Run comprehensive pre-push validation covering [steps]. Use when: (1) Completing a PR
  or feature implementation, (2) Before pushing significant changes, (3) After large refactors,
  (4) User says 'b4push', 'before push', 'check everything', or 'ready to push'.
user-invocable: true
allowed-tools:
  - Bash
---

# Before Push Check

Run `pnpm b4push` from the project root (`scripts/run-b4push.sh`):

1. [step list]

Takes ~[duration]. All steps must pass.

## On failure

Identify the failed step, auto-fix what you can (`pnpm check:fix`, `pnpm lint:fix`, same under `doc/`), re-run `pnpm b4push`, report the final status.

Record the failed command, status and output. Never weaken tests. Report platform-bound or confirmed environmental failures as deferred only when the exact check will run in CI or on a suitable host and is tracked in a deferred-verification issue. Otherwise report it as unverified and stop before merging.
```

## 4. CI workflow (optional, GitHub, no CI yet)

`.github/workflows/ci.yml` mirrors the b4push steps one-to-one, each as its own `run` step so failures are identifiable.

```yaml
name: CI
on:
  pull_request:
    types: [opened, synchronize, reopened]
    branches: [main]
  push:
    branches: [main]
concurrency:
  group: ci-${{ github.head_ref || github.ref }}
  cancel-in-progress: true
jobs:
  checks:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
        with:
          version: 10
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: pnpm install --frozen-lockfile
      # one step per b4push step
```

No `cache:` on setup-node — a fresh install from the npm CDN beats cache restore (see `/gh-actions-wisdom` rule 5).

## 5. Verify

Run `pnpm b4push` and fix whatever it surfaces.

## Reference setups

- **message (zudomessages)**: 4 steps (workspace tests, app tests, doc checks, doc build), ~1-2 min
- **mdx-formatter**: 6 steps (quality, build, test, doc data, doc quality, doc build), ~40s
- **zmod**: 9 steps including e2e against a production server, ~3-4 min
- **zpanels**: dual-track (quick ~3-5 min, full with e2e ~10-15 min)
