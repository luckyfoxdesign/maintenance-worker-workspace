---
type: done_short
status: done
project: app
created: 2026-12-03
area:
  - renovate
related_code:
  - app/renovate/default.json
  - app/test/renovate.cjs
source:
  kind: observation
related_docs:
  - docs/product/architecture/maintenance-worker.md
---

# Renovate не обновляет npm lockfile: EALLOWREMOTE в npm 12

**Commits:**
- app `f3a2e75` — "fix: let Renovate npm artifact updates fetch registry tarballs"

## What Changed

- Общий preset Renovate задаёт `npmrc: "allow-remote=all"` и `npmrcMerge: true`: npm 12
  в artifact-запусках Renovate снова принимает registry tarballs, `.npmrc` репо не теряется.
- Тест политики в `app/test/renovate.cjs`.

## Verification Evidence

- `bash app/scripts/verify.sh` → `OK: all configured gates passed` (worker `main` `3a5fd17`).
- Живой Renovate: lockfile группового PR обновлён (vite 7.3.8) без `EALLOWREMOTE`,
  `verify` — success; PR слит владельцем.
- Один проход ревью: `NO_BLOCKING_FINDINGS`.

---
[Full plan](../long/03-12-26-app-renovate-npm-allow-remote.md)
