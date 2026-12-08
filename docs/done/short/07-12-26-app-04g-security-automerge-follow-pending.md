---
type: done_short
status: done
project: app
created: 2026-12-08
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

# Security automerge доводит пачку fix-PR до конца за один запуск

**Commits:**
- app `a2f6af6` — "feat: keep security automerge running while a fix-PR batch is in progress"
- app `65537b6` — "Merge task/04g-security-automerge-follow-pending" (deployed: `main` `8e6cf0b..65537b6`)
- workspace `7aa8aa4` — "docs: describe security automerge repeat passes and ci_pending"

## What Changed

- `security_merge_ci` различает «CI ещё идёт, ничего не упало» (код 3). Для head моложе 60 минут это `reason=ci_pending`, иначе прежний `ci_incomplete`.
- Живой запуск `Security automerge` повторяет полный проход до 8 раз с паузой 240 с, пока проход дал `merged PR`, `branch update requested` или `ci_pending`; dry-run — один проход; `timeout-minutes: 45`; упавший проход валит job.
- Правила merge, SHA-guard и update-branch из 04f не менялись.
- Живой повторный проход перенесён в `03-12-26-app-08-goal-acceptance`.

## Verification Evidence

- `bash app/scripts/verify.sh` OK (278/278 bats); `security-automerge.bats` 22/22.
- Деплой `main` `65537b6`; ручной dry-run run `47951703681` success, один проход.
- Review pass: `NO_BLOCKING_FINDINGS`.

---
[Full plan](../long/07-12-26-app-04g-security-automerge-follow-pending.md)
