---
type: done_long
status: done
project: app
created: 2026-11-27
campaign: server-maintenance
area:
  - scanners
  - github-actions
related_code:
  - app/.github/workflows/security-scan.yml
  - app/bin/mw
related_docs:
  - docs/runbook-prod.md
source:
  kind: discussion
---

**Commits:**
- app `b5a6603` — "feat: share scanner image cache across sequential project scans"
- app `72d9600` — "fix: use prepared Docker socket throughout shared scans"
- app `93fd34c` — "fix: adopt accepted scanner with native database cache evidence"
- app `89b32de` — "Merge task/server-maintenance-shared-scanner-cache"
- workspace `4eb1418` — "docs: update accepted scanner release pin"


# Общие образы сканеров и кэш для всех подключённых проектов

**Status:** done
**Last checked:** 2026-11-28

## Goal

Ежедневный worker сканирует все зарегистрированные проекты, повторно используя
одни и те же образы сканеров и пригодную базу уязвимостей. Подключение следующего
проекта не создаёт отдельную сборку или копию тяжёлого образа Trivy.

## Context

Требование пользователя: подключить весь парк, не собирать и не скачивать тяжёлый
сканер заново для каждого проекта. Под «truv» в этом требовании понимается Trivy.
Зависимость — [SM-06c](03-10-26-app-07-vulnerability-scan.md), текущая
реализация vulnerability workflow. Эта задача дополняет её экономией ресурсов;
синхронизация Issues и routine остаётся в SM-06c.

В проверенном коде Vuelta `internal/vulnscan/database.go` имя DB cache зависит
от scanner image, а не проекта; уже есть проверка свежести и блокировка.
`internal/toolchain/build.go` использует content-addressed cache рецепта/профиля.
Сначала использовать существующие механизмы. Shared cache относится к сканеру:
образы сканируемых приложений, их отчёты и identities остаются отдельными.
На ephemeral runner локальное состояние не гарантировано между запусками:
нужен проверяемый restore/save, а cold start, eviction и обновление версии
допускают повторную загрузку. Вечно неизменная DB недопустима.

## Non-goals

- Не менять код Vuelta, форматы finding/registry и правила закрытия Issues.
- Не создавать scanner Dockerfile/Compose service для каждого приложения.
- Не добавлять постоянный сервер, собственный scheduler или production Docker endpoint.
- Не объединять разные toolchain/platform в один несовместимый образ;
  исходные application image builds остаются в CI приложений.

## Invariants

- Все проекты одного daily run используют один runner/Docker daemon и общий
  approved machine config; обход registry последовательный, без отдельного matrix job на проект.
- Trivy для package/image scans использует одну совместимую pinned identity
  на платформу. Подготовка каждого уникального scanner image выполняется до
  цикла; внутри цикла нет принудительных build/pull или project-specific тегов.
- Образ идентифицируется версией и digest, Vuelta — approved SHA256;
  восстановленные артефакты проверяются перед запуском. Нет fallback на latest.
- Ключ кэша включает версию/identity сканера, platform и storage contract;
  не включает имя проекта. Разные несовместимые toolchains имеют разные ключи.
- DB общая только через штатный механизм Vuelta с проверкой возраста,
  целостности и блокировкой; штатные две DB generations допустимы.
  Ошибка/partial/устаревшая непригодная DB не становятся clean и не закрывают Issues.
- Между daily runs восстанавливается scanner image cache. DB переносится
  только при поддерживаемом безопасном импорте/экспорте; иначе обновляется один
  раз на runner и повторно используется всеми проектами этого прогона.
- Кэш содержит только scanner assets/DB, без исходников, reports, registry,
  credentials и Docker auth config. Недоверенный PR не может публиковать trusted cache.
- Очистка временных контейнеров сохраняет общие образы/DB; volumes не удаляются.
  Worker не получает SSH/production-доступа.

## Change Budget

- Не более 5 production-файлов в app/: security workflow, scripts/security-scan.sh,
  scripts/security-cache.sh, bin/mw, один approved scanner config.
- Tests и документация вне лимита. 0 новых package dependencies,
  0 постоянных сервисов, 0 generic cache abstractions; один helper script.
- Не более 1 общего scanner image cache на совместимую identity/platform;
  1 daily scan job, 1 одновременно сканируемый проект.
- Если необходимы изменения Vuelta или неподдерживаемый импорт DB — остановить
  соответствующую часть и оформить upstream задачу; не обходить её Docker boundary.

## Verification

```bash
bash app/scripts/verify.sh
docker compose --project-directory app --env-file /dev/null run --rm --build test bats test/security-cache.bats
```

Новая Bats suite проверяет orchestration через stubs: два разных проекта и
повторный обход используют одинаковые scanner IDs/cache keys; cold preparation
ровно одна на identity; warm restore не вызывает build/pull; смена identity или
platform инвалидирует cache; повреждённый restore отвергается; ошибки одного
проекта не смешивают отчёты и не закрывают его Issues. Существующие DB tests
Vuelta не заменять тестами собственной реализации.

По согласованию пользователя от 2026-11-28 живая приёмка совмещается с
подключением следующего проекта: текущий пилот и новый проект сканируются
в одном workflow dry-run и повторном запуске. Отдельные синтетические test repos
не требуются. Записать scanner IDs, счётчики build/pull/cache hit, DB timestamp,
cache size и длительность. Второй проект не вызывает загрузку образа или DB
при пригодном общем cache. Второй run подтверждает image restore; отдельно
показать cache miss и обновление DB. Нельзя считать stubs доказательством
реальной экономии сети. Перед использованием Actions проверить официальные
cache limits и pin действий по immutable SHA; переполнение/eviction — явный miss.

## Implementation Steps

1. Сверить готовый SM-06c, approved Vuelta config и текущие scanner identities.
2. Вынести подготовку scanner assets перед последовательным обходом проектов.
3. Добавить проверяемый restore/save image cache и штатное повторное использование DB.
4. Добавить orchestration tests и провести холодную/тёплую workflow приёмку.
5. Записать границы повторного использования, метрики и поведение при cache miss.

## Execution Evidence — 2026-11-27

- План подтверждён пользователем; создана ветка
  `app: task/server-maintenance-shared-scanner-cache` от `main` (`b1f8eff`).
- Проверка зависимости SM-06c выявила блокер: её WIP-документ
  `03-10-26-app-07-vulnerability-scan.md` сообщает, что реализация ещё не начата.
  `git -C app ls-files .github/workflows scripts bin compose.yml` показывает
  только workflow Renovate, без `security-scan.yml` и approved scanner config.
- В `app/bin/mw` нет вызовов Vuelta и команды `security-sync`; существующий
  `cmd_scan` обрабатывает состояние CI/Renovate. Подготовку scanner assets
  пока некуда встроить: daily vulnerability run и его обработка reports/Issues
  должны появиться в SM-06c.
- Production-код не изменён; Verification и живая приёмка не запускались,
  evidence-only review не выполнялся. Замороженные разделы контракта сохранены.
- Возобновить после реализации SM-06c и появления approved machine config,
  pinned scanner identities и последовательного vulnerability scan workflow.
  Реализация SM-06c не включена в эту задачу.

### Dependency handoff — 2026-11-28

- Прежний implementation blocker снят: worker main `c51960f` содержит
  `security-scan.yml`, `security-sync`, `security-setup`, `security-fix`, approved
  config/bootstrap и pinned scanner binary. Обычный run `46081953154` успешен,
  daily scan включён для одного согласованного проекта. Это не заменяет
  положительную security lifecycle acceptance, оставшуюся в SM-06c/SM-06d.
- Binary теперь поставляется из постоянного private worker release
  `scanner-vuelta-39569c4` с тем же approved SHA256. При возобновлении использовать
  этот контракт; не возвращать временный upstream artifact как normal source.
- Текущий workflow использует отдельный matrix job на проект, а значит общий
  scanner cache ещё не реализован. Переход к одному последовательному runner
  остаётся результатом именно этой задачи; её Done When пока не выполнены.
- Владелец подтвердил сохранение routine settings. Искусственные уязвимости в
  подключённые приложения не добавлять. Для cache hit/miss использовать
  разрешённые read-only scans; stubs не выдавать за живую экономию сети.
- Следующая работа после настройки пилота — возобновить эту существующую задачу,
  затем выполнять onboarding по уже созданным fleet tasks. Реализация, новые
  ветки, workflow runs и review в рамках этой актуализации не запускались.

### Implementation resumption — 2026-11-28

- Пользователь подтвердил план словом «погнали». Штатный branch script возобновил
  существующую `task/server-maintenance-shared-scanner-cache`; fast-forward на
  `main` (`c51960f`) добавил готовую зависимость без изменения её реализации.
- Новый внешний факт для Change Budget: SM-06c вынес scan orchestration из
  `bin/mw` в `scripts/security-scan.sh`. Разрешённый путь заменён на фактический;
  численные лимиты и остальные замороженные требования сохранены. Изменены
  4 production-файла: workflow, security-scan.sh, security-cache.sh и один
  approved config security-scanner.json. Tests/документация вне лимита.
- Workflow сканирует registry последовательно на одном runner/daemon с общим
  machine config. Отдельный notification matrix выбирает прежние per-project
  routine credentials и отправляет по одному отложенному urgent reference;
  сканирование в notification jobs отсутствует. Routine settings не изменены.
- Trivy 0.72.0: Linux/amd64 manifest
  `sha256:c6e969c5662a546ad5de4a73c2a6b7a7c627f86d916903e175aa623af5b97ada`
  выбран из исходного approved index
  `sha256:cffe3f5161a47a6823fbd23d985795b3ed72a4c806da4c4df16266c02accdd6f`
  через `docker manifest inspect --verbose`. Package/image config используют
  одну identity. Approved binary/release и SHA256 не изменены.
- Реальный Docker 29.8.2/containerd показал: save/load отфильтрованного index
  теряет исходную digest identity. Поэтому архивируется именованный platform
  manifest, а исполнение/проверка всегда использует digest. Проверка без stubs:
  save → удаление только скачанного для эксперимента образа → load → inspect
  по version+digest дала Linux/amd64 и тот же manifest ID. Архив — 61 348 KiB.
  Это локальная проверка transport, не доказательство live workflow/network savings.
- Approved config прошёл `config validate --json` настоящим accepted Linux
  binary в Docker (checksum подтверждён, `valid:true`, warnings/errors пусты).
  Config копируется с mode 0600; machine socket повторно attested Vuelta.
- DB не экспортируется и не импортируется: accepted CLI не предоставляет
  поддерживаемого DB transport. Используются штатные volumes, freshness,
  integrity и locks Vuelta на одном runner. Новый runner получает свежую DB.
- Официальные GitHub cache limits проверены 2026-11-28:
  https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching
  — default 10 GB, default eviction после 7 дней без доступа, с возможностью
  иных настроенных лимитов. Eviction/cache service failure даёт cold miss.
  Actions закреплены immutable SHA; branch cache не заменяет main cache.
- Живые workflow runs не запускались: ожидаются два разрешённых тестовых
  репозитория, запрошенных у пользователя. Нет commit/push/deploy этой реализации,
  evidence-only review не выполнялся; он остаётся для отдельного lifecycle шага.
- Финальная локальная Verification после всех изменений:
  `bash app/scripts/verify.sh` — exit 0; ShellCheck, 113 Bats tests,
  строгие Renovate validators и 9 Node/config/workflow tests прошли.
  `docker compose --project-directory app --env-file /dev/null run --rm --build test bats test/security-cache.bats`
  — exit 0, 8/8. `git -C app diff --check` — exit 0.
  Stubs покрывают cold/warm, identity/platform invalidation, corruption и
  failed load, checksum rejection, общий config/ID/key, продолжение после
  partial первого проекта и отдельные reports. Это не live workflow acceptance.

### Acceptance handoff to onboarding — 2026-11-28

- Пользователь предложил проверить cache в рамках добавления нового проекта.
  Это новое требование меняет только площадку живой приёмки: текущий пилот плюс
  следующий разрешённый проект вместо двух отдельных синтетических repos.
- После readiness нового проекта выполнить один общий read-only workflow dry-run
  и повторный run. Подтвердить общую identity, отсутствие второго скачивания
  scanner/пригодной DB внутри run, восстановление image cache между runs,
  cold/miss и DB refresh; записать предусмотренные Verification метрики.
- Cache acceptance runs не пишут Issues и не запускают routines. Обычная
  onboarding/lifecycle acceptance остаётся отдельной частью fleet task.
- Локально проверенная cache implementation позволяет начать readiness и dry-run
  следующего onboarding; закрытие cache task и расширение fleet требуют живого
  evidence. Задача cache остаётся WIP; живые результаты пока не получены.
- Для согласованного onboarding implementation сохранена commit `app b5a6603`;
  branch main не изменён. Это позволяет включить dependency commit в изолированную
  onboarding branch и провести branch workflow acceptance перед публикацией.
  Формальное закрытие и единственный cache review ещё не выполнялись.
- Первый live branch run `46151214794` подтвердил cold prepare/save scanner
  image, но scan остановился до проектов: `Prepare the approved scanner before
  traversal`. Новый внешний факт: prepare получил custom Docker socket из setup
  action, а run phase использовала default socket. Минимальная правка передаёт
  тот же `MW_DOCKER_SOCKET` в scan step; добавлен workflow regression assertion.
  Affected renovate/config gate — exit 0, 9 tests. Исправление включено в
  onboarding branch; повторная live проверка запущена, результат ещё ожидается.
- Повторный run `46151701143` подтвердил warm image restore:
  `Cache restored successfully`, archive ~58 MB (60 919 979 B), helper
  `restore=true pull=0 build=0 platform=linux/amd64`. Socket fix работает:
  projects получают одну scanner identity/key, текущий пилот завершает scan.
  Новый private repo не удалось получить под SECURITY_TOKEN (HTTP 404), поэтому
  positive two-project scan/DB reuse пока не доказаны. Ожидается обновление
  владельцем доступа PAT; приёмку не подменять одним успешным пилотом.

## Done When

### Live evidence after owner access update — 2026-11-28

- Run `46154955759` — success: два проекта последовательно используют scanner
  ID `sha256:c6e969c5662a546ad5de4a73c2a6b7a7c627f86d916903e175aa623af5b97ada`
  и один cache key. Image restore успешен, archive 60 919 979 B,
  helper `restore=true pull=0 build=0`. Project durations — 65 s и 6 s.
  Reports раздельные; preflight/vulnerability succeeded в обоих.
- Run `46155215966` — повторный success с тем же worker branch snapshot.
  Исходная ошибка доступа снята владельцем; отдельная stack ambiguity нового
  проекта устранена его native `.vuelta.yaml` в repo-local readiness task.
- Успешные CLI reports не содержат DB UpdatedAt/download counters. Время
  второго проекта само по себе не считать доказательством нулевого DB network
  traffic. Native DB механизм не изменён; точный DB timestamp/counter evidence
  и единственный formal cache review пока не записаны. Задача не закрыта.
- Уточнение 2026-11-28: принятую Vuelta `39569c4` сверили по
  `internal/vulnscan/database.go`, `vulnscan.go` и `cmd/vuelta/scan.go`.
  Native lifecycle имеет нужные данные, но success Report/scanResult их не
  передают; failure capabilities раскрывают только ограниченную error metadata.
  По Stop condition создана отдельная upstream task в Vuelta workspace:
  `docs/backlog/todo/28-11-26-app-scanner-database-cache-evidence.md`.
  Полный контракт и frontmatter проходят оба strict validator для нового файла.
  Задача не запущена, Vuelta code/binary не менялись; DB telemetry/live acceptance
  этой worker-задачи приостановлены до upstream evidence. Прямого обхода native
  Docker boundary, чтения volume storage и выдуманных счётчиков нет.
- Upstream task запущена после подтверждения пользователя. Native acquisition
  теперь отдаёт ограниченные observations на package/built-image путях; четыре
  runtime/CLI файла, DB decisions не менялись. Локальные lint/test/race/build
  прошли; source `54132fa`, Linux CI `46164841035` — success, включая read-only
  fixtures и реальные repair acceptance. Старый worker pin пока сохранён.
  Полный CI log автоматическая проверка доступа отклонила из-за риска секретов;
  чтения/скачивания не было. Upstream бюджет до правки дополнен пятым production
  файлом (workflow) для отдельного JSON artifact только с DB observations.
  Run `46177576350` для `eeb74d3` ожидается; timestamp/counters до получения
  этого artifact не объявлять подтверждёнными. Чтение полных logs не повторять.
- Upstream завершил техническую приёмку: source `36ef129`, final Linux run
  `46178014473` — success; отдельный JSON artifact `15276227532` доказал cold
  `miss/1` и второй input `hit/0`, общий cache key `2bc65f44cf124f34` и UpdatedAt
  `2026-11-28T13:03:49.996234356Z`. Binary checksum проверен:
  `90eac47fc172d1890cd29734594320d478018bfd4ae0a9ebb4ad6d360638a2e7`.
  Один upstream review — `NO_BLOCKING_FINDINGS`; его WIP готов к явному закрытию.
  Это evidence из изолированных public fixtures, не из двух реальных worker
  проектов. Принятый worker binary/scanner pin пока прежний; нужны отдельное
  adoption и повторные two-project runs с новыми observations. Formal review
  этой worker cache task пока не запускался. Handoff — в private onboarding matrix.
- Upstream закрыт по явному `/complete-task`: Vuelta done record
  `docs/done/long/28-11-26-app-scanner-database-cache-evidence.md`, docs commit
  `d1c0cbd`, локальный app/main `36ef129`. Все четыре completion gate exit 0;
  прежний единственный review сохранён без второго прохода. Worker adoption
  ещё не выполнялся; исходный approved binary pin этой cache task не менялся.

- [x] Все команды Verification проходят; регрессии существующих CLI/workflow отсутствуют.
- [x] Два проекта используют одинаковый scanner image без отдельной сборки/загрузки на проект; это подтверждено живым run. — Evidence: successful runs `46154955759`, `46155215966`, shared ID/key and warm prepare pull=0/build=0.
- [x] Повторный run восстанавливает проверенный image cache; cold/miss/corruption/version/platform сценарии проверены.
- [x] DB повторно используется без потери freshness/integrity; ошибки и partial не закрывают Issues.
- [x] Нет исходников/секретов в cache, отдельные project reports и identities сохранены.
- [x] Нет подтверждённых blocker/high из одного evidence-only review; review выполнен ровно один раз.
- [x] Diff укладывается в Change Budget; нет новых production-сервисов или доступа к серверу.

## Related

- [Подключение stateless-парка](../../backlog/todo/27-11-26-app-server-maintenance-connect-stateless-fleet.md).
- [Подключение stateful-парка](../../backlog/todo/27-11-26-app-server-maintenance-connect-stateful-fleet.md).
- [Контракт поставки Vuelta](../../../../vuelta/docs/product/architecture/image-scan-live-acceptance.md).

### Worker adoption resumed — 2026-11-28

- User authorized adoption of upstream source `36ef129` (docs `d1c0cbd`), permanent worker release, checksum update and two real-project repeat dry-runs; closure remains separate.
- New external fact: the accepted binary installer pin is in `app/bin/mw`. Replace unused `compose.yml` budget path with `bin/mw` before adoption; the five-production-file limit and other frozen requirements remain unchanged.
- Onboarding worktree has existing changes in ROUTINE.md, ops/maintenance/onboarding.json, routine/setup.sh, test/setup.bats and test/stubs/docker; preserve them. Worker cache review has not yet run.

- Permanent worker release `scanner-vuelta-36ef129`: release ID `461795875`,
  Linux/amd64 asset ID `805692745`, 12,641,914 bytes. Local handoff binary,
  uploaded GitHub asset digest and freshly downloaded mirror all match SHA256
  `90eac47fc172d1890cd29734594320d478018bfd4ae0a9ebb4ad6d360638a2e7`.
  No upstream artifact lookup is used during normal worker installation.
- Adoption commit `app 93fd34c` updates installer, workflow and cache checksum
  pins, tests and scanner documentation. Bounded scanner preparation/project
  metrics accompany private report artifacts; only tar/checksum enter image cache.
  Merged into onboarding acceptance snapshot `6e0f148`; existing dirty files
  preserved (four unrelated content hashes unchanged, onboarding evidence not
  modified at merge). Acceptance branch published; main remains unchanged.
- Final adoption verification: `bash app/scripts/verify.sh` exit 0 (ShellCheck,
  113 Bats, strict Renovate validators, 9 config/workflow tests); explicit cache
  suite exit 0 (8/8); `git -C app diff --check` exit 0. Live dry-runs pending.

### Final live worker acceptance and review — 2026-11-28

- Both manual **dry-run=true** runs passed on the same onboarding snapshot
  `6e0f148fe628ee328de84f6ada59d9453907a190`: cold run `46180376567`, repeat
  `46180547712`. Each traversed the two approved real projects sequentially.
  No Issue writes or routine fire; notification job skipped. Reports remain
  separate and their input directories identify distinct repositories.
- Scanner identity remained Trivy 0.72.0 Linux/amd64 manifest
  `sha256:c6e969c5662a546ad5de4a73c2a6b7a7c627f86d916903e175aa623af5b97ada`.
  Both projects and runs share the exact image-cache key (config hash
  `dc68edf6b8d7997b5d761f377c1fdb7e83bfd0dbd8497b6724d7cac6e29ab4f1`,
  approved binary SHA256 above, platform and `scanner-oci-v1` storage contract).
- Cold preparation: restore=false, pull=1, build=0, 3 seconds.
  Repeat preparation: restore=true, pull=0, build=0, 4 seconds.
  Scanner archive: 61,041,152 uncompressed bytes in both runs. Existing earlier
  compressed artifact/cache sizes describe different transport layers.
  Per-project durations in traversal order: 49/5 seconds, then 65/5 seconds.
- Native DB observations in **each** run: first project `miss`,
  `download_attempts=1`; second project `hit`, `download_attempts=0`.
  Shared native DB key `7c4e69419e62304a`; scanner reference and UpdatedAt
  `2026-11-28T19:00:28.355904588Z` match. Both preflight/vulnerability stages
  succeeded; first project had findings, second was clean. Bounded JSON
  assertions verify the DB timestamp is within the approved 24-hour age.
- DB is not transported across runners: each fresh runner downloads the current
  DB once. Both acquired the same current DB snapshot. These runs prove fresh
  acquisition and in-run reuse; they do not simulate expiry on real projects.
  Expired-generation refresh, rejected invalid refresh, stale preservation,
  integrity/platform checks and acquisition locks remain covered by the accepted
  upstream database tests (source `36ef129`, successful CI `46178014473`).
  `download_attempts` means acquisition-command dispatches, not HTTP requests
  or transferred bytes; no claim of measured HTTP traffic/byte savings.
- Private artifacts: `15277906133` and `15277266731`. Local evidence and
  reproducible assertions: `~/.local/share/maintenance-worker/acceptance/2026-11-28/shared-scanner-cache/verify-evidence.sh`
  (exit 0), alongside per-run JSON summaries, adoption metadata and review.json.
  Private onboarding matrix updated without discarding existing evidence.
  No full CI logs or secret-like files were read. Four unrelated dirty file
  content hashes still match their pre-adoption values; all five dirty paths
  remain uncommitted in the onboarding worktree.
- One evidence-only review completed against the frozen contract, cumulative
  `c51960f..93fd34c` diff, executable gates and live artifacts. Separate initial
  decision: no intervention justified. Result: **NO_BLOCKING_FINDINGS**;
  zero findings/fixes, review count **1**. Do not repeat at closure without new
  external evidence; preserve this review record.
- Budget: exactly five production paths (workflow, scan script, cache helper,
  approved config, bin/mw), zero new package dependencies/services/generic
  abstractions. Archive contains only the approved image/checksum; preparation
  precedes project input; metadata and reports are excluded from the cache.
  Corruption, identity/platform change, failed load, checksum rejection, partial
  isolation and no Issue closure on failure passed the cache/worker suites.
- At the implementation handoff all Done When items had evidence; closure was
  deferred until the owner explicitly invoked `/complete-task`. Closure is recorded below.

## What Changed

- Daily scanning uses one runner/daemon and sequential registry traversal, with
  one approved Trivy image prepared before project inputs arrive.
- The image archive is checksum checked and pinned by identity/platform; native
  Vuelta owns DB age, integrity and locks. DB volumes stay within each runner.
- Permanent release `scanner-vuelta-36ef129` supplies the approved binary;
  installer, workflow and cache checksum pins agree. Bounded private metrics
  accompany separate reports; urgent notifications remain per project.

## Verification Evidence

Completion invoked explicitly on 2026-11-28. No production code changed after
review; existing implementation commits are listed above.

| Done When | Reproducible evidence |
|---|---|
| All gates pass | Completion rerun `bash app/scripts/verify.sh`: exit 0; ShellCheck, 113/113 Bats, strict Renovate validators and 9/9 config/workflow tests. Explicit Docker cache suite: exit 0, 8/8. |
| Two real projects share scanner | Runs `46180376567` and `46180547712`, same acceptance commit `6e0f148`, separate reports and identical scanner ID/key. |
| Repeat restore and invalidation | First run restore=false/pull=1/build=0; repeat restore=true/pull=0/build=0. Cache Bats cover corrupt restore, failed load, identity/platform invalidation and rejected binary checksum. |
| Native DB safety/reuse | Each live run has DB miss/1 then hit/0, matching key/image/UpdatedAt within 24 hours of run start. Accepted upstream tests cover expiry, rejected refresh, integrity and locks; worker Bats prove failure/partial cannot close Issues. |
| Cache isolation | Helper archives the single approved scanner before traversal; cache suite asserts exactly tar/checksum files. Reports stay separate; preparation metrics are outside the cached directory. |
| One review/no blocker or high | Original review.json: passes=1, source `93fd34c`, `NO_BLOCKING_FINDINGS`, no findings. Preserved without another review at closure. |
| Budget/no server access | Cumulative diff from `c51960f`: five production paths, zero dependencies/services/new abstractions; tests/docs excluded. No SSH or production access. |

Private reproducible evidence command:
`bash ~/.local/share/maintenance-worker/acceptance/2026-11-28/shared-scanner-cache/verify-evidence.sh`
— exit 0 again at closure; timestamps are checked against retained run metadata,
so the evidence remains replayable after the DB's wall-clock freshness window.
Full CI logs and secret-shaped files were not read.

`bash scripts/task-branch.sh finish app server-maintenance-shared-scanner-cache`
— exit 0, local merge `89b32de`, task branch deleted; app worktree clean.
The merge tree matches the reviewed implementation. At closure, remote main publication was deferred; the owner subsequently
authorized it explicitly, as recorded below. Onboarding worktree and its five pre-existing dirty
paths remain intact; the four unrelated file SHA256 values still match.

Workspace release-pin documentation is commit `4eb1418`; only this task's done
records and generated done index are staged in the final completion commit.


[Short summary](../short/27-11-26-app-server-maintenance-shared-scanner-cache.md)

## Publication — 2026-11-28

- Owner explicitly requested publication after task closure. Pre-deploy
  `bash app/scripts/verify.sh` passed again: ShellCheck, 113 Bats, strict config
  validators and 9 policy tests. Outgoing `origin/main..HEAD` diff inspected for
  secret/debug leftovers and weakened guards; diff check passed. No code changes
  or second task review were made.
- Pushed `app/main` from `c51960f` to `89b32de06ae585ec90467aa06ee4068db7813c65`;
  GitHub main SHA verified. Routine settings, registry and existing onboarding
  worktree changes were preserved. `SECURITY_SCAN_ENABLED` was already true
  and was not changed; subsequent daily runs use the published implementation.
- Post-publication main dry-run `46181815047` — **success**, exact SHA `89b32de`.
  The existing registered pilot reported clean with preflight/vulnerability
  succeeded; routine notification skipped. This main run covers the current
  registry; the two-project evidence remains in the branch runs above.
- Accepted binary installation/checksum, scanner preparation, trusted cache save
  and scratch cleanup succeeded. Main's initially cold image preparation used
  one pull, zero builds; cache entry `11250882940` now exists under
  `refs/heads/main`, 60,919,997 compressed bytes. DB was acquired once, key
  `7c4e69419e62304a`, UpdatedAt `2026-11-28T19:00:28.355904588Z`.
  The main JSON artifact is `15277614528`; curated publication evidence and
  reports are retained alongside the earlier private acceptance evidence.
- This verifies published worker/scanner execution; no new cloud routine session
  was started by this dry-run. Existing routine schedules and triggers were not
  changed.
