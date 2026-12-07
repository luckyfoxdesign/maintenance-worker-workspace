---
type: done_short
status: done
project: vuelta
created: 2026-08-03
area:
  - automation
  - local-update
  - cli
  - real-engine-acceptance
related_code:
  - vuelta/scripts/local-update-smoke.sh
  - vuelta/acceptance/realengine_test.go
  - vuelta/cmd/vuelta/project_verify.go
  - vuelta/cmd/vuelta/update.go
  - vuelta/internal/toolchain
  - vuelta/internal/updater
source:
  kind: observation
---

# Harden the CLI-only local update flow

**Commits:**
- app `1f65b1e` — "fix: harden CLI-only local update flow"

## What Changed

- Added a one-command CLI-only real-engine smoke for the first-run npm update
  path through `update local --dry-run` and an explicitly selected Docker
  socket.
- Fixed trusted-endpoint use during verification setup, cross-process embedded
  toolchain snapshot restoration, platform-specific verification image digest
  selection, and protected local failure diagnostics.
- Added regression coverage proving private details are bounded/redacted and
  absent from console and public results.
- Docker test, race, lint, and Docker Desktop `linux/arm64` smoke passed.

---
[Full plan](../long/03-08-26-vuelta-cli-local-update-smoke.md)
