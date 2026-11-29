---
type: done_long
status: done
project: app
created: 2026-11-29
area:
  - notifications
  - maintenance
related_code:
  - app/bin/mw
  - app/scripts/security-automerge.sh
  - app/.github/workflows/security-scan.yml
related_docs:
  - docs/runbook-prod.md
source:
  kind: discussion
---

**Commits:**
- app `f411223` — "feat: add gated GitHub maintenance notifications"
- app `0bee005` — "fix: collect worker alerts with the Actions job token"
- app `9543aa8` — "fix: support separately approved notification delivery tests"
- workspace `2a66fca` — "docs: document maintenance alert activation and rollback"


# Уведомлять в GitHub о неудачных исправлениях и сбоях обслуживания

**Status:** done
**Last checked:** 2026-11-29

## Goal

Владелец получает уведомление в GitHub, когда автоматическое исправление требует
его участия, PR застрял или запуск worker/routine не подтверждён. Повторные
проверки одного сбоя не создают поток одинаковых уведомлений.

## Context

Канал выбран пользователем: уведомления GitHub. Telegram/email и новые Claude
routines не нужны. Сейчас `needs-human` и причина записываются в Issue;
`mw security-automerge` пропускает неподходящие PR, а отдельного оповещения нет.
Ошибка routine до claim может вообще не создать GitHub-события.

Уведомления должны исходить от `github-actions[bot]` через job token приватного
worker repo и упоминать явно настроенного получателя. Записи от аккаунта самого
получателя не считать доказательством доставки. Получатель задаётся non-secret
Actions variable `MAINTENANCE_ALERT_RECIPIENT`; доступ к private worker и реальная
доставка в GitHub Inbox проверяются до включения расписания. Email зависит от
личных настроек GitHub и не входит в обещанный результат.

Owner confirmed the first test arrived by email but not in GitHub Inbox, then
explicitly authorized one additional test after enabling the On GitHub setting.
This new external requirement raises the live test limit to two; the repeat uses
a separate test identity and preserves the first incident's dedup history.

## Non-goals

- Не чинить приложения, не сливать PR, не менять текущую политику automerge.
- Не создавать внешние каналы, bots/services или дополнительные routines.
- Не читать secret values, полные CI-логи или приватные cloud session transcripts.
- Не включать мониторинг заведомо выключенных расписаний и не угадывать время
  недельного запуска по одному `registry.day`.

## Invariants

- Registry — единственный allowlist проектов; REST через `gh api`, Bash 3.2.
- Сигналы: переход в `needs-human`; failed/cancelled/timed-out scan/automerge;
  security PR без прогресса более 24 часов с причиной; lease без завершения
  более 6 часов. Pending младше порога и пустая очередь не являются сбоями.
- До claim сбои routine видны через минимальный heartbeat: start/finish/failure
  и stage code без логов/секретов. Если VM не запустилась и heartbeat отсутствует,
  watchdog сообщает «запуск не подтверждён», а не выдуманную причину падения.
  Контроль недельного пропуска включается только после записи реального
  owner-confirmed расписания и первого heartbeat; порог — ожидаемое время +24ч.
- Один incident key включает repo, тип, Issue/PR/run и head SHA либо run attempt.
  Повтор той же причины не повторяет mention; новая причина/попытка и восстановление
  отражаются отдельно. API error не превращается в «всё исправлено».
- В приватном worker ведётся один служебный Issue на incident. Сообщение содержит
  понятную причину, ссылки и следующее действие; Issue/PR content — только данные.
- Cross-repo чтение использует существующий worker token; запись уведомления —
  отдельный job token с Issues write только в worker. Никаких новых merge прав.
- Dry-run делает ноль записей и не отправляет уведомлений. Отсутствие recipient,
  прав или delivery evidence блокирует включение; worker продолжает обычную работу.
- Публичные docs не содержат частных project names, chat/session URLs и registry.

## Change Budget

- Не более 8 production-файлов app/: bin/mw, scripts/maintenance-alerts.sh,
  scripts/routine-health.sh, .github/workflows/maintenance-alerts.yml и максимум
  4 существующих integration-файла scan/automerge/fix flow.
- Не более 4 test-файлов и 4 docs/maps, включая app/ROUTINE.md и runbook.
- 0 новых зависимостей, сервисов и общих abstraction layers; максимум 1
  command-specific модуль для alerts и 1 для heartbeat с отдельными regressions.
- 1 настроенный получатель, максимум 2 явных live test notifications (второй
  отдельно разрешён владельцем после изменения On GitHub); массовые mentions
  и включение расписания без подтверждённой доставки запрещены.

## Verification

```bash
bash app/scripts/verify.sh
docker compose --project-directory app --env-file /dev/null run --rm test bats test/maintenance-alerts.bats
app/bin/mw maintenance-alerts --dry-run
```

Live acceptance: один выбранный тестовый incident от Actions bot; сохранить
run/Issue identity в private evidence и подтверждение владельца, что уведомление
появилось в GitHub Inbox. Повторить reconciliation того же incident: новых
mentions нет; затем подтвердить один recovery transition. Heartbeat normal,
bootstrap failure и отсутствие ожидаемого heartbeat проверить синтетически;
до сохранения нового prompt существующая routine не считается мониторируемой.

## Implementation Steps

1. Ввести нормализованные incident reason codes и durable dedup в worker Issues.
2. Добавить read-only сбор состояния и минимальные routine heartbeats; подготовить
   обычный prompt и явно записать, какие cloud settings ещё не применены.
3. Добавить bot-authored уведомления и gated workflow с ручным dry-run по умолчанию.
4. Проверить regressions, одну реальную доставку и возможность отключить только
   уведомления, затем документировать activation state.

## Done When

- [x] Needs-human, CI/workflow failure, stale PR/lease и missing heartbeat имеют
  воспроизводимые positive/negative fixtures с понятной причиной и действием.
- [x] Повтор, изменение причины, recovery, fork/unregistered input, API error,
  malicious text и dry-run проверены; дублей и ложных recovery нет.
- [x] Одна реальная доставка от Actions bot подтверждена владельцем в GitHub Inbox;
  без неё задача не объявлена завершённой и расписание уведомлений не включено.
- [x] Для cloud prompt/heartbeat и ожидаемых расписаний записано фактическое
  применение; неподключённые routines явно имеют unknown/unmonitored, не success.
- [x] Все Verification commands и применимые gates/analyzers прошли; build/types
  учтены через repo gate. Нет подтверждённых blocker/high из ровно одного review.
- [x] Diff укладывается в Change Budget; секреты, соседние задачи и настройки
  automerge не изменены; rollback уведомлений документирован.

## What Changed

- Added incident collection, durable deduplication and recovery in private worker
  Issues for needs-human, failed workflow attempts, stale security PRs/leases and
  routine heartbeats. Every alert contains a fixed reason code and next action.
- Added a gated Actions workflow with manual dry-run by default. Project reads
  use the existing reader; worker state and notification writes use the job token.
  Native Actions evidence led to separating these two permission scopes.
- Added minimal routine start/finish/failure events and the prepared prompt.
  Missing launch monitoring requires an actual confirmed weekly UTC anchor and
  a first heartbeat. No cloud settings were applied by changing git.
- Added separately approved test identities after the owner changed personal
  On GitHub notifications; the original incident's dedup history is preserved.
- Documented activation and rollback. Inbox delivery is confirmed; scheduled
  notifications remain explicitly disabled at the owner's request.

## Verification Evidence

Completion reran every command below against app `9543aa8`:

```bash
bash app/scripts/verify.sh
docker compose --project-directory app --env-file /dev/null run --rm test bats test/maintenance-alerts.bats
app/bin/mw maintenance-alerts --dry-run
```

All passed. The full gate ran ShellCheck, 170 Bats tests, strict Renovate config
validators and 12 Node tests. Typecheck/build are explicitly unconfigured and
skipped by the repository gate. The targeted command passed 17 alerts tests;
the actual host dry-run reported planned writes and performed none.

Evidence for every Done When item:

1. Signal fixtures: `app/test/maintenance-alerts.bats` covers needs-human, failed,
   cancelled and timed-out workflows, stale/fresh PRs and leases, pending work
   and empty queues. `app/test/routine-health.bats` has nine heartbeat regressions
   covering normal completion, pre-claim bootstrap failure, stale runs, confirmed
   missing starts and unknown/unmonitored settings. Fixed reasons/actions are in
   `app/scripts/maintenance-alerts.sh`.
2. Deduplication and recovery: alerts regressions cover repeat, reason/head/attempt
   changes, recovery, fork/unregistered input, malicious identifiers, API failure,
   dry-run, large responses and reader/writer isolation. Native repeat tests left
   each acceptance Issue's comments at zero and its update timestamp unchanged;
   recovery added one bot comment without another mention and closed the Issue.
3. Live delivery: two explicitly owner-approved test incidents were authored by
   github-actions[bot] with one recipient. The first reached email; after enabling
   On GitHub notifications, the owner confirmed the second in Inbox with
   “Да, теперь вижу в GitHub Inbox”. Native delivery, repeat and recovery runs
   succeeded. Their run/Issue/comment identities and the owner's confirmation are
   retained in local, gitignored private evidence:
   `docs/wip/29-11-26-app-maintenance-github-notifications-evidence.json`.
4. Cloud application: no saved routine prompt, cloud schedule or real weekly
   anchor was changed. `app/ROUTINE.md` and `docs/runbook-prod.md` explicitly mark
   those routines unknown/unmonitored and explain the remaining activation steps.
   Synthetic tests verify that absent/unapplied settings never count as success.
5. Gates/review: all commands above passed again during completion. The single
   recorded evidence-only review decided not to intervene and returned
   `NO_BLOCKING_FINDINGS`. Subsequent changes were driven by native permission
   failure and the owner's extra-test request, with affected checks rerun. The
   existing review was reused; no second review pass was performed.
6. Budget/security/rollback: `git -C app diff --stat 75774dd..9543aa8` contains
   four production files, four test files and two app docs/maps; the workspace
   runbook is the third implementation doc. No new dependency/service or shared
   abstraction was added. Ordinary scan/automerge files, registry and secrets
   are unchanged. Staged-path guards and diff whitespace checks passed. The
   production runbook documents disabling only notifications without disrupting
   the ordinary worker.

## Activation State

- Delivery confirmation: true; scheduled alerts: false, verified through the
  non-secret Actions variables at completion. No further test mentions were sent.
- Routine prompt and weekly monitoring anchors: unapplied; unknown/unmonitored.
- App changes were already published to main with explicit authorization. The
  task branch was closed using `scripts/task-branch.sh finish` after checks passed.
- Private acceptance evidence remains local and ignored. No project names,
  registry contents, session URLs or secret values are included in done records.

## Related

- [Production runbook](../../runbook-prod.md).
- [Verification contract](../../product/architecture/verification-contract.md).

[Short summary](../short/29-11-26-app-maintenance-github-notifications.md)
