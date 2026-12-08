---
type: done_long
status: done
project: workspace
created: 2026-12-08
area:
  - onboarding
  - routine
  - llm-workflow
related_code:
  - app/bin/mw
related_docs:
  - docs/runbook-prod.md
  - app/ROUTINE.md
  - docs/product/architecture/maintenance-worker.md
source:
  kind: discussion
---

**Commits:**
- workspace `8f4c80a` — "feat: add /connect-project skill for end-to-end project connection"
- app `04aac9d` — "fix: describe routine creation through the routines API"


# Skill `/connect-project`: LLM подключает проект от начала до конца

**Status:** done
**Last checked:** 2026-12-09

## Goal

Владелец пишет `/connect-project <путь или owner/repo>`, отвечает «да» на один план и
делает одно действие в вебе: выпускает API-токен рутины. Остальное делает агент по
фиксированным фазам: подготовка проекта, `mw connect`, рутина, проверки, деплой `app/`.
После каждой фазы агент показывает `mw doctor`. Проект считается подключённым, когда
`mw doctor <name>` возвращает `0`.

## Context

- Обсуждение 2026-12-08. Принципы владельца: минимум действий пользователя, максимум
  прозрачности статуса, понятный воркфлоу для LLM.
- Зависит от `08-12-26-app-04k-mw-doctor` (статус и условие завершения) и
  `08-12-26-app-04l-mw-connect` (локальная часть).
- Проверено 2026-12-08 через API рутин (`RemoteTrigger list`): обе рабочие рутины созданы
  `created_via: http_api`. Значит, создание рутины (repos, cron, prompt, model,
  `environment_id`, коннекторы), разовый запуск и чтение логов делаются агентом.
  Утверждения «there is no API for it» в `app/ROUTINE.md` и runbook устарели.
- Через API недоступно:
  - выпуск API-токена: только веб, **Edit → Add another trigger → API → Generate token**.
    Токен не должен проходить через чат, поэтому владелец сам выполняет
    `gh secret set ROUTINE_TOKEN_<X>`;
  - создание environment (setup script, сеть). Рутина ссылается на `environment_id`.
    Если подходящего environment нет, это второе действие владельца в вебе: агент
    выдаёт готовые значения из `projects/<name>/setup.sh` и `routine.json` → `network`.
- После создания через API агент заполняет: `ROUTINE_ID_<X>` = id рутины
  (`gh variable set`), `schedule.expected_at` = `next_run_at` из ответа API (реальный
  якорь, не вывод из `registry.day`), `prompt_applied: true`, `owner_confirmed: true`
  (подтверждено «да» на план).
- `app/ROUTINE.md` требует перед включением расписания две проверочные сессии, одну из
  кэша environment. Агент делает их через разовый запуск и `get_run_log`.
- «Да» на план — это разрешение владельца на коммит и push в `main` `app/` и merge
  PR-ов из плана. Агент останавливается и спрашивает снова, только если план
  меняется или гейт красный.
- Алерты вне скоупа (решение владельца 2026-12-08).
- 2026-12-09, решение владельца: действия в вебе собраны в один визит. Рутина создаётся
  выключенной на чужом environment (фаза 4), владелец создаёт свой environment, выбирает
  его в рутине и выпускает токен (фаза 5), агент читает `environment_id` через `get`,
  делает проверочные сессии и включает расписание (фаза 6).
- 2026-12-09, проверено пробной рутиной через API: `run` запускает выключенную рутину и
  оставляет её выключенной (сессия `success`); без `model` сервер оставляет модель пустой и
  берёт модель аккаунта по умолчанию; `next_run_at` сдвинут от времени cron на несколько
  минут. Пробную рутину удаляет владелец в вебе (в API нет delete).
- Workspace публичный: skill не называет подключённые проекты, примеры синтетические.

## Non-goals

- Не ослаблять гейты: readiness `mw`, `verify.sh` проекта, pre-deploy checks `app/`,
  ручной merge Renovate-обновлений до отдельного одобрения automerge.
- Не читать, не печатать и не передавать значения токенов; не просить вставить токен в чат.
- Не трогать Telegram и переменные алертов.
- Не менять код `app/bin/mw` (это `04k`/`04l`).
- Не поддерживать stateful-проекты (restore и миграции): skill останавливается с
  объяснением, что это не входит в автоматический путь.

## Invariants

- Каждая фаза: вход = `mw doctor` → действие → выход = `mw doctor`. Повторный запуск
  skill продолжает с первой фазы, у которой есть `fail`.
- Владельцу показывается: план до начала, одна строка статуса на фазу, таблица
  `mw doctor` после фазы, итог. Ничего не делается молча.
- Остановка с понятной причиной и следующим шагом при: красном гейте после одной
  попытки исправления, изменении плана, stateful-проекте, существующем Renovate-конфиге.
- Действия владельца собраны в один блок с точными шагами и командами; агент ждёт
  его и проверяет результат через `mw doctor`.
- Изменения в репо проекта идут через PR и зелёный CI, не прямым push в default-ветку.
- Push в `main` `app/` только после `bash app/scripts/verify.sh` и просмотра диффа на
  секреты (runbook → Pre-Deploy Checks).
- У рутины только нужные коннекторы (`clear_mcp_connections`, если не нужен ни один).

## Change Budget

- Файлы: не больше 4 — `.claude/skills/connect-project/SKILL.md` (новый),
  `docs/runbook-prod.md`, `app/ROUTINE.md` (только исправление «no API» и ссылка на
  skill), `AGENTS.md` (одна строка в списке workflow, в пределах бюджета контекста).
- 0 новых скриптов и зависимостей: skill использует только `mw`, `gh`, `git`, Docker и
  API рутин.
- SKILL.md не больше 200 строк.

## Verification

```bash
bash scripts/verify.sh
bash scripts/check-context-budget.sh --strict
bash app/scripts/verify.sh
```

Фазы, которые должен описывать SKILL.md (каждая с входом, действием, выходом, остановкой):

0. Разведка: стек, Dockerfile, lockfile, CI, локальный путь проекта → план и одно «да».
1. Подготовка проекта: `verify.sh` в Docker, CI на PR, lockfile, smoke → PR в проект →
   зелёный CI → merge.
2. `mw connect --dry-run`, затем `mw connect`; merge onboarding-PR после зелёного CI.
3. Деплой `app/`: verify, просмотр диффа, коммит, push.
4. Рутина: environment (свой или существующий), создание через API, `ROUTINE_ID_<X>`,
   `schedule` в `routine.json`, две проверочные сессии, коммит и push.
5. Действие владельца: токен → `gh secret set ROUTINE_TOKEN_<X>`.
6. Финал: `mw doctor <name>` = 0 (или 3 только из-за первого heartbeat) → итог.

## Done When

- [x] `.claude/skills/connect-project/SKILL.md` описывает фазы 0–6 с входом, выходом и
  остановками; `bash scripts/verify.sh` и `check-context-budget.sh --strict` зелёные.
- [x] Runbook «Connecting A Project» начинается с `/connect-project`; ручной путь остаётся
  справочным; «there is no API for it» исправлено в runbook и `app/ROUTINE.md`.
- [x] Живая приёмка: следующий подключаемый проект прошёл через skill, владелец сделал
  не больше двух действий в вебе и ответил на один план, `mw doctor` = 0. Доказательство
  записано в приватный evidence или перенесено пунктом в
  `03-12-26-app-08-goal-acceptance`.
- [x] Один проход `/review-task` без подтверждённых `blocker`/`high`.

## Verification Evidence

- SKILL.md: workspace `8f4c80a`, 176 строк из 200; фазы 0–6 с входом, действием, выходом и
  остановками. По решению владельца 2026-12-09 действия в вебе собраны в один визит:
  рутина создаётся выключенной в фазе 4, environment и токен — фаза 5, проверочные сессии и
  включение — фаза 6.
- `bash scripts/verify.sh`: `OK: all workspace gates passed`;
  `bash scripts/check-context-budget.sh --strict`: rc 0, все файлы в бюджете.
- `bash app/scripts/verify.sh`: rc 0, 311 `ok`, 0 `not ok`, `OK: all configured gates passed`.
- Runbook: «Connecting A Project» начинается с `/connect-project`, шаги 1–6 остались
  справочными, шаг 4 описывает API; `app/ROUTINE.md`: app `04aac9d`. В обоих файлах больше
  нет «there is no API for it».
- API проверен пробной рутиной 2026-12-09: выключенная рутина запускается через `run`
  (сессия `success`) и остаётся выключенной; без `model` сервер оставляет модель пустой;
  `next_run_at` отличается от времени cron на несколько минут. Пробную рутину удаляет
  владелец в вебе.
- Живая приёмка перенесена пунктом в `03-12-26-app-08-goal-acceptance` (живого подключения
  на 2026-12-09 не было).
- Review: `NO_BLOCKING_FINDINGS`; `medium` (повтор фазы 4 создаёт вторую рутину) →
  `09-12-26-workspace-04p-connect-project-routine-reuse`.

[Short summary](../short/08-12-26-workspace-04m-connect-project-skill.md)
