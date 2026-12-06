---
type: done_short
status: done
project: app
created: 2026-12-06
area:
  - security
  - automerge
related_code:
  - app/scripts/security-automerge.sh
  - app/test/security-automerge.bats
source:
  kind: observation
related_docs:
  - docs/runbook-prod.md
---

# Security automerge молча пропускает PR: fine-grained PAT не читает check runs

**Commits:**
- app `cebc233` — "fix: read security automerge CI from Actions runs"
- app `6b74402` — "Merge task/security-automerge-check-runs-pat"

## What Changed

- `app/scripts/security-automerge.sh` читает CI из Actions runs на head SHA (вместо
  check runs, недоступных fine-grained PAT) плюс commit statuses; ошибка чтения —
  `ci_unreadable` или падение run, а не тихий skip; runs проецируются до
  `{id,head_sha,status,conclusion}` (argv-лимит).
- Runbook описывает источник CI и право Actions read для `RENOVATE_TOKEN`.

## Verification Evidence

- `bash app/scripts/verify.sh` → `OK: all configured gates passed`.
- Ручной `security-automerge.yml`: dry-run 47680662635 (would merge, без 403), live
  47680719222 — реальный security fix-PR смержен на проверенном head SHA.
- Один проход ревью (2026-12-05): `high` исправлен, других находок нет.

---
[Full plan](../long/05-12-26-app-security-automerge-check-runs-pat.md)
