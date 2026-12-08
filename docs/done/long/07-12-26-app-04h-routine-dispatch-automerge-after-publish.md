---
type: done_long
status: done
project: app
created: 2026-12-07
area:
  - security-automerge
  - routine
related_code:
  - app/bin/mw
  - app/.claude/skills/fix-dependency/SKILL.md
  - app/.github/workflows/security-automerge.yml
source:
  kind: observation
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - docs/runbook-prod.md
---

**Commits:**
- app `4542d2b` — "feat: start security automerge right after a security fix-PR is published"
- workspace `04e3355` — "docs: describe security automerge dispatch after a security publish"


# Routine запускает security automerge сразу после публикации fix-PR

**Status:** done
**Last checked:** 2026-12-08

## Goal

Опубликованный routine security fix-PR попадает в живой запуск `Security automerge`
через минуты, а не через 8–10 часов. Сразу после успешного `mw publish` routine запускает
workflow automerge.

## Context

- 2026-12-07: GitHub запускает расписания репо worker раз в 8–10 часов (данные в 04g).
  04g доводит пачку до конца в одном запуске, но первый запуск после публикации всё равно
  ждёт cron.
- После 04g живой запуск, увидев свежую PR с идущим CI (`ci_pending`), ждёт CI и
  сливает её в том же job. Если запуск стартует в момент публикации, PR сливается
  примерно через время CI.
- Запуск: REST
  `POST repos/<worker>/actions/workflows/security-automerge.yml/dispatches` с
  `ref=main` и `inputs[dry-run]=false`. Repo worker берётся из той же константы, что
  `ALERT_WORKER` (`MW_WORKER_REPO`, по умолчанию repo worker в
  `scripts/maintenance-alerts.sh`).
- В routine `gh` работает через GitHub-подключение claude.ai. Оно уже пишет Issues и
  комментарии в репо worker (`mw routine-health`). Есть ли у него `actions: write`,
  нужное для dispatch, **не проверено**. Без этого права задача невыполнима без
  изменения настроек подключения владельцем.
- Workflow automerge принимает ручной запуск (`workflow_dispatch`). Живой режим — только
  при `dry-run=false`; проверки merge не зависят от того, кто запустил.
- Для живого режима при ручном запуске сейчас не нужен `SECURITY_AUTOMERGE_ENABLED`
  (`if: workflow_dispatch || vars…`). Это меняет смысл выключателя: routine не должна
  запускать живой merge, когда владелец выключил automerge.

- 2026-12-08, шаг 1: разовый облачный запуск `maintenance-worker diagnostics 04h dispatch`
  (окружение и репо routine пилотного проекта) сделал dry-run dispatch: `HTTP/1.1 204 No Content`, rc=0,
  создан запуск `47954984510` (`workflow_dispatch`, success, 2026-12-08T00:34:41Z).
  GitHub-подключение routine может делать dispatch. `SECURITY_AUTOMERGE_ENABLED=true`.
- Реализация: dispatch только для security publish (`FX_KIND == security`): automerge сливает
  только security PR. Успешный security publish есть только в фикстурах
  `test/security-targets.bats`, поэтому сценарии dispatch лежат там; `test/renovate.cjs`
  закреплял старое условие `if` workflow и обновлён. Это тесты, не production-файлы.
  Блок `## Prompt` в `app/ROUTINE.md` (ожидание CI до 15 минут) не менялся: он генерирует
  `projects/*/prompt.txt`, а облачные routines обновляются вручную.

- 2026-12-08, `/complete-task` (остановлен на шаге 7): verify exit 0, bats 117/117
  (`mw.bats` + `security-automerge.bats`), `security-targets.bats` зелёный в verify.
  Review-проход выполнен один раз: `NO_BLOCKING_FINDINGS` (булево приведение `inputs.dry-run`
  подтверждено запуском `47680719222`: вход `false` → `MW_MERGE_DRY_RUN: false`).
  Коммиты: app `4542d2b` (merge `5a95d84`), workspace `04e3355`.
- 2026-12-08 00:55Z: задеплоено, app `origin/main` = `5a95d84`. Ручной dry-run после деплоя
  `47958046344`: job `merge` success, `MW_MERGE_DRY_RUN: true`. В очереди один security
  Issue `llm-fix` у пилотного проекта; его routine запускается ежедневно утром.
  01:05Z ручной запуск routine пилотного проекта (`cse_01ThFS9T3pRt5pixN4V1jSZB`, worker `5a95d84`):
  scan без изменений, `mw queue` пуст. Этот Issue — image-находка (`kind: image`), routine её не
  берёт по дизайну. Открытых package security Issues в подключённых репо нет; живой случай
  ждёт новой package-уязвимости.
- 2026-12-08, решение владельца: живой случай вынесен в
  `08-12-26-app-04i-security-automerge-dispatch-live-check`; эта задача закрывается без него.

## Non-goals

- Не менять правила merge и проверки `security-automerge.sh`.
- Не добавлять токены, secrets и внешние планировщики; не менять права подключения
  claude.ai без решения владельца.
- Не менять cron и расписания.
- Не делать dispatch из `--dry-run` publish и при `needs-human`.

## Invariants

- Dispatch только после успешного `mw publish`, открывшего или обновившего fix-PR, и только
  в репо worker.
- Ошибка dispatch не меняет результат publish: PR и Issue уже опубликованы, routine пишет
  предупреждение, cron остаётся запасным путём.
- Выключатель `SECURITY_AUTOMERGE_ENABLED != true` останавливает и запуск от routine. Ручной
  dry-run владельца работает как раньше.
- Только REST через `gh api`, без GraphQL. Секреты не попадают в лог.

## Change Budget

- At most 3 production files: `app/bin/mw`, `app/.claude/skills/fix-dependency/SKILL.md`,
  `app/.github/workflows/security-automerge.yml`.
- No new dependencies, scripts or workflows.
- No new abstraction layers.
- Тесты: `app/test/mw.bats`, `app/test/security-automerge.bats`. Docs: строки про
  routine и automerge в `app/PROJECT_MAP.md`, `app/ROUTINE.md`,
  `docs/product/architecture/maintenance-worker.md`, `docs/runbook-prod.md`.

## Verification

```bash
bash app/scripts/verify.sh
docker compose -f app/compose.yml run --rm test bats test/mw.bats test/security-automerge.bats
gh run list -R luckyfoxdesign/maintenance-worker-app --workflow "Security automerge" --event workflow_dispatch --limit 5
```

Bats-сценарии (мок `gh`):

- успешный publish → один `POST …/security-automerge.yml/dispatches` с `ref=main` и
  `dry-run=false`;
- `publish --dry-run`, неуспешный guard или `needs-human` → dispatch нет;
- dispatch вернул ошибку → publish успешен, в выводе предупреждение;
- workflow: живой ручной запуск при выключенном `SECURITY_AUTOMERGE_ENABLED` пропускается;
  ручной dry-run работает.

## Done When

- [x] Шаг 1: проверено, может ли GitHub-подключение routine делать dispatch (результат
  одного безопасного dry-run dispatch из routine-сессии записан). Если не может — стоп,
  владелец решает: выдать право или закрыть задачу как невозможную.
- [x] `bash app/scripts/verify.sh` проходит, сценарии из `Verification` зелёные.
- [x] Живой случай: routine опубликовала fix-PR, в течение 10 минут стартовал
  `Security automerge` с событием `workflow_dispatch` в живом режиме, PR слита в том же
  job после зелёного CI. **Вынесено** решением владельца 2026-12-08 в
  `08-12-26-app-04i-security-automerge-dispatch-live-check`.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Diff в пределах `Change Budget`.

## Implementation Steps

1. После деплоя 04g одна диагностическая routine-сессия делает dispatch с
   `dry-run=true`. Записать HTTP-код и id созданного запуска. 403/404 → стоп-условие.
2. Красные тесты на dispatch после publish и на выключатель в workflow.
3. `mw publish`: после успешной публикации — dispatch с предупреждением при ошибке.
   Workflow: живой ручной запуск требует `SECURITY_AUTOMERGE_ENABLED == 'true'`.
4. Skill и docs: routine не ждёт merge сама, автоматизация делает это.
5. Gate, деплой, живая проверка на следующей публикации.

## Related

- `07-12-26-app-04g-security-automerge-follow-pending` (должна быть сделана раньше).
- `03-12-26-app-08-goal-acceptance`.

## Verification Evidence

- Шаг 1: разовый облачный запуск в окружении routine пилотного проекта сделал dry-run
  dispatch: `HTTP/1.1 204 No Content`, запуск `47954984510` (`workflow_dispatch`, success).
- `bash app/scripts/verify.sh`: exit 0 (lint, test 280 bats, routine-config, renovate);
  `bats test/mw.bats test/security-automerge.bats`: 117/117. Новые сценарии (dispatch после
  security publish, нет dispatch при CI-fix/guard fail/`--failed`/`--dry-run`, предупреждение
  при ошибке dispatch, `MW_WORKER_REPO`, условие `if` workflow) были красными до реализации.
- Живой случай: вынесен решением владельца в
  `08-12-26-app-04i-security-automerge-dispatch-live-check`. Деплой app `main` `5a95d84`;
  ручной dry-run после деплоя `47958046344` success, `MW_MERGE_DRY_RUN: true`; ручной
  запуск routine пилотного проекта: очередь пуста (единственный security Issue — image).
- Review pass: `NO_BLOCKING_FINDINGS`; булево приведение `inputs.dry-run` подтверждено
  запуском `47680719222` (вход `false` → `MW_MERGE_DRY_RUN: false`).
- Diff: 3 production-файла (`bin/mw`, `security-automerge.yml`, `SKILL.md`); тесты
  `mw.bats`, `security-automerge.bats`, `security-targets.bats`, `renovate.cjs`; docs
  `app/PROJECT_MAP.md`, архитектура, runbook.

[Short summary](../short/07-12-26-app-04h-routine-dispatch-automerge-after-publish.md)
