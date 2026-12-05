---
type: done_short
status: done
project: app
created: 2026-12-05
area:
  - alerts
  - routine
related_code:
  - app/.github/workflows/maintenance-alerts.yml
  - app/scripts/maintenance-alerts.sh
  - app/ROUTINE.md
source:
  kind: observation
related_docs:
  - docs/runbook-prod.md
---

# Включить Maintenance alerts и мониторинг routines

**Commits:**
- app `dd873d6` — "Maintenance alerts schedule enabled on worker main"
- workspace `5684e2f` — "docs: record maintenance alerts activation state"

## What Changed

- Плановый `Maintenance alerts` включён (`MAINTENANCE_ALERTS_ENABLED=true`) после
  dry-run и просмотра инцидентов владельцем; код не менялся.
- `docs/runbook-prod.md`: состояние активации — enabled; мониторинг routines ждёт
  `MAINTENANCE_ROUTINE_SCHEDULES` (задача 06).

## Verification Evidence

- Плановые запуски 2026-12-03…2026-12-05 — `success`, не `skipped`; live reconcile
  создал 12 incident Issues (ID — в приватном evidence).
- `bash app/scripts/verify.sh` → `OK: all configured gates passed`; ревью — один проход,
  `NO_BLOCKING_FINDINGS`.

---
[Full plan](../long/03-12-26-app-01-maintenance-alerts-activation.md)
