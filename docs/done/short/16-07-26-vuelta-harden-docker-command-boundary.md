---
type: done_short
status: done
project: vuelta
created: 2026-07-16
area:
  - security
related_code:
  - vuelta/internal/dockerexec/dockerexec.go
  - vuelta/internal/updater/updater.go
  - vuelta/internal/vulnscan/vulnscan.go
  - vuelta/internal/autofix/autofix.go
  - vuelta/internal/testrunner/testrunner.go
  - vuelta/internal/egress/egress.go
  - vuelta/internal/deployworker/compose.go
---

# Harden Docker Command Boundary

**Commits:**
- app `2751948` — "fix: harden docker command boundary"

## What Changed

- Added a single `internal/dockerexec` boundary that resolves and verifies one absolute Docker CLI path, rejecting non-executable or group/world-writable binaries and unapproved ownership.
- Docker commands now receive a minimal explicit environment with an isolated empty `DOCKER_CONFIG`; caller `PATH`, `DOCKER_*`, proxy, Compose, credential-helper, and home configuration are not inherited.
- Centralized bounded output capture, hard output limits, cancellation wait bounds, and errors that do not expose argv, environment, or child output.
- Migrated updater, vulnerability scanning, autofix, test execution, egress inspection, deployworker, and Docker preflight checks to the shared executor while preserving their existing container security flags.
- Added regression coverage for one-time resolution, exact absolute path execution, hostile environment removal, isolated config, and binary permission rejection.

Verified with `docker compose run --rm test`, `docker compose run --rm race`, `docker compose run --rm lint`, and `git diff --check`.

[Full plan](../long/16-07-26-vuelta-harden-docker-command-boundary.md)
