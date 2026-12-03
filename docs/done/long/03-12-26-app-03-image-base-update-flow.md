---
type: done_long
status: done
project: app
created: 2026-12-03
area:
  - security-scan
  - renovate
  - routine
related_code:
  - app/renovate/default.json
  - app/scripts/security-report.jq
  - app/scripts/security-sync.sh
  - app/bin/mw
  - app/.claude/skills/fix-dependency/SKILL.md
source:
  kind: observation
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - app/SECURITY-SCAN.md
---

**Commits:**
- app `2e20df5` — "feat: automerge base image digest updates in their own group"


# Уязвимость в базовом образе закрывается PR с обновлением образа

**Status:** done
**Last checked:** 2026-12-03

## Goal

Находка в базовом Docker-образе (`kind: image`) с доступным исправлением приводит к PR,
который обновляет тег или digest базового образа в репо проекта. После зелёного CI PR
сливается, следующий полный скан закрывает Issue. Это шаг 3 основной цели в
`maintenance-worker.md` для образов.

## Context

- Наблюдение 2026-12-02/03: в одном подключённом репо 446 открытых security Issues и 0
  закрытых. Почти все — ОС-пакеты Alpine базового `nginx:…-alpine@sha256:…`.
- Сейчас путь для образа закрыт намеренно: `mw security-fix` отвечает
  `image remediation needs image/deployment owner` (`app/bin/mw`, проверка
  `SECURITY_KIND == package`), skill `fix-dependency` отдаёт такие Issues в `needs-human`.
  Комментарий routine: «Owner must decide on a rebuilt/updated nginx base digest».
- Renovate уже обновляет Dockerfile/Compose (`enabledManagers`: `dockerfile`,
  `docker-compose`), и обновления `digest`/`pin` входят в группу `non-major`. Но правило
  automerge в `app/renovate/default.json` перечисляет только `minor`/`patch`, поэтому
  `digest`/`pin` не сливаются сами. Предположительно из-за этого не сливается и вся
  группа. Проверить настоящим матчером в `app/test/renovate.cjs`.
- Scope находки в образе — ссылка на образ (`base_scope` в `app/scripts/security-report.jq`:
  `["base-image", ref, [digest, platform]]` или `["reference", ref]`). После обновления
  тега или digest ссылка меняется, старый scope больше не сканируется и его Issues не
  закрываются никогда. Это гипотеза о второй причине «0 закрытых», её нужно проверить
  до изменения кода.
- Связано: `03-12-26-app-02-security-group-image-findings` (одна Issue на образ) делается
  раньше или вместе. `29-11-26-app-13-security-deployment-evidence` (заморожена) касается
  digest работающего на сервере образа, а не ссылки в Dockerfile; её правило «другой
  digest не закрывает находку» относится к production-scope и здесь не применяется.
- Проверка гипотез (2026-12-03):
  - Группа: подтверждено. В закреплённом Renovate 45.1.0
    (`dist/workers/repository/updates/generate.js`) `config.automerge =
    config.upgrades.every(u => u.automerge)`: один `digest` без automerge держит всю
    группу `non-major`.
  - Закрытие: уже сделано. `e55d17b` (reference ушёл из Dockerfile) и `references`
    (новый digest той же ссылки) закрывают image Issues только по полному скану; тесты
    `security.bats` есть. Не покрыт случай ссылки с digest (`tag@sha256:old` →
    `@sha256:new`): добавить тест.
  - Routine: после task 02 image-находки сгруппированы, очередь их исключает
    (`QUEUE_ENTRIES`, тест `queue leaves out image findings`), urgent не будят. Путь в
    `needs-human` остался только в тексте `SKILL.md` и комментарии `security-sync.sh`.
  - Риски вне scope: `minimumReleaseAgeBehaviour` по умолчанию `timestamp-required`,
    без даты (не Docker Hub, например ghcr) digest не созреет; non-Docker `digest`/`pin`
    и 0.x patch по-прежнему держат npm-группу.
- Предположение: обновление ОС-пакетов приходит с новым digest того же тега или новым
  patch-тегом upstream. Если upstream ещё не пересобран, Issue остаётся `no-fix` до
  появления образа, а не уходит в `needs-human`.
- Репозиторий workspace публичный: не называть подключённые проекты.
- Живая проверка 2026-12-03 (app `2e20df5` в `main`): ручной Renovate dry-run на
  пилотном репо прошёл успешно, ветки `docker-digests` нет. Причина внешняя: в
  Dockerfile уже стоит текущий digest базового `nginx:<patch>-alpine` (на Docker Hub
  тег последний раз пушился 2026-11-25, digest совпадает с `stable-alpine`). Нового
  digest для PR нет, пока upstream не пересоберёт образ. Пункт Done When про
  dry-run с закрытиями ждёт этого события.

## Non-goals

- Не деплоить и не трогать работающий на сервере образ и его production-scope.
- Не менять automerge для major и stateful-образов (postgres, mysql и т. д.).
- Не добавлять `apk upgrade` или другие слои в Dockerfile проектов автоматически.
- Не менять сканер (vuelta, Trivy) и package-путь (`kind: package`).

## Invariants

- Merge только при зелёном CI проекта; красный CI даёт `needs-human` и уведомление.
- Закрытие Issue — только по полному успешному скану репо, в котором старой ссылки на
  образ больше нет или в новом образе нет находки; частичный или ошибочный скан ничего
  не закрывает.
- Данные находок остаются недоверенными; routine не получает production-доступа.
- `SCAN_DRY_RUN` делает ноль записей.

## Change Budget

- Не больше 4 production-файлов: `app/renovate/default.json`,
  `app/scripts/security-report.jq` или `app/scripts/security-sync.sh`, `app/bin/mw`,
  `app/.claude/skills/fix-dependency/SKILL.md`. Тесты и документация не считаются.
- Без новых зависимостей, workflows и абстракций.

## Verification

```bash
bash app/scripts/verify.sh
app/bin/mw scan <project> --dry-run
```

Исправлено 2026-12-03: `mw` сбрасывает `SCAN_DRY_RUN=0` при старте (`app/bin/mw:629`),
переменная окружения dry-run не включает; только флаг `--dry-run`. Прогон с переменной
сделал реальную запись (закрыл одну уже неактуальную CI-Issue по штатной логике `mw scan`;
оставлена закрытой по решению владельца).

Новые тесты: `app/test/renovate.cjs` — `digest`/`pin` обновление базового образа
non-stateful получает automerge; `app/test/security.bats` — полный скан без старой
ссылки закрывает её image Issues, частичный скан не закрывает; routine для image Issue
с исправлением не отвечает «нужен владелец».

## Done When

- [x] Тест доказывает automerge для `digest`/`pin` базовых образов, кроме stateful major.
- [x] Тест доказывает закрытие image Issues после полного скана без старой ссылки и
  отсутствие закрытия при частичном скане.
- [x] Image Issue с исправлением ведёт к PR с обновлением образа (Renovate или routine),
  без исправления остаётся `no-fix`, не `needs-human`.
- Вынесено 2026-12-03 по решению владельца в
  `docs/backlog/todo/03-12-26-app-03c-image-base-update-live-check.md`: «Dry-run на
  подключённом проекте показывает ожидаемые закрытия без записей» ждёт нового digest
  upstream (внешний факт, см. `Context`).
- [x] Команды из `Verification` проходят.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Дифф в пределах `Change Budget`.

## Implementation Steps

1. Проверить гипотезы: группа non-major с digest не automerge; смена ссылки оставляет
   Issues открытыми. Записать результат в `Context`.
2. Добавить `digest`/`pin` в правило automerge (без stateful major), тест матчером.
3. Закрывать image Issues scope, который полный скан больше не находит в репо.
4. Routine: image Issue с исправлением — проверить, есть ли PR Renovate с новым образом;
   если нет — `no-fix` до выхода upstream вместо `needs-human`.
5. Dry-run на подключённом проекте, затем живой прогон после подтверждения.

## Verification Evidence

- automerge `digest`/`pin`: `app/test/renovate.cjs` «base image digest/pin updates
  automerge in their own group; stateful images stay manual» — настоящий матчер Renovate
  45.1.0; nginx/alpine/ghcr digest и pin → automerge в группе `docker-digests`, stateful
  (postgres…valkey) digest/pin/major и nginx major — вручную, digest GitHub Actions — как
  раньше. На старой политике тест падает (проверено `git stash`).
- Закрытие: `app/test/security.bats` «security Renovate digest update of a pinned base
  closes the old group only on a complete report» — `partial` → exit 1, ноль закрытий;
  полный отчёт → новая group Issue и старая закрыта `completed` с комментарием «no longer
  referenced». Логика уже была в `e55d17b`, код sync не менялся.
- Routine: `app/test/mw.bats` «security claim refuses a fixable image finding without a
  lease» — `mw claim` отказывает без записей; очередь image-находки не берёт (тест
  «queue leaves out image findings»); label `no-fix`/`llm-fix` ставит sync по наличию
  исправления. PR приходит от Renovate (`app/renovate/default.json`).
- `Verification`: `bash app/scripts/verify.sh` → `OK: all configured gates passed`
  (237 bats, 14 Renovate-тестов); `app/bin/mw scan <project> --dry-run` для обоих
  проектов → `no changes`.
- Живой прогон: app `2e20df5` в `main`; ручной Renovate dry-run на пилотном репо —
  success, без записей; `docker-digests` нет, так как digest базового образа уже текущий.
- Ревью: один проход, `NO_BLOCKING_FINDINGS`.
- Бюджет: 4 production-файла (`renovate/default.json`, `bin/mw`,
  `scripts/security-sync.sh` — только комментарий, `SKILL.md`), без зависимостей.
- Инцидент: первый прогон по старой `Verification` (`SCAN_DRY_RUN=1 ... mw scan`) был
  живым и закрыл одну уже неактуальную CI-Issue по штатной логике; оставлена закрытой по
  решению владельца, команда исправлена.

[Short summary](../short/03-12-26-app-03-image-base-update-flow.md)
