---
type: task
status: todo
project: app
created: 2026-12-08
area:
  - routine
  - onboarding
related_code:
  - app/bin/mw
  - app/test/mw.bats
  - app/projects
related_docs:
  - docs/runbook-prod.md
  - app/ROUTINE.md
source:
  kind: observation
---

# `mw doctor` ловит отставание `base_images` от строк `FROM`

**Status:** todo, not started
**Last checked:** 2026-12-08

## Goal

`mw doctor <name>` сравнивает `base_images` из `projects/<name>/routine.json` со строками
`FROM` в Dockerfile проекта на default-ветке. Если образа из `FROM` нет в `base_images`,
doctor печатает `fail base-images` и следующий шаг. Найденное отставание исправлено, и
live `mw doctor` по всем проектам не показывает `fail base-images`.

## Context

- Найдено 2026-12-08 dry-run'ом `mw connect` (задача `04l`) против реальных репо. У одного
  подключённого проекта в `base_images` записан старый тег тестового образа, а в его
  `Dockerfile*` на default-ветке уже стоит новый. Имя проекта в публичные docs не пишем:
  его покажет сама новая проверка.
- Причина: Renovate обновляет теги в `FROM`, а `routine.json` и сгенерированный `setup.sh`
  (`MW_BASE_IMAGES`) правятся руками. Отставание повторится после каждого обновления
  базового образа.
- Почему это важно: Setup и bootstrap перетегируют с proxy CA только образы из
  `MW_BASE_IMAGES`. Новый тег из `FROM` остаётся без CA, поэтому Node-инструменты внутри
  него в сессии рутины могут упасть на TLS.
- Зависит от `08-12-26-app-04l-mw-connect`: оттуда берётся `repo_base_images` (чтение
  `FROM` по REST, пропуск имён стадий, `scratch` и образов, закреплённых по digest).
- Правило сравнения: каждый образ, найденный в `FROM`, должен быть в `base_images`. Лишние
  записи в `base_images` допустимы: у проекта могут быть образы не из `Dockerfile*`,
  например из compose verify. `FROM` с переменной → `skip base-images`.
- Исправление отставания в `projects/<name>/` вступает в силу только после того, как
  владелец заново загрузит `setup.sh` в окружение рутины и обновит переменную
  `MW_BASE_IMAGES` в claude.ai. Doctor этого не видит, поэтому шаг `next:` его называет.
- Допущение: автоматическую синхронизацию `base_images` (запись из doctor, workflow или
  Renovate) в этой задаче не делаем: doctor остаётся только читающим. Это отдельная идея,
  если ручное исправление начнёт мешать.

## Non-goals

- Не делать запись из `mw doctor`: он остаётся read-only (только GET и чтение файлов).
- Не менять формат `routine.json` и правила `ROUTINE_PROBLEMS`.
- Не менять вывод и коды выхода существующих проверок doctor, а также поведение `mw connect`,
  `mw add` и `routine-config`.
- Не трогать рутины в claude.ai, секреты, переменные GitHub, Telegram и
  `MAINTENANCE_ROUTINE_SCHEDULES`.
- Не писать имена подключённых проектов и содержимое реестра в публичные docs.

## Invariants

- Doctor делает ноль записей: в GitHub-логе тестов нет `--method` и `-X`.
- Новая проверка печатает одну строку в формате `<ok|fail|wait|skip> base-images <detail>`,
  а после `fail` — `  next: <действие>`. Exit-коды doctor: `0`, `1`, `3`, как сейчас.
- `base-images` в состоянии `ok` никогда не скрывает ошибку чтения: недоступный репо или
  Dockerfile дают `fail` с причиной.
- Если `projects/<name>/` невалиден (`files` = `fail`), `base-images` печатается как `skip`.
- `bin/mw routine-config --check` после исправления данных чист.

## Change Budget

- Production-файлы: не больше 3 — `app/bin/mw`, `app/ROUTINE.md`, `docs/runbook-prod.md`.
  Плюс данные одного проекта: его `app/projects/<name>/routine.json` и перегенерированный
  `setup.sh`.
- Тесты: `app/test/mw.bats` и фикстуры.
- 0 новых зависимостей и скриптов. Не больше 1 нового хелпера: сравнение использует
  `repo_base_images` из `04l`.

## Verification

```bash
bash app/scripts/verify.sh
bash scripts/verify.sh
app/bin/mw doctor
```

Последняя команда — live и только читающая; в её выводе по проектам нет `base-images` в
`fail`. Подробности по одному проекту — `app/bin/mw doctor <name>`.

Bats-покрытие (stub `gh`):

- `FROM` совпадает с `base_images` → `ok base-images`;
- в `base_images` есть лишний образ не из `FROM` → `ok`;
- новый тег в `FROM`, старый в `base_images` → `fail base-images` с перечнем недостающих и
  `next:` (правка `routine.json`, `mw routine-config <name>`, повторная загрузка `setup.sh`
  и `MW_BASE_IMAGES` в claude.ai);
- `FROM ${BASE}` → `skip base-images`;
- Dockerfile не читается → `fail` с причиной, не `ok`;
- невалидный `projects/<name>/` → `skip base-images`;
- ноль записей в GitHub-логе.

## Done When

- [ ] `bash app/scripts/verify.sh` зелёный, bats-случаи из Verification есть и проходят.
- [ ] `bash scripts/verify.sh` в workspace зелёный.
- [ ] `base_images` отставшего проекта исправлен, `setup.sh` перегенерирован,
  `routine-config --check` чист.
- [ ] Live `app/bin/mw doctor` не показывает `base-images` в `fail` ни у одного проекта.
- [ ] `app/ROUTINE.md` и runbook (шаг про `mw doctor`) описывают проверку `base-images` и
  ручной шаг повторной загрузки `setup.sh` и `MW_BASE_IMAGES`.
- [ ] Один проход `/review-task` без подтверждённых `blocker`/`high`.
