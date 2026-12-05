---
type: done_long
status: done
project: app
created: 2026-12-03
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

**Commits:**
- app `dd873d6` — "Maintenance alerts schedule enabled on worker main"
- workspace `5684e2f` — "docs: record maintenance alerts activation state"


# Включить Maintenance alerts и мониторинг routines

**Status:** done
**Last checked:** 2026-12-05

## Goal

Плановый `Maintenance alerts` реально работает: зависшие PR, `needs-human` и
молчащие routines приходят владельцу в GitHub Inbox, а routines перестают быть
«unknown/unmonitored».

## Context

- Наблюдение 2026-12-02: все запуски `Maintenance alerts` — `skipped`. Job выполняется только
  при `MAINTENANCE_ALERTS_ENABLED == 'true'`, `MAINTENANCE_ALERT_DELIVERY_CONFIRMED == 'true'`
  и непустом `MAINTENANCE_ALERT_RECIPIENT`.
- `docs/runbook-prod.md`, «Maintenance alerts»: доставка подтверждена,
  `MAINTENANCE_ALERTS_ENABLED=false` оставлен по просьбе владельца; промпт routines и
  `MAINTENANCE_ROUTINE_SCHEDULES` не применены.
- В подключённых репо висят зелёные fix-PR и major PR с 2026-11-26/27, а у одного проекта
  ни одного fix-PR от routine. Без alerts это никто не видит.
- Задача операционная: код не меняется, меняются Actions variables worker-репо и
  cloud-промпты. Каждое внешнее действие (variable, сохранение промпта) — после
  подтверждения владельца в сессии.
- Ожидаемо первый dry-run покажет много старых инцидентов; это не ошибка.

- 2026-12-03, с разрешения владельца: dry-run дал 12 инцидентов `needs-human` в одном
  репо (11 по образу, 1 по сбою базы Trivy), зависших PR нет. `MAINTENANCE_ALERTS_ENABLED=true`,
  ручной reconcile — success, бот создал incident Issues с упоминанием владельца.
  Зелёный fix-PR, ждущий ручного merge, сейчас инцидентом не считается — пробел
  относительно цели, решается отдельно.

## Non-goals

- Не менять код, workflows, пороги alerts (24 ч для PR, 6 ч для лизинга).
- Не менять расписание scan/automerge и `SECURITY_*` variables.
- Не мержить и не закрывать PR/Issues подключённых проектов.
- Не создавать новые routines и не менять их дни.

## Invariants

- Порядок из runbook: dry-run → проверка списка → только потом `MAINTENANCE_ALERTS_ENABLED=true`.
- `expected_at` в `MAINTENANCE_ROUTINE_SCHEDULES` — реальный якорь из настроек cloud routine,
  подтверждённый владельцем, не выведенный из `registry.day`.
- Variables без секретов; в публичных документах не называть проекты и не показывать
  значения registry, run ID и Issue ID (они — в приватных evidence worker-репо).

## Change Budget

- 0 файлов кода. Документация: не больше 1 файла — `docs/runbook-prod.md` (строка
  «Current activation state»).
- Без новых зависимостей, скриптов и workflows.

## Verification

```bash
bash app/scripts/verify.sh
gh variable list -R luckyfoxdesign/maintenance-worker-app
gh run list -R luckyfoxdesign/maintenance-worker-app --workflow maintenance-alerts.yml --limit 3 --json event,conclusion
```

Ожидаемо: `MAINTENANCE_ALERTS_ENABLED=true`; последний `schedule`-запуск — `success`, не `skipped`.

## Implementation Steps

1. Запустить **Maintenance alerts → dry-run**, разобрать инциденты с владельцем.
2. С подтверждения владельца выставить `MAINTENANCE_ALERTS_ENABLED=true`.
3. Промпты routines, heartbeat и `MAINTENANCE_ROUTINE_SCHEDULES` перенесены в
   `03-12-26-app-06-project-settings-folders` (решение владельца 2026-12-03).
4. Обновить «Current activation state» в `docs/runbook-prod.md`.

## Done When

- [x] Dry-run выполнен, владелец просмотрел инциденты (evidence в приватном worker-репо).
- [x] Плановый запуск `Maintenance alerts` — `success`.
- [x] Команды из `Verification` проходят.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Дифф в пределах `Change Budget`.
- [x] Ревью проходило не больше одного раза.

## Stop Conditions

- Dry-run падает или показывает инциденты, которых не должно быть по правилам runbook —
  остановиться, оформить bug в `docs/backlog/bugs/`.
- Routine проекта не существует или не даёт heartbeat — остановиться, описать владельцу;
  создание routine — отдельное решение.

## Related

- `docs/runbook-prod.md`, «Maintenance alerts» и мониторинг routines.
- `03-12-26-app-routine-queue-priority` — меняет `ROUTINE.md`; если она сделана раньше,
  в шаге 3 сохраняется уже новый промпт.

## Verification Evidence

- Dry-run 2026-12-03: 12 инцидентов `needs-human` в одном репо (11 по образу, 1 по сбою
  базы Trivy), зависших PR нет; владелец просмотрел список и разрешил включение. Ручной
  live reconcile (`workflow_dispatch`, `success`) создал 12 incident Issues. ID прогонов и
  Issues — в приватном evidence `docs/wip/03-12-26-app-01-maintenance-alerts-activation-evidence.json`
  (gitignored, как у `29-11-26-app-maintenance-github-notifications`).
- `gh run list ... --workflow maintenance-alerts.yml`: пять плановых запусков подряд
  2026-12-03…2026-12-05 — `schedule`/`success`, ни одного `skipped`.
- `gh variable list`: `MAINTENANCE_ALERTS_ENABLED=true`,
  `MAINTENANCE_ALERT_DELIVERY_CONFIRMED=true`.
- `bash app/scripts/verify.sh` (2026-12-05, app `87353bf`) → `OK: all configured gates passed`.
- Ревью: один проход, `NO_BLOCKING_FINDINGS`.
- Дифф: 0 файлов кода, 1 doc-файл (`docs/runbook-prod.md`, абзац «Current activation
  state»), workspace `5684e2f`.
- Не входило и осталось в задаче 06: промпты routines, heartbeat и
  `MAINTENANCE_ROUTINE_SCHEDULES`; до неё routines в alerts — `unknown/unmonitored`.

[Short summary](../short/03-12-26-app-01-maintenance-alerts-activation.md)
