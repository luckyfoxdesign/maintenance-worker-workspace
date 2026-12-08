---
type: task
status: todo
project: workspace
created: 2026-12-09
area:
  - onboarding
  - routine
related_code:
  - app/bin/mw
related_docs:
  - .claude/skills/connect-project/SKILL.md
source:
  kind: review
---

# `/connect-project`: повтор фазы 4 не создаёт вторую рутину

**Status:** todo, not started
**Last checked:** 2026-12-09

## Goal

Повторный запуск `/connect-project` после обрыва между `RemoteTrigger create` и
`gh variable set ROUTINE_ID_<X>` находит уже созданную рутину `maintenance-worker <name>`
и продолжает с ней, а не создаёт вторую.

## Context

- Находка `medium` ревью задачи `08-12-26-workspace-04m-connect-project-skill`.
- Сценарий: фаза 4 шаг 1 создала рутину, сессия оборвалась до шага 2. `mw doctor`
  по-прежнему показывает `fail routine-id`, повтор входит в фазу 4 и снова вызывает
  `create`. Новая рутина создаётся выключенной, поэтому вред — лишняя рутина и путаница
  с id, а не двойные запуски.
- В API рутин нет удаления: лишнюю рутину владелец удаляет в вебе.

## Non-goals

- Не менять `app/bin/mw` и `mw doctor`.
- Не менять остальные фазы skill и порядок действий владельца.

## Invariants

- В фазе 4 перед `create` агент ищет в `RemoteTrigger list` рутины с именем
  `maintenance-worker <name>`: одна — переиспользовать её id; больше одной — остановиться
  и показать их владельцу.
- Токены по-прежнему не проходят через агента.

## Change Budget

- Файлы: не больше 1 — `.claude/skills/connect-project/SKILL.md`.
- 0 новых скриптов и зависимостей.
- SKILL.md не больше 200 строк.

## Verification

```bash
bash scripts/verify.sh
bash scripts/check-context-budget.sh --strict
```

## Done When

- [ ] Фаза 4 `SKILL.md` описывает поиск существующей рутины перед `create` и остановку
  при дубликатах; `bash scripts/verify.sh` зелёный.
- [ ] Один проход `/review-task` без подтверждённых `blocker`/`high`.
