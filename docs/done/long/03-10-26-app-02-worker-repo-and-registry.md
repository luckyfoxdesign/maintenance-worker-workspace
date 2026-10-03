---
type: done_long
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

**Commits:**
- app `b4f098d` — "feat: add mw CLI with project registry and add/list/remove"

# Репо worker'а, registry и `mw add/list/remove`

**Status:** done
**Last checked:** 2026-10-03

## Goal

Есть приватный репо worker'а в `app/` с работающим gate `scripts/verify.sh`, registry проектов и CLI `mw`. `mw add` подключает проект: проверяет готовность, создаёт лейблы, записывает в registry. `mw remove` отключает проект, `mw list` показывает подключённые.

## Context

- Архитектура — `docs/product/architecture/maintenance-worker.md`, разделы «Подключение проекта» и «Жизненный цикл Issue».
- Подключаются только явно добавленные проекты. Проект — имя, день недели, один или несколько GitHub-репо и необязательный workspace-репо для контекста агента.
- Registry — `registry.json` в приватном репо: `schema_version` и `projects[]` с полями `name`, `day` (`mon`…`sun`), `repos[]` (`owner/repo`), `context_repo` (необязательно).
- Стек — bash, git, gh, jq: jq есть в macOS 15 (`/usr/bin/jq`), на GitHub-hosted runner и в cloud VM Claude. Те же скрипты потом выполняются в облаке, где GraphQL через прокси урезан, поэтому все вызовы GitHub — только REST через `gh api`.
- Проверки кода (shellcheck, bats) — только в Docker, по правилам workspace.
- Готовность репо, которую проверяет `mw add`: есть `scripts/verify.sh`; workflow в `.github/workflows/` вызывает его; есть `package-lock.json` или `uv.lock`; известна default branch. Если репо не готов, `mw add` печатает, чего не хватает, и ничего не меняет.
- Лейблы: `dependency-update`, `security`, `llm-fix`, `llm-in-progress`, `fix-proposed`, `needs-human`, `no-fix`, `auto-generated`.
- GitHub-имя репо — `luckyfoxdesign/maintenance-worker-app`, private. Если при создании выбрано другое имя, обновить ссылки в docs.
- `--from-workspace <path>` собирает `owner/repo` из git remotes подпапок локального workspace — удобно для проектов из нескольких репо.

## Non-goals

- Renovate и onboarding-PR — задача `03-10-26-app-03-self-hosted-renovate`.
- `mw scan` и `mw status` — задача `03-10-26-app-05-renovate-failures-to-issues`.
- Создание routines: API для этого нет, `mw add` печатает ручной шаг.

## Invariants

- `mw` пишет в подключаемые репо только лейблы.
- Токены не печатаются и не хранятся в репо.
- Все вызовы GitHub — REST через `gh api`.
- При невалидном `registry.json` `mw` завершается с ошибкой и ничего не меняет.

## Change Budget

- Не больше 8 production-файлов в `app/`, не считая тестов и документации.
- На хосте — только bash, git, gh, jq; shellcheck и bats — Docker-образы с закреплённым digest.
- Без CLI-фреймворков.

## Verification

```bash
bash app/scripts/verify.sh
app/bin/mw --help
```

## Implementation Steps

1. Создать приватный репо и `app/` из `_templates/sub-repo/`; заполнить `AGENTS.md`, `CLAUDE.md`, `PROJECT_MAP.md`.
2. `scripts/verify.sh`: shellcheck и bats через `docker compose run --rm`.
3. `registry.json` и его проверка при каждом запуске `mw`.
4. `mw add <owner/repo>... --name <name> --day <day> [--context-repo <owner/repo>] [--from-workspace <path>]`: проверки готовности, лейблы, запись в registry; `mw remove <name>`, `mw list`.
5. bats-тесты с заглушкой `gh`: готовый репо, неготовый репо, повторный `add`, невалидный registry.

## Done When

- [x] Команды из `Verification` проходят.
- [x] `mw add` на готовом тестовом репо создаёт лейблы и запись в registry; на неготовом печатает недостающее и ничего не меняет.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Дифф в пределах `Change Budget`.
- [x] Ревью проходило не больше одного раза.

## Related

- Architecture: `docs/product/architecture/maintenance-worker.md`
- Предыдущая задача: `03-10-26-workspace-01-project-setup.md`; следующая: `03-10-26-app-03-self-hosted-renovate.md`

## Verification Evidence

- `Verification`: `bash app/scripts/verify.sh` — exit 0: `lint` (shellcheck v0.11.0 по `bin/`, `scripts/`, `test/`) без замечаний, `test` — bats 1.14.0 на bash 3.2.57, 22 из 22 `ok`, `OK: all configured gates passed`. `app/bin/mw --help` на хосте (`/bin/bash` 3.2.57) — exit 0.
- `mw add`, тесты `app/test/mw.bats` с заглушкой `test/stubs/gh`:
  - готовый репо: 8 POST `repos/<repo>/labels` и запись в registry (тест 6); создаются только недостающие лейблы, сравнение без учёта регистра (7);
  - неготовый репо: три недостающих пункта, 0 вызовов на запись, registry побайтно прежний (8);
  - из двух репо один не готов: не меняется ничего (9); нечитаемый и пустой репо (10);
  - повторный `add` и репо, который уже есть в другом проекте: ошибка без единого вызова `gh` (12, 13);
  - невалидный registry: `list`, `remove` и `add` завершаются с кодом 1 и ничего не меняют (19–22).
- Живой прогон на чтение: `MW_REGISTRY=<копия> app/bin/mw add luckyfoxdesign/maintenance-worker-workspace --from-workspace . --name smoke --day mon`. Оба репо, второй найден через `--from-workspace`, признаны неготовыми с верными причинами; exit 1, registry не изменился. Путь записи на хосте (bash 3.2.57, jq 1.7.1) с заглушкой `gh`: `add` (8 POST), затем `list` и `remove`; после этого registry побайтно совпал с исходным.
- Тесты ловят поломки: проверено на 11 намеренно испорченных версиях `bin/mw`, каждую ловит хотя бы один тест. Поломки: убрана проверка registry; игнорируется готовность; убран каждый из трёх пунктов готовности по отдельности; лейблы сравниваются с учётом регистра; убрана проверка конфликтов; не пишется registry; печатается URL remote; синтаксис bash 4; `help` читает registry. Первая версия тестов этого не ловила: в bash 3.2 упавший `[[ ]]` не валит bats-тест, поэтому проверки вывода переведены на `output_has`/`output_lacks`.
- Инварианты:
  - единственный вызов на запись — `gh api --method POST repos/$repo/labels`;
  - все обращения к GitHub идут через `gh api`, GraphQL нет;
  - `mw` не читает токены и не печатает URL remote (тест 15: токен в URL не попадает в вывод);
  - registry проверяется до любого вызова `gh`.
- Change Budget: `b4f098d` — 17 новых файлов. Production-файлов 7 из 8: `bin/mw`, `registry.json`, `compose.yml`, `scripts/verify.sh`, `scripts/update-project-map.sh`, `.claude/settings.json`, `.gitignore`. Остальное — документация (`AGENTS.md`, `CLAUDE.md`, `PROJECT_MAP.md`, `.claude/commands/*`) и тесты (`test/`). Образы `koalaman/shellcheck-alpine:v0.11.0`, `bats/bats:1.14.0`, `bash:3.2.57` закреплены по digest; CLI-фреймворков нет.
- Ревью: один проход по контракту, решение не вмешиваться — `NO_BLOCKING_FINDINGS`; второго прохода не было.
- Решения, согласованные на старте:
  - `help` не читает registry; повторный `add` — ошибка;
  - готовность — `scripts/verify.sh` в дереве default branch, workflow, в тексте которого есть `scripts/verify.sh`, и lockfile где угодно в дереве;
  - «тестовый репо» в Done When — bats с заглушкой `gh` плюс живой прогон на чтение;
  - тесты идут на bash 3.2; jq и git в тестовом образе ставятся из apk без закрепления версии.
- GitHub: создан приватный `luckyfoxdesign/maintenance-worker-app`, в `main` запушен только пустой `f1c3f9e`. Слияние `267191d` (`task/02-worker-repo-and-registry` → `main`) сделано локально; push в `main` — это деплой по `docs/runbook-prod.md`.

[Short summary](../short/03-10-26-app-02-worker-repo-and-registry.md)
