---
type: done_short
status: done
project: app
created: 2026-12-08
area:
  - security
  - routine
related_code:
  - app/bin/mw
  - app/test/mw.bats
source:
  kind: observation
---

# Allow failed publication to release an unsafe-target claim

**Commits:**
- app `276627b` — "fix: allow failed security handoff for unsafe source targets"

## What Changed

- `mw publish --failed` checks the security target directory only after the
  explicit-failure branch, so an unsafe source target no longer leaves the Issue stuck in
  `llm-in-progress`: it goes to `needs-human` with the draft branch.
- Normal summary publication of an unsafe target stays blocked; registry, Issue key,
  claim and checkout checks still run before any handoff.
- Two bats regressions: unsafe-target handoff and forged key without writes.

## Verification Evidence

- `bash app/scripts/verify.sh` → `OK: all configured gates passed` (2026-12-08).
- Both regressions pass; they failed before the fix (2026-11-30).
- The real stuck claim reached `needs-human` with no PR and no config read (2026-11-30).
- Review: one pass, `NO_BLOCKING_FINDINGS`.

---
[Full plan](../long/30-11-26-app-publish-failed-unsafe-target.md)
