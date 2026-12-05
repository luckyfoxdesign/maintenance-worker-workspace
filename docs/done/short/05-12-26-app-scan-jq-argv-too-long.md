---
type: done_short
status: done
project: app
created: 2026-12-05
area:
  - scan
  - routine
related_code:
  - app/bin/mw
  - app/test/mw.bats
source:
  kind: observation
related_docs:
  - docs/runbook-prod.md
---

# `mw scan` passes PR lists through argv: jq "Argument list too long", scan still exits 0

**Commits:**
- app `9206ee1` — "fix: feed scan PR lists and CI payloads to jq through stdin"

## What Changed

- `handle_issue`, `ci_check`, the `SC_STATES` append, `pr_packages` and the Issue
  attempts read/write now feed API payloads to jq through stdin
  (`printf ... | jq -s` / `jq -Rs`) instead of `--argjson`/`--arg`; jq programs unchanged.
- Every jq assignment in `handle_issue` and the `SC_STATES` append now fails closed;
  `scan_repo` prints `mw: cannot handle issues of <repo>` and `mw scan` exits non-zero.
- Two bats regression tests: >128 KiB PR lists and check-run output, and a jq
  failure inside `handle_issue`.

## Verification Evidence

- Before the fix both new tests failed: `/usr/bin/jq: Argument list too long` with
  `cannot read CI`; and a jq error ignored, the Issue closed as "no longer relevant".
- `bash app/scripts/verify.sh` exit 0: ShellCheck, 253 Bats tests (new `ok 68`,
  `ok 69`), routine-config, Renovate validators and 17 Node tests.
- One review pass: `NO_BLOCKING_FINDINGS`. Diff: `app/bin/mw`, `app/test/mw.bats`
  only; staged-path check passed; pre-deploy diff review found no secrets/debug.
- Deployed: `origin/main` of `app/` at `87353bf`. Both affected routines then ran on
  worker `87353bf` with `mw scan` exit 0 and no argv error (fixed code fails closed,
  so exit 0 means no jq failure); one built a non-empty queue. Session references
  are kept privately.

---
[Full plan](../long/05-12-26-app-scan-jq-argv-too-long.md)
