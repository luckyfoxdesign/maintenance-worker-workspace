---
type: done_short
status: done
project: app
created: 2026-12-09
area:
  - onboarding
  - routine
related_code:
  - app/bin/mw
  - app/test/mw.bats
  - app/test/routine-config.bats
  - app/ROUTINE.md
related_docs:
  - docs/runbook-prod.md
source:
  kind: discussion
---

# `mw connect`: подключение проекта одной повторяемой командой

**Commits:**
- app `3a05cd4` — "feat: add mw connect for one repeatable project connection"
- workspace `951f647` — "docs: describe mw connect as the main way to connect a project"

## What Changed

- `mw connect <owner/repo>... --name --day [--context-repo] [--network] [--base-image]... [--dry-run]`:
  `add` (preflight, labels, onboarding PR, registry), `projects/<name>/routine.json` from the
  `FROM` lines (stage names, `scratch`, digest-pinned skipped; `$` → `--base-image`), then
  `routine-config` and `mw doctor <name>`. Re-run skips the registered project and keeps an
  existing `routine.json`; every check runs before the first write.
- The write part of `mw add` moved to `register_project`; `add` output unchanged.
- Runbook «Connecting A Project» and `ROUTINE.md`: `mw connect` is the main path.

## Verification Evidence

- `bash app/scripts/verify.sh`: OK, 311 bats, 0 `not ok`, 11 new `connect` cases.
- `bash scripts/verify.sh`: OK.
- Real dry-runs: zero writes; no connectable repo exists today, `FROM` detection matched real
  Dockerfiles; owner accepted this evidence. Details private.
- Review: `NO_BLOCKING_FINDINGS`; `medium` → `09-12-26-app-04o-connect-repo-order`.

---
[Full plan](../long/08-12-26-app-04l-mw-connect.md)
