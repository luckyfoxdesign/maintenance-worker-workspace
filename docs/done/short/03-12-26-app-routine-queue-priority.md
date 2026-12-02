---
type: done_short
status: done
project: app
created: 2026-12-03
area:
  - routine
related_code:
  - app/bin/mw
  - app/ROUTINE.md
  - app/test/mw.bats
source:
  kind: observation
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - docs/runbook-prod.md
---

# Приоритет очереди routine: красные Renovate PR раньше security, без image-находок

**Commits:**
- app `36aa783` — "feat: add deterministic routine queue order"
- workspace `f961389` — "docs: document routine queue order"

## What Changed

- Новая read-only команда `mw queue <project> [--limit N]`: `owner/repo#N` построчно, сначала Issues красных Renovate PR, затем security по severity, внутри по возрасту; image-находки, PR и Issues вне очереди исключены; ошибка чтения GitHub — ошибка без вывода.
- `ROUTINE.md` шаг 2 использует `mw queue` вместо ручного листинга через `gh api`; лимит 3 и ветка явного `owner/repo#N` не изменены.
- `docs/runbook-prod.md`: новый порядок действует только после пересохранения промпта в каждой routine.

## Verification Evidence

- `bash app/scripts/verify.sh` — exit 0: ShellCheck, 218/218 Bats (7 новых для `mw queue`), Renovate check.
- Один review-проход: `NO_BLOCKING_FINDINGS`. Бюджет: 3 production-файла, 0 зависимостей.
- Локальный merge `106272b`, push не выполнялся; cloud routines не менялись.

---
[Full plan](../long/03-12-26-app-routine-queue-priority.md)
