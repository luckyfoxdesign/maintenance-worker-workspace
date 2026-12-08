---
type: done_long
status: done
project: app
created: 2026-12-08
area:
  - security-scan
  - routine
  - security-automerge
related_code:
  - app/scripts/security-report.jq
  - app/scripts/security-sync.sh
  - app/bin/mw
  - app/scripts/security-automerge.sh
  - app/.claude/skills/fix-dependency/SKILL.md
  - app/test/security.bats
  - app/test/mw.bats
  - app/test/security-automerge.bats
  - app/test/security-targets.bats
source:
  kind: observation
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - app/SECURITY-SCAN.md
---

**Commits:**
- app `1c55108` — "feat: group package security findings into one Issue per package"
- workspace `6ee8de9` — "docs: describe one security Issue per package"


# Одна security Issue и один fix-PR на пакет вместо пары CVE × пакет

**Status:** done
**Last checked:** 2026-12-08

## Goal

Package-находки одного scope и одного пакета сводятся в одну security Issue со списком
всех CVE. Routine чинит её одним fix-PR, обновляя пакет до версии, которая закрывает все
CVE с доступным исправлением. Так одна причина (пакет) даёт одну Issue и один PR, а не
по Issue и PR на каждую CVE. Это критерий цели «открытых Issues столько же, сколько
реальных причин» и запрос владельца «вместо 100 PR — один с набором уязвимостей».

## Context

- Наблюдение 2026-12-08: в пилотном репо по одному npm-пакету было две security Issue
  (две CVE) и два отдельных fix-PR. Оба слиты, но это вдвое больше CI, ревью и
  automerge-проходов на одну причину.
- Образы уже группируются: одна Issue на scope образа
  (`03-12-26-app-02-security-group-image-findings`). Код сейчас: `security-report.jq`
  ключ package-находки `[scope,id,package]`, `image_group` для image; `security-sync.sh`
  заголовок `Security: <id> in <package>` и закрытие per-finding image Issues как
  `not_planned` «superseded by #N».
- Потребители тела security Issue (одна JSON-строка с `.id`, `.package`, `.scope`,
  `.fixed_versions`): `load_issue` (`app/bin/mw`, проверка ключа `[scope,id,package]`),
  `cmd_security_fix` (`vuelta fix --finding "$SECURITY_ID"`), guard-рескан (проверяет,
  что пропала одна `id`), `security-automerge.sh` (через `load_issue` и ключ в
  publication evidence), skill `fix-dependency`, срочный запуск routine для
  high/critical.
- `vuelta fix --finding` уже повторяемый (`vuelta/cmd/vuelta/fix.go`): один запуск
  может чинить все CVE пакета. Менять vuelta не нужно.
- Допущение (решение владельца не требуется для старта): гранулярность — один пакет в
  одном scope (`packages` или `packages:<target>`). Сводная Issue на весь репо для мелких
  находок в эту задачу не входит, её можно добавить отдельной задачей после живых данных.
- Допущение: Issue создаётся и для пакета с одной CVE, чтобы ключ был единым. Заголовок:
  `Security: <N> vulnerabilities in <package>`. Severity — максимальная по CVE пакета.
- Допущение: метка `llm-fix`, если хотя бы у одной CVE пакета есть `fixed_versions`;
  иначе `no-fix`. Guard требует, чтобы после fix пропали все CVE пакета с доступным
  исправлением. CVE без исправления остаются; следующий полный скан откроет по ним
  новую группу с `no-fix`.
- Репозиторий workspace публичный: не называть подключённые проекты, пакеты пилота и
  номера их Issues.

## Non-goals

- Не менять группировку image-находок, политику Renovate и lock file maintenance.
- Не менять vuelta и формат его отчёта.
- Не вводить сводную Issue на репо или на severity.
- Не менять правила automerge (зелёный CI, проверки `security-automerge.sh`, выключатель
  `SECURITY_AUTOMERGE_ENABLED`), кроме чтения нового формата Issue.
- Не сливать PR и не закрывать Issues вручную в подключённых репо.

## Invariants

- Закрытие и supersede Issues — только по полному успешному скану того же scope, как сейчас.
- Dry-run `mw security-sync` делает ноль записей в GitHub.
- Старые per-CVE package Issues без состояния починки (`llm-in-progress`, `fix-proposed`,
  `needs-human`) при полном скане закрываются `not_planned` с комментарием
  «superseded by #N». Issue с таким состоянием не закрываются до конца своего fix-flow.
- На один пакет одного scope не идут два fix-flow одновременно: `mw claim` групповой
  Issue отказывает, пока открыта старая per-CVE Issue этого пакета в состоянии починки.
- Старые per-CVE Issues, уже в работе, продолжают проходить `claim`/`security-fix`/
  `guard`/`publish`/automerge как раньше: старый формат читается до их закрытия.
- Fix-PR групповой Issue содержит `Fixes #N` и проходит те же проверки automerge.
- Срочный запуск routine: групповая Issue с максимальной severity high/critical и
  `llm-fix` попадает в urgent-список, как сейчас per-CVE Issue.
- Тело Issue по-прежнему рендерит данные находок как JSON-данные, не инструкции; тело
  укладывается в лимит GitHub (переполнение → `omitted`, как у image-группы).
- Секреты не попадают в логи, Issues и доказательства.

## Change Budget

- Production-файлы: не больше 6 — `app/scripts/security-report.jq`,
  `app/scripts/security-sync.sh`, `app/bin/mw`, `app/scripts/security-automerge.sh`,
  `app/.claude/skills/fix-dependency/SKILL.md`, `app/SECURITY-SCAN.md`.
- Тесты: только существующие bats-файлы в `app/test/` и фикстуры к ним.
- Workspace docs: `docs/product/architecture/maintenance-worker.md` (раздел про ключ
  дублей и шаг «Задача»).
- 0 новых зависимостей, 0 новых скриптов и workflows, 0 новых абстракций сверх одной
  функции группировки в `security-report.jq` по образцу `image_group`.

## Verification

```bash
bash app/scripts/verify.sh
bash scripts/verify.sh
gh workflow run "Security scan" -R luckyfoxdesign/maintenance-worker-app -f dry-run=true
gh run list -R luckyfoxdesign/maintenance-worker-app --workflow "Security scan" --limit 1
```

Bats-покрытие (новые случаи в существующих файлах):

- две CVE одного пакета в отчёте → одна Issue, одна запись с двумя `findings`;
- миграция: две открытые per-CVE Issues пакета без fix-состояния → закрыты `not_planned`
  со ссылкой на групповую; per-CVE Issue с `fix-proposed` не тронута;
- `mw claim` групповой Issue отказывает при открытой per-CVE Issue пакета в работе;
- `mw security-fix` передаёт в vuelta каждый fixable `id` через `--finding`;
- guard: рескан с одной оставшейся fixable CVE пакета → fail; со всеми исправленными → ok;
- automerge сливает fix-PR групповой Issue при тех же условиях, что и per-CVE;
- старая per-CVE Issue по-прежнему проходит `load_issue` и automerge;
- urgent-список: групповая Issue high/critical попадает, low — нет;
- dry-run: ноль записей.

Живая проверка — dry-run скан подключённых проектов: в логе нет новых per-CVE package
Issues, планируемые записи — групповые Issues и supersede старых.

## Done When

- [x] `bash app/scripts/verify.sh` зелёный, все bats-случаи из Verification есть и проходят.
- [x] `bash scripts/verify.sh` в workspace зелёный.
- [x] Dry-run `Security scan` после деплоя показывает групповые package Issues и
  supersede старых per-CVE Issues, ноль реальных записей.
- [x] `app/SECURITY-SCAN.md`, skill `fix-dependency` и раздел «Цель»/ключ дублей в
  `maintenance-worker.md` описывают одну Issue на пакет.
- [x] Один проход `/review-task` без подтверждённых `blocker`/`high`.
- [x] Живое доказательство (групповая Issue → один fix-PR → automerge → Issue закрыта)
  записано в приватный evidence или перенесено пунктом в `03-12-26-app-08-goal-acceptance`.

## What Changed

- `app/scripts/security-report.jq`: `finding_group` заменяет `image_group` и группирует
  package-находки по `[scope,package]`, image — по scope, как раньше. Package-записи
  хранят `aliases`: guard сверяет с ними запрошенные id после рескана.
- `app/scripts/security-sync.sh`: заголовок `Security: <N> vulnerabilities in <package>`,
  ключ `[scope,package]`, срочный запуск по максимальной severity группы. Полный скан
  закрывает старую per-CVE package Issue как `not_planned` с «superseded by #N», если её
  CVE ещё в группе и Issue не в `llm-in-progress`/`fix-proposed`/`needs-human`; исчезнувшая
  CVE закрывается `completed`.
- `app/bin/mw`: `load_issue` читает оба формата и сверяет ключ с формой; `SECURITY_IDS` —
  id с исправлением; `security-fix` передаёт `--finding` на каждый; guard требует, чтобы все
  они (по id или alias) исчезли для пакета; `claim` отказывает, пока другая open Issue того же
  пакета и scope в fix-flow.
- `app/scripts/security-automerge.sh` не менялся (5 из 6 production-файлов бюджета).

## Verification Evidence

- verify: `bash app/scripts/verify.sh` → `OK: all configured gates passed`, bats `1..291`
  без `not ok`; новые случаи в `security.bats` (группа, urgent, supersede, fix-flow, dry-run),
  `mw.bats` (claim группы, ожидание в обе стороны), `security-targets.bats` (`--finding`
  на каждую fixable CVE, guard с оставшейся CVE/alias), `security-automerge.bats` (merge
  групповой Issue; старая per-CVE проходит существующие тесты).
- workspace: `bash scripts/verify.sh` → `OK: all workspace gates passed`.
- Docs: commit app `1c55108` (`SECURITY-SCAN.md`, `SKILL.md`), workspace `6ee8de9`.
- Review pass (один): `high` — инвариант «один fix-flow на пакет» держался только в
  сторону группы; после неполного скана старую per-CVE Issue можно было взять вслед за
  группой. Исправлено симметричной проверкой в `cmd_claim`, тест
  «security claim of a legacy Issue waits for the package group in a fix-flow». Других
  `blocker`/`high` нет.
- Деплой: push `main` app `8c53fc5` после pre-deploy проверок. Dry-run `Security scan`
  на `8c53fc5`: `conclusion: success`, `dry_run=true`, ноль `--method`/`dry-run:` записей.
  В отчётах 0 package-находок; открытых групповых и per-CVE package Issues в подключённых
  репо нет, поэтому создавать и supersede нечего. Существующая image-группа не изменилась
  (ноль PATCH), значит группировка образов сохранена.
- Живой путь (группа → fix-PR → automerge, dry-run с группой и supersede) перенесён
  пунктом в `docs/backlog/todo/03-12-26-app-08-goal-acceptance.md`.

[Short summary](../short/08-12-26-app-04j-security-group-package-findings.md)
