---
type: task
status: todo
project: app
created: 2026-12-03
area:
  - acceptance
related_code:
  - app/bin/mw
  - app/.github/workflows/
source:
  kind: discussion
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - docs/runbook-prod.md
---

# Приёмка основной цели на подключённых проектах

**Status:** todo, not started
**Last checked:** 2026-12-03

## Goal

Живыми данными подтвердить три критерия из раздела «Цель» в `maintenance-worker.md`
на уже подключённых проектах. После этого можно размораживать задачи со
`status: blocked`.

## Context

- Задачи 01–07 этой серии чинят отдельные звенья цикла; эта задача проверяет цикл целиком.
- Прежнюю сквозную приёмку вела `26-11-26-app-server-maintenance-pilot-activation`
  (SM-06d). Она заморожена: в её gates входят деплой и production-export, которых в
  цели нет. Эта задача её не заменяет и не закрывает.
- Владелец отказался намеренно добавлять уязвимость в приложение. Положительный случай
  берётся из естественных находок: в подключённых репо их сотни.
- Наблюдение за плановыми запусками занимает до недели: routine работает раз в неделю
  в день проекта.
- Имена проектов, номера Issues, run ID и ссылки на сессии — только в приватном evidence
  worker-репо, не в публичных docs.

## Non-goals

- Не деплоить и не проверять работающие на сервере образы.
- Не подключать новые проекты и не менять код: найденный дефект — отдельный bug в
  `docs/backlog/bugs/`.
- Не добавлять уязвимости намеренно.

## Invariants

- Каждый критерий подтверждается ссылкой на живой объект GitHub (Issue, PR, run),
  записанной в приватный evidence.
- Ручное вмешательство в Issue или PR во время приёмки делает этот случай недействительным
  для критерия «без ручной работы».

## Change Budget

- 0 файлов кода. Документация: `docs/product/architecture/maintenance-worker.md`
  (отметка о достижении цели) и `docs/runbook-prod.md`.
- Без новых зависимостей, скриптов и workflows.

## Verification

```bash
bash app/scripts/verify.sh
app/bin/mw status
gh run list -R luckyfoxdesign/maintenance-worker-app --limit 20
```

## Done When

- [ ] Уязвимость в пакете с доступным исправлением прошла путь Issue → fix-PR → зелёный
  CI → automerge → Issue закрыта, без ручных действий.
- [ ] Пакет с двумя и более CVE дал одну групповую Issue `Security: <N> vulnerabilities in
  <package>` и один fix-PR, который слит automerge и закрыл Issue; dry-run перед этим
  показал создание группы и supersede старых per-CVE Issues, если они были открыты
  (перенесено из `08-12-26-app-04j-security-group-package-findings`: на 2026-12-08 в
  подключённых репо не было ни package-находок, ни открытых per-CVE Issues).
- [ ] Два и более fix-PR одного репо слиты automerge без ручных действий: отставший после
  merge первого получил update branch от automerge (`branch update requested`), прошёл CI и
  был слит штатным запуском (перенесено из `04f-security-automerge-update-behind-fix-pr`).
- [ ] Живой запуск `Security automerge` с незавершённой работой (fix-PR с идущим CI или
  отставшая PR) сделал повторный проход в том же job: в логе `Pass 2 of 8` или дальше после
  `merged PR`, `branch update requested` или `reason=ci_pending` (перенесено из
  `07-12-26-app-04g-security-automerge-follow-pending` решением владельца 2026-12-08).
- [ ] Уязвимость в базовом образе прошла путь Issue → PR с новым образом → merge →
  полный скан закрыл Issue, без ручных действий.
- [ ] Обновление с красными тестами дало `needs-human` и уведомление в Inbox владельца.
- [ ] Зависший PR (major или fix-PR) дал уведомление в течение суток.
- [ ] В каждом подключённом репо открытых security Issues не больше, чем реальных причин
  (пакет или образ), без дублей по парам CVE × пакет.
- [ ] За последнюю неделю у каждой routine есть heartbeat start/finish.
- [ ] Следующий подключаемый проект прошёл через `/connect-project`: владелец ответил на один
  план, сделал один визит в claude.ai (environment при необходимости и токен), и
  `mw doctor <name>` = 0 или 3 только из-за первого heartbeat. После выбора environment в
  вебе `RemoteTrigger get` показал новый `job_config.ccr.environment_id` (перенесено из
  `08-12-26-workspace-04m-connect-project-skill`: живого подключения на 2026-12-09 не было).
- [ ] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
