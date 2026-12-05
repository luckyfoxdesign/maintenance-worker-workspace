---
type: done_long
status: done
project: app
created: 2026-11-29
---

**Commits:**
- app `c31b245` — "feat: automatically merge verified security fixes"
- workspace `292186d` — "docs: describe verified security PR automerge"


# Security PR automerge

Status: wip. Last checked: 2026-11-29.

## Goal

Automatically merge worker security fix PRs when current-commit tests succeed.

## Context

The user explicitly replaces manual security PR merges with automatic merges for passing tests, including application-code fixes. Existing Renovate automerge remains separate. Implement directly under this authorization; do not start or close the unrelated fleet task.

## Non-goals

No new routines, production deployment of connected projects, changes to Renovate policy, branch-rule bypass, or automatic approval of reviews. No retroactive trust for PRs lacking SHA-bound publication evidence.

## Invariants

- Registry is the only repo allowlist; REST only and Bash 3.2 compatibility.
- Only same-repo, non-draft worker PRs to the current default branch for open security Issues in fix-proposed qualify.
- Successful mw guard (including vulnerability rescan) is bound to the published SHA and target identity. A changed SHA invalidates publication evidence.
- All reported check runs, GitHub Actions suites and latest commit statuses must explicitly succeed; missing, pending, skipped, cancelled, failed or unreadable evidence never permits merging.
- Default branch must be an ancestor of the tested SHA; recheck head/base immediately before merge and submit the expected SHA to GitHub.
- Dry-run performs no writes; routine never merges. Never read secrets or execute PR code in the merge workflow.

## Change Budget

- At most 5 production files: bin/mw, scripts/security-automerge.sh, .github/workflows/security-automerge.yml, plus 2 spare files only if required by executable evidence.
- At most 4 test files and 4 documentation/map files, plus this contract.
- 0 new dependencies, 0 new general abstraction layers; one command-specific script is justified by isolated regression coverage.

## Verification

```bash
bash app/scripts/verify.sh
python3 scripts/validate-docs-frontmatter.py --strict
python3 scripts/check-task-contract.py --strict
app/bin/mw security-automerge --dry-run
```

## Done When

- [x] Positive SHA-bound security publication merges exactly the expected PR and SHA after successful tests. Evidence: `test/security-automerge.bats` positive fixture asserts exactly one PUT with expected SHA; `test/security-targets.bats` runs real local Git push plus complete synthetic rescan before publication proof.
- [x] Regression tests prove missing/red/pending/skipped/cancelled/truncated/API-error evidence and mismatched provenance/head/base/target never merge. Evidence: all 13 automerge regression tests passed; complete worker gate passed 144 Bats tests.
- [x] Repeated runs and dry-run are safe; non-security and unregistered PRs are excluded. Evidence: positive/repeat, no-write preview, invalid registry/project and state/provenance regressions passed; real registered-repo CLI preview exited 0 with no eligible security fixes.
- [x] Schedule/manual workflow, rollback and the new policy are documented; external activation evidence is stated accurately. Evidence: `docs/runbook-prod.md` and architecture policy in workspace commit `292186d`; native PR CI, manual workflow preview and first live pass all succeeded, with the schedule variable read back as true.
- [x] Required gates pass; diff fits the budget; exactly one evidence-only review has no unresolved blocker/high. Evidence: Docker worker gate exit 0 (144 Bats, ShellCheck, strict validators, 10 policy tests); final workflow checks exit 0 (11 Node tests and 13 automerge tests); workspace gate exit 0. Three production files, four test files and three docs/maps; zero new dependencies. One review: decision not to intervene; NO_BLOCKING_FINDINGS. App implementation commit `c31b245`; worker PR #4 has native CI running. No second review.

## Operational Evidence

- Local dry-run exited 0 and made no writes; no currently eligible security fixes.
- Initial schedule variable absent (404); first publication cannot enable the schedule before manual workflow dry-run.
- Native PR CI run `46209398395` at exact implementation SHA completed/success, including the Docker worker gate and real Linux nested scan/fix/rescan fixture.
- Worker PR #4 merged with expected-head guard: merge `75774dd7452fb32a86587df3fc9500e255b11a6c`; local main fast-forwarded and its tree equals verified implementation `c31b245` exactly.
- Manual workflow dry-run `46209765701` on that main completed/success using the existing worker token. Then `SECURITY_AUTOMERGE_ENABLED=true` was set and read back, activating the 30-minute schedule.
- First manual live pass `46209835292` on the same main completed/success. No eligible security fix existed during acceptance; a real security PR merge and later cron delivery are not claimed. Positive merging and negative boundaries have the executable synthetic evidence above.
- Workspace policy/runbook commit: `292186d`. App main is clean. Existing unrelated workspace modifications were not staged.
- No task closure or fleet changes requested/performed.

## Verification Evidence

- 2026-12-05, повторный прогон перед закрытием:
  - `bash app/scripts/verify.sh` → `OK: all configured gates passed`: 262 Bats, 0 `not ok`; 17/17 Node-тестов workflow.
  - Strict-проверки frontmatter и контракта задач и `scripts/verify.sh` workspace → OK.
  - `app/bin/mw security-automerge --dry-run` → exit 0. Оба зарегистрированных репо: `mode=verified reason=policy_selected`, записей нет.
- Реализация: app `c31b245`, смержена в `main` через worker PR #4 (`75774dd`). Политика и runbook — в workspace `292186d`. Ветка `task/security-pr-automerge` закрыта через `task-branch.sh finish` (уже была в `main`).
- Ревью: один проход во время реализации, `NO_BLOCKING_FINDINGS`. Второго нет.
- Не заявлено: настоящий security PR этим путём ещё не смержен. Латентный 403 на check runs у fine-grained PAT ведёт отдельная задача `05-12-26-app-security-automerge-check-runs-pat`.

[Short summary](../short/29-11-26-app-security-pr-automerge.md)
