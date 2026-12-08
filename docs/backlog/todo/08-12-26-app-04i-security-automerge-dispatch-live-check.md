---
type: task
status: todo
project: app
created: 2026-12-08
area:
  - security-automerge
  - routine
related_code:
  - app/bin/mw
  - app/.github/workflows/security-automerge.yml
source:
  kind: observation
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - docs/runbook-prod.md
---

# Живая проверка: security fix-PR сливается сразу после публикации routine

**Status:** todo, waiting for a package security Issue in a connected repo
**Last checked:** 2026-12-08

## Goal

Доказать на подключённом проекте, что опубликованный routine security fix-PR сливается
через минуты: `mw publish` запускает `Security automerge`, а тот сливает PR после зелёного
CI в том же job. Это пункт Done When, вынесенный из
`07-12-26-app-04h-routine-dispatch-automerge-after-publish`.

## Context

- Код в app `5a95d84` (в `main`, задеплоен 2026-12-08): после успешного security
  `mw publish` идёт REST `POST …/security-automerge.yml/dispatches` с `ref=main` и
  `dry-run=false`; ошибка запуска только предупреждает. Живой запуск требует
  `SECURITY_AUTOMERGE_ENABLED == 'true'` (сейчас `true`).
- 2026-12-08: dry-run dispatch из облачной сессии routine вернул HTTP 204 (запуск
  `47954984510`), право на dispatch есть. Ручной dry-run после деплоя: `47958046344`.
- 2026-12-08: ручной запуск routine пилотного проекта нашёл пустую очередь: единственный
  открытый security Issue — image-находка, routine их не берёт по дизайну. Проверка
  возможна только на package-уязвимости (npm и т. п.).
- 04g: живой запуск, увидев `ci_pending`, ждёт CI и сливает PR в том же job (до 8 проходов
  с паузой 240 секунд).
- Репозиторий workspace публичный: не называть подключённые проекты и не копировать
  содержимое Issues.

## Non-goals

- Не менять код воркера, workflow и skill; найденный дефект оформляется отдельной
  задачей или багом.
- Не сливать PR, не менять метки и не закрывать Issues вручную.
- Не создавать искусственную уязвимость в подключённом проекте ради проверки.

## Invariants

- Merge только при зелёном CI и всех проверках `security-automerge.sh`.
- Выключатель `SECURITY_AUTOMERGE_ENABLED` не меняется ради проверки.
- Только REST через `gh api`; секреты не попадают в лог и доказательства.

## Change Budget

- 0 production-файлов: задача только собирает доказательства.
- Без новых зависимостей, workflows и абстракций.

## Verification

```bash
bash app/scripts/verify.sh
gh run list -R luckyfoxdesign/maintenance-worker-app --workflow "Security automerge" --event workflow_dispatch --limit 5
```

Доказательства: время строки `published:` в сессии routine, id запуска `Security automerge`
с событием `workflow_dispatch`, строки лога `MW_MERGE_DRY_RUN: false` и `merged PR #`,
время merge PR и закрытие Issue по `Fixes #N`.

## Done When

- [ ] Routine опубликовала security fix-PR; в течение 10 минут после `published:` стартовал
  `Security automerge` с событием `workflow_dispatch` и `MW_MERGE_DRY_RUN: false`.
- [ ] Этот запуск слил PR после зелёного CI в том же job; Issue закрыта как `completed`.
- [ ] Команды из `Verification` проходят.
- [ ] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [ ] Дифф в пределах `Change Budget`.

## Implementation Steps

1. Ждать открытый package security Issue в очереди routine (`bin/mw queue <project>`
   печатает его; image-находки не считаются).
2. После публикации routine найти запуск `Security automerge` с событием
   `workflow_dispatch` и сравнить время старта со строкой `published:`.
3. Дождаться конца запуска, сохранить строки лога и время merge PR.
4. Если dispatch не стартовал или запуск не слил PR, собрать лог сессии и запуска и
   оформить баг.

## Related

- `07-12-26-app-04h-routine-dispatch-automerge-after-publish` (реализация).
- `03-12-26-app-08-goal-acceptance`.
