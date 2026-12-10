---
type: done_short
status: done
project: app
created: 2026-12-10
area:
  - routine
  - onboarding
related_code:
  - app/bin/mw
  - app/test/mw.bats
  - app/projects
related_docs:
  - docs/runbook-prod.md
  - app/ROUTINE.md
source:
  kind: observation
---

# `mw doctor` ловит отставание `base_images` от строк `FROM`

**Commits:**
- app `9bfabc7` — "feat: check base_images against FROM lines in mw doctor"
- workspace `54991c0` — "docs: describe the mw doctor base-images check"

## What Changed

- `mw doctor` gets a read-only `base-images` check after `files`: every `FROM` image on the
  default branches (same detection as `connect`) must be in `base_images`; missing → `fail`
  with the regenerate-and-upload `next:` step, unreadable → `fail`, `FROM` with a variable →
  `skip`, invalid folder → `skip`. Extra `base_images` are fine.
- The lagging project's `routine.json` got the new test image tag; `setup.sh` regenerated.
- `ROUTINE.md` and runbook describe the check and the manual claude.ai upload.

## Verification Evidence

- `bash app/scripts/verify.sh`: OK, 315 bats, 0 `not ok`, 4 new doctor cases.
- `bash scripts/verify.sh`: OK.
- Live `mw doctor`: rc 0, `ok base-images` for both projects; old data gave `fail base-images`.
- Review: `NO_BLOCKING_FINDINGS`.

---
[Full plan](../long/08-12-26-app-04n-routine-base-images-drift.md)
