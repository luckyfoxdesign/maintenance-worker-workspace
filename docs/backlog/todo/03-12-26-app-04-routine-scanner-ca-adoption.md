---
type: task
status: todo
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

# Routine скачивает базу Trivy: принять готовый worker PR с CA сканера

**Status:** todo, not started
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

- [ ] PR #8 перебазирован на текущий `main`, gate и native fixture зелёные на новом head.
- [ ] Исходящий дифф проверен на секреты и отладочные остатки; PR слит.
- [ ] Облачная диагностика: база Trivy скачивается.
- [ ] Одна package Issue после requeue доходит до fix-PR или до `needs-human` по причине,
  не связанной с инфраструктурой.
- [ ] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
