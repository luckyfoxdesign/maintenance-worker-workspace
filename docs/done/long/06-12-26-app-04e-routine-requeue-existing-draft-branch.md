---
type: done_long
status: done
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

**Commits:**
- app `3a3f3ae` — "fix: publish a requeued Issue over its earlier draft branch without force"
- app `f06a08a` — "Merge pull request #78 from luckyfoxdesign/task/04e-routine-requeue-existing-draft-branch"
- workspace `72c9f28` — "docs: describe requeue over an existing draft branch"


# Requeue Issue с существующей draft-веткой `claude/mw-<n>` доходит до публикации

**Status:** done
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

- [x] Сценарий воспроизведён тестом и исправлен.
- [x] Requeue Issue с draft-веткой доходит до fix-PR или до `needs-human` не из-за push.
- [x] Команды из `Verification` проходят.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Дифф в пределах `Change Budget`.
- [x] Ревью проходило не больше одного раза.

## Stop Conditions

- Единственный путь — force push или удаление веток — решение владельца.

## Related

- `06-12-26-app-04d-routine-project-verify-alpine-apk` — где найден пробел.

## Progress

- 2026-12-06: ветка `task/04e-routine-requeue-existing-draft-branch` в app от `637f211`.
- 2026-12-06: тест bats воспроизвёл отказ: earlier draft `claude/mw-5` не предок нового
  HEAD → `mw publish` → `needs-human` (push non-fast-forward).
- 2026-12-06: выбрано поведение без force: `mw publish` и `publish_fail`, если удалённая
  `claude/mw-<n>` не предок HEAD, делают `commit-tree` с деревом HEAD и старой веткой
  вторым родителем (`update-ref`, без hooks и без изменения рабочего дерева) → push
  fast-forward; SHA старой ветки в комментарии Issue. Join идёт до guard, поэтому guard и
  rescan судят ровно пушимый SHA. Проверка guard «нет фикса» сравнивает файлы
  (`git diff --quiet FX_BASE HEAD`), а не SHA: merge-коммит без фикса не проходит как фикс.
- 2026-12-06: изменены `bin/mw`, `.claude/skills/fix-dependency/SKILL.md` (2 production-файла),
  тесты `test/mw.bats` (+3 теста, 3 правки), `PROJECT_MAP.md` (manual note); workspace —
  строка в архитектурном доке (ручной режим). `ROUTINE.md` не менялся.
- 2026-12-06: gate `OK: all configured gates passed`; PR worker — CI `fixture` pass,
  merge `f06a08a` в `main`.
- 2026-12-06: requeue одной package Issue пилота (`needs-human` → `llm-fix`); её draft-ветка
  diverged от `main` (ahead 1, behind 2). Один прогон routine (trigger с её ссылкой,
  payload доставлен), расписание не менялось.
- 2026-12-06: результат прогона (worker `f06a08a` = `origin/main`, bootstrap 0, scan 0):
  claim → ветка от текущего `main` → `mw security-fix` (только lockfile) → `mw verify` 0 →
  `mw publish` 0 → fix-PR открыт, Issue → `fix-proposed`. Head PR — merge-коммит
  join: первый родитель — фикс на текущем `main`, второй — старая draft-ветка; дерево =
  дереву фикса; PR 0 behind `main`, дифф — один lockfile. Комментарий Issue называет SHA
  старой draft-ветки. Guard: protected paths untouched, `scripts/verify.sh: green`,
  `requested vulnerability: absent after complete vuelta rescan`. CI PR `verify` success.
  Heartbeat `start` → `finish` записан. Ссылки на сессию/Issue/PR — только в приватных
  данных, не в публичных docs.

## Verification Evidence

- Сценарий: bats «publish of a requeued issue joins its earlier draft branch…» до фикса
  падал (`needs-human: acme/app#5`, отказ push), после — зелёный; ещё 2 теста
  (`--failed`, нет PR без фикса). app `3a3f3ae`.
- Requeue: package Issue пилота с diverged draft-веткой (ahead 1, behind 2) после одного
  прогона routine на worker `f06a08a` → fix-PR, Issue `fix-proposed`; head PR — join-коммит
  (второй родитель — старая draft-ветка), дифф — один lockfile, CI `verify` success.
- `bash app/scripts/verify.sh` → `OK: all configured gates passed` (bats 1..270, renovate
  17 pass); workspace `scripts/verify.sh` → `OK: all workspace gates passed`.
- Один проход ревью при закрытии: `NO_BLOCKING_FINDINGS`.
- Бюджет: 2 из 3 production-файлов (`app/bin/mw`, `app/.claude/skills/fix-dependency/SKILL.md`),
  плюс `app/test/mw.bats` и заметки в `app/PROJECT_MAP.md`; новых зависимостей нет.
- Ревью проходило один раз.

[Short summary](../short/06-12-26-app-04e-routine-requeue-existing-draft-branch.md)
