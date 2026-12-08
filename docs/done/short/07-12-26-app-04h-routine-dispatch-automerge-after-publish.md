---
type: done_short
status: done
project: app
created: 2026-12-08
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

# Routine запускает security automerge сразу после публикации fix-PR

**Commits:**
- app `4542d2b` — "feat: start security automerge right after a security fix-PR is published"
- app `5a95d84` — "Merge task/04h-routine-dispatch-automerge-after-publish" (deployed: `main` `65537b6..5a95d84`)
- workspace `04e3355` — "docs: describe security automerge dispatch after a security publish"

## What Changed

- Успешный security `mw publish` сразу делает REST dispatch `Security automerge` в репо worker (`MW_WORKER_REPO`, `ref=main`, `dry-run=false`); ошибка запуска только предупреждает, расписание остаётся запасным путём. CI/Renovate fix-PR dispatch не делают.
- Workflow: любой живой запуск требует `SECURITY_AUTOMERGE_ENABLED == 'true'`; ручной dry-run разрешён всегда (раньше ручной живой запуск обходил выключатель).
- Skill: routine не ждёт и не делает merge сама; предупреждение о dispatch не считается ошибкой.
- Право dispatch у GitHub-подключения routine проверено до кода; живой случай вынесен в `08-12-26-app-04i-security-automerge-dispatch-live-check`.

## Verification Evidence

- `bash app/scripts/verify.sh` OK (280 bats); `mw.bats` + `security-automerge.bats` 117/117.
- Dry-run dispatch из routine-окружения: HTTP 204, run `47954984510`.
- Деплой `main` `5a95d84`; ручной dry-run run `47958046344` success.
- Review pass: `NO_BLOCKING_FINDINGS`.

---
[Full plan](../long/07-12-26-app-04h-routine-dispatch-automerge-after-publish.md)
