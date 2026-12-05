---
type: done_short
status: done
project: app
created: 2026-12-05
area:
  - routine
  - onboarding
related_code:
  - app/registry.json
  - app/ROUTINE.md
  - app/routine/setup.sh
  - app/bin/mw
  - app/scripts/verify.sh
source:
  kind: discussion
related_docs:
  - docs/runbook-prod.md
  - docs/product/architecture/maintenance-worker.md
---

# Своя папка настроек для каждого подключённого проекта и новые промпты routines

**Commits:**
- app `2360924` — "Merge task/06-project-settings-folders"
- workspace `03e6cc6` — "docs: describe per-project routine settings in the runbook"

## What Changed

- `app/projects/<name>/`: `routine.json` и сгенерированные `prompt.txt`/`setup.sh`;
  `bin/mw routine-config` генерирует, `--check` в gate ловит расхождения,
  `--schedules` даёт значение `MAINTENANCE_ROUTINE_SCHEDULES`.
- Heartbeat из облачной сессии находит одно health Issue (маркер по первой строке);
  Setup останавливает dockerd перед снимком кэша.
- Промпты сохранены во всех routines, `MAINTENANCE_ROUTINE_SCHEDULES` выставлена,
  routines больше не `unknown/unmonitored`.

## Verification Evidence

- `bash app/scripts/verify.sh` → `OK: all configured gates passed`.
- Run now 2026-12-05: пара `start` → `finish` в health Issue каждого проекта.
- Dry-run `Maintenance alerts` (`workflow_dispatch`) — `success`, без
  `unknown/unmonitored`. Ревью — один проход, `NO_BLOCKING_FINDINGS`.

---
[Full plan](../long/03-12-26-app-06-project-settings-folders.md)
