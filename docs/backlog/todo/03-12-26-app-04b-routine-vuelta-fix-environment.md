---
type: task
status: todo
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

# `vuelta fix` в облачной routine: package Issue доходит до fix-PR

**Status:** todo, not started
**Last checked:** 2026-12-03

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

- [ ] Причина `package_environment_unavailable` установлена и устранена или вынесена.
- [ ] Одна package Issue после requeue доходит до fix-PR или до `needs-human` по
  причине, не связанной с инфраструктурой.
- [ ] Команды из `Verification` проходят.
- [ ] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [ ] Дифф в пределах `Change Budget`.
- [ ] Ревью проходило не больше одного раза.

## Stop Conditions

- Решение требует ослабить TLS, egress или ограничения контейнеров — остановиться.
- Причина в коде vuelta — вынести в её workspace, не патчить бинарник в worker.
- Нужен платный Docker Hub или новые секреты — решение владельца.

## Related

- `03-12-26-app-04-routine-scanner-ca-adoption` — база Trivy в облаке.
- `03-12-26-app-renovate-npm-allow-remote` — Renovate-путь обновления пакетов.
