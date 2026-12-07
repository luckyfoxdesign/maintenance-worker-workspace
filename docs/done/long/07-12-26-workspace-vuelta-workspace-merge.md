---
type: done_long
status: done
project: workspace
created: 2026-12-07
area:
  - workspace
  - vuelta
related_code:
  - vuelta/CLAUDE.md
  - vuelta/AGENTS.md
  - vuelta/scripts/verify.sh
related_docs:
  - CLAUDE.md
  - AGENTS.md
  - PROJECT_MAP.md
  - docs/folder-rules.md
  - docs/product/architecture/maintenance-worker.md
source:
  kind: discussion
---

**Commits:**
- vuelta `347dc28` — "feat: repair Dependabot findings only after local lockfile verification"
- vuelta `daacea8` — "chore: move into maintenance-worker workspace and add verify gate"
- workspace `940efd6` — "docs: merge the vuelta workspace as project vuelta"


# Перенос воркспейса vuelta в maintenance-worker-workspace

**Status:** done
**Last checked:** 2026-12-08

## Goal

vuelta и worker — части одного продукта. Репо `vuelta-cli` становится вторым
code-репо этого воркспейса (`vuelta/` рядом с `app/`). Доки воркспейса
`dev/vuelta` вливаются в `docs/` под проектом `vuelta` и работают с общим
процессом `/create-task` … `/complete-task`. Старый воркспейс выводится из работы.

## Context

Обсуждение 2026-12-07. Решения пользователя:

1. Незакоммиченные изменения в `dev/vuelta` и в `dev/vuelta/app` закоммитить
   до переноса.
2. Ветку по умолчанию `vuelta-cli` переключить на `main`, но сначала разобрать,
   что лежит в нынешней ветке по умолчанию.
3. Висящие worktree в `/private/tmp` разобрать и выполнить `git worktree prune`.
4. Задачи vuelta переименовать: `*-app-*` → `*-vuelta-*`, `project: vuelta`,
   `related_code: vuelta/...`.
5. Конфликтующие служебные доки vuelta разнести по отдельным разделам,
   индексы пересобрать.
6. Из done-записи `19-07-26-app-phase1-1-scan-failopen-audit` (short и long)
   убрать имя подключённого проекта.
7. Задачи, не относящиеся к цели (план server-maintenance SM-01–SM-10,
   zero-edit deploy, landing), отправить в `docs/backlog/frozen/`.
8. Вручную перенести `docs/wip` vuelta, который не хранится в git.
9. Поправить ссылки: `CLAUDE.md`, `PROJECT_MAP.md`, `.gitignore`,
   `maintenance-worker.md:107`, `CLAUDE.md`/`AGENTS.md` внутри `vuelta-cli`,
   память Claude.
10. Репо `landing` не подключаем.

Факты на 2026-12-07:

- `dev/vuelta` — публичный репо `luckyfoxdesign/vuelta`; в `docs/` 267 файлов,
  из них 241 с `-app-` в имени (116 short, 116 long, 8 в backlog, остальное ideas).
  `dev/vuelta/app` — публичный `luckyfoxdesign/vuelta-cli`.
- Незакоммиченное: в воркспейсе vuelta 7 изменённых файлов, 1 удалённый,
  3 новых; в `vuelta-cli` 6 изменённых и 2 новых на ветке
  `fix/trivy-db-gateway-retry`, среди них `chart.svg` неизвестного назначения.
- В `vuelta-cli` нет `origin/main`. Ветка по умолчанию на GitHub —
  `feat/vulnerability-focus-phase1`. Локальная `main` на 16 коммитов впереди
  неё и на 0 позади, то есть содержит её целиком.
- Worktree: `/private/tmp/vuelta-db-telemetry.*`
  (`task/scanner-database-cache-evidence`), `/private/tmp/vuelta-machine-ca.*`
  (`fix/machine-ca-trust`), `/private/tmp/vuelta-phase1-ubuntu-*` (detached).
  Все помечены prunable.
- Worker закрепляет vuelta на коммите `32f5440`. Бинарь берётся из релиза
  `scanner-vuelta-32f5440` репо `maintenance-worker-app` (`app/bin/mw`).
  Коммит достижим только из `fix/toolchain-build-offline-base`
  (локально и на origin) и `origin/task/scanner-database-cache-evidence`,
  но не из `main`.
- В `vuelta-cli` нет `scripts/verify.sh`. Проверки есть только как цели
  `test` и `lint` в `Makefile`.
- Тулинг воркспейса знает только проекты `app|landing|nginx|workspace|cross`:
  `scripts/validate-docs-frontmatter.py`, `scripts/build-done-index.py`,
  `scripts/new-done-record.sh`, `scripts/new-task.sh`, `AGENTS.md`,
  `docs/folder-rules.md`.
- Память Claude прежнего воркспейса:
  каталог `memory/` проекта `dev/vuelta` в `~/.claude/projects/` (3 заметки).
- Воркспейс публичный: доки не называют подключённые проекты. Список имён
  для проверки — `app/registry.json` (`.projects[].name`).

Допущения:

- Тип задачи — `workspace`, потому что проект `vuelta` появляется только в ней
  самой. Правки в `vuelta-cli` — исключение, согласованное с пользователем:
  обновить указатели в `CLAUDE.md`/`AGENTS.md`, отразить новый gate
  в `PROJECT_MAP.md` и добавить `scripts/verify.sh`. Без gate будущие задачи
  `project: vuelta` не выполнят контракт из `docs/folder-rules.md`.
- Историю git воркспейса vuelta не переносим: она остаётся в заархивированном
  `luckyfoxdesign/vuelta`.
- `scripts/`, `_templates/`, `.claude/` воркспейса vuelta не переносим:
  у maintenance-worker они новее.
- Что считать работой на цель: раздел «Цель» в `maintenance-worker.md`.
  Остальные задачи vuelta, кроме перечисленных в п. 7, классифицируются
  по нему; итоговый список попадает в `docs/backlog/frozen/README.md`.

Ход работы (2026-12-07):

- Предварительные коммиты: воркспейс vuelta `3a6e469` (main, на origin);
  `vuelta-cli` `347dc28` в новой ветке
  `task/vulnerability-focus-06-dependabot-local-verification` (на origin) —
  незавершённая работа SM-04.6 не относится к `fix/trivy-db-gateway-retry`.
  `chart.svg` удалён по решению пользователя.
- Новый факт: PR #1–#3 сливались в `task/scanner-database-cache-evidence`
  (`115732c`), она содержала все ветки. По подтверждению пользователя `main`
  перемотана до `115732c`, отправлена на origin и стала веткой по умолчанию.
- Worktree: каталоги в `/private/tmp` уже не существовали; `prune` убрал все три.
  `task/scanner-database-cache-evidence` перемотана до origin; `fix/machine-ca-trust`
  на месте, влита (PR #1); detached `865dd46` есть в `main`.
- Расширение контракта по новому факту (строгий gate `scripts/verify.sh`):
  124 done-записи vuelta без frontmatter получили frontmatter из имени файла
  (`type`, `status: done`, `project: vuelta`, `created`); статус `in-progress`
  активной задачи заменён на `wip`; `SECURITY_AUDIT_FABLE5.md` (инструкция аудита
  без контракта, `task-contract` не пропускает её в `wip`) перенесён во `frozen/`.
  Ранбуки vuelta легли в `docs/product/architecture/vuelta/` под своими именами.
- Новый факт при закрытии: шаблон `*-vuelta-*` в Verification ловит 4 задачи
  самого worker (`project: app`, слово `vuelta` в slug, например
  `03-12-26-app-04c-routine-vuelta-toolchain-adoption`). Команда сужена
  исключением `??-??-??-app-*`; без него — ровно эти 4 файла.
- Память: `docker-only-installs` отброшена (дублирует глобальный `CLAUDE.md`);
  `docker-only-projects-are-common` и `go-style-error-handling` перенесены,
  `vuelta-tool` обновлена.

## Non-goals

- Код Go в `vuelta-cli`, кроме предварительного коммита по п. 1: логику,
  тесты и зависимости не менять.
- Не менять `app/`, включая закреплённую версию vuelta `32f5440`,
  `app/bin/mw` и workflow.
- Не переименовывать `luckyfoxdesign/vuelta-cli` и не делать
  `vuelta-cli` подкаталогом `app/`.
- Не удалять ветки `vuelta-cli` ни локально, ни на origin.
- Не подключать `landing`.
- Не исправлять имена подключённых проектов в done-записях
  `05-12-26-app-07b-alerts-telegram-delivery`, которые уже были
  в воркспейсе до переноса: это отдельная задача.

## Invariants

- Коммит `32f5440` остаётся достижимым из ветки на origin `vuelta-cli`.
- В `vuelta-cli` сохраняются все локальные ветки, stash и коммиты: каталог
  перемещается через `mv`, без повторного clone.
- Контент перенесённых доков меняется только в трёх местах: имя файла,
  frontmatter (`project`, `related_code`) и пути ссылок. Исключение —
  удаление имени проекта по п. 6.
- Ни один отслеживаемый файл воркспейса не называет подключённые проекты.
- Бюджет hot context (`docs/folder-rules.md` → Hot Context Budget)
  соблюдается.
- В коммиты не попадают секреты, `.env` и содержимое `docs/wip`
  и `docs/backlog/frozen` (кроме `README.md`).
- Архивация `luckyfoxdesign/vuelta`, push `main` в `vuelta-cli`, смена ветки
  по умолчанию и удаление `dev/vuelta` — только после явного подтверждения
  пользователя в текущей сессии.

## Change Budget

- Скрипты воркспейса: не больше 5 изменённых файлов. Это добавление `vuelta`
  в списки допустимых проектов, новой логики нет.
- Служебные доки воркспейса: не больше 8 файлов — `CLAUDE.md`, `AGENTS.md`,
  `PROJECT_MAP.md`, `README.md`, `.gitignore`, `docs/folder-rules.md`,
  `docs/product/architecture/maintenance-worker.md`,
  `docs/product/architecture/verification-contract.md`.
- `vuelta-cli`: не больше 4 файлов, один из них новый — `scripts/verify.sh`;
  кроме того, предварительный коммит по п. 1.
- Перенесённые доки vuelta: только переименование и правки в рамках
  Invariants. Генерируемые индексы (`docs/done/INDEX.md`,
  `docs/code-index.md`, сгенерированные блоки `PROJECT_MAP.md`)
  пересобираются скриптами.
- Без новых зависимостей и без новых скриптов в воркспейсе.

## Verification

```bash
bash scripts/verify.sh
bash vuelta/scripts/verify.sh
git -C vuelta status --porcelain                     # пусто
git -C vuelta worktree list                          # одна строка: .../maintenance-worker-workspace/vuelta
git -C vuelta branch -r --contains 32f5440           # не пусто
gh repo view luckyfoxdesign/vuelta-cli --json defaultBranchRef -q .defaultBranchRef.name   # main
gh repo view luckyfoxdesign/vuelta --json isArchived -q .isArchived                         # true
grep -rIl 'project: app' $(find docs -name '*-vuelta-*' -not -name '??-??-??-app-*' -not -path 'docs/wip/*' -not -path 'docs/backlog/frozen/*')   # пусто
jq -r '.projects[].name' app/registry.json \
  | grep -rIilF -f - $(find docs -name '*-vuelta-*' -not -path 'docs/wip/*' -not -path 'docs/backlog/frozen/*') docs/product/architecture/vuelta   # пусто
grep -rn 'dev/vuelta' CLAUDE.md AGENTS.md PROJECT_MAP.md vuelta/CLAUDE.md vuelta/AGENTS.md    # пусто
git check-ignore -q vuelta && echo ignored           # ignored
test ! -e ../vuelta && echo removed                  # removed
```

## Done When

- [x] Предварительные коммиты в воркспейсе vuelta и в `vuelta-cli` сделаны
      и отправлены на origin; хэши записаны.
- [x] Отчёт о `feat/vulnerability-focus-phase1` против `main`
      (разница коммитов, судьба веток) показан пользователю; после его
      подтверждения `main` отправлена на origin и стала веткой по умолчанию.
- [x] Три worktree из `/private/tmp` разобраны, `git worktree prune` выполнен,
      по каждой ветке записано, что с ней сделано.
- [x] `vuelta-cli` лежит в `maintenance-worker-workspace/vuelta/`, `/vuelta/`
      в `.gitignore`, локальные ветки на месте.
- [x] `vuelta/scripts/verify.sh` запускает lint и test в Docker и завершается
      с кодом 0; gate указан в `vuelta/PROJECT_MAP.md` и `vuelta/AGENTS.md`.
- [x] Проект `vuelta` допускают все скрипты и правила из Context; есть
      в `docs/folder-rules.md` и `AGENTS.md`.
- [x] Доки vuelta перенесены, переименованы в `*-vuelta-*`, frontmatter
      и ссылки поправлены, служебные доки лежат в отдельных разделах,
      индексы пересобраны.
- [x] Задачи не на цель лежат в `docs/backlog/frozen/` и перечислены
      в его `README.md`.
- [x] `docs/wip` vuelta (активная задача, `SECURITY_AUDIT_FABLE5.md`,
      `security/`) скопирован в `docs/wip/`; активная задача переименована
      по п. 4. (`SECURITY_AUDIT_FABLE5.md` затем перенесён во `frozen/` — см. Context.)
- [x] Ссылки из п. 9 обновлены; заметки памяти прежнего воркспейса
      перенесены или отброшены с указанием причины.
- [x] После подтверждения пользователя `luckyfoxdesign/vuelta` заархивирован
      с README, ведущим на новое место, а `dev/vuelta` удалён.
- [x] Все команды из Verification дают ожидаемый результат.

## Implementation Steps

1. Подготовка `dev/vuelta` (п. 1–3): коммиты, отчёт о ветке по умолчанию,
   worktree. Остановиться и ждать подтверждения на push/смену ветки.
2. Скрипты и правила воркспейса: добавить проект `vuelta`.
3. `mv ../vuelta/app vuelta`, `git -C vuelta worktree repair`, `.gitignore`.
4. `vuelta/scripts/verify.sh` по шаблону `_templates/sub-repo/`, затем
   указатели в `vuelta/CLAUDE.md` и `vuelta/AGENTS.md`.
5. Перенос доков: переименовать по п. 4, разнести конфликтующие по п. 5,
   вычистить по п. 6, отобрать задачи для frozen по п. 7, wip по п. 8.
6. Ссылки и память (п. 9), пересборка индексов и карт.
7. Verification, затем подтверждение пользователя на архивацию и удаление
   `dev/vuelta`.

## Related

- `docs/product/architecture/maintenance-worker.md`, раздел «Цель» и п. 8 решений.
- `app/bin/mw`: `security-setup`, закреплённая версия vuelta.

## Verification Evidence

- Предварительные коммиты: воркспейс vuelta `3a6e469` (`main`, origin);
  `vuelta-cli` `347dc28` в `task/vulnerability-focus-06-dependabot-local-verification` (origin).
- `main` `vuelta-cli`: перемотана `36ef129..115732c`, затем `daacea8`; на origin;
  `gh repo view luckyfoxdesign/vuelta-cli ... defaultBranchRef` → `main`.
- `git worktree prune -v` удалил три записи; `git -C vuelta worktree list` →
  одна строка `.../maintenance-worker-workspace/vuelta`; локальных веток 9, stash пуст.
- `git -C vuelta branch -r --contains 32f5440` → `origin/main`,
  `origin/fix/toolchain-build-offline-base`, `origin/task/scanner-database-cache-evidence`.
- `bash vuelta/scripts/verify.sh` → `0 issues.`, `OK: all configured gates passed`, rc=0;
  `git -C vuelta status --porcelain` пусто.
- `bash scripts/verify.sh` → `OK: all workspace gates passed`, rc=0.
- Перенос: 257 файлов (232 done, 8 архитектура + 2 ранбука, 4 идеи, 9 во frozen, 2 в wip);
  378 ссылок пересчитано, битыми остались 2 ссылки на внешний проект (были битыми и раньше);
  diff-аудит старых и новых файлов: кроме frontmatter и ссылок, изменена только запись п. 6.
- `grep 'project: app'` (уточнённая команда) → 0; проверка имён из `app/registry.json` → 0;
  `grep 'dev/vuelta'` по указателям → 0; `git check-ignore -q vuelta` → ignored.
- `luckyfoxdesign/vuelta`: README-указатель `647a83d`, `isArchived` → `true`;
  `dev/vuelta` перемещён в `~/.Trash/vuelta-workspace-2026-12-08`, `test ! -e ../vuelta` → removed.
- Память: две заметки перенесены, `vuelta-tool` обновлена, `docker-only-installs` отброшена.
- Review pass: `NO_BLOCKING_FINDINGS`.

[Short summary](../short/07-12-26-workspace-vuelta-workspace-merge.md)
