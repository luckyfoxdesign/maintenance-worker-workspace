---
type: done_long
status: done
project: app
created: 2026-11-27
campaign: server-maintenance
task_id: SM-06e
labels:
  - server-maintenance
area:
  - claude-routines
  - environment
related_code:
  - app/ROUTINE.md
  - app/routine/setup.sh
  - app/compose.yml
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - docs/runbook-prod.md
---

**Commits:**
- app `29990ed` — "fix: bootstrap routine Docker builds with the proxy CA"
- app `2254a33` — "Merge task/routine-docker-proxy-ca"


# SM-06e — Docker и сертификат прокси в окружении routine

**Status:** done
**Last checked:** 2026-11-27

## Goal

`scripts/verify.sh` Docker-проекта проходит внутри Claude routine без ручных обходов агента: демон запущен, Docker-сборки доверяют сертификату прокси песочницы, проверка TLS не отключается. Доказательство — один живой прогон, который открывает непустой fix-PR.

## Context

- Найдено в приёмке SM-06b (`docs/done/short/03-10-26-app-06-routine-fix-flow.md` после закрытия). В облачной песочнице routine Docker-демон на старте не запущен, а `npm ci` внутри Docker-сборки падает с `SELF_SIGNED_CERT_IN_CHAIN`: сборка не доверяет сертификату исходящего прокси песочницы. Режим сети окружения «Full» это не меняет.
- Прогон 1: агент сам запустил `dockerd` и пересобрал базовые образы node и playwright под прежними тегами с сертификатом прокси; verify прошёл, fix-PR открыт. Прогон 3: агент правильно отказался отключать TLS, не смог проверить фикс, и Issue ушёл в `needs-human` с непроверенной черновой веткой.
- На старте задачи живого прогона «непустой fix-PR + `target versions: kept` + зелёный CI» не было: он был покрыт только bats-тестами SM-06b. Подтверждённый результат текущей приёмки записан ниже.
- Setup script окружения вставляется вручную на claude.ai (поле Setup script). Чтобы он был воспроизводим и проверяем линтером, его текст живёт в git репо worker'а, а `ROUTINE.md` ссылается на него.
- Точные команды (как поднять демон, где лежит сертификат прокси, как добавить его в образы) неизвестны и выясняются в шаге 1 диагностическим прогоном; в задаче они не угадываются.
- Docs публичные: имён подключённых проектов и содержимого registry в них нет.
- Уточнение по документации Anthropic: Setup кешируется как файловая система, процессы не сохраняются; переменные из диалога окружения недоступны во время Setup; repository SessionStart hooks не загружаются в multi-repo сессиях. Пользователь разрешил routine вызывать готовый bootstrap в начале каждого прогона. Это уточняет «без ручных обходов»: агент вызывает готовый скрипт, но не придумывает команды запуска демона и пересборки образов.
- Setup-обёртка сохраняет копию `routine/setup.sh` в `/opt/mw-routine/setup.sh` и прогревает образы. Prompt вызывает этот путь при каждом запуске; инструкция упаковки находится в `app/ROUTINE.md`.

## Non-goals

- Не отключать проверку TLS ни в каком виде (`NODE_TLS_REJECT_UNAUTHORIZED=0`, `strict-ssl=false`, `--insecure` и аналоги).
- Не менять `bin/mw`, `guard`, `publish`, skill `fix-dependency` и их тесты.
- Не менять репозитории подключённых проектов и их `scripts/verify.sh`.
- Не добавлять секреты в окружение routine; не давать доступ к серверам и production.
- Не создавать routine через API (его нет) и не включать расписания: это SM-06d.

## Invariants

- Setup script не содержит секретов и не печатает значения окружения.
- Доверие к сертификату прокси добавляется только внутри песочницы и только для Docker-сборок; хостовые и чужие настройки TLS не ослабляются.
- Скрипт идемпотентен: повторный запуск ничего не ломает.
- `mw guard` и список «Never» в skill не ослабляются.

## Change Budget

- Не больше 3 production-файлов в `app/`: `routine/setup.sh`, `ROUTINE.md`, `compose.yml` (расширить glob линтера на `routine/*.sh`). Тесты и документация не считаются.
- Без новых зависимостей и без новых абстракций.

## Verification

```bash
bash app/scripts/verify.sh
! grep -nE 'NODE_TLS_REJECT_UNAUTHORIZED|strict-ssl|--insecure|insecure-registr' app/routine/setup.sh
```

Живая приёмка на тестовом Docker-проекте: красная Renovate-ветка с настоящим обновлением версии и починяемой поломкой → `mw scan` заводит Issue → routine с этим setup script (Run now) открывает fix-PR с `Fixes #N`, непустым диффом, зелёным CI и строкой `target versions: kept` в блоке проверок `mw guard`; агент не запускает `dockerd` и не пересобирает образы сам.

### Evidence so far

- **Живая приёмка пройдена.** Для тестового Issue #18 открыт непустой fix-PR #19, HEAD `a55ae4096acf6c081670f0f9837a89dd9ecfe14e`, с `Fixes #18`. Проверено через GitHub REST: PR открыт, не draft, не merged; Issue имеет `fix-proposed`; `pull_request` workflow run `46055712458`, check `140697576469` (`verify`) — `completed/success` на этом HEAD. Push workflow `46054305822` также `success`. В PR body: protected paths/tests untouched, diff 2 of 15 без lockfile, `target versions: kept`, `scripts/verify.sh: green`. Сессия приёмки: `session_01ThFS9SxBqs3m5McUF9yteE`.
- Дифф fix-PR относительно default branch содержит 3 файла: package manifest, lockfile и Dockerfile тестов. Собственный фикс поверх Renovate HEAD меняет только одну строку Docker image tag; целевые версии обновления сохранены. Пользователь подтвердил: bootstrap подготовил новый тег, локальный verify прошёл, отдельных команд dockerd/docker build вне штатного verify не было, TLS не отключался, build-файлы ради CA не менялись. После сохранения доказательств при завершении задачи PR #19 закрыт без merge, Issue #18 закрыт как `not_planned`, тестовая ветка удалена после проверки её SHA. Исходный Renovate PR не менялся. Merge/deploy в подключённый проект и включение расписания не выполнялись.
- Последний локальный `bash app/scripts/verify.sh`: exit 0; lint, 79 Bats-тестов и 8 Renovate-тестов прошли, включая подготовку нового image tag с повторным использованием старых тегов. Отрицательный grep из Verification — exit 0, запрещённые способы отключения TLS отсутствуют.
- Предварительная живая попытка создала Issue и сохранила однострочный фикс Docker image tag в черновой ветке, но завершилась `needs-human`: при продолжении был пропущен bootstrap, а новый image tag из фикса не входил в подготовленный список. Новое внешнее свидетельство уточнило prompt: bootstrap обязателен после возобновления и перед verify/guard/publish; при корректном изменении image tag список `MW_BASE_IMAGES` расширяется новым тегом, затем вызывается тот же скрипт. Повторная попытка завершилась успешной приёмкой, описанной выше.
- Предварительный облачный прогон успешно выбрал worker SHA `43ce42c87bb5aff22ad740dcc9c4361c0c0ae50f`: checkout чистый, навык и команды присутствуют. `scan` штатно перезапустил упавший CI обновления (`run_attempt: 2`); до завершения CI Issue не создавался. Процедура prompt уточнена: дождаться результата retry через REST, затем повторить scan, не запрашивая новый retry вручную.
- Первый переход к fix-PR приёмке остановился до scan/claim: в GitHub default branch worker отсутствовали `mw scan` и `fix-dependency`, хотя локально они уже были реализованы завершёнными задачами. Для приёмки опубликован существующий проверенный коммит `43ce42c87bb5aff22ad740dcc9c4361c0c0ae50f` в отдельную ветку worker `claude/mw-routine-acceptance`; `main` не менялся. Prompt приёмки должен явно выбирать этот коммит в worker checkout. Текущие незакоммиченные изменения задачи не публиковались; bootstrap установлен через Setup.
- Локальный `bash app/scripts/verify.sh`: exit 0; lint, 78 Bats-тестов и 8 Renovate-тестов прошли, включая сценарий перезапуска демона при сохранённых подготовленных образах.
- Пользователь сообщил об успешной облачной проверке на SHA `5225d33acf3388a0a088977213b4c584d1aeeef2`: `/opt/mw-routine/setup.sh` — exit 0, оба образа уже доверяют proxy CA; `bash scripts/verify.sh` — exit 0, syntax, static build (16 страниц), browser acceptance и production smoke пройдены. Это результат инфраструктурного прогона, а не доказательство fix-PR. Ссылка на сессию и отдельное подтверждение двух новых сессий пока не записаны.

## Implementation Steps

1. Диагностический прогон routine (только чтение и `docker info`/`docker build` на тестовом проекте): выяснить, как запускается демон, где лежит сертификат прокси и что нужно образам, чтобы `npm ci` прошёл с включённой проверкой TLS.
2. Написать `app/routine/setup.sh` по результатам шага 1: идемпотентно, без секретов, без отключения TLS.
3. Расширить glob линтера в `app/compose.yml` на `routine/*.sh`.
4. Описать в `app/ROUTINE.md`, как вставить скрипт в Setup script окружения, и убрать из него заметку про обходы агента.
5. Живая приёмка на тестовом проекте и уборка тестовых PR, Issue и веток.

## Done When

- [x] Команды из `Verification` проходят — exit 0, результаты приведены в Evidence so far.
- [x] Живая приёмка пройдена: непустой fix-PR с `Fixes #N`, зелёным CI и `target versions: kept`, без ручных обходов агента — PR #19, HEAD `a55ae4096acf6c081670f0f9837a89dd9ecfe14e`, pull_request CI run `46055712458`; доказательства приведены выше.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task` — один evidence-only проход, `NO_BLOCKING_FINDINGS`, вмешательство в код не потребовалось.
- [x] Дифф в пределах `Change Budget` — `git diff 43ce42c 29990ed --name-only`: три разрешённых контрактом файла (`routine/setup.sh`, `ROUTINE.md`, `compose.yml`), сопутствующая карта и четыре тестовых файла; новых зависимостей и слоёв нет.
- [x] Ревью проходило не больше одного раза — один проход при `/complete-task`; повторного ревью не было.

## What Changed

- Добавлен идемпотентный bootstrap Docker с proxy CA и `NODE_EXTRA_CA_CERTS` в копиях перечисленных Node tooling images; проверка TLS остаётся включённой.
- Линтер охватывает `routine/*.sh`; Bats проверяет старт/повторный старт демона, повторное использование образов, новые теги, отсутствие CA и отказ для digest-pinned образов.
- Документированы загрузка Setup-обёртки, кеширование файлов вместо процессов, bootstrap при возобновлении и перед verify/publish, расширение списка тегов после dependency fix и ожидание CI retry перед повторным scan.

## Verification Evidence

- `bash app/scripts/verify.sh` — exit 0 при завершении: lint, 79 Bats-тестов и 8 Renovate-тестов; typecheck/build отсутствуют и штатно пропускаются.
- `! grep -nE 'NODE_TLS_REJECT_UNAUTHORIZED|strict-ssl|--insecure|insecure-registr' app/routine/setup.sh` — exit 0.
- GitHub REST: fix-PR #19, HEAD `a55ae4096acf6c081670f0f9837a89dd9ecfe14e`, `Fixes #18`; PR workflow run `46055712458` / check `140697576469` — success; guard `target versions: kept` и verify green. Сессия `session_01ThFS9SxBqs3m5McUF9yteE`; реальное имя тестового репозитория не включено в публичные docs.
- Уборка: PR #19 closed/unmerged, Issue #18 closed/not_planned, тестовая ветка удалена. Ветка worker `claude/mw-routine-acceptance` с завершёнными ранее командами сохранена до публикации локального main: её использует prompt облачной routine.
- Реализация: app `29990ed`; локальное завершение ветки штатным `task-branch.sh finish`: merge `2254a33`, ветка `task/routine-docker-proxy-ca` удалена. Push в main не выполнялся; несвязанный `routine/sdqwd.txt` сохранён.
- Один review pass: `NO_BLOCKING_FINDINGS`; budget подтверждён списком файлов коммита `29990ed`; stage-path gate проверил все 8 путей перед коммитом и при merge.

## Related

- Architecture: `docs/product/architecture/maintenance-worker.md` («Известные риски», «Ограничения облака»)
- Предыдущая задача: `03-10-26-app-06-routine-fix-flow.md`; следующая: `26-11-26-app-server-maintenance-pilot-activation.md`

## Server maintenance

Программа `server-maintenance`, этап `SM-06e`. Зависимости: [SM-06b](03-10-26-app-06-routine-fix-flow.md). Блокирует [SM-06d](26-11-26-app-server-maintenance-pilot-activation.md).
[Индекс программы](../../../../../traefik-apps/docs/backlog/todo/server-maintenance/README.md).

[Short summary](../short/27-11-26-app-routine-docker-proxy-ca.md)
