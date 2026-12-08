---
type: done_long
status: done
project: app
created: 2026-12-08
area:
  - onboarding
  - routine
related_code:
  - app/bin/mw
  - app/test/mw.bats
  - app/ROUTINE.md
related_docs:
  - docs/runbook-prod.md
  - docs/product/architecture/maintenance-worker.md
source:
  kind: discussion
---

**Commits:**
- app `9c9b18f` — "feat: add read-only mw doctor connection status"
- workspace `fd5391b` — "docs: describe mw doctor and the ROUTINE_ID variable step"


# `mw doctor`: один статус «проект подключён полностью?»

**Status:** done
**Last checked:** 2026-12-08

## Goal

`mw doctor [<project>]` только читает и одним списком показывает, какие части подключения
проекта на месте, каких нет и что сделать дальше. Это единый источник статуса: для
владельца (прозрачность) и для LLM (механическое «готово / не готово» вместо суждения).

## Context

- Обсуждение 2026-12-08: подключение размазано по шести местам (реестр, `projects/<name>/`,
  PR в репо проекта, секреты и переменные `app/`, рутина в claude.ai, health Issue).
  Пропуск любого пункта не даёт явной ошибки, а тихо выключает часть цикла.
- Найденный пробел: `security-scan.yml` читает `vars.ROUTINE_ID_<SUFFIX>`, `routine.json`
  требует `routine_id_variable`, но в runbook «Connecting A Project» шага
  `gh variable set ROUTINE_ID_<X>` нет.
- Владелец: «минимум действий пользователя, максимум прозрачности статуса, понятный
  воркфлоу для LLM». `mw doctor` — проверка завершения для `04l-mw-connect` и
  `04m-connect-project-skill`.
- Алерты вынесены отдельно (решение владельца 2026-12-08): `TELEGRAM_TOPICS` и
  `MAINTENANCE_ROUTINE_SCHEDULES` не проверяются в этой задаче.
- `mw` не видит claude.ai: существование рутины проверяется косвенно (переменная
  `ROUTINE_ID_<X>`, секрет `ROUTINE_TOKEN_<X>`, heartbeat в health Issue
  `Routine health: <project>`, маркер `<!-- mw:health <project> -->`). Прямую проверку
  рутины делает LLM-skill через API (`04m`).
- `check_repo` (preflight `mw add`) не подходит для уже подключённого репо: существующий
  Renovate-конфиг там блокирует. Doctor проверяет CI и onboarding отдельно.
- Допущение: значения секретов недоступны и не нужны, `gh secret list` отдаёт только имена.
- Репозиторий workspace публичный: в docs и примерах только синтетические имена.

## Non-goals

- Не писать ничего: ни GitHub, ни `registry.json`, ни `projects/`.
- Не проверять Telegram, `TELEGRAM_TOPICS`, `MAINTENANCE_ROUTINE_SCHEDULES`.
- Не менять `mw add`, `routine-config`, `scan` и их вывод.
- Не обращаться к API claude.ai.

## Invariants

- Ноль мутирующих вызовов: все `gh api` — GET, плюс `gh secret list` и `gh variable list`.
- Значения секретов и переменных-токенов никогда не печатаются; секреты — только имя и факт наличия.
- Формат строки стабилен для разбора LLM: `<ok|fail|wait|skip> <check> <detail>`, у `fail`
  следующая строка `  next: <команда или действие>`.
- Код выхода: `0` — всё `ok`/`skip`; `1` — есть `fail`; `3` — нет `fail`, но есть `wait`
  (ждём внешнего события: CI, первый heartbeat).
- Ошибка чтения API — это `fail` с причиной, никогда не `ok`.
- Без аргумента — одна строка-сводка на каждый проект реестра и общий код выхода.

## Change Budget

- Production-файлы: не больше 4 — `app/bin/mw`, `app/ROUTINE.md`,
  `docs/runbook-prod.md`, `docs/product/architecture/maintenance-worker.md`
  (одна строка про `mw doctor` в разделе команд, если такой раздел есть).
- Тесты: `app/test/mw.bats` и фикстуры рядом, новых bats-файлов нет.
- 0 новых зависимостей, 0 новых скриптов; одна функция `cmd_doctor` плюс не больше
  трёх хелперов внутри `app/bin/mw`.

## Verification

```bash
bash app/scripts/verify.sh
bash scripts/verify.sh
app/bin/mw doctor
```

Проверки (`ok`/`fail`/`wait`) для проекта `<name>`:

1. `registry` — проект есть в `registry.json`.
2. `files` — `projects/<name>/` есть, `routine-config --check <name>` чист.
3. `ci` — по каждому репо CI на HEAD default-ветки зелёный (`ci_check`); в процессе → `wait`.
4. `onboarding` — по каждому репо `renovate.json` на default-ветке; открытый onboarding-PR → `fail` со ссылкой.
5. `labels` — метки worker есть в каждом репо.
6. `routine-token` — секрет `ROUTINE_TOKEN_<X>` есть в репо worker.
7. `routine-id` — переменная `ROUTINE_ID_<X>` есть в репо worker.
8. `schedule` — в `routine.json` `enabled`, `owner_confirmed`, `prompt_applied` true и `expected_at` задан.
9. `heartbeat` — в health Issue есть хотя бы одно событие; нет Issue или событий → `wait`.

Bats-покрытие в `app/test/mw.bats` (stub `gh`):

- полностью подключённый проект → все `ok`, exit 0;
- нет `ROUTINE_ID_<X>` → `fail routine-id`, строка `next:` с `gh variable set`, exit 1;
- нет `projects/<name>/` → `fail files`;
- открытый onboarding-PR → `fail onboarding` со ссылкой;
- CI в процессе и нет heartbeat, прочее ok → `wait`, exit 3;
- ошибка `gh api` → `fail` с причиной, не `ok`;
- проект не в реестре → `fail registry`, остальные проверки не выполняются;
- без аргумента → одна строка на проект;
- stub `gh` фиксирует вызовы: нет ни одного не-GET запроса; вывод не содержит значения
  тестового секрета.

Живая проверка: `app/bin/mw doctor` на подключённых проектах; найденные `fail`
исправлены или записаны в приватный evidence.

## Done When

- [x] `bash app/scripts/verify.sh` зелёный, bats-случаи из Verification есть и проходят.
- [x] `bash scripts/verify.sh` в workspace зелёный.
- [x] `mw doctor` описан в `usage`, `app/ROUTINE.md` и в runbook «Connecting A Project»;
  в runbook добавлен шаг `gh variable set ROUTINE_ID_<X>`.
- [x] Живой `app/bin/mw doctor` по подключённым проектам выполнен, итог записан в
  приватный evidence (в публичных docs — без имён проектов).
- [x] Один проход `/review-task` без подтверждённых `blocker`/`high`.

## What Changed

- `app/bin/mw`: `cmd_doctor` и три хелпера (`doctor_line`, `doctor_repo`, `doctor_project`).
  Девять проверок: `registry`, `files` (дочерний `mw routine-config <name> --check`), по
  каждому репо `ci` (`ci_check` на HEAD default-ветки), `onboarding` (`renovate.json` на
  default-ветке, иначе ссылка на открытый onboarding-PR), `labels`; затем `routine-token`
  и `routine-id` (REST GET `actions/secrets` и `actions/variables` репо worker, только имена;
  значение переменной проверяется на `trig_` внутри jq и не печатается), `schedule`
  (`skip`, если `files` не прошёл), `heartbeat` (существующий `routine_health_events`).
  Без аргумента одна строка на проект; код выхода `0`/`1`/`3`. Описан в `usage`.
- `app/test/mw.bats`: фикстура полностью подключённого проекта и 9 случаев `doctor`.
- `app/ROUTINE.md`: шаг 5 сохраняет `ROUTINE_ID_<NAME>`, новый шаг 7 — `mw doctor`.
- `docs/runbook-prod.md` «Connecting A Project»: шаг `gh variable set ROUTINE_ID_<PROJECT>`,
  `mw doctor <name>` вместо `mw list` как проверка завершения.
- `docs/product/architecture/maintenance-worker.md`: одна строка в «Ручной режим».
- Бюджет: 4 production-файла, 3 хелпера, 0 зависимостей и скриптов, новых bats-файлов нет.

## Verification Evidence

- `bash app/scripts/verify.sh` → `OK: all configured gates passed`: lint (shellcheck) чист,
  300 bats без `not ok`, routine-config, renovate. Девять случаев `doctor` в `mw.bats`:
  полный проект → все `ok`, exit 0; нет `ROUTINE_ID` → `fail routine-id` + `next: gh variable set`,
  exit 1; нет папки → `fail files`, `skip schedule`; открытый onboarding-PR → `fail` со ссылкой;
  CI в процессе и нет heartbeat → `wait`, exit 3; ошибка `gh api` → `fail` с причиной, не `ok`;
  проект не в реестре → только `fail registry`, ноль вызовов gh; без аргумента — строка на
  проект; проверка аргументов. Лог stub `gh` без `--method`/`-X`, вывод без значений
  тестовых секрета и переменной.
- `bash scripts/verify.sh` → `OK: all workspace gates passed`.
- Документы: app `9c9b18f` (`usage`, `ROUTINE.md`), workspace `fd5391b` (runbook, архитектура).
- Живой `app/bin/mw doctor` на хосте: exit 0, оба подключённых проекта `all checks pass`;
  по каждому проекту девять `ok`, `fail` не найдено. Переменные `ROUTINE_ID_<X>` уже были
  заданы вручную, так что пробел runbook на живые проекты не повлиял. Детали — в приватном
  `docs/wip/08-12-26-app-04k-mw-doctor-evidence.json` (gitignored).
- Review pass (один): `NO_BLOCKING_FINDINGS`.

[Short summary](../short/08-12-26-app-04k-mw-doctor.md)
