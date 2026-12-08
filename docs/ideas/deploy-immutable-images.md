---
type: idea
status: draft
created: 2026-10-03
area:
  - deploy
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - docs/runbook-prod.md
---

# Деплой через immutable-образы

## Summary

Прод обновляется только через GitHub: merge → сборка образа в CI → деплой. Образ тегируется commit SHA и не пересобирается на сервере; на сервере нет `git pull`, `npm install` и сборки. Вынесено из maintenance-worker в отдельную задачу: worker доводит обновления до default branch, но прод не трогает.

Отправная точка — vuelta: в ней уже есть central release engine (сборка на GitHub-hosted runner, OCI-образ с меткой коммита) и blue/green-деплой с откатом. По задаче `03-10-26-app-vulnerability-focus` этот код переезжает в `attic/` vuelta, и его можно взять за основу.

## Open Questions

- Где хранить образы: GHCR или другой registry?
- Как сервер узнаёт о новом образе: pull по расписанию или push из CI по SSH?
- Как работать с миграциями БД и откатом?
- Нужен ли staging перед продом (см. `staging-environment.md`)?
- Как быть с обновлениями, которые копятся в default branch до появления автодеплоя?
