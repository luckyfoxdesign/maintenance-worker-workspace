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
  - app/ROUTINE.md
source:
  kind: observation
related_docs:
  - app/SECURITY-SCAN.md
  - docs/runbook-prod.md
---

# Принять vuelta без forced pull: package Issue в routine доходит до fix-PR

**Status:** todo, ждёт исправления в vuelta
**Last checked:** 2026-12-03

## Goal

Worker использует версию vuelta, которая собирает repair toolchain без обращения к
Docker Hub и с CA прокси, и package Issue в облачной routine доходит до fix-PR или до
`needs-human` по причине, не связанной с инфраструктурой.

## Context

- Выделено из `03-12-26-app-04b-routine-vuelta-fix-environment`: причина
  `package_environment_unavailable` установлена — vuelta собирает образ toolchain с
  `docker build --pull`, директивой `# syntax=docker/dockerfile:1.7` и без CA машины;
  то же для сборки egress proxy. `MW_BASE_IMAGES` эту сборку не покрывает.
- Исправление — в vuelta: её bug `03-12-26-app-toolchain-build-forced-pull`
  (workspace vuelta). Эта задача начинается только после того, как исправленная версия
  vuelta принята и выпущена.
- Worker закрепляет бинарь vuelta: тег релиза-зеркала, имя кэша и sha256 в
  `security_engine` (`app/bin/mw`); принятие новой версии повторяет схему PR #8.

## Non-goals

- Не менять TLS verification, pinned images, ограничения контейнеров и egress.
- Не давать проекту право задавать CA или образы инструментов.
- Не подделывать кэш-теги образов vuelta и не патчить бинарь в worker.
- Не менять Issues вручную, кроме одного requeue выбранной package Issue.

## Invariants

- Сканер закреплён: релиз-зеркало worker и sha256 в `app/bin/mw` меняются вместе.
- Secrets и сырые логи не публикуются.
- Полный gate worker зелёный на SHA, который уходит в `main`.

## Change Budget

- Не больше 2 production-файлов в worker (`app/bin/mw`, `app/ROUTINE.md`) и тесты к ним.
- Без новых зависимостей и абстракций.

## Verification

```bash
bash app/scripts/verify.sh
```

Плюс прогон routine по одной package Issue после requeue; результат (fix-PR или
`needs-human` с причиной) записан в задаче.

## Implementation Steps

1. Проверить, что исправление vuelta принято, и взять SHA и checksum её linux/amd64 бинаря.
2. Зеркалировать бинарь в релиз worker, обновить тег, имя кэша и sha256 в `app/bin/mw`;
   убрать из `app/ROUTINE.md` примечание о forced pull.
3. Gate worker, PR и слияние по `docs/runbook-prod.md`.
4. Requeue одной package Issue и один прогон routine.

## Done When

- [ ] `app/bin/mw` закрепляет исправленную версию vuelta, релиз-зеркало и checksum совпадают.
- [ ] Одна package Issue после requeue доходит до fix-PR или до `needs-human` по
  причине, не связанной с инфраструктурой.
- [ ] Команды из `Verification` проходят.
- [ ] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [ ] Дифф в пределах `Change Budget`.
- [ ] Ревью проходило не больше одного раза.

## Stop Conditions

- Исправление vuelta ещё не выпущено — не начинать.
- Решение требует ослабить TLS, egress или ограничения контейнеров — остановиться.
- Новая причина в коде vuelta — вынести в её workspace.
- Нужен платный Docker Hub или новые секреты — решение владельца.

## Related

- `03-12-26-app-04b-routine-vuelta-fix-environment` — установление причины.
- `03-12-26-app-04-routine-scanner-ca-adoption` — схема принятия версии vuelta (PR #8).
