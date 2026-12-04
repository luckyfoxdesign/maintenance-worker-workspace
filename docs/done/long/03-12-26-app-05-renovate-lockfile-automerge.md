---
type: done_long
status: done
project: app
created: 2026-12-03
area:
  - renovate
related_code:
  - app/renovate/default.json
  - app/bin/mw
  - app/test/renovate.cjs
  - app/test/mw.bats
source:
  kind: observation
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - docs/runbook-prod.md
---

**Commits:**
- app `9181c74` — "feat: automerge npm lock file maintenance on green CI"
- workspace `79a3c24` — "docs: document npm lock file maintenance automerge policy"


# Automerge для lock file maintenance при зелёном CI

**Status:** done
**Last checked:** 2026-12-04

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
- Ответ шага 1 (2026-12-04, исходники Renovate 45.1.0 в `renovate-check`,
  `lib/workers/repository/update/branch/status-checks.ts`, `lib/util/minimum-release-age.ts`;
  docs: https://docs.renovatebot.com/key-concepts/minimum-release-age/,
  https://docs.renovatebot.com/configuration-options/#minimumreleaseagebehaviour):
  у апгрейда lock file maintenance нет `releaseTimestamp`; при `minimumReleaseAge: 3 days` и
  дефолтном `minimumReleaseAgeBehaviour: timestamp-required` `checkMinimumReleaseAge` даёт
  `isPending: true` всегда → `renovate/stability-days` навсегда `PENDING`, automerge
  (`resolveBranchStatus` ≠ green) невозможен. Исключение — экспериментальный
  `minimumReleaseAgePackageManagerSync` и менеджер с `enforcesMinimumReleaseAge` (есть у npm и
  cargo, нет у pep621/uv). npm и без него получает `--before` = now − `minimumReleaseAge`
  (`getBeforeAgeMs`), uv lock — без ограничения по возрасту. Сработал Stop Condition.

## Non-goals

- Не менять automerge для major, 0.x minor и stateful-образов.
- Не менять значение `minimumReleaseAge`, `platformAutomerge`, расписания и окна проектов.
- Не трогать `renovate.json` подключённых проектов.
- Не включать automerge lock file maintenance для uv и других менеджеров, кроме npm.

Решение владельца 2026-12-04 (по ответу шага 1): вариант «только npm» — правило
`matchUpdateTypes: [lockFileMaintenance]` + `matchManagers: [npm]` с `automerge: true` и
`minimumReleaseAgeBehaviour: timestamp-optional`; 3 дня соблюдает npm через `--before`.
Второе решение 2026-12-04 (новый факт: `matchPackageNames` не матчит lock file
maintenance без `packageName`): `mw add` дописывает правило
`{matchUpdateTypes: [lockFileMaintenance], automerge: false}`, чтобы новые проекты
оставались на ручном merge до одобрения.

## Invariants

- Merge только при зелёных проверках; Renovate не мержит красный или pending PR.
- Существующие правила `packageRules` дают прежний результат (тесты).
- Новый проект после `mw add` остаётся на ручном merge для всех типов обновлений,
  включая lock file maintenance.
- Без секретов и названий подключённых проектов в коде, тестах и документах.

## Change Budget

- Не больше 4 production-файлов: `app/renovate/default.json`, `app/bin/mw`,
  `docs/product/architecture/maintenance-worker.md`, `docs/runbook-prod.md`.
  Тесты не считаются.
- Без новых зависимостей и абстракций.

## Verification

```bash
bash app/scripts/verify.sh
```

Новые тесты в `app/test/renovate.cjs` через настоящий путь Renovate для lock file
maintenance (`flattenUpdates`, без `packageName`): npm — `automerge: true`,
`minimumReleaseAge: 3 days`, stability-статус зелёный; uv — `automerge: false`; с правилами
из `mw add` — `automerge: false`. Major, 0.x minor и major stateful-образов — по-прежнему
`automerge: false`. `app/test/mw.bats`: `mw add` пишет оба ручных правила.

## Implementation Steps

1. Выяснить по документации Renovate (версия из `app/compose.yml`), ставит ли
   `minimumReleaseAge` статус `renovate/stability-days` для lock file maintenance и может
   ли он остаться `PENDING` навсегда.
2. Добавить `"automerge": true` в `lockFileMaintenance`.
3. Дописать в архитектуру: lock file maintenance — automerge при зелёном CI.

## Done When

- [x] Тест подтверждает automerge для npm lock file maintenance и прежнюю политику остального.
- [x] Тест подтверждает ручной merge lock file maintenance для uv и для нового проекта `mw add`.
- [x] Записан ответ шага 1 со ссылкой на документацию.
- [x] Команды из `Verification` проходят.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Дифф в пределах `Change Budget`.
- [x] Ревью проходило не больше одного раза.

## Stop Conditions

- `renovate/stability-days` для lock file maintenance не может стать зелёным, и automerge
  требует ослабить `minimumReleaseAge` — остановиться и вынести решение владельцу.

## Related

- `docs/product/architecture/maintenance-worker.md`, «Политика Renovate».

## Verification Evidence

- Тесты `app/test/renovate.cjs` строят lock file maintenance настоящим `flattenUpdates` и
  `computeInternalChecksStatus` Renovate 45.1.0: npm — `automerge: true`,
  `minimumReleaseAge: 3 days`, stability `green`; uv (`pep621`) — `automerge: false`, stability
  `yellow`; с правилами `mw add` — `automerge: false`, а с одним `matchPackageNames: ["*"]` —
  `true` (дыра закрыта). Major, 0.x minor, stateful-образы — прежние тесты, `automerge: false`.
- `app/test/mw.bats`: `mw add` пишет оба ручных правила (точное сравнение `packageRules`).
- Ответ шага 1 — в Context: `status-checks.ts`, `minimum-release-age.ts`;
  https://docs.renovatebot.com/key-concepts/minimum-release-age/ и
  https://docs.renovatebot.com/configuration-options/#minimumreleaseagebehaviour.
- `bash app/scripts/verify.sh` → exit 0, `OK: all configured gates passed` (lint, 237 bats,
  renovate: 17 pass / 0 fail, strict config validator); `bash scripts/verify.sh` → exit 0.
- Один проход ревью: `NO_BLOCKING_FINDINGS`. Проверен смешанный npm+uv репо: ветка lock file
  maintenance общая, `generate.js` берёт `upgrades.every(automerge)` → ручной merge, uv
  stability `yellow`.
- Дифф: 4 production-файла (`app/renovate/default.json`, `app/bin/mw`,
  `docs/product/architecture/maintenance-worker.md`, `docs/runbook-prod.md`) — в пределах
  расширенного решением владельца бюджета 4; тесты `app/test/renovate.cjs`, `app/test/mw.bats`.
  Без новых зависимостей. Коммиты app `9181c74`, workspace `79a3c24`.

[Short summary](../short/03-12-26-app-05-renovate-lockfile-automerge.md)
