---
type: done_long
status: done
project: app
created: 2026-12-03
area:
  - routine
  - security-scan
related_code:
  - app/bin/mw
  - app/routine/setup.sh
  - app/ROUTINE.md
source:
  kind: observation
related_docs:
  - app/SECURITY-SCAN.md
  - docs/runbook-prod.md
---

**Commits:**
- app `48bf02e` — "fix: note that MW_BASE_IMAGES does not cover the vuelta repair toolchain"


# `vuelta fix` в облачной routine: package Issue доходит до fix-PR

**Status:** done
**Last checked:** 2026-12-04

## Goal

В облачной routine `mw security-fix` для package Issue с `fixed_versions` готовит
изменение, и Issue доходит до fix-PR или до `needs-human` по причине, не связанной с
инфраструктурой.

## Context

- Выделено из `03-12-26-app-04-routine-scanner-ca-adoption`: база Trivy в облаке уже
  скачивается (Allowed domains + CA сканера), этот остаток задачи 04 не закрыт.
- Прогоны routine 2026-12-03 по одной package Issue: preflight, bootstrap, scan, claim
  успешны; `mw security-fix` → exit 6, `package_environment_unavailable`, Issue уходит
  в `needs-human` через `publish --failed`.
- Первая диагностика `vuelta fix --verbose`: сборка образа инструментов vuelta
  (`scanner-images/node-ncu.Dockerfile`, `FROM node:22-bookworm-slim`) упала на
  `429 Too Many Requests` от Docker Hub. После добавления `node:22-bookworm-slim` в
  `MW_BASE_IMAGES` и нового Setup script ошибка та же; точная причина не снята.
- В health Issue осталась запись `start` без `finish`: агент сессии дважды выполнил
  preflight.
- Обновление того же пакета уже идёт через Renovate (исправлен EALLOWREMOTE), поэтому
  задача не блокирует основной путь для npm-пакетов, но нужна для пакетов без
  Renovate-PR и для security-фиксов вне окна Renovate.

## Non-goals

- Не менять TLS verification, pinned images, ограничения контейнеров и egress.
- Не давать проекту право задавать CA или образы инструментов.
- Не менять Issues вручную, кроме одного requeue выбранной package Issue.

## Invariants

- Сканер и его checksum закреплены; secrets и сырые логи не публикуются.
- Отсутствие нужного образа валит setup явно.
- Полный gate worker зелёный на SHA, который уходит в `main`.

## Change Budget

- Не больше 3 production-файлов в worker (`app/routine/setup.sh`, `app/ROUTINE.md`,
  `app/bin/mw`); изменения vuelta — отдельной задачей в её workspace.
- Без новых зависимостей.

## Verification

```bash
bash app/scripts/verify.sh
```

Плюс прогон routine по одной package Issue после requeue; диагностика
`vuelta fix --verbose` с зачищенным выводом, посмотренная владельцем.

## Implementation Steps

1. Снять точную причину `package_environment_unavailable` после изменения
   `MW_BASE_IMAGES` (`--verbose`, только зачищенные поля).
2. Устранить причину в окружении routine или в `routine/setup.sh`; если причина в
   vuelta — вынести в её workspace.
3. Requeue одной package Issue и прогон routine.

## Done When

- [x] Причина `package_environment_unavailable` установлена и устранена или вынесена.
- [ ] Одна package Issue после requeue доходит до fix-PR или до `needs-human` по
  причине, не связанной с инфраструктурой. — перенесено в
  `03-12-26-app-04c-routine-vuelta-toolchain-adoption` (решение владельца, см. Closure).
- [x] Команды из `Verification` проходят.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Дифф в пределах `Change Budget`.
- [x] Ревью проходило не больше одного раза.

## Stop Conditions

- Решение требует ослабить TLS, egress или ограничения контейнеров — остановиться.
- Причина в коде vuelta — вынести в её workspace, не патчить бинарник в worker.
- Нужен платный Docker Hub или новые секреты — решение владельца.

## Progress — 2026-12-03

- Причина установлена по исходникам vuelta `99e2c7b` (то же на её `main` `36ef129`),
  облачный прогон диагностики пропущен по решению владельца:
  - `internal/toolchain/build.go:244` — `docker build --pull`: базовый образ всегда
    тянется с Docker Hub, локальная CA-копия из `MW_BASE_IMAGES` не используется
    (поэтому её добавление ничего не изменило, тот же 429);
  - `# syntax=docker/dockerfile:1.7` в `scanner-images/*.Dockerfile` — ещё один pull
    с Docker Hub;
  - CA машины (`ca_certificate_file`) в сборку toolchain не передаётся, только в
    run-контейнеры: `npm install` в `RUN` не прошёл бы TLS за прокси;
  - сборка egress proxy (`internal/egress/egress.go:302`) тоже с `--pull`.
- Подделка тега `vuelta-scanner-cache:<key>` из `setup.sh` отвергнута: обходит
  `validateBuiltDefault`.
- Вынесено в vuelta: `docs/backlog/bugs/03-12-26-app-toolchain-build-forced-pull.md`.
- `app/ROUTINE.md`: уточнено, что `MW_BASE_IMAGES` не покрывает сборку toolchain vuelta.
- `bash app/scripts/verify.sh` → `OK: all configured gates passed`.
- Осталось после выпуска vuelta: зеркало бинаря и checksum в `app/bin/mw`, requeue одной
  package Issue, один прогон routine.

## Closure — 2026-12-03

- Решение владельца: разделить и закрыть. Причина установлена и вынесена в vuelta;
  принятие исправленной vuelta, requeue и прогон routine — в
  `03-12-26-app-04c-routine-vuelta-toolchain-adoption`.
- Gate при закрытии: `bash app/scripts/verify.sh` → exit 0,
  `OK: all configured gates passed`.
- Ревью (один проход): `NO_BLOCKING_FINDINGS`; дифф — 1 строка в `app/ROUTINE.md`
  (1 из 3 файлов бюджета), без зависимостей.

## Related

- `03-12-26-app-04-routine-scanner-ca-adoption` — база Trivy в облаке.
- `03-12-26-app-renovate-npm-allow-remote` — Renovate-путь обновления пакетов.

## Verification Evidence

- Причина установлена и вынесена: исходники vuelta `99e2c7b` (и `main` `36ef129`) —
  `internal/toolchain/build.go:244` `docker build --pull`, `# syntax=docker/dockerfile:1.7`
  в `scanner-images/*.Dockerfile`, CA машины не передаётся в сборку toolchain,
  `internal/egress/egress.go:302` тоже `--pull`; bug в workspace vuelta
  `docs/backlog/bugs/03-12-26-app-toolchain-build-forced-pull.md`.
- Fix-PR через routine: не выполнено здесь, перенесено в
  `03-12-26-app-04c-routine-vuelta-toolchain-adoption` (решение владельца).
- `bash app/scripts/verify.sh` → exit 0, `OK: all configured gates passed`.
- Ревью: один проход, `NO_BLOCKING_FINDINGS`.
- Бюджет: app `48bf02e` — 1 файл (`ROUTINE.md`, +1 строка), без зависимостей.

[Short summary](../short/03-12-26-app-04b-routine-vuelta-fix-environment.md)
