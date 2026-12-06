---
type: task
status: todo
project: app
created: 2026-12-06
area:
  - routine
related_code:
  - app/bin/mw
  - app/.claude/skills/fix-dependency/SKILL.md
  - app/ROUTINE.md
source:
  kind: review
related_docs:
  - docs/runbook-prod.md
---

# Requeue Issue с существующей draft-веткой `claude/mw-<n>` доходит до публикации

**Status:** todo, not started
**Last checked:** 2026-12-06

## Goal

Package Issue в `needs-human`, у которой уже есть draft-ветка `claude/mw-<n>`, после
requeue проходит routine до fix-PR или до `needs-human` по причине, не связанной с
push.

## Context

- Найдено при закрытии `06-12-26-app-04d-routine-project-verify-alpine-apk` (finding
  `medium`). Две package Issues пилота ушли в `needs-human` из-за инфраструктуры, которая
  теперь исправлена; у обеих есть draft-ветки на старом `main`.
- Skill строит ветку `claude/mw-<n>` заново от `origin/<default>`, а `mw publish` и
  `publish_fail` пушат `HEAD:refs/heads/claude/mw-<n>` обычным `git push` без force.
  Новая ветка не потомок старой draft-ветки → push отклоняется как non-fast-forward →
  `needs-human` с причиной «git push … failed».
- Ограничения worker: никогда не force push и не удалять ветки из routine.

## Non-goals

- Не разрешать force push и удаление веток в routine или в `mw`.
- Не менять Issues вручную, кроме одного requeue для проверки.
- Не трогать подключённые проекты.

## Invariants

- `mw` пушит только `claude/mw-<n>` обычным push; default branch не затрагивается.
- Работа на существующей draft-ветке не теряется без следа (её SHA остаётся в Issue).
- Полный gate worker зелёный на SHA, который уходит в `main`.

## Change Budget

- Не больше 3 production-файлов: `app/bin/mw`, `app/.claude/skills/fix-dependency/SKILL.md`,
  `app/ROUTINE.md`; плюс тесты к изменённому поведению.
- Без новых зависимостей.

## Verification

```bash
bash app/scripts/verify.sh
```

Плюс один requeue package Issue с существующей draft-веткой и один прогон routine;
результат записан в задаче.

## Implementation Steps

1. Тест bats: requeue Issue с существующей удалённой `claude/mw-<n>`, не являющейся
   предком нового HEAD, воспроизводит отказ publish.
2. Выбрать минимальное поведение без force: например, начинать ветку от существующей
   draft-ветки и подтягивать default branch merge-коммитом, либо явный понятный отказ
   `claim` с инструкцией владельцу.
3. Gate, PR и merge по `docs/runbook-prod.md`; requeue и прогон routine.

## Done When

- [ ] Сценарий воспроизведён тестом и исправлен.
- [ ] Requeue Issue с draft-веткой доходит до fix-PR или до `needs-human` не из-за push.
- [ ] Команды из `Verification` проходят.
- [ ] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [ ] Дифф в пределах `Change Budget`.
- [ ] Ревью проходило не больше одного раза.

## Stop Conditions

- Единственный путь — force push или удаление веток — решение владельца.

## Related

- `06-12-26-app-04d-routine-project-verify-alpine-apk` — где найден пробел.
