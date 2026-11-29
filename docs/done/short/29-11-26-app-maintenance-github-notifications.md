---
type: done_short
status: done
project: app
created: 2026-11-29
area:
  - notifications
  - maintenance
related_code:
  - app/bin/mw
  - app/scripts/security-automerge.sh
  - app/.github/workflows/security-scan.yml
related_docs:
  - docs/runbook-prod.md
source:
  kind: discussion
---

# Уведомлять в GitHub о неудачных исправлениях и сбоях обслуживания

**Commits:**
- app `f411223` — "feat: add gated GitHub maintenance notifications"
- app `0bee005` — "fix: collect worker alerts with the Actions job token"
- app `9543aa8` — "fix: support separately approved notification delivery tests"
- workspace `2a66fca` — "docs: document maintenance alert activation and rollback"

## What Changed

- Added GitHub Actions bot alerts with durable incident deduplication, recovery,
  manual dry-run and separate reader/writer permissions.
- Added minimal routine heartbeats and documented activation/rollback. Cloud
  routines remain unknown/unmonitored until their prompt and schedule are applied.
- Owner confirmed Inbox delivery after changing personal notification settings.
  Two separately approved test incidents passed repeat/recovery checks; the
  notification schedule remains disabled.

## Verification Evidence

- Completion verification passed: `bash app/scripts/verify.sh` (ShellCheck,
  170 Bats tests, strict validators and 12 Node tests), the exact targeted Docker
  command (17 alerts tests), and actual `app/bin/mw maintenance-alerts --dry-run`.
- Native Actions delivery/repeat/recovery succeeded. Private run/Issue identities
  and owner confirmation are retained locally outside versioned docs.
- One recorded review: `NO_BLOCKING_FINDINGS`; reused without a second pass.
  Diff fits the task budget; staged-path and whitespace checks passed.

---
[Full plan](../long/29-11-26-app-maintenance-github-notifications.md)
