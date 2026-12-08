---
type: done_short
status: done
project: workspace
created: 2026-12-09
area:
  - onboarding
  - routine
  - llm-workflow
related_code:
  - app/bin/mw
related_docs:
  - docs/runbook-prod.md
  - app/ROUTINE.md
  - docs/product/architecture/maintenance-worker.md
source:
  kind: discussion
---

# Skill `/connect-project`: LLM подключает проект от начала до конца

**Commits:**
- workspace `8f4c80a` — "feat: add /connect-project skill for end-to-end project connection"
- app `04aac9d` — "fix: describe routine creation through the routines API"

## What Changed

- New `.claude/skills/connect-project/SKILL.md`: phases 0–6 with `mw doctor` before and after
  each (survey and one plan, project readiness PR, `mw connect`, `app/` deploy, routine via
  the routines API, one owner visit to claude.ai for environment and token, verification
  runs and enable); resume mapping from doctor checks; stop rules; token never via chat.
- Runbook «Connecting A Project» starts with `/connect-project`; the manual steps stay as
  reference. Runbook and `app/ROUTINE.md` no longer say there is no routines API.
- `AGENTS.md`: one line pointing to the skill.

## Verification Evidence

- `bash scripts/verify.sh` and `check-context-budget.sh --strict`: OK.
- `bash app/scripts/verify.sh`: OK, 311 bats, 0 `not ok`.
- A probe routine confirmed: `run` works on a disabled routine and keeps it disabled.
- Live acceptance moved to `03-12-26-app-08-goal-acceptance`.
- Review: `NO_BLOCKING_FINDINGS`; `medium` → `09-12-26-workspace-04p-connect-project-routine-reuse`.

---
[Full plan](../long/08-12-26-workspace-04m-connect-project-skill.md)
