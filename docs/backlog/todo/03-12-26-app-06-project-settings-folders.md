---
type: task
status: todo
project: app
created: 2026-12-03
area:
  - routine
  - onboarding
related_code:
  - app/registry.json
  - app/ROUTINE.md
  - app/routine/setup.sh
  - app/bin/mw
  - app/scripts/verify.sh
source:
  kind: discussion
related_docs:
  - docs/runbook-prod.md
  - docs/product/architecture/maintenance-worker.md
---

# Своя папка настроек для каждого подключённого проекта и новые промпты routines

**Status:** todo, not started
**Last checked:** 2026-12-03

## Goal

У каждого проекта из registry есть папка `app/projects/<name>/` с его настройками cloud
routine: промпт ровно в том виде, в каком он сохранён на claude.ai, переменные окружения,
расписание и Setup script. Внутри задачи промпты всех routines обновляются из этих папок,
и каждая routine присылает heartbeat. Настройки перестают жить только в интерфейсе
claude.ai, где их не видно и нельзя сравнить с кодом.

## Context

- Решение владельца 2026-12-03: «под каждый внедрённый проект нужна своя папка с
  настройками, в рамках неё и обновим промпты». Задача заменяет
  `03-12-26-app-06-routine-queue-prompt-rollout` и забирает шаги промптов, heartbeat и
  `MAINTENANCE_ROUTINE_SCHEDULES` из `03-12-26-app-01-maintenance-alerts-activation`.
- Сейчас настройки разбросаны: `registry.json` (имя, repos, день, `scan_targets`),
  шаблон промпта в `app/ROUTINE.md` → `## Prompt` с ручной подстановкой `<project>` и
  `<worker>`, Setup wrapper собирается командой из `ROUTINE.md` → «Prepare the Setup
  script», `MW_BASE_IMAGES` вписывается руками в диалог окружения, routine ID — Actions
  variables `ROUTINE_ID_<NAME>`, расписание — только в UI routine.
- Routine не читает промпт из git: она работает по копии, сохранённой в её настройках.
  Код `mw queue` уже в `origin/main` worker (локальный `main` совпадает с `origin/main`
  на 2026-12-03), поэтому новый промпт можно сохранять без отдельного push.
- Actions variables содержат routine ID для трёх проектов, а в registry их два. Третью
  routine владелец либо выключает, либо подключает проект отдельной задачей.
- 2026-12-03, задача 04: окружению routine нужен домен
  `pkg-containers.githubusercontent.com` в **Allowed domains** (blob-хост базы Trivy на
  `ghcr.io`, его нет в стандартном allowlist). Сетевые настройки окружения тоже входят в
  `routine.json`.
- 2026-12-03, задача 04: `MW_BASE_IMAGES` должен включать не только `FROM` проекта, но и
  базовые образы инструментов vuelta для его стека (для npm — `node:22-bookworm-slim` из
  `scanner-images/node-ncu.Dockerfile`), иначе `vuelta fix` в облаке падает на 429 Docker
  Hub и на TLS npm. Генерация должна выводить этот список из стека целей registry.
  Отдельный вариант снижения зависимости от Docker Hub — `--registry-mirror` для `dockerd`
  в `routine/setup.sh` (`mirror.gcr.io` входит в стандартный allowlist через `*.gcr.io`);
  проверить отдельно, в задачу не входит без подтверждения.
- Предположение о составе папки: `routine.json` (имя routine, repos, `MW_BASE_IMAGES`,
  network access и allowed domains,
  день и UTC-время запуска, имя variable с routine ID, `enabled`), `prompt.txt` и
  `setup.sh` — сгенерированные из шаблонов файлы, которые копируются в claude.ai.
- Имена проектов, ID routines и ссылки на сессии — только в приватном `app/`, не в
  публичных docs.

## Non-goals

- `registry.json` остаётся единственным allowlist проектов: папка его не дублирует и не
  заменяет; repos берутся из registry.
- Не менять логику промпта, skill `fix-dependency`, `mw scan/claim/guard/publish/queue`.
- Не хранить в папке секреты: API-токены routines остаются в Actions secrets.
- Не создавать новые routines и не подключать проекты.

## Invariants

- Набор папок `app/projects/*` совпадает с проектами registry; лишняя или
  отсутствующая папка валит `app/scripts/verify.sh`.
- Сгенерированные `prompt.txt` и `setup.sh` совпадают с шаблонами (`app/ROUTINE.md`,
  `app/routine/setup.sh`) и `routine.json`; расхождение валит verify.
- Сохранение промпта и **Run now** в каждой routine — после подтверждения владельца в сессии.
- `MAINTENANCE_ROUTINE_SCHEDULES` выводится из `routine.json` с реальным UTC-якорем,
  подтверждённым владельцем, а не из `registry.day`.

## Change Budget

- Не больше 3 production-файлов кода: `app/bin/mw` (команда генерации и проверки),
  `app/scripts/verify.sh`, `app/ROUTINE.md`. Папки проектов, тесты и docs не считаются.
- Без новых зависимостей и workflows.

## Verification

```bash
bash app/scripts/verify.sh
gh variable list -R luckyfoxdesign/maintenance-worker-app
app/bin/mw maintenance-alerts --dry-run
```

Новые bats-тесты: генерация даёт тот же промпт, что ручная подстановка по `ROUTINE.md`;
verify падает на лишней или отсутствующей папке и на устаревшем `prompt.txt`.
Ожидаемо в dry-run alerts: ни одна routine не `unknown/unmonitored`.

## Done When

- [ ] У каждого проекта registry есть `app/projects/<name>/` с `routine.json`, `prompt.txt`, `setup.sh`.
- [ ] Тесты на генерацию и проверку расхождений проходят.
- [ ] В каждой routine сохранён промпт из её папки, выполнен **Run now**, в health Issue
  worker есть пара start/finish heartbeat.
- [ ] `MAINTENANCE_ROUTINE_SCHEDULES` содержит каждый проект registry; dry-run alerts не
  показывает `unknown/unmonitored`.
- [ ] Решение по третьей routine записано в приватном evidence.
- [ ] `app/ROUTINE.md` и `docs/runbook-prod.md` описывают новую процедуру.
- [ ] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [ ] Дифф в пределах `Change Budget`.

## Implementation Steps

1. Описать формат `routine.json` и заполнить его для каждого проекта; время запуска и
   `MW_BASE_IMAGES` сверить с настройками routine вместе с владельцем.
2. Команда `mw` генерирует `prompt.txt` и `setup.sh`; verify проверяет актуальность.
3. Тесты, gate, merge в worker `main` по pre-deploy процедуре.
4. С владельцем: сохранить промпты, Run now, дождаться heartbeat.
5. Выставить `MAINTENANCE_ROUTINE_SCHEDULES`, обновить runbook.
