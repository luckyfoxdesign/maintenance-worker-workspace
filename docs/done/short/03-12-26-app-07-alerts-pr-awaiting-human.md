---
type: done_short
status: done
project: app
created: 2026-12-05
area:
  - alerts
related_code:
  - app/scripts/maintenance-alerts.sh
  - app/test/maintenance-alerts.bats
source:
  kind: observation
related_docs:
  - docs/runbook-prod.md
  - docs/product/architecture/maintenance-worker.md
---

# Alerts о PR Renovate и fix-PR, которые ждут человека

**Commits:**
- app `5f289b1` — "feat: alert on stalled Renovate and routine fix PRs"
- app `cbc318a` — "fix: read stale PR CI from head Actions runs"
- workspace `c83a25f` — "docs: describe stalled worker PR alert coverage"
- workspace `0d7a50d` — "docs: require Actions read for alert PR CI"

## What Changed

- Stale-PR alerts охватывают не только security PR, но и PR с веток `renovate/…` и
  `claude/mw-<N>` того же репо; PR владельца с других веток и форки исключены.
- Renovate PR с pending `renovate/stability-days` (ожидание `minimumReleaseAge`) не
  даёт alert.
- CI PR читается из Actions runs head SHA вместо check runs: fine-grained PAT не
  читает check runs в приватных репо. `RENOVATE_TOKEN` получил Actions: Read.

## Verification Evidence

- `bash app/scripts/verify.sh` → `OK: all configured gates passed`; alerts bats 21/21.
- Dry-run на подключённых проектах: 4 зависших PR (fix-PR, два major, lock file
  maintenance), ноль записей.
- Ручной reconcile на `main` (по решению владельца вместо ожидания cron) → `success`,
  4 incident Issues `stale-pr (pr-awaiting-merge)`. Перед этим первый запуск упал с 403
  на check runs, и это исправлено.
- Ревью: один проход, `NO_BLOCKING_FINDINGS`.

---
[Full plan](../long/03-12-26-app-07-alerts-pr-awaiting-human.md)
