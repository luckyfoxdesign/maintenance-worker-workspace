---
type: done_long
status: done
project: app
created: 2026-12-06
area:
  - security-automerge
related_code:
  - app/scripts/security-automerge.sh
  - app/test/security-automerge.bats
  - app/test/security-automerge-setup.bash
source:
  kind: observation
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - docs/runbook-prod.md
---

**Commits:**
- app `2757607` — "fix: update a lagging security fix-PR branch and merge its new head"
- app `8e6cf0b` — "Merge task/04f-security-automerge-update-behind-fix-pr"
- workspace `7cc707e` — "docs: describe security automerge update of lagging fix-PR branches"


# Security automerge подтягивает `main` в отставший fix-PR и сливает его

**Status:** done
**Last checked:** 2026-12-07

## Goal

Несколько зелёных fix-PR одного репозитория сливаются автоматически друг за другом, без
ручных merge. Это критерий цели «уязвимость в пакете закрывается без ручной работы».

## Context

- 2026-12-06, пилотный проект: после requeue четыре package Issue получили fix-PR с
  зелёным CI. Один запуск `Security automerge` слил первый PR. Остальные он пропустил с
  `publication_ineligible`, потому что сразу после merge GitHub ещё пересчитывал
  `mergeable`. Следующие запуски дали бы `base_not_current`. Два PR слили вручную.
  Третий стал конфликтовать по lockfile, его исправление уже было в `main`, и PR закрыли.
- Причина: `security_merge_one` в `app/scripts/security-automerge.sh` требует
  `compare(<default>...<head>).status == ahead` и при отставании только пишет
  `base_not_current; skip`. Ветку `claude/mw-<n>` никто не обновляет, поэтому после
  первого merge в репозитории остальные fix-PR не сливаются никогда.
- Второе препятствие для любого обновления ветки: `security_merge_proof` требует, чтобы
  `sha` в комментарии `mw:security-published` совпадал с текущим head PR. Новый head
  после обновления ветки proof не пройдёт.
- GitHub API `PUT /repos/{owner}/{repo}/pulls/{n}/update-branch` с `expected_head_sha`
  мержит default branch в ветку PR от имени владельца токена. Force push нет, история не
  переписывается. При конфликте или сменившемся head API отвечает 422 и ничего не пишет.
- Workflow использует `secrets.RENOVATE_TOKEN` (classic PAT с правом записи). Push от
  PAT, в отличие от `GITHUB_TOKEN`, запускает CI проекта на новом head.
- Cron automerge `11,41 * * * *`: после обновления ветки и зелёного CI следующий запуск
  сливает PR штатным путём.
- Решение по конфликту: только запись `reason=update_conflict; skip` в лог, без записей в
  GitHub. Зависший PR уже покрывают уведомления задачи 07. Закрытие PR, исправление
  которого уже есть в `main`, остаётся отдельной задачей, если повторится.
- Репозиторий workspace публичный: в docs не называть подключённые проекты, номера Issues
  и PR.

## Non-goals

- Не менять `bin/mw` (claim/guard/publish), формат комментария `mw:security-published`,
  routines, Renovate и сканер.
- Не закрывать PR и Issues, не снимать и не ставить labels.
- Не делать force push, не удалять ветки, не создавать коммиты локально в проекте.
- Не менять политику automerge (`security_policy_check`, `security_required_verify`) и
  workflow `security-automerge.yml`.

## Invariants

- Merge только SHA-guarded (`merge` с `sha` текущего head), только при зелёном CI этого
  head и пройденной required verification и policy для `base...head`.
- Принимается head, отличный от опубликованного, только если от опубликованного SHA до
  него ведёт цепочка первых родителей из merge-коммитов, каждый с двумя родителями.
  Второй родитель каждого — предок текущего default branch, коммит подписан GitHub
  (`verification.verified == true`). Любой другой head даёт `publication_ineligible`.
- `--dry-run` не делает ни одной записи в GitHub и печатает
  `would update branch of PR #<n>`.
- `update-branch` вызывается только с `expected_head_sha` и только для PR, прошедшего
  проверки Issue, PR и proof.
- Секреты не попадают в лог.

## Change Budget

- Production: не больше 1 файла (`app/scripts/security-automerge.sh`).
- Тесты: `app/test/security-automerge.bats`, `app/test/security-automerge-setup.bash`.
- Docs: `app/PROJECT_MAP.md`, `docs/product/architecture/maintenance-worker.md`,
  `docs/runbook-prod.md`, только строки про automerge.
- Без новых зависимостей, скриптов, workflows и abstraction layers.

## Verification

```bash
bash app/scripts/verify.sh
docker compose -f app/compose.yml run --rm test bats test/security-automerge.bats
gh run list -R luckyfoxdesign/maintenance-worker-app --workflow "Security automerge" --limit 10
```

Bats-сценарии (мок `gh` из `security-automerge-setup.bash`):

- head отстал от default branch → вызывается `update-branch` с `expected_head_sha`, лог
  `reason=base_not_current; branch update requested`, merge нет;
- `update-branch` вернул 422 → лог `reason=update_conflict; skip`, запуск не падает;
- `--dry-run` при отставании → `would update branch`, ни одного write-вызова;
- head = merge от GitHub поверх опубликованного SHA, второй родитель в default branch,
  CI зелёный → merge с `sha` нового head;
- head с чужим коммитом поверх опубликованного SHA (не merge, или не verified, или второй
  родитель не в default branch) → `publication_ineligible`, ни update, ни merge.

## Implementation Steps

1. Тест на отставание и proof нового head, сначала красный.
2. В `security_merge_proof` принять head, который подходит под правило из `Invariants`.
   Исходный опубликованный SHA берётся из proof-комментария.
3. В ветке `base_not_current` вызвать `update-branch` с `expected_head_sha`, обработать
   202, 422 и dry-run.
4. Обновить строки про automerge в docs.
5. Живая проверка: дождаться двух и более fix-PR одного репо (естественно или после
   requeue `needs-human` Issues) и посмотреть, как их сливают запуски `Security automerge`.

## Done When

- [x] `bash app/scripts/verify.sh` проходит, пять bats-сценариев из `Verification` зелёные.
- [x] ~~Живой случай на подключённом проекте: fix-PR, отставший после merge другого fix-PR,
  получил update branch от automerge, прошёл CI и был слит automerge без ручных действий,
  Issue закрыта.~~ Перенесено в `03-12-26-app-08-goal-acceptance` решением владельца
  2026-12-07 (изменение контракта, см. Progress).
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Diff в пределах `Change Budget`.
- [x] Прошёл не больше одного прохода ревью.

## Progress (2026-12-06)

- `bash app/scripts/verify.sh`: OK, all configured gates passed; `bats test/security-automerge.bats`: 19/19 ok.
- Review pass ran once: `NO_BLOCKING_FINDINGS`. Do not run it again.
- Diff: 1 production file, 2 test files, automerge lines in `app/PROJECT_MAP.md`, runbook, architecture.
- Commits: app `2757607` (merge `8e6cf0b`, deployed); workspace docs `7cc707e`.
- Deploy 2026-12-06: pre-deploy checks OK (verify.sh, outgoing log = the 2 task commits, no secrets), pushed
  app `main` f06a08a..8e6cf0b. Manual dry-run of `Security automerge` on 8e6cf0b: success, no lagging fix-PR
  at that moment (only `policy_selected` / `pr_not_unique`).
- 2026-12-07: live case not observed. Since the deploy only the manual dry-run ran (scheduled automerge
  fires every 8–9 h), and an owner's manual dependency migration plus a live rescan closed every package
  Issue of the pilot, so no fix-PR is queued. Owner decision 2026-12-07 (user requirement = contract change):
  move the live item to `03-12-26-app-08-goal-acceptance` and close 04f on test evidence.
- Live-check risk: the proof also requires `committer.login == "web-flow"`; if GitHub reports another committer for
  update-branch merges, the PR gets `publication_ineligible` (safe skip) and the check needs adjustment.

## Related

- Architecture: `docs/product/architecture/maintenance-worker.md`, раздел «Путь к цели».
- Related tasks: `06-12-26-app-04e-routine-requeue-existing-draft-branch` (done),
  `03-12-26-app-07-alerts-pr-awaiting-human`, `03-12-26-app-08-goal-acceptance`.

## Verification Evidence

- Gate: `bash app/scripts/verify.sh` → `OK: all configured gates passed` on deployed app `main`
  `8e6cf0b`; `bats test/security-automerge.bats` → `1..19`, 19 ok. Five new scenarios: diverged head →
  `update-branch -f expected_head_sha=<sha>` and `branch update requested`, no merge; 422 →
  `update_conflict; skip`, exit 0; dry-run → `would update branch of PR #7`, zero writes; GitHub merge head
  over the published SHA → merge with the new head SHA; foreign head (single parent, unverified, other
  committer, wrong first parent, second parent not in default branch) → `publication_ineligible`, no writes.
  The old `diverged → skip` case now checks `behind`/`identical` → `base_not_current; skip`.
- Workspace gate: `bash scripts/verify.sh` → `OK: all workspace gates passed`.
- Live item: moved to `03-12-26-app-08-goal-acceptance` by owner decision 2026-12-07 (Progress).
  Deploy evidence: app `main` pushed `f06a08a..8e6cf0b`; manual dry-run of `Security automerge` on
  `8e6cf0b` succeeded (`gh run list ... --workflow "Security automerge"`).
- Review: one pass, `NO_BLOCKING_FINDINGS`.
- Budget: production 1 file (`app/scripts/security-automerge.sh`); tests `app/test/security-automerge.bats`,
  `app/test/security-automerge-setup.bash`; docs: one line in `app/PROJECT_MAP.md`, automerge lines in
  `docs/runbook-prod.md` and `docs/product/architecture/maintenance-worker.md`. No new dependencies,
  scripts or workflows.

[Short summary](../short/06-12-26-app-04f-security-automerge-update-behind-fix-pr.md)
