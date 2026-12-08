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
  - app/test/routine-config.bats
  - app/ROUTINE.md
related_docs:
  - docs/runbook-prod.md
source:
  kind: discussion
---

**Commits:**
- app `3a05cd4` — "feat: add mw connect for one repeatable project connection"
- workspace `951f647` — "docs: describe mw connect as the main way to connect a project"


# `mw connect`: подключение проекта одной повторяемой командой

**Status:** done
**Last checked:** 2026-12-09

## Goal

`mw connect <owner/repo>... --name <name> --day <day>` выполняет всю локальную часть
подключения: preflight и `add`, заготовку `projects/<name>/routine.json`, генерацию
`prompt.txt`/`setup.sh`. В конце печатает `mw doctor <name>`. Повторный запуск продолжает
с первого несделанного шага и ничего не дублирует.

## Context

- Обсуждение 2026-12-08, владелец согласовал. Сейчас после `mw add` руками пишется
  `routine.json` по образцу и запускается `routine-config`. Между этими шагами `verify`
  `app/` красный: проект в реестре есть, папки нет.
- Зависит от `08-12-26-app-04k-mw-doctor`: итоговый статус печатает `mw doctor`.
- Поля `routine.json` и как их получить:
  - `routine_name` = `maintenance-worker <name>`; `routine_id_variable` = `ROUTINE_ID_<NAME>`;
    `worker_path` — тот же, что у существующих проектов (константа шаблона);
  - `base_images` — из строк `FROM` в `Dockerfile*` репо проекта (GET дерева и файлов
    default-ветки). Пропускаются имена стадий multi-stage, `scratch` и ссылки с `$`/`${`.
    Пусто или есть `$` → остановка с просьбой задать `--base-image` (флаг повторяемый);
  - `network` — флаг `--network none|limited|full`, по умолчанию `limited` с
    `allow_package_managers: true` и `allowed_domains: []`;
  - `schedule` — `{"enabled": false, "owner_confirmed": false, "prompt_applied": false, "expected_at": null}`.
    Заполняет его skill `04m` после создания рутины.
- Существующий `routine.json` не перезаписывается: при повторном запуске он только
  проверяется (`routine_problems`).
- Алерты вне скоупа (решение владельца 2026-12-08).
- Допущение: `mw add` остаётся как есть, `connect` вызывает его внутренние функции.

## Non-goals

- Не создавать рутину в claude.ai и не трогать секреты и переменные GitHub.
- Не мержить onboarding-PR, не коммитить и не пушить `app/`.
- Не менять поведение и вывод `mw add`, `mw remove`, `routine-config`.
- Не трогать Telegram, `TELEGRAM_TOPICS`, `MAINTENANCE_ROUTINE_SCHEDULES`.

## Invariants

- Не готов хотя бы один репо → ничего не меняется (как у `mw add`), печатается, чего не хватает.
- `--dry-run` делает ноль записей: ни GitHub, ни `registry.json`, ни `projects/`.
- Повторяемость: проект уже в реестре с теми же repos и day → шаг `add` пропускается;
  отличаются repos или day → остановка без изменений.
- Существующий `routine.json` никогда не перезаписывается.
- После успешного `connect` `bin/mw routine-config --check` чист.
- `registry.json` и `projects/<name>/` ссылаются друг на друга: при сбое генерации
  остаётся состояние, которое следующий `connect` доводит до конца.

## Change Budget

- Production-файлы: не больше 4 — `app/bin/mw`, `app/ROUTINE.md`, `docs/runbook-prod.md`,
  `app/PROJECT_MAP.md` (если там перечислены команды).
- Тесты: `app/test/mw.bats`, `app/test/routine-config.bats` и фикстуры.
- 0 новых зависимостей и скриптов; `cmd_connect` плюс не больше трёх хелперов
  (разбор `FROM`, заготовка `routine.json`).

## Verification

```bash
bash app/scripts/verify.sh
bash scripts/verify.sh
MW_REGISTRY=<синтетический пустой реестр> app/bin/mw connect <owner/repo> --name example --day wed --dry-run
```

Bats-покрытие (stub `gh`):

- новый готовый репо → labels, onboarding-PR, запись в реестре, `projects/example/`
  с `routine.json`, `prompt.txt`, `setup.sh`; `routine-config --check` чист;
- повторный запуск → ноль новых записей в GitHub, файлы не изменены;
- реестр есть, папки нет (состояние после старого `mw add`) → создаётся только папка;
- проект в реестре с другим `day` → остановка, ничего не изменено;
- неготовый репо → ничего не изменено, вывод перечисляет недостающее;
- `FROM` разбор: multi-stage с именами стадий, `--platform`, `scratch`, digest → верный
  `base_images`; `FROM ${BASE}` без `--base-image` → остановка с подсказкой;
- `--base-image` и `--network full` попадают в `routine.json`;
- `--dry-run` → ноль записей и ноль новых файлов;
- в конце вывода блок `mw doctor example`.

## Done When

- [x] `bash app/scripts/verify.sh` зелёный, bats-случаи из Verification есть и проходят.
- [x] `bash scripts/verify.sh` в workspace зелёный.
- [x] `usage`, `app/ROUTINE.md` и runbook «Connecting A Project» описывают `mw connect`
  как основной путь; ручное написание `routine.json` убрано из шагов.
- [x] Dry-run на синтетическом реестре против реального готового репо проходит без записей.
- [x] Один проход `/review-task` без подтверждённых `blocker`/`high`.

## Verification Evidence

- `bash app/scripts/verify.sh` (2026-12-09): `OK: all configured gates passed` — lint, 311 bats, 0 `not ok`, routine-config, renovate. 11 new `connect` cases cover every Verification bullet: new repo with the doctor block, re-run without writes, registry without folder, other day/repos/context, not-ready repo, `FROM` parsing (stages, `--platform`, `scratch`, digest, two Dockerfiles), `FROM ${BASE}`/`scratch` hint, `--base-image`/`--network full`, `--dry-run`, invalid existing `routine.json`, arguments.
- `bash scripts/verify.sh`: `OK: all workspace gates passed`.
- Docs: `usage` in `app/bin/mw`, `app/ROUTINE.md` → Project settings folder, runbook «Connecting A Project» steps 1–3 (commit `951f647`); hand-written `routine.json` removed from the steps.
- Real dry-run, synthetic empty registry and empty `MW_PROJECTS`: no connectable repo exists today. Two unconnected candidates were rejected by preflight (own Renovate config; no Docker verify/PR workflow) with exit 1, registry byte-identical, no folder. Two connected repos placed in a synthetic registry (preflight skipped) read their real Dockerfiles over REST: one exit 0 with `base_images` equal to its `FROM` lines, one fully digest-pinned → stop with the `--base-image` hint; registry identical, no folder in both. The owner accepted this as evidence for the item on 2026-12-09. Names stay in private notes.
- Review (one pass): `NO_BLOCKING_FINDINGS`. One `medium` — the re-run comparison depends on repo order in a hand-edited registry (reproduced, fails safe) — routed to `docs/backlog/todo/09-12-26-app-04o-connect-repo-order.md`. Side finding: one connected project's `base_images` lags its `FROM` → `docs/backlog/todo/08-12-26-app-04n-routine-base-images-drift.md`.

[Short summary](../short/08-12-26-app-04l-mw-connect.md)
