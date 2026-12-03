---
type: done_long
status: done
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

**Commits:**
- app `f3a2e75` — "fix: let Renovate npm artifact updates fetch registry tarballs"


# Renovate не обновляет npm lockfile: EALLOWREMOTE в npm 12

**Status:** done
**Last checked:** 2026-12-03

## Goal

Renovate снова обновляет `package-lock.json` в npm-проектах, поэтому плановые и security
обновления пакетов (например, vite с CVE) доходят до PR с зелёным CI и automerge.

## Context

- Наблюдение 2026-12-03: групповой PR `renovate/non-major` в одном подключённом репо
  содержит vite 7.3.0 → 7.3.8 (закрывает CVE из security Issue), но статус
  `renovate/artifacts` — failure. Комментарий Renovate: `npm error code EALLOWREMOTE`,
  `Fetching packages of type "remote" have been disabled` для tarball из registry.
- Причина известна публично: свежие образы Renovate используют npm 12, где `allow-remote`
  по умолчанию `none`; registry-пакеты с bundleDependencies или опциональные tarball
  (например, `@tailwindcss/oxide`) npm считает remote. Обход — `allow-remote=all`
  (значение по умолчанию npm 11) в `npmrc` конфигурации Renovate. Renovate пишет его только
  для своих artifact-запусков; CI и локальный npm проектов не меняются.
- `npmrcMerge: true`, чтобы не терять собственный `.npmrc` репозитория (если есть).
- Связано: задача 04 (`vuelta fix` в облаке пока падает с `package_environment_unavailable`);
  этот фикс даёт отдельный, основной по архитектуре путь обновления пакетов.

## Non-goals

- Не менять automerge, группировку, `minimumReleaseAge` и расписания.
- Не трогать `renovate.json` и `.npmrc` подключённых проектов.
- Не менять версию образа Renovate.

## Invariants

- Политика `packageRules` даёт прежний результат (существующие тесты).
- Без секретов в конфигурации.

## Change Budget

- 1 production-файл: `app/renovate/default.json`; тест — `app/test/renovate.cjs`.
- Без новых зависимостей.

## Verification

```bash
bash app/scripts/verify.sh
```

Плюс живой запуск Renovate по подключённому репо: `renovate/artifacts` на групповом PR — success.

## Done When

- [x] Тест подтверждает `npmrc` с `allow-remote=all` и `npmrcMerge: true` в итоговой политике.
- [x] Gate worker зелёный; изменение в worker `main`.
- [x] Повторный запуск Renovate обновил lockfile группового PR без `EALLOWREMOTE`.

## Evidence — 2026-12-03

- Worker commit `f3a2e75`, merge `c87f3fb` в `main`, push выполнен; gate exit 0, новый тест
  `npm artifact updates allow registry tarballs that npm 12 treats as remote` проходит.
- Флажок rebase/retry в групповом PR отмечен, ручной запуск Renovate по одному репо — success.
  Комментария об ошибке artifacts больше нет, lockfile содержит vite 7.3.8, `verify` — success.
- Найдено попутно: в `renovate.json` этого репо осталось правило онбординга
  `matchPackageNames: ["*"], automerge: false` (opt-in automerge не выполнен), поэтому
  зелёный PR не сливается сам. Решение — за владельцем.
- Решение владельца 2026-12-03: групповой PR слит вручную (squash по проверенному head SHA),
  `verify` и `release` на `main` — success. В репо открыт PR, удаляющий правило онбординга,
  по образцу второго подключённого репо; по решению владельца слит (squash по проверенному
  SHA), `verify` и `release` на `main` — success. Automerge stable-обновлений включён.
  Закрытие security Issue по vite проверит следующий полный скан.

## Verification Evidence

- Тест: `app/test/renovate.cjs` → `npm artifact updates allow registry tarballs that npm 12
  treats as remote` проверяет `npmrc: "allow-remote=all"` и `npmrcMerge: true`.
- Gate при закрытии 2026-12-03 на worker `main` `3a5fd17` (содержит `f3a2e75`):
  `bash app/scripts/verify.sh` → exit 0, `1..230` bats, renovate-тесты все ✔,
  `OK: all configured gates passed`.
- Живой запуск Renovate: см. раздел «Evidence — 2026-12-03» выше (artifacts без
  `EALLOWREMOTE`, lockfile с vite 7.3.8, `verify` — success).
- Ревью: один проход, `NO_BLOCKING_FINDINGS`. Дифф: 1 production-файл
  `app/renovate/default.json` и тест, в пределах `Change Budget`.

[Short summary](../short/03-12-26-app-renovate-npm-allow-remote.md)
