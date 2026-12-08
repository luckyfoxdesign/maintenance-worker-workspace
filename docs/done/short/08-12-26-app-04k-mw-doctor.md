---
type: done_short
status: done
project: app
created: 2026-12-08
area:
  - onboarding
  - routine
related_code:
  - app/bin/mw
  - app/test/mw.bats
  - app/ROUTINE.md
related_docs:
  - docs/runbook-prod.md
  - docs/product/architecture/maintenance-worker.md
source:
  kind: discussion
---

# `mw doctor`: один статус «проект подключён полностью?»

**Commits:**
- app `9c9b18f` — "feat: add read-only mw doctor connection status"
- workspace `fd5391b` — "docs: describe mw doctor and the ROUTINE_ID variable step"

## What Changed

- `mw doctor [<project>]`: только чтение (GET), девять проверок подключения проекта
  строками `<ok|fail|wait|skip> <check> <detail>`, `next:` под каждым `fail`, exit `0`/`1`/`3`;
  без аргумента — строка на проект. Значения секретов и переменных не печатаются.
- Runbook и `ROUTINE.md`: добавлен шаг `gh variable set ROUTINE_ID_<PROJECT>`; проверка
  завершения подключения — `mw doctor <name>`.

## Verification Evidence

- `bash app/scripts/verify.sh`: OK, 300 bats без `not ok`, 9 новых случаев `doctor`, lint чист.
- `bash scripts/verify.sh`: OK.
- Живой `mw doctor`: exit 0, все подключённые проекты `all checks pass`; evidence приватно.
- Review: `NO_BLOCKING_FINDINGS`.

---
[Full plan](../long/08-12-26-app-04k-mw-doctor.md)
