---
type: done_long
status: done
project: app
created: 2026-12-05
area:
  - alerts
related_code:
  - app/scripts/maintenance-alerts.sh
  - app/.github/workflows/maintenance-alerts.yml
  - app/test/maintenance-alerts.bats
  - app/test/renovate.cjs
  - app/AGENTS.md
source:
  kind: discussion
related_docs:
  - docs/runbook-prod.md
  - docs/product/architecture/maintenance-worker.md
---

**Commits:**
- app `8456105` — "feat: deliver maintenance alerts to Telegram topics"
- workspace `321e679` — "docs: describe Telegram maintenance alert delivery"


# Напоминания Maintenance alerts в Telegram, по темам проектов

**Status:** done
**Last checked:** 2026-12-05

## Goal

Владелец получает каждое новое напоминание и каждую смену причины в Telegram-группе,
в теме своего проекта. Упоминания в GitHub больше не шлются, а incident Issues в
worker-репо остаются тихим состоянием для дедупликации.

## Context

- 2026-12-05 владелец сказал, что GitHub-уведомления не смотрит. Поэтому сейчас ни один
  канал не выполняет критерий цели «ни одна Issue и ни один PR не ждут человека молча».
- Владелец выбрал группировку темами: Telegram-группа с включёнными темами (forum),
  одна тема на проект из registry и тема `worker` для инцидентов самого worker.
  Локальные задачи в `~/Documents/dev` отложены.
- `alerts_reconcile` в `app/scripts/maintenance-alerts.sh` создаёт Issue с `@recipient`
  на новый инцидент, пишет комментарий с `@recipient` при смене причины, а при recovery
  пишет комментарий без упоминания и закрывает Issue. Маркеры `mw:alert` и
  `mw:transition` — это состояние дедупликации. Писать их продолжает job token.
- Тема для инцидента: `repo` из registry даёт имя проекта. Для `type=routine` проект
  берётся из `subject`. `workflow` и `delivery-test` идут в тему `worker`.
- Bot API: `sendMessage` с `chat_id`, `message_thread_id` (тема), `text`,
  `disable_notification`. Токен стоит в пути URL (`/bot<token>/`), поэтому заголовком
  его не передать.
- Прецедент: `scripts/security-scan.sh` уже вызывает `curl` только в Actions-пути и
  держит секрет вне argv. Сейчас `app/AGENTS.md` перечисляет runtime-зависимости `mw`
  без `curl`. Это исключение для доставки в Actions нужно записать там.
- Предположение: recovery шлётся в тему тихо (`disable_notification: true`), чтобы
  владелец видел, что вопрос закрыт. Новый инцидент и смена причины шлются со звуком.
- Предположение: конфигурация не секретная и лежит в Actions-переменных:
  - `TELEGRAM_CHAT_ID` — id группы;
  - `TELEGRAM_TOPICS` — JSON `{"<project>":<thread_id>,…,"worker":<thread_id>}`.

  Токен хранится только в Actions-секрете `TELEGRAM_BOT_TOKEN`. Владелец кладёт его сам
  через `gh secret set` и в чат его не вставляет.

## Non-goals

- Не менять сбор инцидентов, причины, пороги, ключи дедупликации и формат маркеров.
- Не добавлять локальный канал (задачи в `~/Documents/dev`), email или другие мессенджеры.
- Не трогать `RENOVATE_TOKEN`, его права и шаг сбора `--collect-projects`.
- Не менять automerge, routines и registry.

## Invariants

- Токен бота не попадает в argv, логи, Issue, снимок и дифф. `curl` получает URL
  через `--config -` из stdin.
- Каждый incident Issue остаётся одним на ключ. Повтор той же причины ничего не шлёт.
  Новый head или попытка дают новый ключ и одно сообщение.
- Сначала Telegram, потом запись в GitHub. Если отправка не удалась, маркер не пишется,
  а следующий запуск повторяет попытку. Потеря сообщения недопустима, повтор после
  сбоя записи допустим.
- В сообщение попадают только проект, тип, номер, код причины, ссылка на источник и
  фиксированный текст действия. Текст Issue и PR остаётся данными.
- Dry-run делает ноль записей и ноль отправок. Ошибка API не разрешает recovery.
- `--test-incident`/`--test-recovery` трогают только delivery-test инцидент и шлют
  только в тему `worker`.
- Неполная конфигурация (нет токена, чата или темы для любого проекта из registry либо
  для `worker`) останавливает reconcile до первой записи.

## Change Budget

- Не больше 2 production-файлов: `app/scripts/maintenance-alerts.sh`,
  `app/.github/workflows/maintenance-alerts.yml`. Тесты, `app/AGENTS.md` и runbook не
  считаются.
- Без новых зависимостей: `curl` уже есть на runner и используется в Actions-пути.
- Без новых абстракций, кроме одной функции отправки, которую требуют тесты.

## Verification

```bash
bash app/scripts/verify.sh
app/bin/mw maintenance-alerts --dry-run
```

Новые bats-тесты в `app/test/maintenance-alerts.bats` используют stub `curl`, который
пишет запросы в лог:

- новый инцидент даёт одно сообщение в тему своего проекта и Issue без `@`;
- повтор ничего не шлёт;
- смена причины даёт одно сообщение;
- recovery даёт одно тихое сообщение;
- `workflow` и `delivery-test` уходят в тему `worker`, routine — в тему проекта;
- сбой `curl` даёт ноль записей в GitHub и ненулевой код, а повторный запуск шлёт снова;
- нет темы для проекта из registry — reconcile падает до первой записи;
- dry-run даёт ноль вызовов `curl`;
- токена нет ни в логе `gh`/`curl` argv, ни в выводе.

`test/renovate.cjs` проверяет workflow:
- секрет `TELEGRAM_BOT_TOKEN` и переменные передаются только в шаг reconcile;
- шаг сбора токен бота не видит.

## Done When

- [x] Команды из `Verification` проходят, все новые тесты есть.
- [x] Владелец создал бота, группу с темами и положил секрет и переменные. Runbook
      описывает эти шаги без значений.
- [x] `delivery-test` после деплоя приходит в тему `worker`, повтор не шлёт ничего,
      `test-recovery` присылает тихое сообщение. Владелец подтвердил получение.
- [x] Плановый reconcile после деплоя шлёт по одному сообщению на открытые инциденты в
      темы их проектов и не пишет `@` в GitHub. Номера run хранятся в приватном репо.
- [x] Раздел «Maintenance notifications in GitHub» в `docs/runbook-prod.md` и
      `app/AGENTS.md` (исключение для `curl`) обновлены.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Дифф в пределах `Change Budget`.

## Implementation Steps

1. Функция отправки: JSON собирается через `jq`, URL с токеном идёт в `curl --config -`,
   ответ проверяется на `ok:true`.
2. В `alerts_reconcile` вместо `@recipient` перед каждой записью Issue/комментария шлётся
   сообщение в тему. Recovery шлёт тихое сообщение.
3. Проверка конфигурации в `cmd_maintenance_alerts` рядом с delivery-гейтами.
4. Workflow: секрет и переменные передаются только в шаг reconcile.
5. Тесты, runbook, `app/AGENTS.md`. Деплой и delivery-test по runbook.

## Related

- Предыдущая задача: `03-12-26-app-07-alerts-pr-awaiting-human`.
- Активация alerts: `03-12-26-app-01-maintenance-alerts-activation`.

## Verification Evidence

- `bash app/scripts/verify.sh` → `OK: all configured gates passed`; bats 262 ok, из них
  alerts 25/25 (новые: Telegram-доставка, сбой и повтор, маршрутизация тем, пробелы
  конфигурации, отсутствие токена в argv/логах/выводе); workflow-тесты 17/17.
  Мутационная проверка: поломка тихого recovery и маршрутизации валит тесты 1 и 3.
- `app/bin/mw maintenance-alerts --dry-run` → exit 0, ноль записей и отправок.
- Деплой `ef8d4df` в `main`; dry-run в Actions → `success`, печатает темы.
- delivery-test → одно сообщение в теме `worker`, подтверждено владельцем; повтор →
  ноль сообщений; test-recovery → `success`, тестовая Issue закрыта.
- Ручной reconcile после деплоя (по решению владельца вместо ожидания cron, который
  GitHub запускает примерно раз в 9 часов) → `success`, 12 инцидентов, ни одного `@`;
  владелец подтвердил 10 сообщений в теме `sudoku` и 2 в `truv-landing`.
  Run ID и номера Issues — в приватном репо.
- Review pass: `NO_BLOCKING_FINDINGS`. Production-файлов в диффе 2 из 2.

[Short summary](../short/05-12-26-app-07b-alerts-telegram-delivery.md)
