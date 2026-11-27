---
type: task
status: todo
project: app
created: 2026-11-26
campaign: server-maintenance
task_id: SM-06d
labels:
  - server-maintenance
area:
  - acceptance
  - operations
related_code:
  - app/.github/workflows/
  - app/bin/mw
related_docs:
  - docs/runbook-prod.md
  - docs/product/architecture/maintenance-worker.md
---

# SM-06d — Сквозная приёмка и включение обслуживания одного пилота

**Status:** todo — remaining end-to-end and scheduled-run acceptance; existing activation preserved
**Last checked:** 2026-11-28

## Goal

Включить регулярный цикл обслуживания одного подготовленного проекта: Renovate,
scan → Issues → routine → fix-PR. Доказать, что состояние работающего образа
учитывается отдельно от исправленного default branch, и передать пилот в SM-09
для управляемого выпуска на all-apps.

## Context

SM-05, SM-06a/b/c реализуют отдельные части; эта задача проверяет их совместную
работу и реальные расписания, затем включает один пилот. Зависимости:
[SM-07](../../../done/long/24-11-26-app-server-maintenance-project-readiness.md),
[SM-05](../../../done/long/03-10-26-app-03-self-hosted-renovate.md),
[SM-06a](../../../done/long/03-10-26-app-05-renovate-failures-to-issues.md),
[SM-06b](../../../done/long/03-10-26-app-06-routine-fix-flow.md),
[SM-06c](../../../done/long/03-10-26-app-07-vulnerability-scan.md),
[SM-08a](../../../../../vuelta/docs/product/architecture/image-scan-live-acceptance.md).
Worker работает в GitHub Actions, routines — в облаке. Реальные имена и registry
сохраняются только в приватном app/; этот публичный workspace содержит общий
контракт. Доступность routines/API и их актуальный способ запуска проверяются
при старте; недоступность блокирует соответствующий gate.

Актуальное состояние 2026-11-28: worker main `c51960f` опубликован; два dry-run
и обычный clean scan выполнены, последний normal run `46081953154` успешен;
ежедневное сканирование одного согласованного проекта включено. Владелец
подтвердил сохранение security-aware routine prompt и weekly settings.
Повторно подключать пилот или пересоздавать его secrets/routine не требуется.
Реальные private references находятся в app/.git evidence, вне public docs.

Владелец отказался намеренно добавлять уязвимость в подключённое приложение.
Положительный security lifecycle проверяется на естественной находке подходящего
следующего проекта; чистый scan не считается доказательством create/fire/fix/close.
Actual cron/weekly runs и свежий cloud session после изменения prompt ещё нужно
подтвердить. Подтверждение сохранения настроек не подменяет результаты запуска.
Эта задача остаётся владельцем сквозной/scheduled приёмки; дубликат не создавать.

При закрытии SM-06c здесь остаются открытыми все отложенные живые сценарии:
естественная исправимая high/critical → одна security Issue → один `/fire`
на проект → routine/fix-PR → повтор без дублей → после исправления закрытие,
если Issue ещё открыта. Также обязательны отсутствие закрытия при partial/error,
разные CI/production digest и недоступный image scan. Проверки SM-06c на clean
проекте и stubs не заменяют это evidence. Нельзя закрывать эту задачу только
по факту завершения SM-06c или сохранения настроек владельцем.

## Non-goals

Не реализовывать заново SM-05/06a/b/c, не подключать весь парк, не запускать
automerge, не деплоить приложения и не давать worker SSH/Docker endpoint
production. Не создавать собственный scheduler/framework. Не читать значения
secrets: проверяется настройка и успешность штатного запуска без вывода значений.

## Invariants

- Только один пилот, готовый по SM-07; остальные проекты не попадают в запуск.
- Первый этап — детерминированные tests и dry-run; искусственные уязвимости в
  подключённые приложения не добавлять. Live security case требует естественной
  находки; новые проекты/записи/расписания активируются только в согласованном scope.
- Dependency PR и fix-PR мержатся вручную; routine не пушит в default branch.
- Повторный scan не плодит Issues, один прогон запускает не более одной routine
  на проект; неуспех или отсутствие routine видны как actionable failure.
- Partial/error/unavailable digest не закрывает security Issue; merge исправления
  не закрывает проблему работающего уязвимого digest. После нового разрешённого
  production-export чистого выпущенного digest повторный scan обновляет состояние.
- Secrets/приватные имена не попадают в публичные docs, evidence или логи.
- Отключение расписания/триггеров останавливает новые запуски без изменений
  production, удаления Issues и force push.

## Change Budget

Не более 3 production-файлов app/ плюс acceptance tests/docs, 0 новых
зависимостей, 0 новых сервисов/абстракций, 1 пилот. Функциональные пробелы
родительских этапов исправляются в их задачах либо отдельными дефектами.

## Verification

```bash
bash app/scripts/verify.sh
```

До активации записать точные workflow names/refs, команды ручного dry-run и
триггера routine из готовых SM-05/06, pinned Vuelta SHA/checksum и способ
отключения. Приёмка: успешный dependency PR; красный PR → одна Issue → routine
→ зелёный fix-PR; неисправимый случай → needs-human; повтор без дублей;
разные CI/production digest и недоступный image scan не закрывают Issue.
Проверить как ручной запуск, так и минимум один фактический scheduled run
каждого включённого расписания, без подмены ручного прогона cron evidence.
Для production-обновления метаданных использовать экспорт после SM-09 либо
явно пометить тестовый экспорт как synthetic, не называя его production evidence.

## Implementation Steps

1. Сверить готовность зависимостей, свежесть inventory metadata и пилот SM-07.
2. Выполнить сквозные положительные/отрицательные сценарии на тестовом repo;
   записать evidence, команды и отключение automation.
3. Включить только пилотный registry entry, расписания Actions и routine;
   выполнить первый реальный прогон с ручным merge.
4. Дождаться scheduled runs и проверить идемпотентность/ошибки, включая режим
   needs-human и сохранение Issues при неполном image scan.
5. Передать SM-09 проверенную версию/CI artifact и исходную production identity;
   после пилотного выпуска проверить переход состояния на новом exported digest.

## Done When

- [ ] bash app/scripts/verify.sh проходит; один evidence-only review выполнен, подтверждённых blocker/high нет.
- [ ] Сквозные сценарии PR/Issue/routine/fix-PR/needs-human подтверждены ссылками на запуски без секретов.
- [ ] Один пилот активирован, automerge выключен, фактические scheduled runs прошли.
- [ ] Повторный scan идемпотентен; partial/error и merge без выпуска не закрывают production finding.
- [ ] Процедура отключения проверена; включение после проверки восстановлено только для пилота.
- [ ] После SM-09 получен разрешённый экспорт нового digest и проверено обновление состояния; synthetic evidence явно отделено от реального.
- [ ] Diff в бюджете; остальные проекты и production-доступ worker не затронуты.

## Related

- [План программы](README.md).
- [SM-09 — deploy/rollback pilot](../../../../../traefik-apps/docs/backlog/todo/server-maintenance/24-11-26-server-maintenance-deploy-rollback-pilot.md).
