---
type: done_short
status: done
project: app
created: 2026-10-03
area:
  - registry
  - cli
related_code:
  - app/bin/mw
  - app/registry.json
  - app/scripts/verify.sh
related_docs:
  - docs/product/architecture/maintenance-worker.md
---

# Репо worker'а, registry и `mw add/list/remove`

**Commits:**
- app `b4f098d` — "feat: add mw CLI with project registry and add/list/remove"

## What Changed

- Приватный репо `luckyfoxdesign/maintenance-worker-app` в `app/` из `_templates/sub-repo/`. Заполнены `AGENTS.md` (bash 3.2, только REST, схема registry), `CLAUDE.md`, `PROJECT_MAP.md`.
- `bin/mw`:
  - `add` проверяет готовность всех репо, затем создаёт недостающие лейблы и делает запись в registry; есть `--context-repo` и `--from-workspace`;
  - также `remove`, `list`, `help`;
  - печатает ручные шаги: routine и секрет `ROUTINE_TOKEN_<PROJECT>`.
- `registry.json` (`schema_version: 1`, пустой). Перед каждой командой он проверяется; запись атомарная, через проверенный временный файл.
- Gate `scripts/verify.sh`: `lint` — shellcheck, `test` — bats на bash 3.2 (`test/Dockerfile`). Образы закреплены по digest, контейнеры без сети и не от root.
- 22 bats-теста с заглушкой `test/stubs/gh`.

## Verification Evidence

- `bash app/scripts/verify.sh` — exit 0, 22 из 22 тестов на bash 3.2.57; `app/bin/mw --help` на хосте — exit 0.
- Живой прогон на чтение по двум репо: оба не готовы, registry не изменился. Путь записи на хосте (jq 1.7.1) с заглушкой `gh` проходит.
- Все 11 намеренных поломок `bin/mw` ловятся тестами. Production-файлов 7 из 8. Один проход ревью — `NO_BLOCKING_FINDINGS`.

---
[Full plan](../long/03-10-26-app-02-worker-repo-and-registry.md)
