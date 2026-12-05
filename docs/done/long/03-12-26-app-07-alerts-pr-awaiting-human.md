---
type: done_long
status: done
project: app
created: 2026-12-03
area:
  - alerts
related_code:
  - app/scripts/maintenance-alerts.sh
  - app/test/maintenance-alerts.bats
source:
  kind: observation
related_docs:
  - docs/runbook-prod.md
  - docs/product/architecture/maintenance-worker.md
---

**Commits:**
- app `5f289b1` — "feat: alert on stalled Renovate and routine fix PRs"
- app `cbc318a` — "fix: read stale PR CI from head Actions runs"
- workspace `c83a25f` — "docs: describe stalled worker PR alert coverage"
- workspace `0d7a50d` — "docs: require Actions read for alert PR CI"


# Alerts о PR Renovate и fix-PR, которые ждут человека

**Status:** done
**Last checked:** 2026-12-05

## Goal

Открытый PR Renovate или fix-PR routine, который больше суток стоит без движения
(ждёт ручного merge, красный, в конфликте), даёт владельцу уведомление так же, как
security PR сейчас. Это критерий цели: «ни одна Issue и ни один PR не ждут человека молча».

## Context

- `alerts_collect_repo` в `app/scripts/maintenance-alerts.sh` отбирает только PR с лейблом
  `security` или PR, закрывающие security Issue (`Fixes #N`). Остальные PR в alerts не
  попадают.
- Наблюдение 2026-12-03: в одном подключённом репо зелёный fix-PR routine (Renovate-сбой)
  ждёт ручного merge с 2026-11-27, major `actions/checkout` зелёный ждёт с 2026-11-26.
  Dry-run alerts их не показал.
- Причины уже есть в контракте: `pr-draft`, `pr-conflict`, `pr-ci-failed`, `pr-ci-missing`,
  `pr-ci-pending`, `pr-awaiting-merge`. Дедупликация по head SHA и переходы причин
  уже покрыты тестами `stale security PR …` и `reason changes ping once …`.
- Renovate держит статус `renovate/stability-days` в `pending`, пока не прошёл
  `minimumReleaseAge` (3 дня). Это commit status, не check run, и ожидание тут нормальное.
- Ветки worker: Renovate — `renovate/…`, fix-PR — `claude/mw-<N>`. PR владельца с других
  веток не относятся к обслуживанию.
- Предположение: тот же порог 24 часа без нового head или завершённых проверок.
- Внешний факт 2026-12-05 (расширение контракта): первый боевой запуск на новом коде упал
  с `Resource not accessible by personal access token (HTTP 403)` на `commits/<sha>/check-runs`.
  Fine-grained PAT (`RENOVATE_TOKEN`) не умеет читать check runs в приватных репо; раньше
  до этого вызова не доходило. CI PR теперь читается из Actions runs head SHA (последний
  run на workflow+event), токену нужно право Actions: Read. Владелец выбрал чинить сразу,
  без отката.

## Non-goals

- Не менять пороги, формат incident Issues, дедупликацию и delivery-гейты.
- Не мержить PR и не менять политику automerge.
- Не трогать сбор Issues (`needs-human`, lease) и workflow-инциденты.

## Invariants

- Кандидаты — только PR из того же репо (не форки) в репо из registry.
- Текст PR остаётся данными: в incident попадают только номер, SHA и код причины.
- Dry-run делает ноль записей; ошибка API не разрешает recovery.
- Один head — одно упоминание; повтор той же причины не пингует снова.

## Change Budget

- 1 production-файл: `app/scripts/maintenance-alerts.sh`. Тесты и runbook не считаются.
- Без новых зависимостей и абстракций.

## Verification

```bash
bash app/scripts/verify.sh
app/bin/mw maintenance-alerts --dry-run
```

Новые bats-тесты в `app/test/maintenance-alerts.bats`: зелёный `claude/mw-<N>` PR старше
суток — `pr-awaiting-merge`; Renovate PR с pending `renovate/stability-days` не даёт
инцидента; PR с другой ветки и fork-PR исключены; молодой PR — без инцидента.

## Done When

- [x] Тесты из `Verification` проходят, существующие тесты alerts не изменились по смыслу.
- [x] Dry-run на подключённых проектах показывает зависшие fix-PR и major PR.
- [x] После merge в worker `main` плановый запуск создаёт по ним incident Issues.
- [x] Раздел «Maintenance notifications in GitHub» в `docs/runbook-prod.md` описывает новый охват.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Дифф в пределах `Change Budget`.

## Verification Evidence

- Тесты: `bash app/scripts/verify.sh` → `OK: all configured gates passed` (lint, bats
  на bash 3.2, routine-config, renovate). `test/maintenance-alerts.bats`: 21/21. Новые
  тесты: зелёный `claude/mw-<N>` старше суток → `pr-awaiting-merge`, молодой → нет;
  Renovate с pending `renovate/stability-days` → нет, после ожидания → есть, ошибка
  чтения статуса → сбор падает; чужая ветка и fork-PR исключены без запроса деталей;
  CI берётся из последнего Actions run на workflow+event, ошибка чтения → сбор падает.
  У существующих тестов изменилась только форма фикстур CI (check runs → Actions runs),
  смысл тот же.
- Dry-run: `app/bin/mw maintenance-alerts --dry-run` → exit 0, ноль записей, 4 новых
  `stale-pr` с причиной `pr-awaiting-merge`: fix-PR `claude/mw-<N>` (ждёт с 2026-11-27),
  два major `actions/checkout` и Renovate lock file maintenance.
- Боевой запуск: первый ручной reconcile на новом `main` упал до записей с HTTP 403 на
  check runs (fine-grained PAT). Это новый внешний факт, контракт расширен: CI читается
  из Actions runs, владелец добавил `RENOVATE_TOKEN` право Actions: Read. Повторный
  reconcile на `main` с исправлением — `success`, создано 4 incident Issues
  `stale-pr (pr-awaiting-merge)` от `github-actions[bot]`. Владелец решил не ждать
  планового запуска (по cron `23 * * * *`) и принял ручной `workflow_dispatch reconcile`:
  код и шаги те же. Номера run и Issue хранятся в приватном worker-репо.
- Runbook: «Maintenance notifications in GitHub» — абзац PR coverage (`c83a25f`);
  в таблице токенов и описании CI указано право Actions read (`0d7a50d`).
- Review: один проход, `NO_BLOCKING_FINDINGS`.
- Budget: production-файл один, `app/scripts/maintenance-alerts.sh` (+20/−5 строк за
  оба коммита). Новых зависимостей и абстракций нет: используется существующий `alerts_runs`.

[Short summary](../short/03-12-26-app-07-alerts-pr-awaiting-human.md)
