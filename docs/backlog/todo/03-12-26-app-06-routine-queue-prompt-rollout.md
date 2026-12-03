---
type: task
status: todo
project: app
created: 2026-12-03
area:
  - routine
  - deploy
related_code:
  - app/bin/mw
  - app/ROUTINE.md
source:
  kind: observation
related_docs:
  - docs/runbook-prod.md
  - docs/product/architecture/maintenance-worker.md
---

# Выкатить `mw queue`: push worker main и новый промпт в каждой routine

**Status:** todo, not started
**Last checked:** 2026-12-03

## Goal

Каждая cloud routine из registry берёт Issues через `bin/mw queue <project>`:
код опубликован в `origin/main` worker-репо, новый промпт из `app/ROUTINE.md`
сохранён в каждой routine, и один **Run now** на routine это подтверждает.

## Context

- `03-12-26-app-routine-queue-priority` закрыта: app `36aa783` (`mw queue`, шаг 2
  `ROUTINE.md`), локальный merge `106272b`; local `main` впереди `origin/main` на 2
  коммита, push не выполнялся. Workspace runbook `f961389`.
- Routine не читает `ROUTINE.md` из git: она работает по копии промпта, сохранённой
  в её настройках на claude.ai. Шаг 0 промпта берёт worker из `origin/main`.
- Порядок важен: сначала push, потом промпт. Старый промпт `mw queue` не вызывает,
  поэтому push безопасен для routines со старым промптом. Новый промпт без push
  падает на `bin/mw queue` и пишет `routine-health ... failure scan`.
- Push в `main` = деплой (`docs/runbook-prod.md` → Pre-Deploy Checks): gate и ревью
  исходящего диффа обязательны.
- На 2026-12-03 checkout `app/` стоит на `task/security-deployment-evidence` с
  незакоммиченными правками. Gate нужно запускать на чистом дереве именно того
  `main`, который пушится, поэтому `Verification` использует отдельный detached
  worktree. Правки другой задачи не трогаются.
- Промпт копируется целиком из `app/ROUTINE.md` → `## Prompt` с подстановкой
  `<project>` (имя из registry) и `<worker>` (абсолютный путь checkout worker в
  облачной сессии). Если в routine был более старый промпт, она одновременно получит и
  heartbeat (`routine-health`).
- Сохранение промпта в routine и Run now выполняет владелец или агент через `/schedule`,
  но только после подтверждения владельца в сессии для каждой routine.
- Пересекается с шагом 3 задачи `03-12-26-app-01-maintenance-alerts-activation`
  (сохранить промпт и дождаться heartbeat). Эта задача выполняет этот шаг;
  alerts-задача использует её evidence и шаг не повторяет.
- Имена проектов, ID routines, ссылки на сессии и Issues — только в приватном
  evidence worker-репо, не в публичных workspace docs.

## Non-goals

- Не менять код, тесты, workflows, registry и Actions variables worker-репо.
- Не менять расписание, день, триггеры, репозитории, Setup script и `MW_BASE_IMAGES`
  routines; меняется только текст промпта. Ежедневный запуск — отдельное решение.
- Не создавать и не удалять routines; включение расписания остаётся за SM-06d.
- Не мержить, не закрывать и не перезапускать PR/Issues подключённых проектов вручную.
- Не включать `MAINTENANCE_ALERTS_ENABLED` и не задавать `MAINTENANCE_ROUTINE_SCHEDULES`.

## Invariants

- Push только fast-forward `main` → `origin/main`, без force; пушится ровно проверенный
  gate коммит.
- В исходящем диффе нет секретов, debug-остатков и ослабленных guard.
- В каждой routine промпт совпадает с блоком `## Prompt` из `origin/main:ROUTINE.md`,
  отличаясь только подстановкой `<project>` и `<worker>`.
- Run now: preflight проходит на SHA, равном `origin/main`; очередь получена командой
  `bin/mw queue <project>`; пустая очередь допустима; `infrastructure-failed`
  или ошибка `mw queue` — не успех.
- Rollback для кода: `git -C app revert` и push (`docs/runbook-prod.md` → Rollback);
  для промпта: вернуть сохранённый ранее текст.

## Change Budget

- 0 файлов кода и тестов.
- Документация: не больше 1 файла — `docs/runbook-prod.md`, и только если реальная
  процедура сохранения/Run now расходится с описанной.
- Внешние изменения: один push `main` worker-репо и по одному сохранению промпта и
  одному Run now на каждую routine проекта из registry.

## Verification

```bash
# До push: gate на чистом дереве того main, который пушится (= bash app/scripts/verify.sh на main).
WT="$(mktemp -d /tmp/mw-rollout.XXXXXX)"
git -C app worktree add --detach "$WT" main
bash "$WT/scripts/verify.sh"
git -C app log -p origin/main..main    # ревью: секреты, debug, ослабленные guard

# После push.
git -C app fetch origin main
test "$(git -C app rev-parse origin/main)" = "$(git -C app rev-parse main)"
git -C app merge-base --is-ancestor 36aa783 origin/main
git -C app show origin/main:ROUTINE.md | grep -F 'bin/mw queue <project>'
fails=0
for p in $(jq -r '.projects[].name' "$WT/registry.json"); do
  "$WT/bin/mw" queue "$p" >/dev/null || { echo "queue failed: $p"; fails=1; }
done
test "$fails" -eq 0
git -C app worktree remove "$WT"
```

Приёмка в облаке (evidence приватно): для каждой routine из registry — ссылка на
сессию Run now, worker SHA = `origin/main`, exit code bootstrap, вызов
`bin/mw queue <project>` и его результат, исход каждого взятого Issue, пара
start/finish в health Issue worker-репо.

## Implementation Steps

1. Создать worktree `main`, прогнать gate, просмотреть `origin/main..main`.
2. С подтверждения владельца: `git -C app push origin main`; проверки «После push».
3. Для каждой routine: подставить `<project>`/`<worker>` в блок `## Prompt`,
   сохранить промпт (владелец или `/schedule` с подтверждением).
4. Для каждой routine: Run now, собрать приватное evidence из `Verification`.
5. Удалить worktree; при расхождении процедуры поправить `docs/runbook-prod.md`.

## Done When

- [ ] `origin/main` содержит `36aa783`, push выполнен после зелёного gate и ревью диффа.
- [ ] Каждая routine проекта из registry сохранена с новым промптом.
- [ ] Для каждой routine есть успешный Run now с `bin/mw queue` и heartbeat start/finish.
- [ ] Команды из `Verification` проходят.
- [ ] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [ ] Дифф в пределах `Change Budget`.
- [ ] Ревью проходило не больше одного раза.

## Stop Conditions

- Gate красный или в `origin/main..main` есть коммиты кроме `36aa783` и merge
  `106272b` — остановиться и разобрать с владельцем до push.
- `origin/main` ушёл вперёд и fast-forward невозможен — не пушить; обновить `main`,
  повторить gate и ревью.
- Сохранить промпт нельзя без изменения расписания, триггеров, репозиториев или
  environment — остановиться и описать владельцу.
- Routine ещё в acceptance-конфигурации (фиксированный commit/ветка worker) —
  остановиться: перевод на `main` идёт по «Manual Routine Transition To Main».
- Run now: `infrastructure-failed`, ошибка `mw queue` или SHA ≠ `origin/main` —
  остановиться, вернуть прежний промпт этой routine, оформить bug в `docs/backlog/bugs/`.
- Routine проекта из registry не существует — остановиться; создание routine —
  отдельное решение.

## Related

- `03-12-26-app-routine-queue-priority` (done) — реализация `mw queue`.
- `03-12-26-app-01-maintenance-alerts-activation` — шаг 3 закрывается этой задачей.
- `26-11-26-app-server-maintenance-pilot-activation` (SM-06d) — включение расписаний.
- `docs/runbook-prod.md`: Pre-Deploy Checks, Manual Routine Transition To Main, Rollback.
