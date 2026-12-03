---
type: done_long
status: done
project: app
created: 2026-12-03
area:
  - security-scan
related_code:
  - app/scripts/security-report.jq
  - app/scripts/security-sync.sh
  - app/test/security.bats
source:
  kind: observation
related_docs:
  - app/SECURITY-SCAN.md
---

**Commits:**
- app `423221f` — "fix: close base-image Issues reported with a bare digest"


# Image Issues не закрываются: vuelta отдаёт голый digest базового образа

**Status:** done
**Last checked:** 2026-12-03

## Goal

Полный отчёт с разрешённым базовым образом авторизует закрытие его image-Issues, а
прежние Issues того же reference (scope `reference` или `base-image` с другим набором
digest) закрываются или передаются групповому Issue текущего scope.

## Context

- Dry-run скана 2026-12-03 на worker `3a5fd17`: в корневом Docker-отчёте оба образа
  `status: resolved`, но `resolved_digest` — голый `sha256:<64 hex>`. Проверка `resolved`
  в `security-report.jq` ждёт `name@sha256:…`, поэтому `scopes: []`, находки получают
  scope `["reference", R]`, и полный отчёт никогда не закрывает image-Issues. В одном
  подключённом репо 384 открытых image-Issues, ни одного закрытого.
- В тестах фикстуры использовали `alpine@sha256:…`, поэтому расхождение с реальным
  форматом vuelta не ловилось.
- После исправления находки переходят в scope `["base-image", R, [[digest, platform]]]`;
  старые `reference`-Issues остаются сиротами. Плавающий тег (`node:24-bookworm-slim`)
  меняет digest, и прежний `base-image` scope тоже осиротеет.
- Решение владельца 2026-12-03: разрешить закрывать Issue прежнего scope того же
  reference R и той же цели, когда полный отчёт разрешает R (`resolved`). Если для
  текущего scope R есть групповой Issue — «superseded by #N», `not_planned`; если
  находок R нет — `completed`.
- Reference, который больше не сканируется (образ убран из Dockerfile), это правило не
  закрывает — отдельное решение.

## Non-goals

- Не менять package-ключи, Issues экспортированных образов (artifact identity) и сканер.
- Не менять routine, `security-fix`, `guard`, `security-automerge`.
- Не закрывать Issues reference, которого нет среди разрешённых в полном отчёте.

## Invariants

- Закрытие только при полном отчёте; неразрешённый или невалидный digest
  (`alpine:3.22`) не даёт scope и ничего не закрывает.
- Прежний scope сопоставляется точно: тот же префикс цели и тот же R.
- Dry-run — ноль записей; bash 3.2, только REST `gh api`; существующие тесты проходят.

## Change Budget

- Не больше 3 production-файлов: `app/scripts/security-report.jq`,
  `app/scripts/security-sync.sh`, `app/SECURITY-SCAN.md`. Тесты не считаются.
- Без новых зависимостей, скриптов и абстракций.

## Verification

```bash
bash app/scripts/verify.sh
```

Новые bats-тесты в `app/test/security.bats`:
- голый `sha256:` digest даёт `base-image` scope и закрытие при полном чистом отчёте;
- Issues scope `reference` и `base-image` с другим digest того же R закрываются как
  superseded групповым Issue; другой R и неполный отчёт — ни одного закрытия.

## Implementation Steps

1. `resolved` принимает `sha256:<64 hex>` и прежний `name@sha256:<64 hex>`.
2. Отчёт выдаёт для каждого разрешённого R текущий scope, точный прежний
   `reference`-scope и префикс `base-image`-scope с этим R.
3. `security-sync.sh`: при полном отчёте открытый Issue с таким прежним scope
   закрывается — superseded группой текущего scope или `completed`, если её нет.
4. Описать в `app/SECURITY-SCAN.md`.

## Done When

- [x] Голый digest даёт scope и авторизует закрытие (тесты).
- [x] Прежние scope того же R закрываются только при полном отчёте (тесты).
- [x] Команды из `Verification` проходят.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Дифф в пределах `Change Budget`.
- [x] Ревью проходило не больше одного раза.

## Stop Conditions

- Сопоставление прежнего scope требует разбирать тело Issue или угадывать R — остановиться.
- Изменение затрагивает Issues экспортированных образов или package-Issues — остановиться.

## Related

- `03-12-26-app-02-security-group-image-findings` — групповые image-Issues.

## Progress — 2026-12-03

- Изменение контракта по решению владельца: существующий тест `security base-image
  findings close only for the same resolved platform set` закреплял прежнее правило
  «другой digest не закрывает». Он переписан: новый digest того же R закрывает прежний
  scope, только если в отчёте разрешены все платформы прежнего scope (защита от
  закрытия непросканированной платформы сохранена).
- Симуляция `mw security-sync --dry-run` кодом ветки по отчёту dry-run-скана и живым
  Issues: 2 новых групповых Issue, 287 прежних image-Issues — superseded, 97 Issues
  образа, которого больше нет в Dockerfile, не тронуты; записей ноль.

## Verification Evidence

- Голый digest: bats `security bare resolved base digest authorizes closure of its image
  Issue` — полный чистый отчёт закрывает Issue как `completed`.
- Прежние scope: bats `security resolved reference supersedes its earlier scopes only on a
  complete report` (partial → 0 закрытий; полный → `reference` и `base-image` с другим
  digest закрыты «superseded by #42», другой R не тронут), `security earlier scope of a
  clean resolved reference closes as completed`, переписанный `security base-image
  findings close for a new digest only when every earlier platform is rescanned`.
- `bash app/scripts/verify.sh` → exit 0, `1..233`, `OK: all configured gates passed`.
- Живая проверка без записей: `mw security-sync --dry-run` по отчёту dry-run-скана —
  2 POST групп, 287 superseded, Issues неразрешённого reference не тронуты.
- Ревью: один проход, `NO_BLOCKING_FINDINGS`. Дифф: 3 production-файла из 3 и тесты.

[Short summary](../short/03-12-26-app-security-bare-base-digest.md)
