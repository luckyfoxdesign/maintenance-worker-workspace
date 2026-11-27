---
type: done_short
status: done
project: app
created: 2026-11-27
campaign: server-maintenance
task_id: SM-06f
labels:
  - server-maintenance
area:
  - claude-routines
  - operations
related_code:
  - app/ROUTINE.md
  - app/routine/setup.sh
related_docs:
  - docs/runbook-prod.md
  - docs/done/short/27-11-26-app-routine-docker-proxy-ca.md
---

# SM-06f — Перевести routine на обычный процесс из main

**Commits:**

- app `11d7585` — "fix: run saved routines from current worker main"
- workspace `8e66b5e` — "docs: document manual routine transition to main"

## What Changed

- Сохранённая routine переведена на текущий worker origin/main с проверкой чистоты checkout, командами/skill и обязательным bootstrap.
- Один новый ручной запуск опубликовал штатный fix с зелёными guard и CI; временная worker ветка удалена после проверки ancestry.
- Обновлены ROUTINE.md и production runbook. Расписание остаётся выключенным по подтверждению владельца; следующий этап разработки — SM-06c, активация — SM-06d.

## Verification Evidence

- `bash app/scripts/verify.sh`: exit 0; lint, 79 Bats, два Renovate validators и 8 policy tests прошли.
- Отчёт cloud запуска: worker HEAD равен origin/main на preflight, команды/skill доступны, bootstrap exit 0; REST подтвердил оба успешных verify checks на HEAD fix PR. Приватные ссылки и identifiers оставлены в приватной сессии; cloud настройки и image/bootstrap/TLS приняты по подтверждению владельца.
- Ancestry проверена; после удаления временной ветки ls-remote завершился с кодом 0 и пустым stdout.
- Единственный review: `NO_BLOCKING_FINDINGS`. Бюджет двух документов соблюдён, новых зависимостей/абстракций нет. App локально слит в main (`b1f8eff`), task branch удалена.

---
[Full plan](../long/27-11-26-app-routine-normal-process.md)
