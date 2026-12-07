---
type: done_short
status: done
project: vuelta
created: 2026-07-13
area:
  - bootstrap
  - build
  - ops
  - docs
related_code:
  - vuelta/Makefile
  - vuelta/compose.yml
  - vuelta/egress/
  - vuelta/internal/updater/
  - vuelta/config.example.yaml
---

# vuelta — часть I: локальный bootstrap, сборка и runbook

**Commits:**
- app `e7b6f9f` — "feat: bootstrap vuelta app"

## What Changed

- Created and committed the app repository, including the Go CLI, fixtures,
  Docker tooling, scheduler examples, and repo-local context.
- Added a Docker-only cross-build workflow and a config example with real
  image digest pins and exact tool versions.
- Added a fail-closed internal egress network and registry-allowlisting proxy;
  updater preflight rejects an absent or stopped proxy.
- Rewrote the local runbook with configuration, fixtures, digest refresh, and
  acceptance-check guidance.

[Full plan](../long/13-07-26-vuelta-init-i-local-bootstrap.md)
