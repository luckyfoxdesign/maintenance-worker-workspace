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
- app `e55d17b` — "fix: close Issues of base images removed from the target"


# Закрывать image-Issues базового образа, которого больше нет в Dockerfile цели

**Status:** done
**Last checked:** 2026-12-03

## Goal

Полный Docker-отчёт цели закрывает как `completed` открытые base-image Issues этой
цели, чей reference больше не встречается среди image-сканов отчёта.

## Context

- После `03-12-26-app-security-bare-base-digest` в одном подключённом репо остаются
  97 открытых Issues образа, убранного из Dockerfile: ни один отчёт не разрешает этот
  reference, поэтому правило «тот же scope / тот же reference» их не закрывает.
- Решение владельца 2026-12-03: закрывать такие Issues автоматически.
- Допущение: Docker-отчёт с входом `docker-manifest` перечисляет в `image_scans` каждый
  reference из Dockerfile/Compose цели (в любом статусе). Для fail-closed правило
  требует непустой `image_scans`.
- Формы scope (URI-кодированный JSON с префиксом цели): `["reference","R"]` и
  `["base-image","R",[[digest,platform],…]]`. Docker reference не содержит запятых и
  кавычек, поэтому форму можно проверить по закодированной строке без разбора тела.

## Non-goals

- Не трогать package-Issues, Issues экспортированных образов и Issues других целей.
- Не менять сканер, routine, `security-fix`, `guard`, `security-automerge`.

## Invariants

- Только полный отчёт цели с `docker-manifest` и непустым `image_scans`; неполный — ноль
  закрытий.
- Scope текущих image-находок отчёта не закрывается этим правилом.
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
- Issues `reference` и `base-image` scope исчезнувшего R закрываются `completed` с
  комментарием; partial и отчёт без `docker-manifest` — ни одного закрытия;
- scope текущей находки и scope вида artifact identity не закрываются.

## Implementation Steps

1. Отчёт для полной Docker-цели выдаёт префиксы base-scope цели и список
   присутствующих reference (точный `reference`-scope и префикс `base-image`).
2. `security-sync.sh`: Issue с base-scope цели, не совпадающим ни с одним
   присутствующим reference и не являющимся scope текущей находки, закрывается
   `completed` с комментарием.
3. Описать в `app/SECURITY-SCAN.md`; симуляция dry-run по реальному отчёту.

## Done When

- [x] Issues исчезнувшего reference закрываются только полным Docker-отчётом (тесты).
- [x] Чужие scope не закрываются (тесты).
- [x] Команды из `Verification` проходят.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Дифф в пределах `Change Budget`.
- [x] Ревью проходило не больше одного раза.

## Stop Conditions

- Отчёт vuelta не перечисляет все reference цели (симуляция закрывает Issues
  присутствующего образа) — остановиться.
- Нужно разбирать тело Issue — остановиться.

## Related

- `03-12-26-app-security-bare-base-digest`.

## Progress — 2026-12-03

- Симуляция `mw security-sync --dry-run` кодом ветки по отчёту dry-run-скана и живым
  Issues: 2 группы; 287 superseded, 97 Issues убранного образа — `completed`; 61
  package-Issue другой цели не тронута; ни одного закрытия присутствующего образа по
  новому правилу. Записей ноль.

## Verification Evidence

- bats `security complete Docker report closes Issues of a base reference no longer in the
  target`: partial → 0 закрытий; полный → `reference` и `base-image` scope исчезнувшего R
  закрыты `completed` с комментарием; scope вида export identity и `packages:web` не тронуты.
- bats `security unreferenced base closure needs a Docker manifest and spares current
  finding scopes`: без `docker-manifest` и для scope текущей находки — 0 закрытий.
- `bash app/scripts/verify.sh` → exit 0, `1..235`, `OK: all configured gates passed`.
- Dry-run sync по реальному отчёту: 287 superseded + 97 убранного образа, 61 package-Issue
  другой цели не тронута, записей ноль.
- Ревью: один проход, `NO_BLOCKING_FINDINGS`; остаточное допущение — vuelta перечисляет
  все reference цели (см. Context). Дифф: 3 production-файла из 3 и тесты.

[Short summary](../short/03-12-26-app-security-unreferenced-base-image.md)
