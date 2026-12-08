---
type: architecture
status: draft
created: 2026-10-03
area:
  - dependencies
  - renovate
  - vulnerabilities
  - automation
related_docs:
  - docs/product/architecture/verification-contract.md
  - docs/ideas/deploy-immutable-images.md
---

# Maintenance Worker

## Цель

Главная цель проекта, утверждена 2026-12-03. Всё остальное в документе подчинено ей.

Worker держит подключённые проекты и их Docker-образы на исправленных и свежих
версиях. Цикл из трёх шагов:

1. **Скан.** Ежедневно vuelta сканирует зависимости проекта по lockfile и Docker-образ:
   базовый образ и его ОС-пакеты.
2. **Задача.** Каждая причина обновления — одна GitHub Issue или PR с объяснением: что
   обновить, с какой версии на какую и зачем. Уязвимость и сломанный Renovate-PR дают
   Issue (CVE и severity, лог CI); плановое и major-обновление — PR Renovate с release
   notes, без отдельной Issue. Пакет даёт одну Issue и один fix-PR со списком всех своих
   CVE, образ — одну Issue на образ со списком CVE, а не Issue на пару CVE × пакет.
3. **Обновление.** Worker сам готовит PR: зависимости — Renovate или `vuelta fix`,
   образ — новый тег или digest базового образа в Dockerfile/Compose. Зелёный CI —
   merge автоматически, Issue закрывается.

Если тесты на обновлении красные или обновление нельзя сделать автоматически, Issue
получает `needs-human` с причиной и веткой, а владельцу приходит уведомление. Третьего
исхода нет: Issue либо закрыта, либо ждёт человека, и человек об этом знает.

Цель достигнута, когда на подключённых проектах:

- уязвимость с доступным исправлением в пакете или образе закрывается без ручной
  работы, если тесты зелёные;
- открытых Issues столько же, сколько реальных причин, а не сотни дублей;
- ни одна Issue и ни один PR не ждут человека молча: `needs-human`, major и зависший
  зелёный PR дают уведомление в течение суток.

«Обновление образа» — изменение в репо проекта и сборка в его CI. Выкладка на сервер
сюда не входит (см. «Не входит»). Claude routine — ускоритель, а не обязательный
шаг: если она чинит красный CI, PR идёт тем же путём, если нет — `needs-human`.
Задачи, которые не продвигают этот цикл (расширение парка проектов, деплой,
доказательства состояния сервера), ждут, пока цикл не заработает на уже
подключённых проектах.

Состояние ведётся в GitHub Issues: видно, в каком проекте что упало, и любую задачу можно продолжить локально с LLM.

## Сценарии

1. Плановое обновление прошло CI: patch и minor стабильных версий мержатся сами, major ждёт человека.
2. Плановое обновление сломало CI: Issue → routine чинит → fix-PR «bump + fix» → ручной merge.
3. Найдена уязвимость в пакете или образе: Issue → для high/critical с исправлением routine запускается сразу, остальные ждут недельного прогона → fix-PR (для образа — новый тег или digest базового образа) → успешные CI и rescan → автоматическое слияние.
4. Агент не справился или тесты красные: Issue получает `needs-human`, черновую ветку и ссылку на сессию, владельцу приходит уведомление; работа продолжается в браузере или локально через `claude --teleport`.
5. Обзор: `mw status` показывает, что где упало и что ждёт человека.
6. Подключение проекта: `mw add` проверяет готовность, создаёт лейблы и открывает onboarding-PR Renovate.

## Компоненты

| Компонент | Где работает | Что делает |
|---|---|---|
| Registry и CLI `mw` | приватный репо worker'а (`app/`) | список проектов, подключение, обзор, детерминированные шаги починки |
| Renovate (self-hosted) | GitHub Actions репо worker'а, ежедневно | PR с обновлениями в недельное окно проекта, merge зелёных |
| CI проекта | каждый подключённый репо | `scripts/verify.sh` на каждом PR |
| Скан уязвимостей | GitHub Actions репо worker'а, ежедневно | vuelta → Issues → запуск routine для срочных |
| Security automerge | GitHub Actions репо worker'а, каждые 30 минут (GitHub запускает раз в 8–10 часов) | слияние проверенных security fix-PR; живой запуск повторяет проход до 8 раз, пока работа в процессе; `mw publish` security fix-PR сразу запускает его через `workflow_dispatch` |
| Routine проекта | Claude cloud: раз в неделю в день проекта и по API | обход красных PR → Issues → починка → fix-PR |
| GitHub Issues | подключённые репо | состояние каждой задачи и аудит |

## Поток

```text
Renovate PR ──CI──┬─ зелёный: patch/minor stable → automerge; major → ждёт человека
                  └─ красный ──┐
vuelta (ежедневно) ─ находка ──┤
                               ▼
                   Issue (llm-fix) в репо проекта
                               │  routine: раз в неделю; срочные — сразу через API
                               ▼
               mw claim → bump (скрипт / vuelta fix) → verify
                               │ красный
                               ▼
                    Claude правит код → mw guard
                    ┌──────────┴──────────┐
                 зелёный               не вышло
                    ▼                     ▼
         fix-PR «bump + fix»     черновая ветка, needs-human,
         Fixes #N → CI → merge   ссылка на сессию → уведомление → человек
```

## Решения

1. **Задачи — GitHub Issues** в репо проекта, лейблы как состояние. Своих БД и UI нет.
2. **Фикс — отдельный PR «bump + fix»** от ветки Renovate в default branch. Renovate закрывает свой PR, когда обновление уже в default branch.
3. **Security fix-PR мержатся автоматически после успешных тестов**, включая исправления кода приложения. `mw publish` связывает успешные verify/rescan с конкретным SHA и target в комментарии к Issue. Отдельный worker проверяет это подтверждение, текущий CI и свежесть base, затем сливает PR с ожидаемым SHA. Routine никогда не сливает PR. Остальные LLM-PR остаются ручными.
4. **Обычные major тоже идут через LLM**, merge ручной. Для security fix-PR действует пункт 3 независимо от типа обновления; ограничения `mw guard` сохраняются.
5. **Агент — Claude cloud routine**, одна на проект: свой день недели, свои репо, API-триггер для срочных. Каждый прогон — чистая VM с Docker, вне машины разработчика. Детерминированные шаги — скрипты `mw`; Claude только правит код.
6. **Обнаружение — центральный обход**: routine первым шагом запускает `mw scan` по своим репо. В проектах нет своей логики заведения Issues.
7. **Renovate — self-hosted** в GitHub Actions приватного репо worker'а, только по репо из registry. Новые PR — в недельное окно проекта, merge зелёных — на любом ежедневном прогоне: на приватных репо GitHub Free нет защиты веток, поэтому Renovate мержит сам.
8. **Уязвимости — vuelta**, единственный источник: пакеты и ОС-пакеты образов. Security-PR Renovate выключены. Внутри routine исправление сначала делает `vuelta fix`, Claude подключается, только если verify красный. Доработка vuelta — задачи `project: vuelta` этого workspace (код `vuelta/`, кампания — `docs/done/long/03-10-26-vuelta-vulnerability-focus.md`).
9. **Python — `uv.lock`**: все зависимости, включая транзитивные, закреплены и меняются только через PR.
10. **Ритм**: каждый проект раз в неделю в свой день; уязвимости — ежедневно, high/critical с исправлением — сразу.
11. **Код worker'а — приватный репо `app/`** в этом публичном workspace. В docs нет имён приватных проектов; список проектов — только в registry.
12. **Готовность проекта — условие подключения**: CI вызывает `scripts/verify.sh`, verify работает в Docker и без секретов (фиктивный env, как в CI), есть lockfile. Для web/API-проектов в verify желательны smoke-проверки (например, `GET /` → 200).

## Политика Renovate

- patch и minor для версий ≥ 1.0 — automerge при зелёном CI; minor в 0.x — как major.
- major — отдельные PR без automerge.
- non-major — одним PR на репо за неделю: меньше прогонов CI.
- `minimumReleaseAge: 3 days`.
- major stateful-образов (postgres, mysql, mariadb, mongo, redis, valkey) — без automerge и без LLM, только ручное решение.
- rebase только при конфликте; lock file maintenance — в окно проекта.
- lock file maintenance npm — automerge при зелёном CI: у него нет даты релиза, поэтому
  проверка возраста в Renovate не требует её (`timestamp-optional`), а 3 дня соблюдает сам
  npm через `--before`. uv и другие lockfile — ручной merge: возраст там не проверяется.
- Обновляются npm, `pyproject.toml` с `uv.lock`, Dockerfile, Compose, GitHub Actions.
- Dependency Dashboard включён; security-PR (`vulnerabilityAlerts`) выключены.

## Жизненный цикл Issue

Лейблы типа: `dependency-update`, `security`. Служебный: `auto-generated`.

| Состояние | Лейбл | Кто ставит |
|---|---|---|
| в очереди | `llm-fix` | `mw scan`, скан уязвимостей |
| в работе | `llm-in-progress` и комментарий с сессией и временем | `mw claim` |
| ждёт merge | `fix-proposed` | `mw publish` |
| нужен человек | `needs-human` + уведомление владельцу | `mw publish`, `mw scan`; уведомление — Maintenance alerts |
| нет исправления | `no-fix` | скан уязвимостей |

Переходы:

- fix-PR смёржен → Issue закрывается через `Fixes #N`;
- Renovate-PR позеленел, смёржен или закрыт, а fix-PR нет → `mw scan` закрывает Issue как неактуальную;
- уязвимость больше не находится → Issue закрывается;
- `llm-in-progress` дольше 6 часов → снова `llm-fix`, счётчик попыток +1; после 2 попыток → `needs-human`;
- сбой инфраструктуры (лимит подписки, Docker, сеть) → обратно в `llm-fix`, тот же счётчик;
- fix-PR закрыт без merge или красный в CI → `needs-human`.

Дубли исключает скрытый ключ в теле Issue: для Renovate — репо и ветка `renovate/…` (не номер PR: Renovate может пересоздать PR), для уязвимостей пакетов — репо, scope и пакет, для образа — репо и scope образа.

Уязвимости одного пакета в одном scope дают один Issue `Security: <N> vulnerabilities in <package>`
со списком CVE и максимальной severity. Метка `llm-fix`, если исправление есть хотя бы у
одной CVE. `mw security-fix` передаёт vuelta каждую такую CVE, `mw guard` требует, чтобы
после fix пропали все они; CVE без исправления следующий полный скан откроет как `no-fix`.
Полный отчёт закрывает прежние Issues «одна CVE пакета» как `not_planned` с комментарием
«superseded by #<group>». Issue в `llm-in-progress`, `fix-proposed` или `needs-human`
доходит свой fix-flow в прежнем формате, а `mw claim` группы ждёт его завершения.

Image-находки одного scope дают один Issue `Security: <N> findings in <image>` со
списком пар CVE × пакет и максимальной severity; срочный запуск routine он не вызывает,
лечение — у владельца образа. Список в теле ограничен размером Issue, остаток
считается в `omitted`. Полный отчёт того же scope закрывает прежние Issues
«одна находка образа» как `not_planned` с комментарием «superseded by #<group>»;
неполный отчёт ничего не закрывает.

Для Docker в корне и npm во вложенной папке worker registry допускает явные
`scan_targets`: стабильный ID, относительный path и ожидаемый stack/manager.
Отсутствующая настройка сохраняет прежний неявный root. Один checkout и общий
scanner/config/DB обслуживают последовательные цели; отчёт и package scope
изолированы по target ID. Docker-only отчёт не разрешает закрытие package Issues.
Root keys, номера Issues, attempts и lease сохраняются. Закрытие требует полного
повторного скана той же цели с подтверждёнными входами.

Новые source Issues содержат target identity, но исполнение берёт путь только
из registry. Symlink/unsafe/missing targets и drift блокируют fix/guard.
Git и полный verify остаются от корня репо; перед PR обязателен полный rescan
выбранной package-цели с отсутствующим ID/alias и package. Image remediation —
обновление тега или digest базового образа в репо через обычный PR с verify;
выкладку нового образа делает владелец деплоя. Приёмка — реальная native scan/fix/rescan fixture и
dry-run подключённого проекта без Issue writes и routine trigger.

## Проверки перед fix-PR

Агент не решает, что задача выполнена. Перед PR `mw guard` сам проверяет:

- `scripts/verify.sh` проекта зелёный;
- целевая версия зависимости не откатилась;
- не тронуты `.github/workflows/`, `renovate.json`, `scripts/verify.sh`; тесты не удалены и не отключены;
- дифф не больше 15 файлов, не считая lock-файлов; больше — `needs-human` с черновой веткой.

Для security fix-PR после публикации `mw security-automerge` проверяет: открытый security Issue в `fix-proposed`, PR из того же репо и ветки `claude/mw-<N>` в текущую default branch, подтверждение публикации от автора PR для точного SHA/Issue/target, успешные check runs и GitHub Actions suites и последние commit statuses. Пустые, pending, skipped, cancelled, failed и недоступные проверки не разрешают merge. Default branch должна входить в проверенный коммит; отставшую ветку worker обновляет через GitHub update-branch с ожидаемым head SHA, при конфликте только пишет `update_conflict` в лог. Подтверждение публикации переходит на новый head, только если над опубликованным SHA лежат одни подписанные GitHub merge-коммиты с default branch; тот же или следующий запуск сливает его после зелёного CI. Живой запуск повторяет полный проход до 8 раз с паузой 240 секунд, пока в проходе было слияние, обновление ветки или `ci_pending` (CI идёт на head моложе 60 минут, ничего не упало); dry-run делает один проход. Успешный `mw publish` security fix-PR сразу запускает живой `Security automerge` через REST `workflow_dispatch` в репо worker (`MW_WORKER_REPO`), поэтому PR сливается примерно через время CI, а не ждёт расписания; ошибка запуска даёт только предупреждение, расписание остаётся запасным путём. Живой запуск любого происхождения требует `SECURITY_AUTOMERGE_ENABLED == true`, ручной dry-run разрешён всегда. Перед merge worker повторно читает SHA/base и eligibility. GitHub получает ожидаемый head SHA; защита ветки и обязательные reviews не обходятся. До включения защиты ветки остаётся узкое окно гонки с обновлением base после последнего чтения. Старые PR без подтверждения требуют повторной публикации через `mw publish`. Остальные fix-PR сливаются вручную.

## Подключение проекта

`mw add` проверяет готовность и печатает, чего не хватает: CI вызывает `scripts/verify.sh`, есть lockfile, известна default branch. Затем создаёт лейблы, записывает проект в registry и открывает onboarding-PR с `renovate.json`.

Вручную остаётся одно — создать routine проекта (claude.ai или `/schedule`): день недели, репо проекта, репо worker'а и, если есть, workspace-репо проекта для контекста агента. API-токен routine сохраняется секретом в репо worker'а. Программного API для создания routines нет.

## Ручной режим

- `mw status` — сводка по всем проектам: Issues по состояниям, красные Renovate-PR, открытые fix-PR.
- `mw doctor [<project>]` — только чтение: подключён ли проект полностью (registry, `projects/<name>/`, CI, `renovate.json`, лейблы, секрет и переменная рутины, schedule, heartbeat); строки `ok|fail|wait|skip` с `next:` под каждым `fail`, exit `0`/`1`/`3`.
- Issue `needs-human` содержит причину, черновую ветку и ссылку на сессию. Сессию можно продолжить в браузере или забрать в терминал: `claude --teleport <id>` в чистом checkout репо, удобнее в отдельном worktree.
- Requeue такой Issue (`needs-human` → `llm-fix`) начинает ветку заново. Если на remote уже есть черновая `claude/mw-<n>`, не предок новой работы, `mw publish` без force добавляет merge-коммит с файлами новой работы и старой веткой вторым родителем: push идёт fast-forward, SHA старой ветки попадает в комментарий Issue.

## Известные риски

- **main не защищён.** На приватных репо GitHub Free нет правил веток, а routine пушит от имени владельца без подтверждений. По ошибке или через prompt injection агент может запушить прямо в main. Принято для пилота; перед подключением остальных проектов — пересмотр (GitHub Pro и отдельный machine-аккаунт для routine).
- **Недоверенный ввод**: release notes в PR, логи CI, код пакетов. Смягчение: агент без секретов, `mw guard`, ручной merge, `minimumReleaseAge`.
- **Routines и API-триггер — research preview**: поведение и лимиты могут меняться.
- **Расход ресурсов**: прогоны routine тратят лимит подписки; Renovate, скан и CI — минуты Actions (на Free 2000 в месяц на приватные репо).
- **Ограничения облака**: GraphQL через прокси урезан, поэтому скрипты используют только REST (`gh api`); routine видит только подключённые к ней репо.

## Крайние случаи

| Ситуация | Обработка |
|---|---|
| Flaky-тест | один перезапуск упавших jobs до заведения Issue |
| Default branch уже красная | одна Issue «default branch сломана» на репо вместо Issue на каждый PR |
| Renovate обновил или пересоздал PR, вышла новая версия | ключ — ветка Renovate, Issue обновляется |
| Group-PR с несколькими пакетами | в Issue перечислены все пакеты; виновника ищет агент |
| Агент ничего не изменил, verify зелёный | перезапуск CI Renovate-PR; снова красный — `needs-human` |
| Агент откатил версию, тронул CI, тесты или `renovate.json` | `mw guard` не пускает в PR → `needs-human` |
| Конфликт в lockfile у fix-PR | `needs-human`, на старте без авто-rebase |
| Одна поломка в нескольких репо | на старте отдельные Issues; позже — подсказка из уже смёрженного фикса |
| Verify требует секретов | verify без секретов — условие подключения |

## Расширяемость

Поток «обнаружение → Issue → routine → проверки → PR → CI» не привязан к Renovate, языку, пакетному менеджеру и проекту. Позже в него можно подать другие источники: падения scheduled jobs, ошибки сборки образов, ошибки прода.

## Не входит

- деплой и доступ к серверам: система никогда не обновляет прод напрямую (идея — `docs/ideas/deploy-immutable-images.md`);
- собственные UI, БД, scheduler и Kubernetes;
- несколько LLM на одной задаче;
- automerge LLM-PR, не связанных с security Issue.

## Порядок внедрения

1. Workspace под проект.
2. Репо worker'а, registry и `mw add/list/remove`.
3. Self-hosted Renovate и общий preset.
4. Подготовка пилотных проектов — задачи в их workspace'ах: CI вызывает `verify.sh`, verify без секретов, `uv.lock`.
5. Красные Renovate-PR → Issues, жизненный цикл, `mw status`.
6. Починка в routine: skill и `mw claim/guard/publish`.
7. Ежедневный скан уязвимостей — после фаз 1–2 задачи vuelta.
8. Пилот на 2–3 проектах; пересмотр рисков и automerge LLM-PR.

Задачи для пунктов 1–3 и 5–7 лежат в `docs/backlog/todo/`, номер пункта стоит в имени файла задачи; пункт 4 — в workspace'ах проектов.

## Путь к цели (с 2026-12-03)

Пункты 1–7 выполнены, но цикл из раздела «Цель» не замкнут. Порядок работ:

1. Уведомления: Maintenance alerts включены 2026-12-03; heartbeat routines — в задаче 06;
   `03-12-26-app-01-maintenance-alerts-activation`.
2. Одна Issue на образ — `03-12-26-app-02-security-group-image-findings`.
3. Образ обновляется PR, старые image Issues закрываются — `03-12-26-app-03-image-base-update-flow`.
4. База Trivy в облачной routine — выполнено (`03-12-26-app-04-routine-scanner-ca-adoption`);
   `vuelta fix` в облачной routine доходит до fix-PR — `03-12-26-app-04b-routine-vuelta-fix-environment`.
5. Lock file maintenance с automerge — выполнено для npm, uv остаётся ручным
   (`03-12-26-app-05-renovate-lockfile-automerge`).
6. Папка настроек каждого проекта и новые промпты routines — `03-12-26-app-06-project-settings-folders`.
7. Уведомления о PR Renovate и fix-PR, ждущих человека — `03-12-26-app-07-alerts-pr-awaiting-human`.
8. Приёмка цели живыми данными — `03-12-26-app-08-goal-acceptance`; после неё
   размораживаются задачи из `docs/backlog/frozen/`.

В `docs/backlog/todo/` лежат только задачи этого пути. Всё остальное (подключение
остальных проектов, доказательства деплоя, сквозная приёмка SM-06d, Bun, мелкие
баги вне цикла) лежит в `docs/backlog/frozen/`. Причина заморозки каждой задачи
записана в `docs/backlog/frozen/README.md`. Задачи ждут, пока критерии цели не
выполнены на подключённых проектах.
