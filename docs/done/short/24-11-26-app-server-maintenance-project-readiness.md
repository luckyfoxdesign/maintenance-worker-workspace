---
type: done_short
status: done
project: app
created: 2026-11-26
campaign: server-maintenance
task_id: SM-07
labels:
  - server-maintenance
area:
  - security
  - maintenance
related_code:
  - app/bin/mw
  - app/test/mw.bats
source:
  kind: discussion
---

# SM-07 — Готовность проектов к подключению

**Commits:**
- app `4519d4e` — "feat: enforce project readiness checks and dry-run onboarding"
- app `e1fc2fa` — "Merge task/server-maintenance-project-readiness"
- workspace `30335fe` — "docs: define readiness gates and pilot handoff"

## What Changed

- `mw add` проверяет lockfile, Docker invocation, PR workflow и успешный CI для текущего default-branch SHA; добавлен dry-run без записи labels/registry.
- Подготовлены один пилот и семь repo-local задач остальных приложений; stateful restore/migrations проверяются отдельно.
- Описан onboarding и handoff source/image/digest metadata. Частные сведения остаются вне публичного Git; production и активация не изменены.

## Verification Evidence

- Worker: ShellCheck + 30 Bats PASS; workspace gate PASS.
- Пилот: 90 browser tests + production smoke PASS локально и в CI; exact SHA/run evidence хранится в закрытом readiness record.
- Review один: `NO_BLOCKING_FINDINGS`; локальный merge сохранил проверенное дерево, бюджет соблюдён.
- Draft PR пилота требует ручного merge; свежий main CI и dry-run обязательны перед последующим подключением.

---
[Full plan](../long/24-11-26-app-server-maintenance-project-readiness.md)
