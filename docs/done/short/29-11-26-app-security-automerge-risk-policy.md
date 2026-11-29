---
type: done_short
status: done
project: app
created: 2026-11-29
area:
  - security
  - automerge
related_code:
  - app/bin/mw
  - app/scripts/security-automerge.sh
  - app/scripts/security-automerge-policy.sh
  - app/test/security-automerge.bats
  - app/test/security-automerge-policy.bats
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - docs/runbook-prod.md
source:
  kind: discussion
---

# Явно задавать допустимые изменения для security automerge

**Commits:**
- app `7a7adac` — "feat: add per-repo security automerge risk policy"
- app `1d7f0c4` — "Merge task/security-automerge-risk-policy"
- workspace `fd1e0b4` — "docs: document security automerge risk modes"

## What Changed

- Добавлены режимы `verified`, `dependencies-only`, `manual` для каждого repo с валидацией registry и понятными reason codes. Отсутствующий режим сохраняет прежний допуск.
- Строгий режим проверяет immutable diff, manifest и npm lockfile v3 без checkout/install/выполнения кода; допустимы только ограниченные обновления существующих зависимостей. Исходники, hooks, metadata, direct major/0.x minor и неопределимые изменения требуют ручного решения.
- Добавлены регрессии отказов и гонок, инструкция выбора режима и возврата к verified. Live registry, Renovate и production не менялись; push не выполнялся.

## Verification Evidence

- Completion: ShellCheck, 203 Bats и 12 Renovate policy checks — PASS; целевые policy/automerge suites — 31/31. Automerge dry-run — exit 0, без записей, оба текущих repo остались verified.
- Единственный review нашёл один high в обработке новых пустых/некорректных manifest-секций; минимальный fix и регрессии прошли до completion. Snapshot полностью совпал, второго review не было; подтверждённых blocker/high не осталось.
- Бюджет: 3 production paths, 1 test file, 3 implementation docs/maps; 0 новых зависимостей/сервисов и live mode changes. Workspace strict gate, staged-path guards и whitespace checks прошли.
- Task-ветка слита в локальный main и удалена; итоговое дерево совпадает с проверенным feature tree. Полное evidence и ограничения поддерживаемых форматов — в long record.

---
[Full plan](../long/29-11-26-app-security-automerge-risk-policy.md)
