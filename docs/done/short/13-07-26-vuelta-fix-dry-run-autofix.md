---
type: done_short
status: done
project: vuelta
created: 2026-07-13
---

# Исправить commit/push после autofix в dry-run

**Commits:**
- app `n/a` — "repository metadata unavailable; changes applied without a commit"

## What Changed

- Dry-run после успешного autofix завершает policy-проверки, но не выполняет commit или push.
- В структурированный результат добавлено поле `autofix_applied`.
- Добавлен регрессионный тест для успешного retry после autofix и отсутствия новых commit/remote refs.

[Full plan](../long/13-07-26-vuelta-fix-dry-run-autofix.md)
