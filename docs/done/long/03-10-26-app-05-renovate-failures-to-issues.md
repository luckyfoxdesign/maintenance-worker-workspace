---
type: done_long
status: done
project: app
created: 2026-10-03
area:
  - issues
  - renovate
  - cli
related_code:
  - app/bin/mw
related_docs:
  - docs/product/architecture/maintenance-worker.md
campaign: server-maintenance
task_id: SM-06a
labels:
  - server-maintenance
---

**Commits:**
- app `a20487c` — "feat: track red Renovate PRs as issues with mw scan and mw status"


# SM-06a — Красные Renovate-PR → Issues, жизненный цикл и `mw status`

**Status:** done
**Last checked:** 2026-11-27

## Goal

`mw scan` по проектам из registry находит Renovate-PR с упавшим CI и ведёт по ним GitHub Issues по жизненному циклу из architecture doc: заводит без дублей, обновляет, закрывает неактуальные, возвращает зависшие в очередь. `mw status` показывает сводку по всем проектам.

## Context

- Состояния, лейблы, переходы, ключ дедупликации и крайние случаи — `docs/product/architecture/maintenance-worker.md`, разделы «Жизненный цикл Issue» и «Крайние случаи».
- `mw scan` запускается первым шагом routine проекта (облако, только REST) и вручную на хосте.
- Renovate-PR определяются по префиксу ветки `renovate/`. Ключ Issue — репо и ветка, а не номер PR.
- Перед заведением Issue — один перезапуск упавших jobs. Если default branch сама красная — одна Issue «default branch сломана» на репо вместо Issue на каждый PR.
- Тело Issue: репо, PR, ветка, пакеты и версии (для group-PR — все), упавший check, хвост лога упавшего шага (не больше 200 строк), ссылки.
- Lease `llm-in-progress` — 6 часов; после 2 неудачных попыток — `needs-human`.

## Non-goals

- Починка — задача `03-10-26-app-06-routine-fix-flow`.
- Уязвимости — задача `03-10-26-app-07-vulnerability-scan`.
- Уведомления сверх стандартных уведомлений GitHub.

## Invariants

- На один ключ — не больше одной открытой Issue.
- `mw scan` идемпотентен: повторный запуск без изменений на GitHub ничего не меняет.
- Только REST через `gh api`.
- В Issue попадает только ограниченный хвост лога упавшего шага.

## Change Budget

- Не больше 6 production-файлов в `app/`, не считая тестов и документации.
- Без новых зависимостей.

## Verification

```bash
bash app/scripts/verify.sh
```

Приёмка на тестовом репо: Renovate-PR, ломающий CI, → `mw scan` заводит одну Issue; повторный запуск ничего не меняет; после закрытия PR Issue закрывается.

## Implementation Steps

1. Обход открытых PR с веток `renovate/` и их статусов (check runs и commit statuses).
2. Перезапуск упавших jobs и правило «default branch красная».
3. Создание и обновление Issue с ключом; шаблон тела.
4. Переходы: закрытие неактуальных, возврат зависших со счётчиком попыток, fix-PR закрыт без merge или красный → `needs-human`.
5. `mw status`: таблица по проектам — Issues по состояниям, красные Renovate-PR, открытые fix-PR.
6. bats-тесты на каждый переход с заглушкой `gh`.

## Done When

- [x] Команды из `Verification` проходят.
- [x] Приёмка на тестовом репо пройдена.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Дифф в пределах `Change Budget`.
- [x] Ревью проходило не больше одного раза.

## Related

- Architecture: `docs/product/architecture/maintenance-worker.md`
- Предыдущая задача: `03-10-26-app-03-self-hosted-renovate.md`; следующая: `03-10-26-app-06-routine-fix-flow.md`

## Server maintenance

Программа `server-maintenance`, этап `SM-06a`. Зависимости: [SM-05](03-10-26-app-03-self-hosted-renovate.md).
[Индекс программы](../../../../../traefik-apps/docs/backlog/todo/server-maintenance/README.md).

## Verification Evidence

- Команды из `Verification`: `bash app/scripts/verify.sh` → `OK: all configured gates passed` (shellcheck чистый, bats 53 из 53, renovate-check зелёный).
- Приёмка на тестовом репо `luckyfoxdesign/truv-test-case-landing`: первый `mw scan` перезапустил упавший run красного Renovate-PR #3; второй завёл ровно одну Issue #8; повторный scan через паузу — `no changes`; после закрытия PR #3 scan закрыл Issue #8 как `not_planned`, `mw status` — нули. Приёмка нашла дубль Issue (#9, закрыт вручную) и неверную колонку версий; оба исправлены, добавлены тесты.
- Review-pass: один проход, `NO_BLOCKING_FINDINGS`. Примечание без блокировки: при сбое `set_state` после PATCH тела счётчик попыток lease может вырасти повторно (требует сбоя GitHub API посреди перехода).
- Дифф: один production-файл `app/bin/mw` (бюджет ≤ 6), без новых зависимостей; плюс `app/test/mw.bats` и `app/PROJECT_MAP.md`. Коммит `a20487c`.

[Short summary](../short/03-10-26-app-05-renovate-failures-to-issues.md)
