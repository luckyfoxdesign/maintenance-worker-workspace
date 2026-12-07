---
type: done_short
status: done
project: vuelta
created: 2026-07-17
area:
  - scanning
  - compatibility
  - containers
related_code:
  - vuelta/internal/updater
  - vuelta/internal/toolchain
  - vuelta/internal/configinit
  - vuelta/internal/pipeline
  - vuelta/scanner-images
  - vuelta/acceptance
---

# Fix node/bun and python/pip-tools scan gaps

**Commits:**
- app `063613a` — "fix: close pip-tools and bun scan gaps"

## What Changed

- Replaced the incorrect pip-tools `pip list --outdated` scan with a bounded,
  read-only helper that inspects exact project pins and queries PyPI metadata
  only through the mandatory proxy.
- Changed pip-tools updates to rewrite reviewed exact pins and run one plain
  `pip-compile requirements.in`, with real-engine coverage for scan and dry-run
  update.
- Marked `node/bun` explicitly unsupported until Bun can provide a safe,
  machine-readable proxied scan; config initialization and resolution now fail
  early with an actionable npm/pnpm alternative.
- Hardened the acceptance path by scanning the allowlist-checked landing copy
  and recognizing Docker Desktop's current daemon identity.

[Full plan](../long/17-07-26-vuelta-node-bun-and-pip-tools-scan-gaps.md)
