---
type: done_long
status: done
project: app
created: 2026-11-30
area:
  - security
  - routine
related_code:
  - app/bin/mw
  - app/test/mw.bats
source:
  kind: observation
---

**Commits:**
- app `276627b` — "fix: allow failed security handoff for unsafe source targets"


# Allow failed publication to release an unsafe-target claim

**Status:** done
**Last checked:** 2026-12-08

## Goal

`mw publish --failed` hands a claimed security Issue to needs-human when source
target validation prevents a fix, without inspecting or weakening unsafe inputs.

## Context

A real SM-06d package case matched the registry but security-fix rejected an npm
config path. The routine did not open that file. Publish checked the filesystem
target before processing --failed, so the Issue stayed in llm-in-progress.
Private Issue/session references remain in SM-06d evidence. The source target
readiness blocker is distinct from this failure-handoff bug.

This separate parent defect accompanies acceptance under its existing budget.
Only the filesystem target check moves after the explicit failure branch.

## Non-goals

No reading, editing or removing real npm config or credentials. No relaxation of
security-fix, guard or successful publication checks. No source dependency fix,
deploy, registry/schedule change or bulk relabel.

## Invariants

- Registry membership, Issue key/target identity, claimed state and checkout
  repository checks still precede handoff.
- A normal summary publication of an unsafe target remains blocked.
- Explicit failure runs no scanner/verify and opens no PR; it uses the existing
  draft-branch and needs-human transition without closing the finding.
- Forged Issue identity produces no GitHub mutation or draft push.
- No secret/config file values are read or copied.

## Change Budget

1 production file (`app/bin/mw`), 1 test file (`app/test/mw.bats`), 0 new
dependencies/services/abstractions. Total SM-06d production-file budget remains 3.

## Verification

```bash
bash app/scripts/verify.sh
```

Regression: unreadable empty npm-config sentinel blocks normal publication but
permits --failed handoff; forged key still fails without writes. The sentinel
contains no config/credentials. Live recovery uses only a no-checkout worktree
at the routine's starting SHA; real source config files are never materialized.

## Done When

- [x] Unsafe-target handoff regression fails before and passes after the fix.
- [x] Summary publication stays blocked; forged identity makes no mutations.
- [x] Full app gate passes and diff fits the separate defect and SM-06d budgets.
- [x] The real stuck claim reaches needs-human without PR or config inspection.
- [x] One evidence-only review and normal completion record the final fix.

## Implementation Evidence

Commit `276627b`, published to worker main after full gate exit 0: 206 Bats,
lint, strict Renovate validation and 12 policy tests. Regression failed before
the fix and passed after it. Real failed-handoff recovery uses a no-checkout
worktree and the normal CLI; REST read confirms open/needs-human with claim
removed. Private references are retained in SM-06d acceptance evidence.
Config/source files were not materialized or inspected; no PR was opened.

## Verification Evidence

Closed 2026-12-08 after unfreezing from `docs/backlog/frozen/` (the fix was already in
app `main`; only review and closure were missing).

- Items 1, 2 and 4: see Implementation Evidence above (2026-11-30).
- Item 2 re-checked 2026-12-08: in current app `main`, `cmd_publish` still runs `fix_ref`,
  `load_issue`, the claim check and `fix_checkout` before the `--failed` branch, and the
  security target check before guard for a normal publication. Bats
  `security publish --failed releases an unsafe target claim…` and
  `…still rejects an Issue with a forged key` → `ok 1`, `ok 2`.
- Item 3: 2026-12-08 `bash app/scripts/verify.sh` → `OK: all configured gates passed`;
  commit `276627b` touches only `bin/mw` and `test/mw.bats`.
- Item 5: one review pass 2026-12-08 → `NO_BLOCKING_FINDINGS`.

[Short summary](../short/30-11-26-app-publish-failed-unsafe-target.md)
