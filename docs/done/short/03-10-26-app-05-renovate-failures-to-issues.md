---
type: done_short
status: done
project: app
created: 2026-11-27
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

# SM-06a — Красные Renovate-PR → Issues, жизненный цикл и `mw status`

**Commits:**
- app `a20487c` — "feat: track red Renovate PRs as issues with mw scan and mw status"

## What Changed

- `mw scan [<project>] [--dry-run]`: обход открытых PR с веток `renovate/`, один перезапуск упавших `pull_request`-прогонов, одна Issue на ключ (репо и ветка), правило «default branch красная», обновление тела, закрытие неактуальных, возврат зависших lease со счётчиком попыток, `needs-human` для красного или закрытого без merge fix-PR, закрытие дублей.
- `mw status`: таблица по проектам: Issues по состояниям, красные Renovate-PR, открытые fix-PR.
- Формат тела Issue: ключ `<!-- mw:key ... -->` и счётчик `<!-- mw:attempts N -->`; default branch не перезапускается; в Issue попадает хвост лога job (≤ 200 строк, ≤ 20 КБ).
- 19 bats-тестов с заглушкой `gh`.

## Verification Evidence

- Команды из `Verification`: `bash app/scripts/verify.sh` → `OK: all configured gates passed` (shellcheck чистый, bats 53 из 53, renovate-check зелёный).
- Приёмка на тестовом репо `luckyfoxdesign/truv-test-case-landing`: первый `mw scan` перезапустил упавший run красного Renovate-PR #3; второй завёл ровно одну Issue #8; повторный scan через паузу — `no changes`; после закрытия PR #3 scan закрыл Issue #8 как `not_planned`, `mw status` — нули. Приёмка нашла дубль Issue (#9, закрыт вручную) и неверную колонку версий; оба исправлены, добавлены тесты.
- Review-pass: один проход, `NO_BLOCKING_FINDINGS`. Примечание без блокировки: при сбое `set_state` после PATCH тела счётчик попыток lease может вырасти повторно (требует сбоя GitHub API посреди перехода).
- Дифф: один production-файл `app/bin/mw` (бюджет ≤ 6), без новых зависимостей; плюс `app/test/mw.bats` и `app/PROJECT_MAP.md`. Коммит `a20487c`.

---
[Full plan](../long/03-10-26-app-05-renovate-failures-to-issues.md)
