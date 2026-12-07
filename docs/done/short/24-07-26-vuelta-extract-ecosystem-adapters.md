---
type: done_short
status: done
project: vuelta
created: 2026-07-24
area:
  - architecture
  - scanning
  - updates
  - extensibility
  - security
related_code:
  - vuelta/internal/config/config.go
  - vuelta/internal/configinit/init.go
  - vuelta/internal/scanner/scanner.go
  - vuelta/internal/scaninput/contract.go
  - vuelta/internal/toolchain
  - vuelta/internal/updater
  - vuelta/cmd/vuelta/scan.go
  - vuelta/cmd/vuelta/update.go
  - vuelta/scanner-images
  - vuelta/acceptance
---

# Extract Built-In Ecosystem Adapters

**Commits:**
- app `a8a1ceb` — "feat: extract ecosystem adapters and add deterministic stack resolution"

## What Changed

- Added stable, capability-oriented adapter contracts and an immutable,
  deterministic built-in catalog without global registration side effects.
- Migrated `node/{npm,pnpm,bun}` and
  `python/{poetry,uv,pip-tools,requirements}` detection, inputs, toolchain,
  scanning, mutation policy, and changed paths behind the catalog boundary.
- Modelled unsupported and scan-only behavior through typed missing
  capabilities; `python/requirements` remains scan-only and `node/bun` remains
  scanner-unsupported.
- Kept all execution and security authority in core, while snapshots now bind
  the selected adapter ID and version.
- Added shared contract/reference tests, real-engine acceptance coverage, and
  documentation for safely adding another built-in adapter.
- Verified with `docker compose run --rm test`, `race`, and `lint`; all pass.

---
[Full plan](../long/24-07-26-vuelta-extract-ecosystem-adapters.md)
