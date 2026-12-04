---
type: done_short
status: done
project: app
created: 2026-12-04
area:
  - renovate
related_code:
  - app/renovate/default.json
  - app/bin/mw
  - app/test/renovate.cjs
  - app/test/mw.bats
source:
  kind: observation
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - docs/runbook-prod.md
---

# Automerge npm lock file maintenance при зелёном CI

**Commits:**
- app `9181c74` — "feat: automerge npm lock file maintenance on green CI"
- workspace `79a3c24` — "docs: document npm lock file maintenance automerge policy"

## What Changed

- Причина висящих PR: у lock file maintenance нет даты релиза, и при дефолтном
  `timestamp-required` `renovate/stability-days` навсегда `PENDING` (Renovate 45.1.0).
- Решение владельца — только npm: правило `lockFileMaintenance` + `npm` с
  `minimumReleaseAgeBehaviour: timestamp-optional` и `automerge: true`; 3 дня соблюдает npm
  через `--before`. uv остаётся ручным.
- `mw add` дописывает `{matchUpdateTypes: [lockFileMaintenance], automerge: false}`:
  `matchPackageNames` не матчит lock file maintenance, и новые проекты иначе сливали бы его
  без одобрения.
- Архитектура и runbook описывают новую политику и оба ручных правила onboarding'а.

## Verification Evidence

- `bash app/scripts/verify.sh` → `OK: all configured gates passed` (237 bats, 17 renovate-тестов).
- Новые тесты на настоящем `flattenUpdates`: npm — automerge и `green`, uv и новый проект —
  ручной merge.
- Один проход ревью: `NO_BLOCKING_FINDINGS`; 4 production-файла в пределах бюджета.

---
[Full plan](../long/03-12-26-app-05-renovate-lockfile-automerge.md)
