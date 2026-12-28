# Heavy local tests and deferred verification

Run the project's documented commands directly in its workspace. No global
scheduler or home-directory installation is required.

## What counts as heavy

Full e2e / integration suites, anything that launches a browser, `b4push`, production builds
followed by a full test run, `cargo build/test --workspace`. Unit tests, type-check, lint, and
single-file test runs are NOT heavy — run them freely and never queue them.

## Run one heavy step at a time within the workflow

- Workers hand heavy steps to the manager for sequential verification on the merged base.
- Keep repository worker and memory limits, browser isolation, port locks, and host restrictions.
  Never delete files under `$HOME/.agent-guard`.
  Use a runner that terminates the whole process group on cancellation or timeout.
  Keep the 30-minute cap per heavy step and any stricter project limit.
- Preserve output and exit status. A nonzero exit (including 75), timeout, or interruption
  is a failed run. Investigate the logs before retrying.
- Fix assertion, type, lint, missing module and snapshot errors even if resources were low.
  Only retry once when there is evidence of an environmental failure such as an OOM kill.
  A timeout alone does not prove resource exhaustion. Record both attempts.

## Deferred verification

When a heavy step cannot produce a trustworthy local result, do not block the workflow and do not
call it green. Defer it:

1. **Deferrable only if all hold:** (a) documented environmental failure that stayed red on the solo rerun, or the step cannot run on this platform at all (a macOS-only step on WSL/Linux, and the
   reverse); (b) the failure output shows no broken expectation; (c) something else WILL
   run that exact step — a CI job that mirrors it, or the other machine.
2. **Record it.** Raise an issue labelled `deferred-verification` (create the label if missing)
   with: the exact command, exit status and diagnostics, the tail of the output, machine/OS, and which CI job
   or machine owes the result. In local / no-issue mode, write the same to the run's cclogs dir.
3. **Continue**, and list the deferred step in the final report as *deferred*, never as passed.
4. **Settle it.** CI green on that step → close the issue. CI red → it was a real failure all
   along; fix it under that issue. Steps owed to another machine stay open until run there.

If (c) fails — no CI job covers the step and no other machine will — it is not deferrable. Report
it as **unverified** and stop short of merging.

Never weaken tests, change worker counts or extend timeouts to fit one machine.
