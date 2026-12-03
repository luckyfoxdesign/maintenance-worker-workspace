---
type: done_short
status: done
project: app
created: 2026-12-03
area:
  - security-scan
  - renovate
  - routine
related_code:
  - app/renovate/default.json
  - app/scripts/security-report.jq
  - app/scripts/security-sync.sh
  - app/bin/mw
  - app/.claude/skills/fix-dependency/SKILL.md
source:
  kind: observation
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - app/SECURITY-SCAN.md
---

# Уязвимость в базовом образе закрывается PR с обновлением образа

**Commits:**
- app `2e20df5` — "feat: automerge base image digest updates in their own group"

## What Changed

- `renovate/default.json`: Docker `digest`/`pin` — отдельная группа `docker-digests` с
  automerge (раньше они без automerge держали всю группу `non-major`); stateful-образы
  digest/pin/major — вручную, отдельными PR.
- `bin/mw`: `mw claim` отказывает image-находкам, их lease не может уйти в `needs-human`.
- `SKILL.md`, комментарий `security-sync.sh`: image Issues закрывает PR Renovate и
  следующий полный скан. Тесты на digest-swap закреплённой ссылки и claim.
- Живая проверка закрытия вынесена в `03-12-26-app-03c-image-base-update-live-check`.

## Verification Evidence

- `bash app/scripts/verify.sh` → `OK: all configured gates passed` (237 bats, 14 Renovate).
- `app/bin/mw scan <project> --dry-run` → `no changes`; Renovate dry-run после деплоя — success.
- Один проход ревью: `NO_BLOCKING_FINDINGS`.

---
[Full plan](../long/03-12-26-app-03-image-base-update-flow.md)
