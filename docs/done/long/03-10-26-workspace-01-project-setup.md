---
type: done_long
status: done
project: workspace
created: 2026-10-03
area:
  - workspace
  - docs
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - PROJECT_MAP.md
  - docs/runbook-local.md
  - docs/runbook-prod.md
---

**Commits:**
- workspace `59a452d` — "feat: set up workspace for maintenance-worker"

# Настроить workspace под maintenance-worker

**Status:** done
**Last checked:** 2026-10-03

## Goal

Workspace описывает maintenance-worker, а не шаблон: плейсхолдеры заменены, единственный code repo — `app/` с кодом worker'а, runbooks соответствуют тому, где и как работает worker.

## Context

- Workspace создан из llm-settings-template. В `CLAUDE.md`, `AGENTS.md`, `PROJECT_MAP.md`, `README.md` и runbooks остались `[project-name]`, репо `app/`, `landing/`, `nginx/` и инструкции про деплой на VPS.
- Архитектура — `docs/product/architecture/maintenance-worker.md`. Код worker'а — приватный репо в `app/` (GitHub `luckyfoxdesign/maintenance-worker-app`), его создаёт задача `03-10-26-app-02-worker-repo-and-registry`.
- Worker не деплоится на серверы: он работает в GitHub Actions (Renovate, скан уязвимостей) и в Claude routines.
- Репо workspace публичный: в docs нельзя писать имена приватных проектов и содержимое registry.
- Скрипты workspace (`new-task.sh`, валидаторы, `task-branch.sh`) принимают `project: app|landing|nginx|workspace|cross`; `app` подходит без изменений.

## Non-goals

- Не менять скрипты workspace и допустимые значения `project`.
- Не создавать `app/` — это задача `03-10-26-app-02-worker-repo-and-registry`.
- Не трогать задачи и done-записи, пришедшие из шаблона.

## Invariants

- `AGENTS.md` ≤ 180 строк и 8 KB, `CLAUDE.md` ≤ 60 строк и 3 KB, `PROJECT_MAP.md` ≤ 200 строк и 7 KB.
- `AGENTS.md` остаётся единственным источником алгоритма задач.
- В docs нет имён приватных проектов, токенов и путей к ним.

## Change Budget

- Не больше 7 изменённых файлов workspace, новых — 0.
- Без новых скриптов и зависимостей.

## Verification

```bash
bash scripts/verify.sh
! grep -n -e '\[project-name\]' -e '\[your-server-alias\]' CLAUDE.md AGENTS.md PROJECT_MAP.md README.md docs/runbook-local.md docs/runbook-prod.md
```

## Implementation Steps

1. Заменить `[project-name]` на `maintenance-worker` в корневых docs и runbooks.
2. В `PROJECT_MAP.md`, `CLAUDE.md`, `AGENTS.md` и `README.md` оставить один code repo — `app/` с кодом worker'а; убрать `landing/` и `nginx/`.
3. `docs/runbook-local.md`: Docker-команды `app/` и запуск `mw` на хосте (bash, git, gh, jq).
4. `docs/runbook-prod.md`: где работает worker (GitHub Actions, Claude routines), секреты `RENOVATE_TOKEN`, `SECURITY_TOKEN`, `ROUTINE_TOKEN_<PROJECT>` и их ротация, ручные шаги подключения проекта; без деплоя на серверы.
5. Прогнать команды из `Verification`.

## Done When

- [x] Команды из `Verification` проходят.
- [x] Docs workspace описывают maintenance-worker с одним code repo `app/`.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Дифф в пределах `Change Budget`.
- [x] Ревью проходило не больше одного раза.

## Related

- Architecture: `docs/product/architecture/maintenance-worker.md`
- Следующая задача: `03-10-26-app-02-worker-repo-and-registry.md`

## Verification Evidence

- `Verification`: `bash scripts/verify.sh` завершился с exit 0 и `OK: all workspace gates passed` (context-budget, flow-duplication, docs-frontmatter, task-contract). `! grep -n -e '\[project-name\]' -e '\[your-server-alias\]' …` по шести файлам — exit 0, совпадений нет; до изменений тот же grep находил плейсхолдеры в 19 строках.
- Один code repo `app/`: после `59a452d` `landing` и `nginx` встречаются в шести файлах только в перечислении допустимых `project` (`AGENTS.md:26,43,54`, `README.md:93`), которое защищает Non-goal. Дерево, таблицы, Grep-примеры и секции карты содержат только `app/`. Остатков шаблона (`[user]`, `[domain]`, `TEMPLATE`, `VPS`) нет: grep — exit 1.
- Runbooks: `docs/runbook-prod.md` описывает GitHub Actions `app/` и Claude routines, три секрета с правами и ротацией, подключение и отключение проекта, без SSH и деплоя на серверы. `docs/runbook-local.md` — Docker-команды `app/` и `mw` на хосте.
- Инварианты: `CLAUDE.md` 54 строки / 2688 B, `AGENTS.md` 88 / 7381 B, `PROJECT_MAP.md` 64 / 2434 B. Flow-duplication: `OK: 11 rules live`. Grep по именам приватных проектов, slug приватного репо и форме токенов в шести файлах — совпадений нет.
- Change Budget: `59a452d` — 6 изменённых файлов, 126 вставок, 175 удалений; новых файлов, скриптов и зависимостей нет.
- Ревью: один проход по контракту, решение не вмешиваться — `NO_BLOCKING_FINDINGS`; второго прохода не было.
- Решение пользователя на старте: workspace живёт в отдельной папке `dev/maintenance-worker-workspace/`, код остаётся в `app/`. Переименование локальной папки, GitHub-репо и папки auto-memory делает пользователь вне задачи.
- Вне объёма по согласованному плану: `docs/folder-rules.md:3` и `docs/product/architecture/verification-contract.md:61` по-прежнему приводят `landing/` и `nginx/` как примеры.

[Short summary](../short/03-10-26-workspace-01-project-setup.md)
