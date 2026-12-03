---
type: task
status: todo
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

# Уязвимость в базовом образе закрывается PR с обновлением образа

**Status:** todo, not started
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
- Предположение: обновление ОС-пакетов приходит с новым digest того же тега или новым
  patch-тегом upstream. Если upstream ещё не пересобран, Issue остаётся `no-fix` до
  появления образа, а не уходит в `needs-human`.
- Репозиторий workspace публичный: не называть подключённые проекты.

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
SCAN_DRY_RUN=1 app/bin/mw scan <project>
```

Новые тесты: `app/test/renovate.cjs` — `digest`/`pin` обновление базового образа
non-stateful получает automerge; `app/test/security.bats` — полный скан без старой
ссылки закрывает её image Issues, частичный скан не закрывает; routine для image Issue
с исправлением не отвечает «нужен владелец».

## Done When

- [ ] Тест доказывает automerge для `digest`/`pin` базовых образов, кроме stateful major.
- [ ] Тест доказывает закрытие image Issues после полного скана без старой ссылки и
  отсутствие закрытия при частичном скане.
- [ ] Image Issue с исправлением ведёт к PR с обновлением образа (Renovate или routine),
  без исправления остаётся `no-fix`, не `needs-human`.
- [ ] Dry-run на подключённом проекте показывает ожидаемые закрытия без записей.
- [ ] Команды из `Verification` проходят.
- [ ] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [ ] Дифф в пределах `Change Budget`.

## Implementation Steps

1. Проверить гипотезы: группа non-major с digest не automerge; смена ссылки оставляет
   Issues открытыми. Записать результат в `Context`.
2. Добавить `digest`/`pin` в правило automerge (без stateful major), тест матчером.
3. Закрывать image Issues scope, который полный скан больше не находит в репо.
4. Routine: image Issue с исправлением — проверить, есть ли PR Renovate с новым образом;
   если нет — `no-fix` до выхода upstream вместо `needs-human`.
5. Dry-run на подключённом проекте, затем живой прогон после подтверждения.
