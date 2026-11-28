---
type: done_short
status: done
project: app
created: 2026-11-28
campaign: server-maintenance
area:
  - scanners
  - github-actions
related_code:
  - app/.github/workflows/security-scan.yml
  - app/bin/mw
related_docs:
  - docs/runbook-prod.md
source:
  kind: discussion
---

# Общие образы сканеров и кэш для всех подключённых проектов

**Commits:**
- app `b5a6603` — "feat: share scanner image cache across sequential project scans"
- app `72d9600` — "fix: use prepared Docker socket throughout shared scans"
- app `93fd34c` — "fix: adopt accepted scanner with native database cache evidence"
- app `89b32de` — "Merge task/server-maintenance-shared-scanner-cache"
- workspace `4eb1418` — "docs: update accepted scanner release pin"

## What Changed

- Общий scanner image готовится один раз перед последовательным обходом registry;
  между runs восстанавливается проверенный image archive.
- Принят Vuelta `36ef129` из постоянного worker release с SHA256 pin;
  штатный DB cache повторно используется внутри runner без экспорта volumes.
- Раздельные reports и bounded metrics сохранены; task branch слита в локальный
  main (`89b32de`) и удалена. Main опубликован после отдельного разрешения владельца.

## Verification Evidence

- Completion gates: ShellCheck, 113/113 Bats, 9/9 config/workflow tests;
  отдельная cache suite 8/8; все команды exit 0.
- Live dry-runs `46180376567` / `46180547712`: два реальных проекта, cold image
  pull=1 → warm restore/pull=0, build=0. В каждом DB miss/1 → hit/0,
  общий key `7c4e69419e62304a` и UpdatedAt `2026-11-28T19:00:28.355904588Z`.
- После публикации main dry-run `46181815047` — success на `89b32de`;
  scanner установлен, scan clean, trusted main cache сохранён.
- Один review: `NO_BLOCKING_FINDINGS`, без повторного прохода при закрытии;
  бюджет пяти production-файлов соблюдён, onboarding dirty work сохранена.
- DB observations считают acquisition-command attempts; HTTP bytes/requests
  не измерялись. DB заново загружается на каждом новом runner.

---
[Full plan](../long/27-11-26-app-server-maintenance-shared-scanner-cache.md)
