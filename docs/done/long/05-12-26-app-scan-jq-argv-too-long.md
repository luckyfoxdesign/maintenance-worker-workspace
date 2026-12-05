---
type: done_long
status: done
project: app
created: 2026-12-05
area:
  - scan
  - routine
related_code:
  - app/bin/mw
  - app/test/mw.bats
source:
  kind: observation
related_docs:
  - docs/runbook-prod.md
---

**Commits:**
- app `9206ee1` — "fix: feed scan PR lists and CI payloads to jq through stdin"


# `mw scan` passes PR lists through argv: jq "Argument list too long", scan still exits 0

**Status:** done
**Last checked:** 2026-12-05

## Goal

`mw scan` handles a repo with many and large PRs without hitting argv limits, and any
jq failure while handling an Issue stops the scan with a non-zero exit instead of
being silently treated as "no changes".

## Context

- Observed 2026-12-05 in the first runs of two cloud routines with the generated
  prompts (task `03-12-26-app-06-project-settings-folders`); private session references
  are kept in that task's private evidence.
- One routine: scan exited 0 with "no changes", yet jq failed 18 times with
  `Argument list too long`; the queue was built separately and was unaffected.
  The other routine: same error, scan exit 0, empty queue; the routine correctly
  refused to trust it and recorded `failure scan`.
- Cause: `handle_issue` (`app/bin/mw`, `fix="$(jq -nc ... --argjson open "$SC_PRS"
  --argjson closed "$SC_CLOSED" ...)"`) passes up to 100 open plus 100 closed PR
  objects with full bodies as command-line arguments; the cloud VM hits the
  argv/`MAX_ARG_STRLEN` limit. The command substitution failure is not checked, so
  `fix` is empty and fix-proposed/closed-PR handling is skipped for that Issue.
- Other `--argjson` uses of large API payloads in `scan_repo` (`--argjson p "$pr"`)
  are smaller per call but should be reviewed under the same rule.

## Non-goals

- No change to Issue states, labels, markers, retry rules or the queue order.
- No change to `mw queue`, claim/guard/publish, alerts or routines.

## Invariants

- Bash 3.2, `set -euo pipefail`, REST-only `gh api`.
- Unreadable or unprocessable GitHub state is a failure, never an empty result.
- The same Issues/comments are produced for inputs that fit in argv today.

## Change Budget

1 production file (`app/bin/mw`), tests in `app/test/mw.bats`; no new dependencies
or abstractions.

## Verification

```bash
bash app/scripts/verify.sh
```

Regression tests: a fixture whose PR lists exceed the argv limit is handled
correctly (fails before the fix, passes after); a jq failure inside `handle_issue`
makes `mw scan` exit non-zero.

## Done When

- [x] PR lists reach jq through stdin or temp files, not argv.
- [x] A jq failure while handling an Issue makes `mw scan` exit non-zero with the repo named.
- [x] Regression tests fail before and pass after the fix; the full gate passes.
- [x] After deploy, a routine run of the affected project completes scan without the error.

## Implementation Steps

1. Reproduce in bats with oversized PR fixtures.
2. Feed `SC_PRS`/`SC_CLOSED` to jq via files (`--slurpfile`) or stdin; check the result.
3. Gate, review, deploy by the pre-deploy procedure, confirm on the next routine run.

## Verification Evidence

- Stdin, not argv: app `9206ee1` (`handle_issue`, `ci_check`, `SC_STATES` append,
  `pr_packages`, Issue attempts).
- Fail closed with repo named: Bats `scan fails and names the repo when jq cannot
  process an issue` — exit 1, `mw: cannot handle issues of acme/app`, no writes.
- Before/after: both new tests failed on the old code (`Argument list too long`;
  Issue closed after an ignored jq error); `bash app/scripts/verify.sh` exit 0 with
  253 Bats tests. Review pass: `NO_BLOCKING_FINDINGS`.
- Live: after deploy (`origin/main` at `87353bf`) both affected routines ran on that
  worker SHA with `mw scan` exit 0, no argv error; session references kept privately.

[Short summary](../short/05-12-26-app-scan-jq-argv-too-long.md)
