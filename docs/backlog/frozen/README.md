---
type: architecture
status: draft
created: 2026-12-05
---

# Замороженные задачи

Задачи, которые не двигают цикл «скан → Issue → PR → merge или человек»
(`docs/product/architecture/maintenance-worker.md` → «Цель»). Файлы задач лежат
здесь локально (gitignored), в git попадает только этот индекс. Задача
возвращается в `docs/backlog/todo/` после приёмки цели (`03-12-26-app-08-goal-acceptance`)
или раньше, если мешает циклу.

Заморожено 2026-12-05.

| Задача | Почему заморожена |
|---|---|
| `27-11-26-app-11-server-maintenance-connect-stateless-fleet` | Подключение остальных проектов: сначала цикл должен работать на уже подключённых. |
| `27-11-26-app-12-server-maintenance-connect-stateful-fleet` | То же, плюс stateful-проекты требуют restore и миграций, которых в цикле нет. |
| `26-11-26-app-server-maintenance-pilot-activation` | SM-06d: приёмка кампании server maintenance, а не цикла обновлений. |
| `server-maintenance-plan` | План SM-01–SM-10 (бывший `todo/server-maintenance/README.md`): серверная кампания, вне цели. |
| `29-11-26-app-13-security-deployment-evidence` | Подтверждение исправления на сервере: worker не деплоит, цель заканчивается merge. |
| `30-11-26-app-10-security-scan-bun-targets` | Bun: среди подключённых проектов нет Bun-проектов. |
| `27-11-26-app-09-publish-relative-summary-path` | Routine передаёт абсолютный путь, поэтому баг её не задевает. |
| `05-12-26-app-status-jq-argv-too-long` | `mw status` — команда оператора, цикл её не вызывает. |
| `30-11-26-app-publish-failed-unsafe-target` | Исправление уже в `main` у app (`276627b`), не хватает только закрытия. Оно привязано к SM-06d. |
| `30-11-26-app-security-sync-dry-run-pipe` | Исправление уже в `main` у app (`eeec8ba`), не хватает только закрытия. Оно привязано к SM-06d. |
