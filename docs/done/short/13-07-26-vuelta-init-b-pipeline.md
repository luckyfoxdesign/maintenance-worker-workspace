---
type: done_short
status: done
project: vuelta
created: 2026-07-13
area:
  - pipeline
related_code:
  - vuelta/internal/scanner/scanner.go
  - vuelta/internal/gitops/gitops.go
  - vuelta/internal/testrunner/testrunner.go
  - vuelta/internal/notify/notify.go
  - vuelta/internal/updater/updater.go
  - vuelta/internal/updater/updater_stacks.go
  - vuelta/internal/updater/updater_docker_image.go
  - vuelta/internal/pipeline/pipeline.go
  - vuelta/internal/pipeline/sandbox.go
  - vuelta/internal/pipeline/stubs.go
  - vuelta/internal/pipeline/unix_lock.go
  - vuelta/cmd/vuelta/main.go
  - vuelta/internal/config/config.go
---

# vuelta — часть B: основной пайплайн апдейта

**Commits:**
- app — no commit yet: `app/` still has no `git init` (deferred at the user's request, same as part A). All files below exist on disk, uncommitted.

## What Changed

- `internal/scanner`: preflight for a workspace — canonical path resolution, working-tree cleanliness, configured-remote existence, and on-disk manifest files matching the declared stack/package_manager.
- `internal/gitops`: `git fetch --prune` + base-SHA capture, a `git worktree`-based "landing copy" (git-backed working copy distinct from the sandbox) that `SyncTree`/`DiffCheck` operate on, allowlist + `git diff --check` enforcement (rejects renames, deletions, symlinks, non-regular files), commit-message templating, and `Push` (review_branch by default, direct_branch only after a local fast-forward check).
- `internal/testrunner`: runs the configured `test` compose profile with a timeout (default 15 min, now configurable via `test.timeout_minutes` — added to `internal/config`), plus a baseline compose-policy check (rejects `privileged`, `network_mode: host`, `pid`/`ipc: host`, docker-socket/absolute-host mounts, `env_file`, and non-digest-pinned images) before ever invoking `docker compose run`.
- `internal/notify`: webhook + Telegram summary delivery; redacts the webhook URL and bot token even inside wrapped HTTP transport errors (Go's `*url.Error` otherwise echoes the raw request URL).
- `internal/updater`: concrete poetry/uv/pip-tools/npm/pnpm updaters (via an injectable `DockerRunner`, pinned images/tool versions from config) plus a `DockerImageUpdater` that bumps only the digest of pinned `FROM`/`image:` references via `docker manifest inspect`.
- `internal/pipeline`: the `vuelta run` orchestrator implementing steps 1–10 for a single workspace and `Run` for iterating every configured workspace sequentially under a `flock`-based process lock. Ships a basic `git archive`-based sandbox (tracked-files-only, no `.git`/secrets) and fail-closed `NotConfiguredSecurityGate`/`NotConfiguredAutofixer` stubs — silently treating "not implemented" as "no vulnerabilities found" would defeat the CVE gate, so `vuelta run` currently refuses to update real projects until part C lands.
- Wired `vuelta run <config-path> [--dry-run] [--lock path]` into `cmd/vuelta`.
- Fixed two swallowed-error spots caught in review: `pipeline.RunWorkspace`'s sandbox/landing-copy cleanup and `Run`'s lock release now log failures to stderr instead of discarding them (a failed `git worktree remove` would otherwise leave a stale worktree on the user's real repo with no signal).

Out of scope (owned by later parts and left as clearly-marked seams): hardened container isolation — non-root, cap-drop, network-egress allowlist, resource limits (part F); real trivy/osv-scanner + GitHub Dependabot integration and the actual `claude -p` autofix invocation (part C); deploy-candidate creation (parts D/G).

Verified via `docker compose run --rm test/lint/build` (all clean) and a manual `vuelta run config.example.yaml`, which correctly refuses the example's placeholder paths/digests through `config.Validate()`.

---
[Full plan](../long/13-07-26-vuelta-init-b-pipeline.md)
