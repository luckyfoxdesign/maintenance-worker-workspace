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
  - docs/product/architecture/maintenance-worker.md
---

# Один security Issue на образ вместо Issue на каждую пару CVE × пакет

**Commits:**
- app `3bf4dc4` — "feat: group image findings into one security Issue per scope"
- workspace `4dbf059` — "docs: describe grouped image security Issues"

## What Changed

- `security-report.jq`: image-находки одного scope сводятся в одну запись с ключом
  `[scope]`, максимальной severity и списком `findings[]`; переполнение тела → `omitted`.
- `security-sync.sh`: заголовок `Security: <N> findings in <image>`, метка по любой
  находке с исправлением, без urgent для image-группы; при полном отчёте старые
  per-finding image Issues закрываются `not_planned` с «superseded by #<group>».
- Документация: `app/SECURITY-SCAN.md`, архитектура (ключ дублей и миграция).

## Verification Evidence

- `bash app/scripts/verify.sh` → `OK: all configured gates passed` (230 bats, 6 новых).
- Workspace `bash scripts/verify.sh` → `OK: all workspace gates passed`.
- Один проход ревью: `NO_BLOCKING_FINDINGS`; идея в
  `docs/ideas/security-image-group-omitted-label.md`.

---
[Full plan](../long/03-12-26-app-02-security-group-image-findings.md)
