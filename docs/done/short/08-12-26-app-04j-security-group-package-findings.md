---
type: done_short
status: done
project: app
created: 2026-12-08
area:
  - security-scan
  - routine
  - security-automerge
related_code:
  - app/scripts/security-report.jq
  - app/scripts/security-sync.sh
  - app/bin/mw
  - app/scripts/security-automerge.sh
  - app/.claude/skills/fix-dependency/SKILL.md
  - app/test/security.bats
  - app/test/mw.bats
  - app/test/security-automerge.bats
  - app/test/security-targets.bats
source:
  kind: observation
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - app/SECURITY-SCAN.md
---

# Одна security Issue и один fix-PR на пакет вместо пары CVE × пакет

**Commits:**
- app `1c55108` — "feat: group package security findings into one Issue per package"
- workspace `6ee8de9` — "docs: describe one security Issue per package"

## What Changed

- `security-report.jq`: одна функция `finding_group` (вместо `image_group`) группирует
  package-находки по `[scope,package]` и image-находки по scope; package-записи хранят `aliases`.
- `security-sync.sh`: заголовок `Security: <N> vulnerabilities in <package>`; полный скан
  закрывает старые per-CVE package Issues как `not_planned` «superseded by #N», кроме
  Issues в fix-flow; исчезнувшая CVE закрывается `completed`, как раньше.
- `bin/mw`: `load_issue` читает групповой и старый формат; `security-fix` передаёт
  `--finding` на каждую CVE с исправлением; guard требует исчезновения всех; `claim`
  отказывает, пока другая Issue того же пакета и scope в fix-flow (в обе стороны).
- `security-automerge.sh` не менялся: читает Issue через `load_issue`.
- Документы: `SECURITY-SCAN.md`, skill `fix-dependency`, `maintenance-worker.md`.

## Verification Evidence

- `bash app/scripts/verify.sh`: OK, bats 291/291, lint, routine-config, renovate.
- `bash scripts/verify.sh`: OK.
- Review: один `high` (claim проверял только группу → старая Issue) исправлен, покрыт тестом.
- Деплой `8c53fc5`; dry-run `Security scan` на этом SHA: success, ноль записей; package-находок
  и открытых per-CVE Issues в подключённых репо нет. Живой путь группы — в `03-12-26-app-08-goal-acceptance`.

---
[Full plan](../long/08-12-26-app-04j-security-group-package-findings.md)
