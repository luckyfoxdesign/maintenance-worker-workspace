---
type: done_short
status: done
project: workspace
created: 2026-12-08
area:
  - workspace
  - vuelta
related_code:
  - vuelta/CLAUDE.md
  - vuelta/AGENTS.md
  - vuelta/scripts/verify.sh
related_docs:
  - CLAUDE.md
  - AGENTS.md
  - PROJECT_MAP.md
  - docs/folder-rules.md
  - docs/product/architecture/maintenance-worker.md
source:
  kind: discussion
---

# Перенос воркспейса vuelta в maintenance-worker-workspace

**Commits:**
- vuelta `347dc28` — "feat: repair Dependabot findings only after local lockfile verification"
- vuelta `daacea8` — "chore: move into maintenance-worker workspace and add verify gate"
- workspace `940efd6` — "docs: merge the vuelta workspace as project vuelta"

## What Changed

- `vuelta-cli` перенесён в `vuelta/` (второй code-репо, gitignored); `main` стала веткой по умолчанию и содержит все ветки; добавлен gate `vuelta/scripts/verify.sh` (lint + test в Docker).
- Скрипты и правила воркспейса принимают `project: vuelta`.
- 257 доков vuelta перенесены под имена `*-vuelta-*` с исправленными frontmatter и ссылками; архитектура и ранбуки — в `docs/product/architecture/vuelta/`; задачи не на цель — во `frozen/` с причинами.
- Старый репо `luckyfoxdesign/vuelta` заархивирован с указателем, `dev/vuelta` убран в корзину; память перенесена.

## Verification Evidence

- `bash scripts/verify.sh` и `bash vuelta/scripts/verify.sh` → rc=0; все 12 команд Verification дают ожидаемый результат.
- Review pass: `NO_BLOCKING_FINDINGS`.

---
[Full plan](../long/07-12-26-workspace-vuelta-workspace-merge.md)
