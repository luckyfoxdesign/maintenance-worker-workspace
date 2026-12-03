---
type: done_long
status: done
project: app
created: 2026-12-03
area:
  - routine
  - security-scan
related_code:
  - app/bin/mw
  - app/scripts/security-cache.sh
  - app/.github/workflows/security-scan.yml
source:
  kind: observation
related_docs:
  - app/SECURITY-SCAN.md
  - docs/runbook-prod.md
---

**Commits:**
- app `ac69885` — "Merge pull request #8: trust the operator CA in the pinned routine scanner"
- workspace `9cdfea6` — "docs: split routine vuelta fix environment into task 04b"


# Routine скачивает базу Trivy: принять готовый worker PR с CA сканера

**Status:** done
**Last checked:** 2026-12-03

## Goal

В облачной routine `mw security-fix` и rescan в `mw guard` получают базу Trivy, поэтому
уязвимость в пакете исправляется и доходит до PR, а не падает в `needs-human` по
инфраструктуре. Без этого шаг 3 основной цели для пакетов не работает.

## Context

- Наблюдение 2026-11-30: package-фикс в routine дважды завершился exit 6
  `Trivy database acquisition failed: category=integrity, cache_status=missing`. Issue
  ушла в `needs-human`. Read-only probe показал проблему TLS: CA прокси облака есть,
  но изолированный сканер ему не доверяет.
- Исправление готово: worker PR #8 `fix: trust the operator CA in the pinned routine
  scanner` (ветка `task/server-maintenance-pilot-activation`, head `82bb641`). Он
  принимает vuelta с opt-in CA сканера (проверенный checksum, prerelease-зеркало в
  worker) и пересоздаёт конфиг сканера из policy. Native fixture на head — success.
  Ждёт решения владельца с 2026-11-30.
- С тех пор worker `main` ушёл вперёд (routine queue, automerge risk policy, alerts),
  mergeability PR неизвестна; конфликт вероятен в `app/bin/mw`.
- Задача выделена из `26-11-26-app-server-maintenance-pilot-activation` (SM-06d,
  заморожена), чтобы не ждать её остальных gates.
- Merge в `main` worker — это деплой: pre-deploy checks из `docs/runbook-prod.md`.

## Non-goals

- Не менять TLS verification, pinned images, ограничения контейнеров и egress.
- Не давать проекту право задавать CA.
- Не менять Issues вручную, кроме одного requeue выбранной package Issue после
  успешной диагностики.
- Не деплоить приложения.

## Invariants

- Сканер и его checksum закреплены; CA — только публичный bootstrap CA облака.
- Отсутствие выбранного CA валит setup явно, а не тихо отключает проверку.
- Полный gate worker зелёный на точном SHA, который уходит в `main`.

## Change Budget

- Не больше файлов, чем в PR #8 (5 production), плюс разрешение конфликтов rebase.
- Без новых зависимостей и абстракций сверх PR #8.

## Verification

```bash
bash app/scripts/verify.sh
gh pr checks 8 -R luckyfoxdesign/maintenance-worker-app
```

Плюс в облачной routine read-only диагностика сканера (`test/security-routine-diagnostics.sh`
из PR #8) — база скачивается.

## Done When

- [x] PR #8 перебазирован на текущий `main`, gate и native fixture зелёные на новом head.
- [x] Исходящий дифф проверен на секреты и отладочные остатки; PR слит.
- [x] Облачная диагностика: база Trivy скачивается.
- [x] Остаток «одна package Issue после requeue доходит до fix-PR или до `needs-human`
  по причине, не связанной с инфраструктурой» вынесен в
  `03-12-26-app-04b-routine-vuelta-fix-environment` (решение владельца 2026-12-03:
  разделить и закрыть).
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.

## Progress — 2026-12-03

- Владелец одобрил задачу («задача 04 да»).
- Вместо rebase в ветку PR влит `origin/main` (`106272b`), без конфликтов: force push не
  нужен. Новый head `08c09e8`, отправлен обычным push.
- Полный gate worker на новом head — exit 0: 224 Bats, lint, 12 policy-тестов.
- Исходящий дифф к `origin/main`: 12 файлов, +177/−34; секретов и отладочных остатков нет.
- SHA-256 бинарника в prerelease `scanner-vuelta-99e2c7b` совпадает с закреплённым
  `21ba96c4…59e8`.
- Исходный PR в vuelta ещё открыт: worker закрепляет бинарник из проверенного коммита
  этого PR, зеркало лежит в релизе worker. Merge source PR — решение владельца в vuelta.
- Native CI на head `08c09e8`: fixture — success. PR #8 слит merge-коммитом
  `ac69885` с `--match-head-commit 08c09e8`. Временный worktree удалён.
- На `main` запущен dry-run `Security scan` с новым сканером (без записей в Issues и
  без запуска routines).

- Dry-run `Security scan` на `ac69885` — success: сканер установлен по новому checksum,
  скан обоих проектов прошёл, routines не запускались, записей нет.

- 2026-12-03, облачная диагностика владельцем после adoption: `scan_exit: 6`,
  `database_categories: [trivy_database_invalid]`, `bootstrap_ca_file_present: true`,
  все signals false, включая `tls_certificate`. TLS-проблема устранена. В vuelta
  `trivy_database_invalid` — ветка `default` в `classifyDatabaseFailure`
  (`internal/vulnscan/database.go`): ошибка не распознана. Возможные шаги: lock кеша,
  Docker volume (ensure/reset/cleanup) или скачивание с неизвестным текстом (например,
  HTTP 407 не входит в шаблон статусов). Запрошен второй read-only probe с
  фиксированными полями (`retry_history`, `cache_status`, `stage`) без `stderr_tail`.

- Второй probe (первый запуск без bootstrap был недействителен: daemon не поднят,
  код выхода сканера маскировался конвейером). Повтор с bootstrap: worker `ac69885`,
  bootstrap/target/setup — 0, `scan_exit=6`, `cache_status: missing`,
  `retry_history: [attempt 1: invalid_database]`. Docker и установка сканера
  работают; падает первая же загрузка `trivy image --download-db-only` с текстом,
  который vuelta не классифицирует, поэтому повторов нет.
- Запрошен третий probe: булевы признаки и HTTP-коды из `stderr_tail` без вывода
  текста. Ветки решения: сетевая политика облака (403/407, блокировка хоста), прокси
  не передан в контейнер сканера (proxyconnect/unreachable/dns), плюс отдельный фикс
  классификации в vuelta. Запасной вариант, требующий решения владельца: routine
  обновляет пакет по `fixed_versions` из Issue без базы, rescan выполняет worker в
  GitHub Actions.

- Третий probe (после исправления пропущенного `mw security-setup`): владелец посмотрел
  зачищенный stderr. Манифест `ghcr.io/aquasecurity/trivy-db:2` получен, загрузка слоя
  по редиректу на `pkg-containers.githubusercontent.com` вернула `Bad Gateway`.
  Документация облачных окружений (`code.claude.com/docs/en/cloud-environments`,
  «Default allowed domains»): `ghcr.io` в списке есть, `pkg-containers.githubusercontent.com`
  нет. Причина — сетевой allowlist окружения routine, не сканер и не CA.
- Решение: в окружении routine оставить **Limited** с **Allow package managers** и добавить
  в **Allowed domains** `pkg-containers.githubusercontent.com` (действие владельца в UI).
  Отдельный мелкий дефект vuelta: «Bad Gateway» без числового кода классифицируется как
  `invalid_database` и не повторяется — в backlog vuelta, не блокирует.

- Владелец добавил `pkg-containers.githubusercontent.com` в Allowed domains окружения.
  Повторный probe: `scan_exit=5` — база Trivy скачана, скан завершён с находками.
  Done When «облачная диагностика: база скачивается» — выполнен.
- Package Issue (high, `fixed_versions` есть, `mw:attempts 0`) возвращена из `needs-human`
  в `llm-fix`; открытых PR с её веткой нет. Ждёт прогона routine только по этой Issue.

- Прогон routine только по package Issue: preflight, bootstrap, scan, claim и heartbeat
  start/finish успешны; `mw security-fix` → exit 6, reason `package_environment_unavailable`,
  Issue штатно ушла в `needs-human` через `publish --failed`.
- Диагностика `vuelta fix --verbose` (вывод зачищен, посмотрен владельцем): сборка образа
  инструментов vuelta `scanner-images/node-ncu.Dockerfile` (`FROM node:22-bookworm-slim`,
  затем `npm install -g npm@10.9.2 npm-check-updates`) упала на `429 Too Many Requests`
  от Docker Hub. Общие IP облачного шлюза упираются в анонимный лимит. Следующим упал бы
  `npm install` внутри сборки без CA прокси.
- Решение без кода: добавить `node:22-bookworm-slim` в `MW_BASE_IMAGES` окружения routine
  (переменная окружения и Setup script). `routine/setup.sh` собирает локальную CA-копию
  под тем же тегом, сборка vuelta берёт её без Docker Hub, а npm доверяет прокси.
  Сгенерирован Setup wrapper по процедуре `ROUTINE.md` для `node:24-bookworm-slim
  node:22-bookworm-slim` на worker `ac69885`.

- Владелец добавил `node:22-bookworm-slim` в `MW_BASE_IMAGES` и загрузил новый Setup
  script. Повторный прогон routine по той же Issue: снова `package_environment_unavailable`,
  `needs-human`. Точная причина после этого изменения не снята (нужен `--verbose`).
  В health Issue осталась лишняя запись `start` без `finish`: агент сессии дважды
  выполнил preflight.
- Решение 2026-12-03: дальнейшую отладку `vuelta fix` в облаке приостановить. Тот же
  пакет обновляет Renovate (групповой PR с vite 7.3.8), его блокировал EALLOWREMOTE —
  исправлено багом `03-12-26-app-renovate-npm-allow-remote`. Part «база Trivy в облаке»
  этой задачи выполнена; part «fix-PR через routine» — открыт.

### Осталось

- Облачная диагностика базы Trivy в routine и одна package Issue после requeue. Routine
  на шаге 0 сама берёт worker `origin/main`, а `routine/setup.sh` в PR #8 не менялся,
  поэтому Setup script перезаливать не нужно: достаточно одного **Run now** у routine
  проекта с package Issue в `needs-human` по инфраструктуре (запускает владелец).

## Closure — 2026-12-03

- Решение владельца: разделить и закрыть. Часть «база Trivy в облачной routine»
  выполнена; часть «fix-PR через routine» (`package_environment_unavailable` в
  `vuelta fix`) перенесена в `03-12-26-app-04b-routine-vuelta-fix-environment`.
- Пункт 1: вместо rebase в ветку PR влит `origin/main` без конфликтов (head `08c09e8`),
  gate exit 0 и native fixture success на этом head; слит `ac69885` с
  `--match-head-commit 08c09e8`.
- Gate при закрытии на worker `main` `3127964`: `bash app/scripts/verify.sh` → exit 0.
- Ревью: один проход по изменениям `ac69885`, `NO_BLOCKING_FINDINGS` (checksum сканера
  закреплён; явный отсутствующий `MW_PROXY_CA` валит setup; без CA конфиг не ослабляет TLS).

## Verification Evidence

- PR #8: head `08c09e8` (влит `origin/main` вместо rebase), gate exit 0 (224 Bats),
  native fixture success; слит `ac69885` с `--match-head-commit 08c09e8`.
- Исходящий дифф: 12 файлов, +177/−34, без секретов и отладочных остатков;
  checksum зеркала сканера совпадает с закреплённым.
- Облачная диагностика после Allowed domains `pkg-containers.githubusercontent.com`:
  `scan_exit=5`, база Trivy скачана.
- Остаток про fix-PR вынесен в `03-12-26-app-04b-routine-vuelta-fix-environment`
  (workspace `9cdfea6`).
- При закрытии: `bash app/scripts/verify.sh` → `OK: all configured gates passed` на
  `3127964`; `gh pr checks 8` → `fixture pass`.
- Ревью: один проход, `NO_BLOCKING_FINDINGS`.

[Short summary](../short/03-12-26-app-04-routine-scanner-ca-adoption.md)
