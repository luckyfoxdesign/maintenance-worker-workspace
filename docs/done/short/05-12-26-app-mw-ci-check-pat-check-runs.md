---
type: done_short
status: done
project: app
created: 2026-12-06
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

# `mw` ci_check читает check runs: проверить токен routine, при 403 перейти на Actions runs

**Commits:**
- workspace `3427ea4` — "docs: name the identities mw uses to read CI"

## What Changed

- Проверено, под какими идентичностями `mw` читает CI. На хосте это `gh auth` владельца, в routine — claude.ai GitHub connection. Обе читают check runs приватных репо, 403 нет.
- Код `app/bin/mw` не менялся. В runbook записано, кто читает CI и что fine-grained PAT для `mw scan` и `mw status` не подходит.

## Verification Evidence

- Хост: `gh api …/check-runs` → 200 на двух приватных репо. Routine: heartbeat `finish` 2026-12-05 19:03Z после обязательного `ci_check`; прямой вызов в сессии не делался.
- `bash app/scripts/verify.sh` → OK (262 Bats); workspace gate → OK. Ревью: один проход, `NO_BLOCKING_FINDINGS`.

---
[Full plan](../long/05-12-26-app-mw-ci-check-pat-check-runs.md)
