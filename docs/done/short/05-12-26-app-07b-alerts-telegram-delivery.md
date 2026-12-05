---
type: done_short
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

# Напоминания Maintenance alerts в Telegram, по темам проектов

**Commits:**
- app `8456105` — "feat: deliver maintenance alerts to Telegram topics"
- workspace `321e679` — "docs: describe Telegram maintenance alert delivery"

## What Changed

- Новый инцидент, смена причины и recovery уходят сообщением в Telegram-группу, в тему
  проекта (`worker` — для workflow и delivery-test). Recovery — тихое сообщение.
  Сообщение отправляется до записи в GitHub; сбой отправки не пишет ничего.
- Incident Issues в worker-репо больше не содержат `@`-упоминаний и остаются тихим
  состоянием дедупликации. Гейт получателя заменён проверкой `TELEGRAM_BOT_TOKEN`,
  `TELEGRAM_CHAT_ID` и `TELEGRAM_TOPICS` (тема > 1 для каждого проекта и `worker`).
- Токен передаётся в `curl` конфигом через stdin; секрет и переменные видит только шаг
  reconcile. `app/AGENTS.md` фиксирует исключение для `curl` в Actions.
- Разовая миграция: 13 открытых инцидентов, о которых сообщали только упоминания,
  переведены в `mw:legacy-alert` и закрыты; reconcile открыл их заново с доставкой.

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

---
[Full plan](../long/05-12-26-app-07b-alerts-telegram-delivery.md)
