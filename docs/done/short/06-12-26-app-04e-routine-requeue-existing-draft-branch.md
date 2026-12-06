---
type: done_short
status: done
project: app
created: 2026-12-06
area:
  - routine
related_code:
  - app/bin/mw
  - app/.claude/skills/fix-dependency/SKILL.md
  - app/ROUTINE.md
source:
  kind: review
related_docs:
  - docs/runbook-prod.md
---

# Requeue Issue с существующей draft-веткой `claude/mw-<n>` доходит до публикации

**Commits:**
- app `3a3f3ae` — "fix: publish a requeued Issue over its earlier draft branch without force"
- app `f06a08a` — "Merge pull request #78 from luckyfoxdesign/task/04e-routine-requeue-existing-draft-branch"
- workspace `72c9f28` — "docs: describe requeue over an existing draft branch"

## What Changed

- Причина: requeue строит `claude/mw-<n>` заново от `main`/Renovate Head, а старая
  draft-ветка не предок новой работы → обычный push отклонялся → `needs-human`.
- `app/bin/mw`: `mw publish`/`publish_fail` без force делают `commit-tree` с деревом HEAD и
  старой draft-веткой вторым родителем (`update-ref`, без hooks и без изменения рабочего
  дерева) → push fast-forward; SHA старой ветки — в комментарии Issue. Join идёт до guard:
  guard и rescan судят пушимый SHA.
- Guard «нет фикса» сравнивает файлы (`git diff --quiet FX_BASE HEAD`), а не SHA.
- Skill и архитектурный док описывают поведение; `ROUTINE.md` не менялся.

## Verification Evidence

- `bash app/scripts/verify.sh` → `OK: all configured gates passed`; 3 новых bats-теста,
  сценарий воспроизведён до фикса.
- Requeue package Issue пилота с diverged draft-веткой, один прогон routine на `f06a08a` →
  fix-PR (дифф — один lockfile, guard green, CVE отсутствует после rescan), CI `verify`
  success, heartbeat finish.
- Один проход ревью: `NO_BLOCKING_FINDINGS`. Бюджет: 2 из 3 production-файлов.

---
[Full plan](../long/06-12-26-app-04e-routine-requeue-existing-draft-branch.md)
