---
type: task
status: todo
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

# Включить Maintenance alerts и мониторинг routines

**Status:** todo — шаги 1–2 выполнены 2026-12-03, остались heartbeat routines и `MAINTENANCE_ROUTINE_SCHEDULES`
**Last checked:** 2026-12-03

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

Ожидаемо: `MAINTENANCE_ALERTS_ENABLED=true`, `MAINTENANCE_ROUTINE_SCHEDULES` содержит каждый
проект registry; последний `schedule`-запуск — `success`, не `skipped`.

## Implementation Steps

1. Запустить **Maintenance alerts → dry-run**, разобрать инциденты с владельцем.
2. С подтверждения владельца выставить `MAINTENANCE_ALERTS_ENABLED=true`.
3. Владелец сохраняет текущий промпт `app/ROUTINE.md` в каждой cloud routine; дождаться
   пары start/finish heartbeat в health Issue worker-репо.
4. Выставить `MAINTENANCE_ROUTINE_SCHEDULES` с реальными UTC-якорями.
5. Обновить «Current activation state» в `docs/runbook-prod.md`.

## Done When

- [ ] Dry-run выполнен, владелец просмотрел инциденты (evidence в приватном worker-репо).
- [ ] Плановый запуск `Maintenance alerts` — `success`.
- [ ] Для каждой routine есть start/finish heartbeat и запись в `MAINTENANCE_ROUTINE_SCHEDULES`.
- [ ] Команды из `Verification` проходят.
- [ ] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [ ] Дифф в пределах `Change Budget`.
- [ ] Ревью проходило не больше одного раза.

## Stop Conditions

- Dry-run падает или показывает инциденты, которых не должно быть по правилам runbook —
  остановиться, оформить bug в `docs/backlog/bugs/`.
- Routine проекта не существует или не даёт heartbeat — остановиться, описать владельцу;
  создание routine — отдельное решение.

## Related

- `docs/runbook-prod.md`, «Maintenance alerts» и мониторинг routines.
- `03-12-26-app-routine-queue-priority` — меняет `ROUTINE.md`; если она сделана раньше,
  в шаге 3 сохраняется уже новый промпт.
