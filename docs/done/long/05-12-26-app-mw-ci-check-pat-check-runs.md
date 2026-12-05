---
type: done_long
status: done
project: app
created: 2026-12-05
area:
  - scan
  - ci
related_code:
  - app/bin/mw
  - app/test/mw.bats
source:
  kind: observation
related_docs:
  - docs/runbook-prod.md
  - app/ROUTINE.md
---

**Commits:**
- workspace `3427ea4` — "docs: name the identities mw uses to read CI"


# `mw` ci_check читает check runs: проверить токен routine, при 403 перейти на Actions runs

**Status:** done
**Last checked:** 2026-12-06

## Goal

`mw scan` и `mw status` видят реальный CI default branch и PR при той GitHub-идентичности,
с которой они работают. Если check runs этой идентичности недоступны, `ci_check` читает
Actions runs и statuses, а не падает на каждом запуске.

## Context

- 2026-12-05, задача `05-12-26-app-security-automerge-check-runs-pat`: fine-grained PAT
  (`RENOVATE_TOKEN`) получил `Resource not accessible by personal access token (HTTP 403)`
  на `repos/<repo>/commits/<sha>/check-runs` в приватном репо. У fine-grained PAT нет
  права Checks. Alerts и security automerge перешли на Actions runs с правом Actions: Read.
- `ci_check` в `app/bin/mw` читает тот же `commits/<sha>/check-runs?per_page=100` и
  `commits/<sha>/status`. Вызовы: `ci_settle_pr` (Renovate PR), `handle_issue` (fix PR),
  `scan_repo` (default branch), `cmd_status` (Renovate PR).
- `ci_check` не вызывается ни в одном workflow этого репо с `RENOVATE_TOKEN`.
  `mw scan` работает в Claude routines через claude.ai GitHub connection (runbook: routines
  не получают секретов). `mw status` работает на хосте под `gh auth` владельца.
  403 под этими идентичностями не наблюдался. Подтверждено только для fine-grained PAT.
- Health Issues routines записывают только stage, без вывода, поэтому по ним 403 не виден.
- Ошибка чтения уже не выглядит как pending: при сбое `gh api` `ci_check` возвращает 1,
  а вызывающие падают с `cannot read CI`. Сломанное чтение остановит scan, а не скроет CI.
- `CI_FAILED` берёт `id` check run как id Actions job для `failure_log`
  (`actions/jobs/<id>` и `/logs`). При переходе на Actions runs id failed jobs придётся
  брать из `actions/runs/<id>/jobs`.
- Check runs сторонних GitHub Apps через Actions runs не видны. Statuses остаются.
- Допущение: сначала собирается доказательство (шаг 1). Код меняется, только если
  идентичность routine или хоста получает 403 на check-runs.

## Non-goals

- Не менять семантику `CI_STATE` (`green`, `pending`, `failed`, `red`), однократный rerun
  в `ci_settle_pr` и переходы labels (`needs-human` для red fix PR).
- Не трогать `scripts/security-automerge.sh` и `scripts/maintenance-alerts.sh`.
- Не давать routines секреты и не менять права claude.ai GitHub connection.

## Invariants

- Сбой или неполный ответ при чтении CI роняет вызывающую команду (`cannot read CI`) и
  никогда не даёт `green` или `pending`.
- API payloads попадают в jq через stdin, не через argv (Linux argv limit 128 KB).
- `failure_log` по-прежнему получает id, имя и URL упавшего Actions job.
- `bin/mw` остаётся совместим с bash 3.2.

## Change Budget

- Не больше 1 production-файла: `app/bin/mw`. Тесты, `app/ROUTINE.md` и runbook не считаются.
- Без новых зависимостей и абстракций. Одна вспомогательная функция для чтения Actions
  runs и failed jobs допустима.
- Если по шагу 1 403 нет: 0 production-файлов, только запись доказательства и runbook.

## Verification

```bash
bash app/scripts/verify.sh
```

Шаг 1, доказательство (в сессии routine через claude.ai GitHub connection и на хосте):

```bash
gh api "repos/<private-repo>/commits/<default-sha>/check-runs?per_page=1" --jq .total_count
```

Если 403 есть, тесты в `app/test/mw.bats`:

- успешные Actions runs и statuses дают `green`, нет runs и statuses дают `pending`;
- failed run даёт `failed`, а `CI_FAILED` содержит id упавшего job из `actions/runs/<id>/jobs`;
- 403 или неполная пагинация роняют `mw scan` и `mw status` с `cannot read CI`;
- runs больше одной argv-строки обрабатываются.

## Done When

- [x] Записан результат шага 1 для идентичности routine и хоста: 200 или 403, дата, репо
      без имени в публичных docs.
- [x] Если 403 есть: `ci_check` читает Actions runs и statuses, тесты из `Verification`
      проходят. Если нет: код не менялся, решение записано.
- [x] Runbook или `app/ROUTINE.md` называет, под какой идентичностью `ci_check` читает CI
      и какие права ей нужны.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Дифф в пределах `Change Budget`.

## Step 1 Evidence

- Хост, 2026-12-05, `gh auth` владельца (OAuth, scopes `gist`, `read:org`, `repo`):
  `gh api repos/<private-repo>/commits/<default-sha>/check-runs?per_page=1 --jq .total_count`
  на двух подключённых приватных репо → 200, `2` и `1`.
- Routine, claude.ai GitHub connection: косвенно. `scan_repo` всегда вызывает `ci_check`
  для default branch, а при ошибке scan падает с `cannot read CI`, и routine пишет
  `failure scan`. Запуски 2026-12-05 19:03Z обеих routines дошли до heartbeat
  `finish/finish`. Сбои `failure scan` в 18:51Z вызваны jq argv (исправлено в app
  `9206ee1`, 19:02Z), а не 403. Прямой вызов `gh api` в сессии routine не делался.
- Решение: 403 нет ни у одной идентичности `ci_check`, поэтому `app/bin/mw` не меняется
  (0 production-файлов). Идентичность и права записаны в `docs/runbook-prod.md` → «Where
  It Runs».

## Related

- `docs/wip/05-12-26-app-security-automerge-check-runs-pat.md`

## Verification Evidence

- Шаг 1: хост → 200 на двух приватных репо; routine → 200 косвенно, через heartbeat `finish`
  после обязательного `ci_check` в scan (подробно в «Step 1 Evidence»).
- Код: 403 нет, `app/bin/mw` не менялся, 0 production-файлов. Решение записано в «Step 1 Evidence».
- Runbook: `docs/runbook-prod.md` → «Where It Runs» называет обе идентичности и права (workspace `3427ea4`).
- `bash app/scripts/verify.sh` → `OK: all configured gates passed` (262 Bats, 0 `not ok`); `scripts/verify.sh` → OK.
- Ревью: один проход, `NO_BLOCKING_FINDINGS`.

[Short summary](../short/05-12-26-app-mw-ci-check-pat-check-runs.md)
