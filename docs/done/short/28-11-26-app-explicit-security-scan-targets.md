---
type: done_short
status: done
project: app
created: 2026-11-29
campaign: server-maintenance
area:
  - security
  - registry
  - routines
related_code:
  - app/bin/mw
  - app/registry.json
  - app/scripts/security-scan.sh
  - app/scripts/security-sync.sh
  - app/scripts/security-report.jq
  - app/test/security-targets.bats
related_docs:
  - docs/runbook-prod.md
  - docs/product/architecture/maintenance-worker.md
source:
  kind: observation
---

# Явные директории security scan: registry → Issue → fix → guard

**Commits:**

- app `447be6b` — "test: prove native nested security scan and repair"
- app `cead9ab` — "feat: isolate security scan and repair by trusted targets"
- app `9e6ddd0` — "fix: block security publication before invalid target side effects"
- app `c40a9cf` — "docs: record approved source lockfile preparation"
- app `6e2ff1a` — "feat: record verified security target acceptance"
- app `9e4629b` — "Merge task/explicit-security-scan-targets"
- workspace `a4b9919` — "docs: document trusted security scan targets"
- connected-source `b0ed0a3` — "fix: allow tracked npm lockfile in security scans (verified PR head)"
- connected-source `6a11053` — "fix: allow tracked npm lockfile in security scans (published main)"

## What Changed

- Added optional registry targets and safe shared resolution for independent root
  Docker and nested npm scans, Issue scopes, repair and guard rescans.
- Preserved legacy root keys/state; incomplete or Docker-only reports cannot close
  package Issues. Git and full verification stay at repository root.
- Added native CI acceptance and regression coverage, configured one private repo,
  documented operations, and published the separately approved one-line source
  ignore exception for its tracked npm lock.

## Verification Evidence

- Completion reran all five required commands: worker Docker gate (130 Bash 3.2
  Bats, 10 policy checks), registry listing, exact-SHA native fixture, retained
  dry-run artifacts and connected-source Docker verification; all exit 0.
- Native scan/fix/guard passed at `c40a9cf`. Real dry-run confirms Docker/npm
  coverage, 61 npm findings, DB hit with zero download attempts, scanner restore
  with zero pulls/builds, and no Issue writes or routine request. All 351 root
  keys match the pre-task normalizer. Private matrix holds exact runs/artifacts.
- One evidence-only review: `NO_BLOCKING_FINDINGS`; no runtime changes.
  Budget: 8 production/config + 6 test/support + 6 docs/context = 20 files;
  no new dependencies, services or abstraction layers.
- Worker task branch merged locally as `9e4629b` and removed. Worker remote main
  was not published. Source-only exception passed local, PR and main CI.

---
[Full plan](../long/28-11-26-app-explicit-security-scan-targets.md)
