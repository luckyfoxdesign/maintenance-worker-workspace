---
type: task
status: todo
project: app
created: 2026-12-09
area:
  - onboarding
related_code:
  - app/bin/mw
  - app/test/mw.bats
source:
  kind: review
---

# `mw connect`: повтор не должен зависеть от порядка repos в реестре

**Status:** todo, not started
**Last checked:** 2026-12-09

## Goal

Повторный `mw connect` пропускает шаг `add`, если проект уже в реестре с тем же набором
repos, в любом порядке. Сейчас он останавливается, если repos в реестре не отсортированы.

## Context

- Находка `medium` из ревью `08-12-26-app-04l-mw-connect` (2026-12-09).
- `cmd_connect` в `app/bin/mw` сравнивает `.repos == $repos`. `$repos` отсортирован
  (`sort -u`), а запись в реестре может быть отсортирована иначе, если реестр правили руками.
- Воспроизведение: реестр
  `{"schema_version":1,"projects":[{"name":"example","day":"wed","repos":["zeta/web","acme/api"]}]}`,
  затем `mw connect zeta/web acme/api --name example --day wed --dry-run`. Результат:
  `project example is in the registry with other repos...`, exit 1. Ожидается
  `add skipped`.
- Срабатывает безопасно (ничего не меняется). `mw add` всегда пишет repos отсортированными,
  в текущем реестре порядок отсортирован.
- Минимальное исправление: `(.repos | sort) == $repos`.

## Non-goals

- Не сортировать и не переписывать `registry.json`.
- Не менять поведение `mw add`, `mw doctor`, `routine-config` и остальные шаги `connect`.

## Invariants

- Отличающийся набор repos, day или context repo по-прежнему останавливает `connect` без
  изменений.
- Совпадающий набор в любом порядке → `add skipped`, ноль записей в GitHub.

## Change Budget

- Production-файлы: не больше 1 — `app/bin/mw`.
- Тесты: `app/test/mw.bats`.
- 0 новых зависимостей, скриптов и хелперов.

## Verification

```bash
bash app/scripts/verify.sh
```

Bats-покрытие (stub `gh`): реестр с неотсортированными repos того же набора → `add skipped`,
ноль `--method` в логе `gh`.

## Done When

- [ ] `bash app/scripts/verify.sh` зелёный, bats-случай из Verification есть и проходит.
- [ ] Один проход `/review-task` без подтверждённых `blocker`/`high`.
