---
type: done_long
status: done
project: app
created: 2026-11-30
area:
  - security
  - acceptance
related_code:
  - app/scripts/security-sync.sh
  - app/test/security.bats
source:
  kind: observation
---

**Commits:**
- app `eeec8ba` — "fix: avoid broken pipe in security sync dry-run previews"


# Security sync dry-run exits on an existing Issue update

**Status:** done
**Last checked:** 2026-12-08

## Goal

A dry-run previews changed existing security Issues and continues through the
remaining findings without GitHub writes or a broken-pipe failure.

## Context

Observed during SM-06d live acceptance: the second attempt produced successful
scanner reports, then synchronization exited 1. Replaying the retained report
with the operator's read-only dry-run reproduced the failure on its first PATCH.
Private run/report references remain in the private acceptance manifest.

`scripts/security-sync.sh` piped JSON from jq into a conditional whose dry-run
branch only printed a preview and exited without reading stdin. With pipefail,
jq's broken pipe caused the synchronization to fail. This is tracked as a
separate SM-06c defect, per SM-06d's parent-gap routing rule. Its minimal fix is
carried on the existing acceptance branch without broader scanner changes.

## Non-goals

No scanner, registry, workflow, schedule, routine or deployment changes. No
change to live PATCH payloads, finding identity, closure or secret handling.

## Invariants

- Dry-run makes no GitHub mutation calls and processes all eligible rows.
- Existing attempts and downstream Issue state remain preserved.
- Real PATCH requests retain the same generated JSON and REST endpoint.
- Bash 3.2, pipefail and Docker-only code verification remain supported.

## Change Budget

1 production file (`app/scripts/security-sync.sh`), 1 regression test file,
0 new dependencies/services/production abstractions. Evidence/docs excluded.

## Verification

```bash
bash app/scripts/verify.sh
```

Also replay the retained real report through `security-sync --dry-run` in the
isolated task worktree. Keep its exact private command/report reference in the
private acceptance manifest; require exit 0 and zero GitHub mutations.

## Done When

- [x] The regression fails before the fix and passes after it, including a
  changed existing Issue, metadata larger than a pipe buffer, a following new
  finding and zero GitHub mutation calls.
- [x] The real retained-report dry-run replay exits 0.
- [x] The full app gate passes; the separate defect stays within its budget.
- [x] One evidence-only review and normal task completion record the final fix.

## Implementation Evidence

- Fix commit `eeec8ba` on `task/server-maintenance-pilot-activation`, published
  only on that task branch for native verification; main unchanged.
- Regression: focused Docker test exit 1 before fix; full gate after fix exit 0,
  204 Bats including the new regression, lint, strict Renovate and 12 policy tests.
- Exact real-report replay is retained in private SM-06d evidence; exit 1 before,
  exit 0 after; no GitHub mutations. No broader scanner behavior changed.
- One production file plus one test file; no dependencies/services added.
- Native Security scan on exact fix SHA succeeded, scan/sync completed and
  routine skipped. Private run identity is retained in SM-06d evidence.
- Review and lifecycle closure remain deferred to the active task acceptance.

## Verification Evidence

Closed 2026-12-08 after unfreezing from `docs/backlog/frozen/`. The fix `eeec8ba`
reached app `main` with the SM-06d branch merge (`git merge-base --is-ancestor eeec8ba
main` → true); only review and closure were missing.

- Items 1 and 2: see Implementation Evidence above (2026-11-30).
- Item 1 re-checked 2026-12-08: current `scripts/security-sync.sh` keeps the dry-run
  branch outside the jq pipe; bats `security dry run previews changed existing Issues and
  continues without writes` → `ok`.
- Item 3: 2026-12-08 `bash app/scripts/verify.sh` on app `5a95d84` → 280 bats tests,
  `OK: all configured gates passed`; `eeec8ba` touches only `scripts/security-sync.sh`
  and `test/security.bats`.
- Item 4: one review pass 2026-12-08 → `NO_BLOCKING_FINDINGS`.

[Short summary](../short/30-11-26-app-security-sync-dry-run-pipe.md)
