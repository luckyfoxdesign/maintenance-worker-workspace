---
type: done_short
status: done
project: app
created: 2026-11-27
area:
  - claude-routines
  - remediation
related_code:
  - app/bin/mw
  - app/.claude/skills/fix-dependency/SKILL.md
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - docs/product/architecture/verification-contract.md
campaign: server-maintenance
task_id: SM-06b
labels:
  - server-maintenance
---

# SM-06b — Починка в Claude routine: skill и `mw claim/guard/publish`

**Commits:**
- app `347a9b0` — "feat: add mw claim, guard, and publish with the fix-dependency skill"
- app `780957e` — "fix: reject empty fix diffs and always push the draft branch"

## What Changed

- `mw claim <owner/repo>#<n>`: `llm-fix` → `llm-in-progress` с комментарием со ссылкой на сессию и временем.
- `mw guard <owner/repo>#<n>`: чистое дерево, коммиты поверх стартовой точки, запретные пути и тесты, непустой дифф против default branch, не больше 15 файлов без lock-файлов, целевая версия сохранена, `scripts/verify.sh` зелёный.
- `mw publish <owner/repo>#<n> (--summary <file> | --failed <reason>)`: сам запускает guard; зелёный — пуш `claude/mw-<n>` без force, PR с `Fixes #N`, лейбл `fix-proposed`; иначе черновая ветка без PR (на стартовом коммите, если коммитов фикса нет), `needs-human`, причина и ссылка на сессию, exit 1. Закрывающие слова в сводке агента заменяются на `Refs`.
- Skill `app/.claude/skills/fix-dependency/SKILL.md` и `app/ROUTINE.md` (prompt и настройка routine; заметка про Docker и сертификат прокси).
- Тесты: 70 bats-тестов на bash 3.2, заглушка `gh` отвечает на записи из фикстур.
- После первой живой приёмки добавлены (коммит `780957e`): отказ guard на пустом диффе, всегда пушится черновая ветка.

## Verification Evidence

1. `Verification`: `bash app/scripts/verify.sh` на `780957e` (2026-11-27) → lint (shellcheck) OK, test 1..70 OK (bats, bash 3.2), renovate-check 8/8, итог `OK: all configured gates passed`.
2. Приёмка на тестовом репозитории — **принято владельцем с исключениями** (решение 2026-11-27):
   - Сценарий 2 пройден: Issue #12 → `needs-human`, причина, ссылка на сессию, черновая ветка `claude/mw-12` (идентична стартовому коммиту Renovate-ветки) — проверено через GitHub API.
   - Сценарий 1, часть «routine открывает fix-PR»: Issue #13 → PR #14 с `Fixes #13`, лейбл `fix-proposed`, CI зелёный. Дифф PR оказался пустым (тестовая ветка не содержала настоящего обновления) — это выявило пробел guard, закрыт коммитом `780957e` и тестом.
   - Прогон с настоящим обновлением версии (Issue #16): агент нашёл причину и закоммитил фикс (черновая ветка отличается от `main` одной строкой `package.json`), но `scripts/verify.sh` в песочнице не прошёл из-за `SELF_SIGNED_CERT_IN_CHAIN` в Docker-сборке; Issue ушёл в `needs-human`, TLS не отключался.
   - **Не подтверждено вживую:** непустой fix-PR с зелёным CI и `target versions: kept` (перенесено в задачу `27-11-26-app-routine-docker-proxy-ca.md`, SM-06e); «после merge Issue закрыта и Renovate закрыл свой PR» (нужен настоящий Renovate-PR и ручной merge; остаётся для сквозной приёмки SM-06d); `claude --teleport <id>` на машине владельца не запускался.
   - Тестовые PR, Issue и ветки в тестовом репозитории закрыты и удалены (проверено списком PR/Issue/веток).
3. Ревью: один проход, результат `NO_BLOCKING_FINDINGS`. Находка `medium` (относительный `--summary` из подкаталога: ветка запушена, затем падение на чтении файла; воспроизведена временным тестом) вынесена в `docs/backlog/todo/27-11-26-app-publish-relative-summary-path.md`.
4. Бюджет: 3 production-файла из 7 (`app/bin/mw`, `app/.claude/skills/fix-dependency/SKILL.md`, `app/ROUTINE.md`), без новых зависимостей; коммиты `347a9b0`, `780957e`, слияние `43ce42c` в локальный `main` (в `origin/main` не пушилось).
5. Проход ревью выполнен один раз.

---
[Full plan](../long/03-10-26-app-06-routine-fix-flow.md)
