---
type: done_long
status: done
project: app
created: 2026-10-03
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

**Commits:**
- app `347a9b0` — "feat: add mw claim, guard, and publish with the fix-dependency skill"
- app `780957e` — "fix: reject empty fix diffs and always push the draft branch"


# SM-06b — Починка в Claude routine: skill и `mw claim/guard/publish`

**Status:** done
**Last checked:** 2026-11-27

## Goal

Routine проекта (раз в неделю и по API-триггеру) берёт Issues `llm-fix`, чинит их и открывает fix-PR «bump + fix» с `Fixes #N` — или возвращает Issue с `needs-human`, черновой веткой и ссылкой на сессию. Успех определяют скрипты и CI, а не агент.

## Context

- Решения и проверки — `docs/product/architecture/maintenance-worker.md`: «Решения» 2–6 и 8, «Проверки перед fix-PR», «Ручной режим», «Известные риски».
- Среда routine: свежая VM (Ubuntu x86_64, Docker, `gh` через прокси, GraphQL урезан). Подключены репо проекта, репо worker'а и, если есть, workspace-репо проекта. Routine работает без подтверждений, пушит от имени владельца, по умолчанию в ветки `claude/…`.
- На GitHub Free main не защищён: процедура пушит только через `mw publish`. Это мягкий забор, риск принят для пилота.
- Ветка фикса — `claude/mw-<номер Issue>` от головы ветки Renovate, PR — в default branch. Для уязвимостей ветка берётся от default branch, bump делает `vuelta fix` (после фазы 2 задачи vuelta), а до неё — пакетный менеджер в Docker.
- `scripts/verify.sh` проекта работает без секретов — это условие подключения.
- Routine создаётся вручную (claude.ai или `/schedule`). Её prompt короткий и ссылается на skill в репо worker'а, чтобы процедура жила в git.

## Non-goals

- Automerge fix-PR.
- Деплой и доступ к серверам.
- Создание routines через API — его нет.

## Invariants

- Fix-PR создаётся только после зелёного `mw guard`, который сам запускает `scripts/verify.sh` проекта.
- Никаких push в default branch, force push и удаления веток; `.github/workflows/`, `renovate.json` и `scripts/verify.sh` не меняются.
- Целевая версия зависимости не откатывается.
- Дифф fix-PR — не больше 15 файлов, не считая lock-файлов.

## Change Budget

- Не больше 7 production-файлов в `app/`: skill, `claim`, `guard`, `publish`, prompt routine, общие функции. Тесты и документация не считаются.
- Без новых зависимостей.

## Verification

```bash
bash app/scripts/verify.sh
```

Приёмка на тестовом репо:

1. Renovate-PR ломает CI → `mw scan` заводит Issue → routine (Run now) открывает fix-PR с `Fixes #N` и зелёным CI → после merge Issue закрыта, Renovate закрыл свой PR.
2. Неисправимая поломка → `needs-human`, черновая ветка, ссылка на сессию; `claude --teleport <id>` открывает её локально.

## Implementation Steps

1. `mw claim <owner/repo>#<n>`: `llm-fix` → `llm-in-progress` и комментарий со ссылкой на сессию (из `CLAUDE_CODE_REMOTE_SESSION_ID`) и временем.
2. Skill `fix-dependency` в репо worker'а: ветка от `renovate/…`; воспроизвести падение через `scripts/verify.sh`; найти причину; минимальная правка без даунгрейда и без изменений вне причины; следовать `AGENTS.md` проекта; ничего не мержить и не деплоить.
3. `mw guard`: verify, версия, запретные пути, бюджет диффа.
4. `mw publish`: push `claude/mw-<n>`, PR с `Fixes #N` — что сломалось, почему, что изменено, какие проверки прошли — и лейбл `fix-proposed`. При неудаче — черновая ветка без PR, комментарий с причиной и сессией, `needs-human`.
5. Prompt routine и инструкция её создания (день, репо, environment, API-триггер) в документации `app/`.
6. Приёмка на тестовом репо.

## Done When

- [x] Команды из `Verification` проходят.
- [x] Оба сценария приёмки пройдены — **принято владельцем с исключениями**, см. Verification Evidence, п. 2.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Дифф в пределах `Change Budget`.
- [x] Ревью проходило не больше одного раза.

## Related

- Architecture: `docs/product/architecture/maintenance-worker.md`
- Предыдущая задача: `03-10-26-app-05-renovate-failures-to-issues.md`; следующая: `03-10-26-app-07-vulnerability-scan.md`

## Server maintenance

Программа `server-maintenance`, этап `SM-06b`. Зависимости: [SM-06a](03-10-26-app-05-renovate-failures-to-issues.md), [SM-07](24-11-26-app-server-maintenance-project-readiness.md).
[Индекс программы](../../../../../traefik-apps/docs/backlog/todo/server-maintenance/README.md).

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

[Short summary](../short/03-10-26-app-06-routine-fix-flow.md)
