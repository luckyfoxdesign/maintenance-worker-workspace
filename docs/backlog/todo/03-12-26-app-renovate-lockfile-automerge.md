---
type: task
status: todo
project: app
created: 2026-12-03
area:
  - renovate
related_code:
  - app/renovate/default.json
  - app/test/renovate.cjs
source:
  kind: observation
related_docs:
  - docs/product/architecture/maintenance-worker.md
---

# Automerge для lock file maintenance при зелёном CI

**Status:** todo, not started
**Last checked:** 2026-12-03

## Goal

PR lock file maintenance от Renovate сливается автоматически при зелёном CI, как
patch/minor, вместо того чтобы висеть до ручного merge.

## Context

- `app/renovate/default.json`: `"automerge": false` по умолчанию,
  `"lockFileMaintenance": {"enabled": true, "schedule": []}`; правило с `automerge: true`
  матчит только `minor`/`patch` при версии ≥ 1.0. Lock file maintenance под него не попадает.
- Наблюдение 2026-12-02: PR lock file maintenance в подключённом репо открыт с 2026-11-27,
  `verify` зелёный, статус `renovate/stability-days` — `PENDING`.
- Архитектура (`maintenance-worker.md`, «Политика Renovate»): lock file maintenance — в окно
  проекта; про automerge ничего не сказано. Запрос владельца 2026-12-02 — включить.
- Lock file maintenance не меняет диапазоны в манифестах, только транзитивные версии в
  lockfile; гарантия — тот же `scripts/verify.sh` проекта в CI.
- `app/test/renovate.cjs` проверяет политику настоящим матчером Renovate.

## Non-goals

- Не менять automerge для major, 0.x minor и stateful-образов.
- Не менять `minimumReleaseAge`, `platformAutomerge`, расписания и окна проектов.
- Не трогать `renovate.json` подключённых проектов.

## Invariants

- Merge только при зелёных проверках; Renovate не мержит красный или pending PR.
- Существующие правила `packageRules` дают прежний результат (тесты).
- Без секретов и названий подключённых проектов в коде, тестах и документах.

## Change Budget

- Не больше 2 production-файлов: `app/renovate/default.json`,
  `docs/product/architecture/maintenance-worker.md`. Тесты не считаются.
- Без новых зависимостей и абстракций.

## Verification

```bash
bash app/scripts/verify.sh
```

Новые тесты в `app/test/renovate.cjs`: lock file maintenance получает `automerge: true`;
major, 0.x minor и major stateful-образов — по-прежнему `automerge: false`.

## Implementation Steps

1. Выяснить по документации Renovate (версия из `app/compose.yml`), ставит ли
   `minimumReleaseAge` статус `renovate/stability-days` для lock file maintenance и может
   ли он остаться `PENDING` навсегда.
2. Добавить `"automerge": true` в `lockFileMaintenance`.
3. Дописать в архитектуру: lock file maintenance — automerge при зелёном CI.

## Done When

- [ ] Тест подтверждает automerge для lock file maintenance и прежнюю политику остального.
- [ ] Записан ответ шага 1 со ссылкой на документацию.
- [ ] Команды из `Verification` проходят.
- [ ] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [ ] Дифф в пределах `Change Budget`.
- [ ] Ревью проходило не больше одного раза.

## Stop Conditions

- `renovate/stability-days` для lock file maintenance не может стать зелёным, и automerge
  требует ослабить `minimumReleaseAge` — остановиться и вынести решение владельцу.

## Related

- `docs/product/architecture/maintenance-worker.md`, «Политика Renovate».
