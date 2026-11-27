---
type: done_short
status: done
project: app
created: 2026-11-27
campaign: server-maintenance
task_id: SM-06e
labels:
  - server-maintenance
area:
  - claude-routines
  - environment
related_code:
  - app/ROUTINE.md
  - app/routine/setup.sh
  - app/compose.yml
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - docs/runbook-prod.md
---

# SM-06e — Docker и сертификат прокси в окружении routine

**Commits:**
- app `29990ed` — "fix: bootstrap routine Docker builds with the proxy CA"
- app `2254a33` — "Merge task/routine-docker-proxy-ca"

## What Changed

- Добавлен идемпотентный bootstrap Docker: proxy CA добавляется в копии Node tooling images без отключения TLS и без правок подключённых проектов ради песочницы.
- Setup сохраняет bootstrap для новых сессий; prompt вызывает его после возобновления и перед проверками, учитывает новые теги образов и ожидает CI retry.
- Расширены shellcheck и Bats-проверки; карта worker обновлена. Ветка задачи слита в локальный main, push и включение расписания не выполнялись.

## Verification Evidence

- `bash app/scripts/verify.sh` — exit 0: lint, 79 Bats-тестов и 8 Renovate-тестов. Проверка отсутствия способов отключения TLS — exit 0.
- Живой fix-PR #19 для тестового Issue #18: HEAD `a55ae4096acf6c081670f0f9837a89dd9ecfe14e`, непустой diff, `Fixes #18`, guard `target versions: kept` и verify green. PR CI run `46055712458` — success. Приёмочные PR/Issue закрыты без merge, тестовая ветка удалена.
- Один review pass: `NO_BLOCKING_FINDINGS`. Контрактный budget соблюдён; зависимости и guards не менялись.

---
[Full plan](../long/27-11-26-app-routine-docker-proxy-ca.md)
