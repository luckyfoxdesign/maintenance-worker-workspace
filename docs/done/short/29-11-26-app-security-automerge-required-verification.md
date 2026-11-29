---
type: done_short
status: done
project: app
created: 2026-11-29
area:
  - verification
  - readiness
related_code:
  - app/bin/mw
  - app/scripts/security-automerge.sh
  - app/scripts/security-verification.sh
  - app/scripts/check-security-readiness.sh
  - app/ops/maintenance/security-readiness.json
  - app/registry.json
related_docs:
  - docs/runbook-prod.md
  - docs/product/architecture/verification-contract.md
source:
  kind: discussion
---

# Перед automerge требовать именно проверки приложения и учитывать их покрытие

**Commits:**
- app `dd3f7e2` — "feat: require trusted full verification for security automerge"
- app `0fb6cd2` — "Merge task/security-automerge-required-verification"
- workspace `bdeabe7` — "docs: document required security verification"

## What Changed

- Automerge для настроенных repo требует полный успешный verify на текущем head SHA: trusted workflow, актуальная попытка, jobs и реально выполненный verify step. Посторонний зелёный CI больше не заменяет эту проверку.
- Добавлены read-only acceptance, проверка private matrix и регрессии отказов. Матрица охватывает оба зарегистрированных repo: пять подтверждённых сценариев, один пробел покрытия и явные unknown для deploy/rollback с владельцами и существующими задачами.
- Настроен один принятый пилот; legacy behavior сохранён. После закрытия отдельно разрешённая публикация доставила `0fb6cd2` в worker main; production операции не выполнялись.

## Verification Evidence

- Полный app gate: ShellCheck, 185 Bats и 12 Renovate policy checks — PASS. Отдельные 13 verification tests, readiness checker и automerge dry-run — PASS; dry-run без записей и без подходящих security candidates.
- Native read-only acceptance подтвердила exact-head workflow/run/attempt/jobs пилота; metadata сохранены приватно. Реальное security слияние и deploy/rollback не заявляются проверенными.
- Единственный review: `NO_BLOCKING_FINDINGS`, повторно использован при completion. После удаления одной пустой EOF-строки fixture прошли затронутые 26 тестов и Docker ShellCheck; runtime behavior не менялся.
- Workspace strict gate и staged-path guards прошли. Бюджет: 6 production/config, 4 test/support, 3 implementation docs/maps; без зависимостей и изменений приложений.
- Публикация: свежий pre-deploy gate прошёл; native Actions dry-run `46261427826` завершился success на опубликованном SHA, с явным `dry-run=true`. Реальное security слияние и Actions-доступ к required-workflow API без подходящего кандидата этим запуском не доказываются.

---
[Full plan](../long/29-11-26-app-security-automerge-required-verification.md)
