---
type: done_short
status: done
project: app
created: 2026-11-27
area:
  - renovate
  - github-actions
related_code:
  - app/renovate/default.json
  - app/.github/workflows/renovate.yml
  - app/bin/mw
related_docs:
  - docs/product/architecture/maintenance-worker.md
campaign: server-maintenance
task_id: SM-05
labels:
  - server-maintenance
---

# SM-05 — Self-hosted Renovate и общий preset

**Commits:**
- app `048b029` — "feat: run self-hosted Renovate with manual pilot onboarding"
- app `151cdf3` — "feat: activate stable dependency automerge after pilot acceptance"
- workspace `d5cf197` — "docs: document Renovate pilot token and automerge opt-in"

## What Changed

- Self-hosted Renovate в GitHub Actions worker'а: ежедневный cron и ручной запуск с `dry-run`; официальный action и образ Renovate закреплены по версии/digest; обрабатываются только репо из `registry.json`.
- Общий preset `renovate/default.json` и глобальный конфиг `renovate/config.cjs`: non-major в одной группе, major отдельно, security-PR выключены, `exitCodeForErrors: true` — ошибки репозитория валят workflow.
- `mw add` открывает onboarding-PR с `renovate.json` (день проекта в Europe/Madrid, ручной merge по умолчанию).
- Пилот принят вручную: dry-run `45910414805` и live-прогон `45910932872` без auto-merge; затем с явного согласия включён stable automerge для patch/minor (`151cdf3`), major и 0.x остаются ручными.
- `docs/runbook-prod.md`: права `RENOVATE_TOKEN` (у fine-grained PAT нет Checks), первичный запуск workflow, процедура opt-in в automerge.
- Бюджет расширен с шести до семи production-путей по явному решению пользователя (`app/registry.json`).

## Verification Evidence

- `bash app/scripts/verify.sh` на `main` (`151cdf3`), 2026-11-27, exit 0: ShellCheck, 34 Bats-теста, strict-валидация preset и глобального конфига, 8 тестов политики/workflow. Прогон через standalone `docker-compose` v5.5.0 как CLI-плагин (на машине нет плагина `docker compose`; `verify.sh` не менялся).
- Один review-проход 2026-11-26: `NO_BLOCKING_FINDINGS`; повторно не запускался.
- `task-branch.sh finish app 03-self-hosted-renovate`: `main` fast-forward до `151cdf3` (уже совпадал с `origin/main`), ветка `task/03-self-hosted-renovate` удалена.

---
[Full plan](../long/03-10-26-app-03-self-hosted-renovate.md)
