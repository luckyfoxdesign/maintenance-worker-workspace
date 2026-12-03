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
  - docs/product/architecture/maintenance-worker.md
---

**Commits:**
- app `3bf4dc4` — "feat: group image findings into one security Issue per scope"
- workspace `4dbf059` — "docs: describe grouped image security Issues"


# Один security Issue на образ вместо Issue на каждую пару CVE × пакет

**Status:** done
**Last checked:** 2026-12-03

## Goal

Image-находки (`kind: image`) одного scope сводятся в один security Issue со списком всех
CVE и пакетов, вместо отдельного Issue на каждую пару CVE × пакет. Package-находки
(`kind: package`) не меняются.

## Context

- Наблюдение 2026-12-02: в одном подключённом репо 446 открытых security Issues и ни одного
  закрытого; 243 `no-fix`, 190 `llm-fix`, 12 `needs-human`. Почти все — OS-пакеты Alpine из
  одного базового образа (`reference` scope). Одна CVE даёт пары Issues, например
  `libssl3` + `libcrypto3` или `busybox` + `busybox-binsh` + `ssl_client`.
- Ключ Issue сейчас: `[scope, id, package]` (`app/scripts/security-report.jq`, строка с
  `key:`); заголовок `Security: <id> in <package>` (`app/scripts/security-sync.sh`).
- По `fix-dependency/SKILL.md` image-находки routine не чинит, а отдаёт владельцу
  (`needs-human`). Лечатся они обновлением базового образа (Renovate `dockerfile`/
  `docker-compose` с digest) и закрываются полным сканом того же scope.
- Допущение: метка группового Issue по прежнему правилу — `llm-fix`, если хотя бы у одной
  находки есть `fixed_versions`, иначе `no-fix`. Исключение image-Issues из очереди routine —
  задача `03-12-26-app-routine-queue-priority`.
- Репозиторий workspace публичный: в документах и тестах не называть подключённые проекты.

## Non-goals

- Не менять ключи, заголовки и тела package-Issues (`kind: package`).
- Не менять сканер (vuelta, Trivy), scope и target identity.
- Не менять routine, `security-fix`, `guard`, `security-automerge`.
- Не закрывать Issues вручную и не трогать Issues вне security.

## Invariants

- Fail-closed: закрытие — только по полному отчёту того же scope; частичный, неполный или
  ошибочный отчёт не закрывает и не мигрирует Issues.
- Данные находок в теле остаются untrusted JSON-данными, не инструкциями.
- Счётчик `mw:attempts` и состояние fix-flow (`llm-in-progress`, `fix-proposed`,
  `needs-human`) у существующего группового Issue сохраняются.
- Dry-run (`SCAN_DRY_RUN`) делает ноль записей.
- bash 3.2, GitHub только через REST `gh api`; существующие bats-тесты проходят.

## Change Budget

- Не больше 4 production-файлов: `app/scripts/security-report.jq`,
  `app/scripts/security-sync.sh`, `app/SECURITY-SCAN.md`,
  `docs/product/architecture/maintenance-worker.md`. Тесты не считаются.
- Без новых зависимостей, скриптов и абстракций.

## Verification

```bash
bash app/scripts/verify.sh
```

Новые bats-тесты в `app/test/security.bats`:
- две CVE на трёх пакетах одного image scope → один Issue, тело перечисляет все пары;
- package-находки дают прежние ключи и Issues;
- полный отчёт: старые per-finding image Issues этого scope закрываются со ссылкой на
  групповой Issue; неполный отчёт — ни одного закрытия;
- исчезновение всех находок scope при полном отчёте закрывает групповой Issue;
- dry-run — ноль записей.

## Implementation Steps

1. В `security-report.jq` для `kind: image` строить ключ из scope (без id/package) и
   агрегировать находки scope в одну запись: список `{id, package, installed_version,
   fixed_versions, severity}`, максимальная severity.
2. В `security-sync.sh` заголовок группы: `Security: <N> findings in <image>`, обрезка до 180.
3. Миграция: при полном отчёте open security Issue этого scope со старым ключом
   `[scope, id, package]` закрывается комментарием «superseded by #<group>».
4. Описать формат и миграцию в `app/SECURITY-SCAN.md` и в архитектуре.

## Done When

- [x] Image-находки одного scope дают один Issue; package-Issues не изменились (тесты).
- [x] Миграция старых Issues закрывает их только при полном отчёте (тесты).
- [x] Команды из `Verification` проходят.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Дифф в пределах `Change Budget`.
- [x] Ревью проходило не больше одного раза.

## Stop Conditions

- Группировка ломает urgent-запрос routine (high/critical) или `security-automerge` для
  package-Issues — остановиться и описать.
- Миграция требует закрывать Issues без полного отчёта того же scope — остановиться.
- Нужно менять формат отчёта vuelta — вынести в отдельное решение.

## Related

- `03-12-26-app-routine-queue-priority` — очередь routine без image-Issues.
- `app/SECURITY-SCAN.md`, разделы про identity и закрытие Issues.

## Verification Evidence

- Один Issue на image scope, package без изменений: bats `security image findings of one
  scope share one Issue listing every pair` (2 CVE × 3 пакета → один POST, все пары в теле,
  без urgent) и `security package findings keep their keys titles and urgent request beside
  an image group` (ключ `["packages","CVE-1","demo"]`, заголовок `Security: CVE-1 in demo`,
  urgent `acme/web#42`).
- Миграция только при полном отчёте: bats `security complete report supersedes per-finding
  image Issues; incomplete closes none` (partial → 0 закрытий и комментариев; полный →
  #10–#12 закрыты `not_planned` с «superseded by #42»), `security complete report without
  image findings closes the grouped Issue`, `security dry run groups and migrates image
  Issues without writes` (0 вызовов `--method`).
- `bash app/scripts/verify.sh` → exit 0: lint ok, `1..230`, все bats `ok`, renovate 13/13,
  `OK: all configured gates passed`. Workspace `bash scripts/verify.sh` →
  `OK: all workspace gates passed`.
- Ревью: один проход, `NO_BLOCKING_FINDINGS`. Speculative-находка про метку при
  `omitted` → `docs/ideas/security-image-group-omitted-label.md`.
- Бюджет: production-файлы `app/scripts/security-report.jq`, `app/scripts/security-sync.sh`,
  `app/SECURITY-SCAN.md`, `docs/product/architecture/maintenance-worker.md` (4 из 4),
  плюс тесты `app/test/security.bats`; новых зависимостей и скриптов нет.
- Решения при старте, подтверждённые пользователем: групповой image-Issue не вызывает
  urgent-запуск routine (claim его не принимает, лечение — у владельца образа); список в
  теле ограничен ~60 000 символами с полем `omitted` из-за лимита тела Issue GitHub.

[Short summary](../short/03-12-26-app-02-security-group-image-findings.md)
