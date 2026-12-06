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
  - app/ROUTINE.md
source:
  kind: observation
related_docs:
  - app/SECURITY-SCAN.md
  - docs/runbook-prod.md
---

**Commits:**
- app `f2d18b0` — "feat: adopt vuelta 32f5440 that builds repair toolchains without forced pull"
- app `5faef43` — "Merge pull request #72: adopt vuelta 32f5440 without forced toolchain pull"


# Принять vuelta без forced pull: package Issue в routine доходит до fix-PR

**Status:** done
**Last checked:** 2026-12-06

## Goal

Worker использует версию vuelta, которая собирает repair toolchain без обращения к
Docker Hub и с CA прокси, и package Issue в облачной routine доходит до fix-PR или до
`needs-human` по причине, не связанной с инфраструктурой.

## Context

- Выделено из `03-12-26-app-04b-routine-vuelta-fix-environment`: причина
  `package_environment_unavailable` установлена — vuelta собирает образ toolchain с
  `docker build --pull`, директивой `# syntax=docker/dockerfile:1.7` и без CA машины;
  то же для сборки egress proxy. `MW_BASE_IMAGES` эту сборку не покрывает.
- Исправление — в vuelta: её bug `03-12-26-app-toolchain-build-forced-pull`
  (workspace vuelta). Эта задача начинается только после того, как исправленная версия
  vuelta принята и выпущена.
- Worker закрепляет бинарь vuelta: тег релиза-зеркала, имя кэша и sha256 в
  `security_engine` (`app/bin/mw`); принятие новой версии повторяет схему PR #8.

## Non-goals

- Не менять TLS verification, pinned images, ограничения контейнеров и egress.
- Не давать проекту право задавать CA или образы инструментов.
- Не подделывать кэш-теги образов vuelta и не патчить бинарь в worker.
- Не менять Issues вручную, кроме одного requeue выбранной package Issue.

## Invariants

- Сканер закреплён: релиз-зеркало worker и sha256 в `app/bin/mw` меняются вместе.
- Secrets и сырые логи не публикуются.
- Полный gate worker зелёный на SHA, который уходит в `main`.

## Change Budget

- Код: не больше 4 production-файлов в worker — `app/bin/mw`, `app/scripts/security-cache.sh`,
  `app/.github/workflows/security-scan.yml`, `app/.github/workflows/security-targets-acceptance.yml`.
- Документация: `app/ROUTINE.md`, `app/SECURITY-SCAN.md`.
- Тесты, где закреплена прежняя версия сканера.
- Без новых зависимостей и абстракций, меняется только закреплённая версия.
- Расширено при старте 2026-12-06 по внешнему факту: пин `99e2c7b` и его sha256 стоят в
  4 кодовых файлах и `SECURITY-SCAN.md`, а инвариант требует менять их вместе.

## Verification

```bash
bash app/scripts/verify.sh
```

Плюс прогон routine по одной package Issue после requeue; результат (fix-PR или
`needs-human` с причиной) записан в задаче.

## Implementation Steps

1. Проверить, что исправление vuelta принято, и взять SHA и checksum её linux/amd64 бинаря.
2. Зеркалировать бинарь в релиз worker, обновить тег, имя кэша и sha256 в `app/bin/mw`;
   убрать из `app/ROUTINE.md` примечание о forced pull.
3. Gate worker, PR и слияние по `docs/runbook-prod.md`.
4. Requeue одной package Issue и один прогон routine.

## Done When

- [x] `app/bin/mw` закрепляет исправленную версию vuelta, релиз-зеркало и checksum совпадают.
- [x] Одна package Issue после requeue доходит до fix-PR или до `needs-human` по
  причине, не связанной с инфраструктурой.
- [x] Команды из `Verification` проходят.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Дифф в пределах `Change Budget`.
- [x] Ревью проходило не больше одного раза.

## Stop Conditions

- Исправление vuelta ещё не выпущено — не начинать.
- Решение требует ослабить TLS, egress или ограничения контейнеров — остановиться.
- Новая причина в коде vuelta — вынести в её workspace.
- Нужен платный Docker Hub или новые секреты — решение владельца.

## Related

- `03-12-26-app-04b-routine-vuelta-fix-environment` — установление причины.
- `03-12-26-app-04-routine-scanner-ca-adoption` — схема принятия версии vuelta (PR #8).

## Progress — 2026-12-06

- vuelta: исправление закрыто в её workspace коммитом `32f5440` (ветка
  `fix/toolchain-build-offline-base` поверх `99e2c7b`); ветка запушена, upstream run
  `47586232362` зелёный (job `linux`).
- Артефакт `vuelta-linux-amd64`: SHA256
  `128ec619e235df199bea5c336031af76e31dd0005a7b62ffb76d5ba1954a5785` совпадает с его
  `.sha256`; buildinfo: `vcs.revision=32f5440…`, `vcs.modified=false`, `CGO_ENABLED=0`,
  linux/amd64.
- Зеркало: prerelease `scanner-vuelta-32f5440` в worker, скачанный ассет даёт тот же SHA256.
- Worker: коммит `f2d18b0` — пин, имя кэша и sha256 в `bin/mw`,
  `scripts/security-cache.sh`, двух workflow, `SECURITY-SCAN.md` и тестах; примечание о
  forced pull в `ROUTINE.md` заменено.
- `bash app/scripts/verify.sh` → `OK: all configured gates passed`; PR #72 check
  `fixture` pass; ручной `security-scan` dry-run на ветке (run `47587058129`) success.
- PR #72 слит в `main`: `5faef43`.
- Requeue одной package Issue (`needs-human` → `llm-fix`, комментарий), прежняя причина
  `package_environment_unavailable`.
- Ждёт: один прогон routine и его результат.

## Routine run — 2026-12-06

- Run `mw-20261206T010636Z-266`, worker SHA `5faef43` (= `origin/main`), bootstrap exit 0.
- Requeued Issue: `mw security-fix` поднял пакет на патч-версию, CVE после rescan
  отсутствует, изменён только lockfile. `package_environment_unavailable` больше нет —
  сборка toolchain vuelta в облаке прошла.
- Project `scripts/verify.sh` упал в стадии образа `nginx:<patch>-alpine@sha256:…`:
  `apk upgrade` → DNS «name does not exist» для `dl-cdn.alpinelinux.org`. Lockfile эту
  стадию не затрагивает. `mw publish --failed` → draft-ветка `claude/mw-<n>`, Issue в
  `needs-human`. Две другие queued Issues не трогались (та же стена).
- Итог: исход `needs-human`, но причина снова инфраструктурная — уже не vuelta, а сеть
  sandbox для Alpine apk в сборке проекта. Done When п.2 не выполнен буквально.
- Гипотеза (не проверена): `dl-cdn.alpinelinux.org` нет в allowlist routine
  (`allow_package_managers` его, видимо, не покрывает); кроме того, стадия nginx
  закреплена по digest, поэтому `setup.sh` не даёт ей CA прокси — после allowlist
  `apk` по https может упасть на TLS.

## Verification Evidence

- Пин: `app/bin/mw`, `scripts/security-cache.sh`, оба workflow и `SECURITY-SCAN.md`
  закрепляют `32f5440` с SHA256 `128ec619…5785`; digest ассета релиз-зеркала
  `scanner-vuelta-32f5440` совпадает; старого пина `99e2c7b` в коде нет (проверено
  2026-12-06).
- Package Issue: прогон routine 2026-12-06 по requeued Issue — `mw security-fix` прошёл в
  облаке (`package_environment_unavailable` больше нет), исход `needs-human` уже по
  сети sandbox для Alpine apk — причина установлена и исправлена в
  `06-12-26-app-04d-routine-project-verify-alpine-apk`. После неё package Issue без
  draft-ветки дошла через `mw security-fix` (vuelta `32f5440`) до fix-PR: guard green,
  CVE отсутствует после rescan, CI `verify` success, PR смержен security automerge
  (run 47680719222). Буквальный путь «после requeue» для Issue с существующей
  draft-веткой не работает — `docs/backlog/todo/06-12-26-app-04e-routine-requeue-existing-draft-branch.md`.
- `bash app/scripts/verify.sh` → `OK: all configured gates passed` (на `f2d18b0` и на
  `main` `637f211`); PR #72 check `fixture` pass; `security-scan` dry-run run
  47587058129 success.
- Один проход ревью (2026-12-06, при закрытии): `NO_BLOCKING_FINDINGS` — пин и checksum
  согласованы во всех файлах и с зеркалом.
- Change Budget (с расширением при старте): 4 production-файла кода, `ROUTINE.md`,
  `SECURITY-SCAN.md` и тесты — 13 файлов, только смена пина.

[Short summary](../short/03-12-26-app-04c-routine-vuelta-toolchain-adoption.md)
