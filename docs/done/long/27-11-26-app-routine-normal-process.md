---
type: done_long
status: done
project: app
created: 2026-11-27
campaign: server-maintenance
task_id: SM-06f
labels:
  - server-maintenance
area:
  - claude-routines
  - operations
related_code:
  - app/ROUTINE.md
  - app/routine/setup.sh
related_docs:
  - docs/runbook-prod.md
  - docs/done/short/27-11-26-app-routine-docker-proxy-ca.md
---

**Commits:**

- app `11d7585` — "fix: run saved routines from current worker main"
- workspace `8e66b5e` — "docs: document manual routine transition to main"


# SM-06f — Перевести routine на обычный процесс из main

**Status:** done
**Last checked:** 2026-11-27

## Goal

Сохранённая routine одного уже подключённого проекта работает по обычному prompt из актуального `main` worker, без закрепления на приёмочных SHA, ветках и номерах Issue/PR. Один ручной запуск подтверждает этот процесс; после него удаляется временная ветка worker. Расписание остаётся выключенным.

## Context

Контекст ниже сохранён на момент постановки задачи; итоговые результаты приведены в What Changed и Verification Evidence.

- SM-06e закрыта: bootstrap запускает Docker и добавляет proxy CA в перечисленные Node tooling images, не отключая TLS. Живой fix-PR с зелёным guard/CI уже доказан, приёмочные PR/Issue и ветка подключённого проекта убраны.
- `main` worker опубликован в GitHub на SHA `2254a33cd558be1fd5b0098f86947318f5e93ec9`. В нём доступны `scan`, `claim`, `guard`, `publish`, skill `fix-dependency` и инструкция bootstrap.
- Для приёмки была опубликована ветка worker `claude/mw-routine-acceptance` на старом SHA `43ce42c87bb5aff22ad740dcc9c4361c0c0ae50f`. Её сохранили, поскольку облачный prompt ссылался на эту версию. Удалять её можно только после сохранения нового prompt и успешного запуска из main.
- Точное текущее содержимое сохранённого prompt ещё нужно сверить в claude.ai: продолжение отдельной сессии не доказывает, что конфигурация самой routine обновлена.
- Под «обычным процессом» в этой задаче понимается стандартная обработка очереди через `Run now`, без включения cron/API/GitHub-триггеров. Их сквозная активация относится к SM-06d; следующая задача разработки — SM-06c.
- Существующие Setup и `MW_BASE_IMAGES` сохраняются. После возобновления сессии и перед verify/guard/publish нужен готовый `/opt/mw-routine/setup.sh`; при законном изменении image tag список образов расширяется до сборки. Multi-repo окружение сохраняется.
- Реальное имя проекта определяется по существующему приватному registry. Имена подключённых репозиториев, значения секретов и содержимое registry не включаются в публичные workspace docs. Если прямой доступ к claude.ai отсутствует, подготовить полный текст для владельца и получить результат запуска; отсутствие результата не заменять локальными тестами.

## Non-goals

- Не включать и не менять расписания, не создавать API/GitHub-триггеры, не активировать новые проекты и не менять registry.
- Не реализовывать SM-06c, не запускать vulnerability scan и не объявлять выполненной SM-06d.
- Не менять `bin/mw`, `guard`, `publish`, skill `fix-dependency`, bootstrap, Dockerfiles и verify подключённых проектов. Фиксы зависимостей в ходе обычного прогона допускаются только штатной процедурой skill.
- Не отключать TLS, не запускать отдельные команды ремонта Docker, не добавлять зависимости, секреты или production-доступ.
- Не создавать искусственную поломку ради доказательства, не возвращать закрытые тестовые Issues в очередь, не сливать PR и не деплоить приложения.
- Не удалять ветки кроме точно указанной временной ветки worker; не выполнять force push и не публиковать несвязанные локальные изменения.

## Invariants

- Сохранённый prompt и новый запуск используют актуальный `origin/main` worker на момент запуска, без фиксированных приёмочных SHA и ограничений на прежние номера Issue/PR.
- При грязном checkout переключение прекращается без reset, удаления или перезаписи изменений. Наличие нужных команд и skill проверяется до scan/claim.
- Bootstrap повторяется при возобновлении и перед проверками; TLS остаётся включённым. Перед подготовкой нового тега сохраняются теги, нужные исходной версии проекта.
- Обрабатывается только выбранный существующий проект; обычный лимит — не более 3 Issues за запуск, точный Issue из явного задания ограничивает обработку им одним. Только REST через `gh api`, публикация только через `mw publish` с зелёным guard.
- Пустая очередь — нормальный результат, CI retry ожидается по существующему протоколу. Ошибка инфраструктуры видима и не считается успешным переносом.
- Приёмочная ветка worker удаляется только после успешного запуска сохранённой routine из main и проверки, что её SHA содержится в main. Ветка не восстанавливается в prompt как скрытый fallback.
- Расписание и существующие триггеры остаются в прежнем состоянии; выключенное расписание не включается. Секреты не читаются, не выводятся и не записываются в evidence.

## Change Budget

- 0 production-файлов с исполняемым кодом, 0 тестовых файлов; допускается до 2 файлов документации: `app/ROUTINE.md` и `docs/runbook-prod.md`. Файлы жизненного цикла этой задачи и генерируемые индексы учитываются отдельно.
- 1 существующая cloud routine, 1 существующий проект, 1 ручной запуск; дополнительный запуск разрешён только после конкретной ошибки или нового внешнего факта.
- Удаление ровно 1 временной ветки worker: `claude/mw-routine-acceptance`.
- 0 новых зависимостей, сервисов и абстракций. Функциональный дефект worker/bootstrap оформляется отдельно, бюджет не расширяется ради рефакторинга.

## Verification

```bash
bash app/scripts/verify.sh
```

Живая проверка выполняется в новой сессии через `Run now` именно сохранённой routine, а не сообщением в старую сессию. До переключения проверить чистоту worker checkout; после `git fetch origin main` и `git checkout --detach origin/main` выполнить в его корне:

```bash
test "$(git rev-parse HEAD)" = "$(git rev-parse origin/main)"
test -f .claude/skills/fix-dependency/SKILL.md
bin/mw --help
: "${MW_BASE_IMAGES:?MW_BASE_IMAGES must be configured}"
bash /opt/mw-routine/setup.sh
```

Записать SHA из `git rev-parse HEAD`, наличие `scan/claim/guard/publish`, bootstrap exit code, session link и результат обычного scan/обработки очереди. При пустой очереди допустим успешный результат без PR. Если очередь непустая, записать штатный исход каждого взятого Issue: опубликованный PR с guard и CI либо обоснованный `needs-human` из-за причины в проекте. Инфраструктурный `needs-human`, отсутствие skill/команд, зависимость от старой ветки или отключение TLS блокируют приёмку. Ожидание CI ограничивается существующими 15 минутами; pending по таймауту фиксируется, успешным исходом не считается.

После подтверждения перехода проверить включение старой версии в main:

```bash
git -C app fetch origin main
git -C app merge-base --is-ancestor 43ce42c87bb5aff22ad740dcc9c4361c0c0ae50f origin/main
```

Удалить только `refs/heads/claude/mw-routine-acceptance` в worker через обычный Git/GitHub REST без force. Затем `git -C app ls-remote --heads origin refs/heads/claude/mw-routine-acceptance` должен завершиться с кодом 0 и пустым stdout. Зафиксировать сохранённый prompt без приёмочных привязок, сохранение выключенного расписания и отсутствие новых триггеров. Реальные имена проекта и ссылки, содержащие их, остаются в приватном evidence или текущей сессии владельца.

## Implementation Steps

1. Сверить опубликованный main, конфигурацию существующей routine и прежнее состояние триггеров; не читать secrets.
2. Подготовить полный обычный prompt по `app/ROUTINE.md`, убрать старый checkout/SHA и привязку к приёмочному Issue/PR, сохранить bootstrap и штатный skill. При необходимости уточнить только разрешённую документацию.
3. Сохранить prompt в настройках routine и выполнить один `Run now`; получить evidence из новой сессии.
4. После успешного запуска проверить ancestry, удалить временную ветку worker и подтвердить её отсутствие. Оставить расписание выключенным.
5. Записать handoff: инфраструктурный переход завершён, следующая реализация — SM-06c, активация расписаний — SM-06d. При нехватке доступа/неуспехе оставить задачу незавершённой с конкретной причиной.

## Done When

- [x] `bash app/scripts/verify.sh` проходит; документировано, какие cloud проверки не заменяются этим gate. Evidence: повторный gate после изменений двух документов завершился с кодом 0 (lint, 79 Bats, 8 Renovate policy tests и оба config validators); ограничения gate описаны в `docs/runbook-prod.md` → Manual Routine Transition To Main.
- [x] Обычный prompt сохранён в самой routine, использует worker main, сохраняет bootstrap и не содержит приёмочных SHA/веток или ограничения на старые Issue/PR. Evidence: подготовленный prompt передан владельцу; владелец подтвердил обновление по инструкции и предоставил отчёт нового запуска с HEAD, равным origin/main на preflight, и штатным новым Issue.
- [x] Один новый ручной запуск сохранённой routine подтвердил worker SHA из origin/main, нужные команды/skill и успешный bootstrap; очередь обработана штатно либо подтверждена пустой, инфраструктурных обходов нет. Evidence: отчёт владельца (worker `2254a33cd558be1fd5b0098f86947318f5e93ec9`, команды/skill доступны, bootstrap exit 0, один Issue, опубликованный fix с зелёным guard); REST подтвердил два completed/success verify checks на точном HEAD PR. Приватные ссылки и check IDs — в текущей сессии.
- [x] Временная ветка worker удалена после успешной приёмки и проверки ancestry; её отсутствие подтверждено пустым результатом ls-remote. Evidence: ancestry exit 0; REST DELETE точного ref exit 0; последующий `git -C app ls-remote --heads origin refs/heads/claude/mw-routine-acceptance` exit 0, stdout пуст.
- [x] Расписание осталось выключенным, новые триггеры/проекты/secrets/production-доступ не добавлены; переход к SM-06c зафиксирован. Evidence: владелец подтвердил выполнение обновлений по переданной инструкции после запроса этих условий; агент не менял cloud настройки или registry. Handoff описан в `docs/runbook-prod.md` → Manual Routine Transition To Main и ниже. Bootstrap/новый image tag/TLS приняты по подтверждению владельца; прямого доступа к cloud конфигурации у агента нет.
- [x] Нет подтверждённых blocker/high из одного evidence-only прохода review; повторного ревью без новых внешних фактов не было. Evidence: единственный completion review 2026-11-27 сначала оценил необходимость вмешательства по frozen contract; оснований для вмешательства не найдено, результат `NO_BLOCKING_FINDINGS`, implementation не менялась.
- [x] Дифф укладывается в Change Budget, новые зависимости и абстракции отсутствуют; все перечисленные условия имеют воспроизводимые доказательства. Evidence: `git -C app diff --numstat` — только ROUTINE.md (35 additions, 8 deletions); workspace implementation — только docs/runbook-prod.md (25 additions). 0 production/test files, 0 новых зависимостей/абстракций; один запуск и один выбранный проект, удалён только согласованный временный ref. У каждого Done When выше приведено evidence.

## Related

- [SM-06e: Docker и proxy CA](../../done/short/27-11-26-app-routine-docker-proxy-ca.md).
- [SM-06c: следующий этап разработки — Vuelta scan](../../backlog/todo/server-maintenance/03-10-26-app-07-vulnerability-scan.md).
- [SM-06d: отдельная активация пилота и расписаний](../../backlog/todo/server-maintenance/26-11-26-app-server-maintenance-pilot-activation.md).

## What Changed

- Обычный prompt обновлён в `app/ROUTINE.md`: чистый worker checkout обновляется до origin/main на каждом старте/возобновлении; проверяются команды и skill, сохраняется обязательный bootstrap, штатная очередь и явные исходы CI/инфраструктуры.
- В `docs/runbook-prod.md` описаны сохранение prompt, новый ручной Run now, приватное evidence, удаление временной ветки после приёмки и отдельная активация SM-06d.
- Владелец сохранил prompt и подтвердил настройки; один новый cloud запуск обработал один подходящий Issue и опубликовал fix с зелёными guard/CI. Прямой доступ агента к cloud настройкам отсутствовал; принято подтверждение владельца вместе с отчётом и независимыми REST checks.
- Временная remote ветка `claude/mw-routine-acceptance` удалена после успешной приёмки и ancestry; её отсутствие проверено. Расписание остаётся выключенным по подтверждению владельца; следующая реализация — SM-06c.

## Verification Evidence

- Completion gate 2026-11-27: `bash app/scripts/verify.sh`, exit 0; lint, 79/79 Bats, оба Renovate config validators и 8/8 policy tests прошли. Typecheck/build штатно не настроены.
- Cloud acceptance: один новый запуск сохранённой routine, worker main `2254a33cd558be1fd5b0098f86947318f5e93ec9`, все команды/skill доступны, bootstrap exit 0; один выбранный Issue завершён опубликованным fix с зелёными guard и двумя verify checks. Приватные session/PR ссылки и check IDs находятся в текущей сессии и приватном evidence вне публичного workspace.
- Подтверждение владельца покрывает сохранение prompt, выключенного расписания/неизменённых триггеров, повтор bootstrap с нужными image tags и сохранением TLS. Прямой инспекции cloud конфигурации у агента нет; локальный gate её не заменяет.
- Completion повторно подтвердил ancestry `43ce42c87bb5aff22ad740dcc9c4361c0c0ae50f` в origin/main (exit 0) и отсутствие временной ветки через ls-remote (exit 0, stdout пуст); существующие CI-checks того же HEAD повторно прочитаны через REST, оба success. Новых запусков routine не было.
- Единственный evidence-only review: `NO_BLOCKING_FINDINGS`; вмешательство в implementation не требуется. Диффы двух документов проходят `git diff --check`, бюджет соблюдён. Следующая реализация — SM-06c; активация остаётся SM-06d.

- App task branch завершена через `bash scripts/task-branch.sh finish app routine-normal-process`: локальный merge commit `b1f8eff`, task branch удалена; app main чистый. Изменения не отправлялись в remote. Отдельный workspace implementation commit — `8e66b5e`.

[Short summary](../short/27-11-26-app-routine-normal-process.md)
