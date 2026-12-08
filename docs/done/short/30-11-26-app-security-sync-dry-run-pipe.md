---
type: done_short
status: done
project: app
created: 2026-12-08
area:
  - security
  - acceptance
related_code:
  - app/scripts/security-sync.sh
  - app/test/security.bats
source:
  kind: observation
---

# Security sync dry-run exits on an existing Issue update

**Commits:**
- app `eeec8ba` — "fix: avoid broken pipe in security sync dry-run previews"

## What Changed

- `security-sync --dry-run` no longer pipes jq into a branch that never reads stdin:
  a changed existing Issue is previewed, and the sync continues to later findings
  instead of failing on a broken pipe under `pipefail`.
- The real PATCH keeps the same JSON payload and endpoint.
- Bats regression: changed existing Issue, metadata larger than a pipe buffer, a
  following new finding, zero GitHub writes.

## Verification Evidence

- `bash app/scripts/verify.sh` → `OK: all configured gates passed` (2026-12-08).
- The regression failed before the fix and passes after it.
- Replaying the retained real report in dry-run: exit 1 before, exit 0 after, no writes
  (2026-11-30, private evidence).
- Review: one pass, `NO_BLOCKING_FINDINGS`.

---
[Full plan](../long/30-11-26-app-security-sync-dry-run-pipe.md)
