---
type: done_short
status: done
project: app
created: 2026-12-03
area:
  - routine
  - security-scan
related_code:
  - app/bin/mw
  - app/scripts/security-cache.sh
  - app/.github/workflows/security-scan.yml
source:
  kind: observation
related_docs:
  - app/SECURITY-SCAN.md
  - docs/runbook-prod.md
---

# Routine скачивает базу Trivy: принять готовый worker PR с CA сканера

**Commits:**
- app `ac69885` — "Merge pull request #8: trust the operator CA in the pinned routine scanner"
- workspace `9cdfea6` — "docs: split routine vuelta fix environment into task 04b"

## What Changed

- Worker принял vuelta с opt-in CA сканера (закреплённый checksum, зеркало в релизе
  worker) и пересоздаёт конфиг сканера из policy при каждом запуске (PR #8).
- Окружение routine: в Allowed domains добавлен `pkg-containers.githubusercontent.com`,
  база Trivy скачивается в облаке.
- «fix-PR через routine» вынесен в задачу 04b.

## Verification Evidence

- `bash app/scripts/verify.sh` → `OK: all configured gates passed`; `gh pr checks 8` →
  `fixture pass`.
- Облачный probe: `scan_exit=5`, база скачана.
- Один проход ревью: `NO_BLOCKING_FINDINGS`.

---
[Full plan](../long/03-12-26-app-04-routine-scanner-ca-adoption.md)
