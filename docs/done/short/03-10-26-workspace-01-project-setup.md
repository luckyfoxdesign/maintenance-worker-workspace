---
type: done_short
status: done
project: workspace
created: 2026-10-03
area:
  - workspace
  - docs
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - PROJECT_MAP.md
  - docs/runbook-local.md
  - docs/runbook-prod.md
---

# Настроить workspace под maintenance-worker

**Commits:**
- workspace `59a452d` — "feat: set up workspace for maintenance-worker"

## What Changed

- `AGENTS.md`, `CLAUDE.md`, `PROJECT_MAP.md`, `README.md`: имя `maintenance-worker`, путь `dev/maintenance-worker-workspace/`, единственный code repo — `app/`; `landing/` и `nginx/` остались только в списке допустимых `project`.
- `CLAUDE.md`: ссылка на architecture doc, правило публичного репо, секция `Runtime` вместо `SSH`. В Security `CLAUDE.md` и `AGENTS.md` секреты worker'а хранятся в GitHub Actions secrets `app/`.
- `README.md`: вступление про worker и «Start Here» для клона этого workspace.
- `docs/runbook-local.md`: gate и Docker-команды `app/`, `mw` на хосте (bash 3.2, git, gh, jq).
- `docs/runbook-prod.md` переписан без VPS: где работает worker, секреты и их ротация, подключение и отключение проекта, проверки перед push в `main` `app/`, откат и наблюдение.

## Verification Evidence

- `bash scripts/verify.sh` — exit 0, все четыре gate'а; grep плейсхолдеров — exit 0.
- Бюджеты: `CLAUDE.md` 54 строки / 2688 B, `AGENTS.md` 88 / 7381 B, `PROJECT_MAP.md` 64 / 2434 B; `59a452d` — 6 изменённых файлов, новых нет.
- Один проход ревью — `NO_BLOCKING_FINDINGS`.

---
[Full plan](../long/03-10-26-workspace-01-project-setup.md)
