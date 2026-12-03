---
type: task
status: todo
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

# Alerts о PR Renovate и fix-PR, которые ждут человека

**Status:** todo, not started
**Last checked:** 2026-12-03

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

- [ ] Тесты из `Verification` проходят, существующие тесты alerts не изменились по смыслу.
- [ ] Dry-run на подключённых проектах показывает зависшие fix-PR и major PR.
- [ ] После merge в worker `main` плановый запуск создаёт по ним incident Issues.
- [ ] Раздел «Maintenance notifications in GitHub» в `docs/runbook-prod.md` описывает новый охват.
- [ ] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [ ] Дифф в пределах `Change Budget`.
