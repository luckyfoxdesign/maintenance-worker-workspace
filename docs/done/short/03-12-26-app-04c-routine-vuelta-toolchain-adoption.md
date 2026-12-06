---
type: done_short
status: done
project: app
created: 2026-12-06
area:
  - routine
  - security-scan
related_code:
  - app/bin/mw
  - app/ROUTINE.md
source:
  kind: observation
related_docs:
  - app/SECURITY-SCAN.md
  - docs/runbook-prod.md
---

# Принять vuelta без forced pull: package Issue в routine доходит до fix-PR

**Commits:**
- app `f2d18b0` — "feat: adopt vuelta 32f5440 that builds repair toolchains without forced pull"
- app `5faef43` — "Merge pull request #72: adopt vuelta 32f5440 without forced toolchain pull"

## What Changed

- Worker закрепляет vuelta `32f5440` (сборка repair toolchain без forced pull и с CA
  машины): тег релиза-зеркала, имя кэша и sha256 в `bin/mw`, `security-cache.sh`, двух
  workflow, `SECURITY-SCAN.md` и тестах; примечание о forced pull в `ROUTINE.md` заменено.

## Verification Evidence

- `bash app/scripts/verify.sh` → `OK: all configured gates passed`; PR #72 `fixture` pass.
- Облако: `mw security-fix` проходит; package Issue дошла до fix-PR, смержен automerge
  (после исправления сети sandbox в `04d`). Requeue с draft-веткой — follow-up `04e`.
- Один проход ревью: `NO_BLOCKING_FINDINGS`.

---
[Full plan](../long/03-12-26-app-04c-routine-vuelta-toolchain-adoption.md)
