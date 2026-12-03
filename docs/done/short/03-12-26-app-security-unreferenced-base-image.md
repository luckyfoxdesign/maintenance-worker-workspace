---
type: done_short
status: done
project: app
created: 2026-12-03
area:
  - security-scan
related_code:
  - app/scripts/security-report.jq
  - app/scripts/security-sync.sh
  - app/test/security.bats
source:
  kind: observation
related_docs:
  - app/SECURITY-SCAN.md
---

# Закрывать image-Issues базового образа, которого больше нет в Dockerfile цели

**Commits:**
- app `e55d17b` — "fix: close Issues of base images removed from the target"

## What Changed

- Полный Docker-отчёт цели (вход `docker-manifest`, непустой `image_scans`) закрывает
  как `completed` Issues её `reference`/`base-image` scope, чей reference больше не
  встречается в отчёте и не держит текущих находок.

## Verification Evidence

- `bash app/scripts/verify.sh` → `OK: all configured gates passed` (235 bats).
- Dry-run sync по реальному отчёту: 97 Issues убранного образа закрываются, записей ноль.
- Один проход ревью: `NO_BLOCKING_FINDINGS`.

---
[Full plan](../long/03-12-26-app-security-unreferenced-base-image.md)
