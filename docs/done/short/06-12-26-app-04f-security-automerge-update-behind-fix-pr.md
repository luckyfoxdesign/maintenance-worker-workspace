---
type: done_short
status: done
project: app
created: 2026-12-07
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

# Security automerge подтягивает `main` в отставший fix-PR и сливает его

**Commits:**
- app `2757607` — "fix: update a lagging security fix-PR branch and merge its new head"
- app `8e6cf0b` — "Merge task/04f-security-automerge-update-behind-fix-pr"
- workspace `7cc707e` — "docs: describe security automerge update of lagging fix-PR branches"

## What Changed

- Причина: после merge одного fix-PR остальные fix-PR репо отставали от default branch, и automerge
  навсегда пропускал их с `base_not_current`.
- `app/scripts/security-automerge.sh`: для `diverged` head automerge вызывает
  `PUT pulls/<n>/update-branch` с `expected_head_sha` (dry-run только пишет `would update branch`;
  422 → `update_conflict; skip`). Для `behind`/`identical` по-прежнему skip.
- Proof публикации переходит на новый head только по цепочке первых родителей из подписанных GitHub
  (`web-flow`, `verified`) merge-коммитов с двумя родителями, второй родитель — предок default branch,
  не больше 10 шагов. Любой другой коммит → `publication_ineligible`. Следующий запуск сливает новый
  head после зелёного CI штатным SHA-guarded путём.
- Живая проверка перенесена в `03-12-26-app-08-goal-acceptance` решением владельца.

## Verification Evidence

- `bash app/scripts/verify.sh` → `OK: all configured gates passed`; `security-automerge.bats` 19/19,
  включая 5 новых сценариев (update, 422, dry-run, merge нового head, чужой head).
- Деплой: app `main` `f06a08a..8e6cf0b`; ручной dry-run `Security automerge` на `8e6cf0b` — success.
- Один проход ревью: `NO_BLOCKING_FINDINGS`. Бюджет: 1 production-файл, 2 тестовых, строки docs.

---
[Full plan](../long/06-12-26-app-04f-security-automerge-update-behind-fix-pr.md)
