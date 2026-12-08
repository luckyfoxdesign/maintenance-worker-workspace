---
type: done_long
status: done
project: app
created: 2026-12-07
area:
  - security-automerge
related_code:
  - app/scripts/security-automerge.sh
  - app/.github/workflows/security-automerge.yml
  - app/test/security-automerge.bats
  - app/test/security-automerge-setup.bash
source:
  kind: observation
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - docs/runbook-prod.md
---

**Commits:**
- app `a2f6af6` — "feat: keep security automerge running while a fix-PR batch is in progress"
- app `65537b6` — "Merge task/04g-security-automerge-follow-pending" (deployed: `main` `8e6cf0b..65537b6`)
- workspace `7aa8aa4` — "docs: describe security automerge repeat passes and ci_pending"


# Security automerge доводит пачку fix-PR до конца за один запуск

**Status:** done
**Last checked:** 2026-12-08

## Goal

Один живой запуск `Security automerge` сам продолжает работу, пока она в процессе:
ждёт свежий CI, ждёт CI после update-branch, проверяет остальные PR после merge. Пачка
fix-PR одного репо сливается за один запуск, а не за несколько cron-интервалов.

## Context

- 2026-12-07, `gh run list --event schedule` в worker: GitHub запускает все расписания
  репо раз в 8–10 часов. `security-automerge` (`11,41 * * * *`) — 12 запусков с 12-03.
  `maintenance-alerts` (`23 * * * *`) — 11. Ежедневные `security-scan` (`43 8`) и
  `renovate` (`17 8`) приходят около 17:20 UTC. Расписание GitHub работает best-effort,
  частые cron молча пропускаются. Чинить cron бесполезно.
- После 04f на одну отставшую PR нужно минимум два запуска: update-branch, потом merge
  после зелёного CI. Свежая PR с CI в процессе тоже ждёт следующего запуска. При запуске
  раз в 8–10 часов пачка сливается сутки.
- `security_merge_ci` возвращает 1 и для «CI идёт», и для «CI упал». Обе ветки пишут
  `reason=ci_incomplete`.
- Тариф GitHub Free: 2000 минут Actions в месяц на приватные репо. Ожидание внутри job
  стоит минут. Поэтому цикл ограничен и не держит упавший или зависший CI.
- Routine после публикации PR могла бы запускать automerge сама. Но есть ли у
  GitHub-подключения claude.ai право `actions: write`, не проверено. Это кандидат в
  отдельную задачу, а не в эту.

## Non-goals

- Не менять правила merge: `security_merge_issue`, `security_merge_pr`,
  `security_merge_proof`, `security_policy_check`, `security_required_verify`,
  SHA-guard и update-branch из 04f.
- Не менять cron и расписания других workflows. Не добавлять внешних планировщиков,
  routines и новых токенов.
- Не менять `bin/mw`, сканер, Renovate и routines.

## Invariants

- Каждый проход цикла — полный `mw security-automerge` со всеми прежними проверками.
  Никаких сокращённых merge.
- Цикл работает только в живом запуске. `--dry-run` делает ровно один проход без записей.
- Повтор только при признаке незавершённой работы в этом проходе: `merged PR`,
  `branch update requested` или `reason=ci_pending`.
- `ci_pending` только если ни один run/status не упал и head-коммит моложе 60 минут.
  Упавший CI и CI старше 60 минут дают прежний `ci_incomplete` без повтора.
- Не больше 8 проходов с паузой 240 секунд. `timeout-minutes` job не больше 45.
- Ошибка прохода (exit ≠ 0) завершает job с ошибкой, как раньше. Workflow-алерт остаётся.
- Секреты не попадают в лог.

## Change Budget

- At most 2 production files: `app/scripts/security-automerge.sh`,
  `app/.github/workflows/security-automerge.yml`.
- No new dependencies, scripts or workflows.
- No new abstraction layers.
- Тесты: `app/test/security-automerge.bats`, `app/test/security-automerge-setup.bash`.
  Docs: строки про automerge в `app/PROJECT_MAP.md`,
  `docs/product/architecture/maintenance-worker.md`, `docs/runbook-prod.md`.

## Verification

```bash
bash app/scripts/verify.sh
docker compose -f app/compose.yml run --rm test bats test/security-automerge.bats
gh workflow run security-automerge.yml -R luckyfoxdesign/maintenance-worker-app --ref main -f dry-run=true
gh run list -R luckyfoxdesign/maintenance-worker-app --workflow "Security automerge" --limit 5
```

Bats-сценарии (мок `gh`):

- run `in_progress`/`queued` или pending status, ничего не упало, head-коммит свежий →
  `reason=ci_pending`, merge нет;
- то же при head-коммите старше 60 минут → `reason=ci_incomplete`;
- упавший run при другом run в процессе → `reason=ci_incomplete`;
- нет ни одного run у свежего head → `reason=ci_pending`;
- workflow: цикл ограничен 8 проходами, пауза 240 с, `timeout-minutes` ≤ 45, повтор
  только по трём маркерам и только в живом режиме.

## Done When

- [x] `bash app/scripts/verify.sh` проходит, сценарии из `Verification` зелёные.
- [x] Ручной dry-run на `main` после деплоя: success, один проход.
- [x] Живой запуск с незавершённой работой (fix-PR с идущим CI или отставшая PR) сделал
  повторный проход в том же job. Если такого случая не будет до закрытия, пункт
  переносится в `03-12-26-app-08-goal-acceptance` решением владельца.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Diff в пределах `Change Budget`.

## Implementation Steps

1. Красные тесты на `ci_pending`/`ci_incomplete`.
2. `security_merge_ci`: отдельный код «CI в процессе». В `security_merge_one` —
   `ci_pending` при свежем head (`commit.committer.date` моложе 60 минут), иначе
   `ci_incomplete`.
3. Workflow: в живом режиме цикл до 8 проходов, пауза 240 с, повтор по маркерам;
   `timeout-minutes: 45`; тест workflow.
4. Docs, gate, деплой по `docs/runbook-prod.md`, dry-run на `main`.

## Execution notes

- 2026-12-08: реализация.
  - `security_merge_ci` возвращает 3, когда CI ещё идёт или не стартовал и ничего не упало: ни одного упавшего run, последние statuses только `success`/`pending`, хотя бы один run не `completed`, нет run вообще или есть `pending` status. Коды 0/1/2 прежние.
  - `security_merge_one` при коде 3 читает `repos/<repo>/commits/<sha>`. Дата коммита моложе 60 минут → `reason=ci_pending`, иначе или при нечитаемой дате → `ci_incomplete`. Ошибка чтения коммита → exit 1, как у остальных чтений.
  - Workflow: `set -o pipefail`, цикл `for pass in 1..8`, вывод через `tee` в `$RUNNER_TEMP`, повтор только в живом режиме по маркерам `: merged PR #`, `; branch update requested for PR #`, `reason=ci_pending;`, пауза 240 с, `timeout-minutes: 45`. Упавший проход валит job через `bash -e` + pipefail.
  - Тесты: в setup head-коммит по умолчанию старше 2 часов (`head_age`), поэтому прежние сценарии остались `ci_incomplete`. Новые: `ci_pending` для `in_progress`/`queued`/нет run/`pending` status на свежем head; `ci_incomplete` при упавшем run рядом с идущим, чужом `head_sha`, `pending`+`error` statuses, head старше 60 минут, нечитаемой дате; exit ≠ 0 без коммита. Поведенческий тест workflow: скрипт шага извлекается из YAML, `mw` и `sleep` подменены: 8 проходов и 7 пауз по 240 с на каждом маркере, 1 проход без маркера, 1 проход в dry-run, остановка и ошибка при exit 1.
  - Красный прогон до кода: 3 новых теста `not ok`, остальные 19 `ok`. После: 22/22.
  - Gate: `bash app/scripts/verify.sh` → `OK: all configured gates passed` (lint, 278/278 bats, routine-config, renovate) на ветке и повторно на `main` после слияния.
  - Diff: 2 production-файла (`scripts/security-automerge.sh`, `.github/workflows/security-automerge.yml`), 2 тестовых, `app/PROJECT_MAP.md`; docs workspace: `maintenance-worker.md`, `runbook-prod.md`. Новых зависимостей, скриптов и workflow нет.
  - Деплой: pre-deploy проверки (gate, `git log -p origin/main..HEAD` без секретов и отладки). Dry-run на ветке задачи (run `47951261827`, success, 1 проход). App `main` запушен `8e6cf0b..65537b6` (коммит `a2f6af6`, merge `65537b6`). Ручной dry-run на `main` (run `47951703681`, head `65537b6`): success, ровно одна строка `Pass 1 of 8`.
  - Живой случай: в момент деплоя ни у одного подключённого репо нет открытого security Issue с `fix-proposed`, повторный проход наблюдать не на чем.
  - Ветка `task/04g-security-automerge-follow-pending` осталась на origin после dry-run.
- 2026-12-08, закрытие: живого случая нет (в 00:16 UTC после деплоя не было ни одного scheduled-запуска, у подключённых репо 0 открытых security Issues с `fix-proposed`). Владелец принял перенос пункта о живом повторном проходе: он добавлен в Done When `03-12-26-app-08-goal-acceptance`.

## Related

- `06-12-26-app-04f-security-automerge-update-behind-fix-pr` (done): update-branch.
- `03-12-26-app-07-alerts-pr-awaiting-human`: зависшие PR.
- `03-12-26-app-08-goal-acceptance`.

## Verification Evidence

- Gate: `bash app/scripts/verify.sh` → `OK: all configured gates passed` (lint, 278/278 bats, routine-config, renovate) на ветке, на `main` после слияния и повторно при закрытии на `65537b6`. `docker compose -f app/compose.yml run --rm test bats test/security-automerge.bats` → 22/22 `ok`; до кода 3 новых теста были `not ok`.
- Dry-run на `main` после деплоя: run `47951703681` (head `65537b6`, `workflow_dispatch`, success), в логе ровно одна строка `Pass 1 of 8`. Перед деплоем dry-run на ветке задачи: run `47951261827`, success.
- Живой повторный проход: не наблюдался (0 открытых security Issues с `fix-proposed`); перенесён в Done When `03-12-26-app-08-goal-acceptance` решением владельца 2026-12-08.
- Review pass (один): `NO_BLOCKING_FINDINGS`.
- Diff: app `a2f6af6` — 2 production-файла (`scripts/security-automerge.sh`, `.github/workflows/security-automerge.yml`), `test/security-automerge.bats`, `test/security-automerge-setup.bash`, `PROJECT_MAP.md`; workspace `7aa8aa4` — `maintenance-worker.md`, `runbook-prod.md`. Новых зависимостей, скриптов и workflow нет.

[Short summary](../short/07-12-26-app-04g-security-automerge-follow-pending.md)
