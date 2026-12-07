---
type: done_short
status: done
project: vuelta
created: 2026-07-13
area:
  - deploy
  - production
  - security
related_code:
  - vuelta/cmd/vuelta/main.go
  - vuelta/config.example.yaml
  - vuelta/deploy/vuelta-deploy-worker.service
  - vuelta/deploy/vuelta-deploy-worker.timer
  - vuelta/internal/config/config.go
  - vuelta/internal/deployworker/compose.go
  - vuelta/internal/deployworker/tag.go
  - vuelta/internal/deployworker/verify.go
  - vuelta/internal/deployworker/worker.go
  - vuelta/internal/tasks/tasks.go
---

# vuelta — часть G: проверяемый production deploy и rollback

**Commits:**
- app — no commit: `app/` has no Git repository; at the user's direction its changes remain on disk as an uncommitted working folder.

## What Changed

- Added a separate production worker with authenticated signed-queue and signed-tag delivery, digest-pinned artifact handling, signed manifest binding, private durable state, per-project locking, health/smoke gates, and automatic rollback/recovery.
- Added a fixed Compose adapter that never builds images, pulls only allowlisted `repository@sha256:<digest>` references, and excludes database migrations.
- Added production-worker configuration, `vuelta deploy worker`, systemd service/timer templates, README guidance, and an updated production runbook.
- Added tests for mutable-tag resistance, forged/wrong-target tags, invalid digests, duplicate candidates, health-failure rollback, restart recovery, locking, and state permissions.

Verified via Docker `test`, `race`, and `lint` (all clean).

---
[Full plan](../long/13-07-26-vuelta-init-g-production-deploy.md)
