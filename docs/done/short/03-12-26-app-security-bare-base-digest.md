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

# Image Issues не закрываются: vuelta отдаёт голый digest базового образа

**Commits:**
- app `423221f` — "fix: close base-image Issues reported with a bare digest"

## What Changed

- `resolved` принимает голый `sha256:` digest из vuelta: полный отчёт снова даёт
  `base-image` scope и авторизует закрытие image-Issues.
- Полный отчёт, разрешивший reference R, закрывает Issues прежних scope R той же цели
  (`reference` или другой digest) — superseded группой или `completed`, если все
  платформы прежнего scope просканированы.

## Verification Evidence

- `bash app/scripts/verify.sh` → `OK: all configured gates passed` (233 bats).
- Dry-run sync по реальному отчёту: 2 группы, 287 superseded, ноль записей.
- Один проход ревью: `NO_BLOCKING_FINDINGS`.

---
[Full plan](../long/03-12-26-app-security-bare-base-digest.md)
