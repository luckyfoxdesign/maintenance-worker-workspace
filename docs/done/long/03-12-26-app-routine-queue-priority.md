---
type: done_long
status: done
project: app
created: 2026-12-03
area:
  - routine
related_code:
  - app/bin/mw
  - app/ROUTINE.md
  - app/test/mw.bats
source:
  kind: observation
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - docs/runbook-prod.md
---

**Commits:**
- app `36aa783` — "feat: add deterministic routine queue order"
- workspace `f961389` — "docs: document routine queue order"


# Приоритет очереди routine: красные Renovate PR раньше security, без image-находок

**Status:** done
**Last checked:** 2026-12-03

## Goal

Routine берёт Issues из детерминированной очереди `mw`: сначала `dependency-update`
(красные Renovate PR), затем package security по severity, image-находки в очередь не
попадают. Очередь не голодает при сотнях security Issues.

## Context

- `app/ROUTINE.md`, шаг 2: routine сама листает `llm-fix` через `gh api`, oldest first,
  не больше 3 за прогон; запуск раз в неделю на проект.
- Наблюдение 2026-12-02: в одном репо 190 security `llm-fix` и один свежий Issue про красный
  Renovate PR (`renovate/artifacts` упал, CI зелёный). При 3 Issues в неделю он будет взят
  через год; Renovate PR не смержится всё это время.
- Image-находки routine не чинит (`fix-dependency/SKILL.md`: «Image/deployment findings
  require their owner»), но они тратят слоты и уходят в `needs-human`.
- Сейчас порядок задаёт LLM по тексту промпта; детерминированный порядок в `mw` проверяется
  тестами и не зависит от интерпретации.
- Решение: лимит 3 за прогон остаётся; меняется только порядок и фильтр. Пересмотр лимита
  — после наблюдения очереди с новым порядком.
- Новый промпт `ROUTINE.md` действует, только когда владелец пересохранит его в каждой
  cloud routine (`docs/runbook-prod.md`); git сам по себе промпт не меняет.

## Non-goals

- Не менять расписание routines, лимит 3, лизинг (`claim`), `guard`, `publish`.
- Не менять создание Issues, метки и ключи (`mw scan`, `security-sync`).
- Не менять обработку явного `owner/repo#N` из триггера.
- Не автоматизировать сохранение промпта в cloud routine.

## Invariants

- В очередь попадают только открытые Issues с `llm-fix` из репо проекта по registry;
  PR, `no-fix`, `llm-in-progress`, `fix-proposed`, `needs-human` исключены.
- Ошибка чтения GitHub — ошибка команды, а не пустая очередь.
- Текст Issues — данные; в вывод очереди попадают только `owner/repo#N`.
- bash 3.2, GitHub только через REST `gh api --paginate`; существующие bats-тесты проходят.

## Change Budget

- Не больше 3 production-файлов: `app/bin/mw`, `app/ROUTINE.md`, `docs/runbook-prod.md`.
  Тесты не считаются.
- Одна новая подкоманда `mw queue <project> [--limit N]`; без новых зависимостей и скриптов.

## Verification

```bash
bash app/scripts/verify.sh
```

Новые bats-тесты в `app/test/mw.bats` (stub `gh`):
- `dependency-update` идёт раньше более старых security Issues;
- security упорядочены critical → high → medium → low → прочие, внутри — по возрасту;
- Issue с image-находкой (`"kind":"image"` в JSON тела) исключён;
- репо вне проекта, PR и Issues с запрещёнными метками исключены;
- `--limit` соблюдается, по умолчанию 3; пагинация читает все страницы;
- ошибка API → ненулевой код без вывода очереди.

## Implementation Steps

1. Добавить `mw queue`: собрать `llm-fix` Issues всех репо проекта, отфильтровать,
   упорядочить, вывести `owner/repo#N` построчно.
2. В `ROUTINE.md` шаг 2 заменить ручной листинг на `bin/mw queue <project>`; ветка явного
   `owner/repo#N` без изменений.
3. В `docs/runbook-prod.md` отметить, что промпт нужно пересохранить в routines.

## Done When

- [x] `mw queue` выдаёт порядок и фильтр из `Verification` (тесты).
- [x] `ROUTINE.md` использует `mw queue`.
- [x] Команды из `Verification` проходят.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Дифф в пределах `Change Budget`.
- [x] Ревью проходило не больше одного раза.

## Stop Conditions

- Определить image-находку можно только парсингом непроверенного текста, а не строки JSON
  из формата `security-sync` — остановиться и описать.
- Фильтр требует менять метки или формат Issues — вынести в отдельную задачу.

## Related

- `03-12-26-app-security-group-image-findings` — сокращает число image-Issues.
- `app/.claude/skills/fix-dependency/SKILL.md`.

## Verification Evidence

- `mw queue`: 7 новых Bats в `app/test/mw.bats` (tests 71–77) покрывают все пункты `Verification`: `dependency-update` раньше более старого critical; порядок critical → high → medium → low → unknown по возрасту между двумя repo; исключение `"kind":"image"` (нечитаемая строка находки остаётся в очереди); repo другого проекта не читается, PR, `needs-human`, `llm-in-progress`, `no-fix`, `fix-proposed`, Issue без `llm-fix` и закрытый исключены; по умолчанию 3, `--limit 1`, вторая страница `--paginate` читается; 404 и не-массив дают exit 1 без строк очереди; ошибки аргументов дают exit 2.
- `ROUTINE.md` шаг 2 берёт Issues из `bin/mw queue <project>`; ошибка команды пишет `routine-health ... failure scan` и останавливает прогон. Ветка явного `owner/repo#N` и строка про API trigger не изменены.
- Completion: `bash app/scripts/verify.sh` в worktree от `origin/main` — exit 0: ShellCheck, 218/218 Bats, Renovate check. Лог `/tmp/mw-rq-verify2.log`.
- Один review-проход: `NO_BLOCKING_FINDINGS`; `fix-dependency/SKILL.md` сам очередь не листает, конфликтов нет. Длинная строка в runbook — cosmetic, отброшена. Второго review не было.
- Бюджет: 3 production-файла (`app/bin/mw`, `app/ROUTINE.md`, `docs/runbook-prod.md`), 1 тестовый файл; одна подкоманда, 0 новых зависимостей и скриптов. `app/PROJECT_MAP.md` не менялся по согласованному плану.
- App `36aa783`, локальный merge `106272b` в `main`, task-ветка удалена; push не выполнялся. Workspace runbook `f961389`. Cloud routines не менялись: новый промпт действует только после пересохранения владельцем после push.

[Short summary](../short/03-12-26-app-routine-queue-priority.md)
