---
type: task
status: todo
project: app
created: 2026-12-03
area:
  - security-scan
  - renovate
related_code:
  - app/renovate/default.json
  - app/scripts/security-sync.sh
  - app/.github/workflows/security-scan.yml
source:
  kind: observation
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - app/SECURITY-SCAN.md
---

# Живая проверка: новый digest базового образа закрывает image Issue

**Status:** todo, waiting for an upstream digest push
**Last checked:** 2026-12-04

## Goal

Доказать на подключённом проекте полный цикл для базового образа: upstream выпускает
новый digest, Renovate сливает PR `docker-digests` при зелёном CI, полный security-скан
закрывает image Issue старого digest. Это пункт Done When, вынесенный из
`03-12-26-app-03-image-base-update-flow`.

## Context

- Код в app `2e20df5` (в `main`): Docker `digest`/`pin` идут отдельной группой
  `docker-digests` с automerge, stateful-образы вручную; закрытие старого scope по
  полному отчёту покрыто тестами.
- 2026-12-03: в пилотном репо Dockerfile уже на последнем digest
  `nginx:<patch>-alpine` (Docker Hub пушил тег 2026-11-25), поэтому ручной Renovate
  dry-run ветки `docker-digests` не показал. Проверка возможна только после нового
  push тега upstream.
- `minimumReleaseAge` 3 дня: PR сливается не раньше трёх дней после push тега.
  Окно Renovate проекта — его день недели в registry.
- `mw scan` dry-run включается только флагом `--dry-run`; переменная
  `SCAN_DRY_RUN` при запуске сбрасывается.
- Репозиторий workspace публичный: не называть подключённые проекты и не копировать
  содержимое Issues.

## Non-goals

- Не менять код воркера, политику Renovate и сканер; найденный дефект оформляется
  отдельной задачей или багом.
- Не сливать PR и не закрывать Issues вручную.
- Не деплоить проект и не трогать production-scope.

## Invariants

- Merge только при зелёном CI проекта.
- Security dry-run делает ноль записей в Issues.
- Закрытие только по полному успешному скану.

## Change Budget

- 0 production-файлов: задача только собирает доказательства.
- Без новых зависимостей, workflows и абстракций.

## Verification

```bash
bash app/scripts/verify.sh
gh workflow run security-scan.yml -R luckyfoxdesign/maintenance-worker-app --ref main -f dry-run=true
```

Доказательства: ссылка на слитый PR `docker-digests` с зелёным CI, id прогона
security-scan dry-run и строки лога с ожидаемым закрытием image Issue старого digest без
записей; затем живой плановый скан закрывает её.

## Done When

- [ ] PR `docker-digests` в подключённом репо слит Renovate при зелёном CI.
- [ ] Security-scan dry-run показывает закрытие image Issue старого digest без записей.
- [ ] Следующий живой скан закрыл эту Issue как `completed`.
- [ ] Команды из `Verification` проходят.
- [ ] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [ ] Дифф в пределах `Change Budget`.

## Implementation Steps

1. Ждать новый push тега базового образа на Docker Hub (сравнить digest с Dockerfile).
2. После окна Renovate и 3 дней проверить PR `docker-digests` и его CI.
3. После merge запустить security-scan dry-run, сохранить id прогона и строки закрытия.
4. Дождаться планового скана и проверить закрытие Issue.

## Progress

- 2026-12-04: branch `task/03c-image-base-update-live-check` in app (empty, budget 0
  files). `bash app/scripts/verify.sh` → `OK: all configured gates passed` (lint, test,
  renovate). Group `docker-digests` (`2e20df5`) is in `origin/main`.
- 2026-12-04: trigger not met. Both base images pinned in connected repos have the same
  digest as Docker Hub now (tags last pushed 2026-11-25 and 2026-10-19). No
  `docker-digests` PR has existed yet. The pilot with open image Issues is the expected
  candidate.
- Next check: the Docker Hub index digest of the pinned tags vs the Dockerfile. After a
  new push, wait at least 3 days and the project's Renovate day, then go to step 2. A new
  patch tag (not a digest rebuild of the same tag) arrives as a version bump, not
  `docker-digests`; record it as such.
