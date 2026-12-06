---
type: done_long
status: done
project: app
created: 2026-12-05
area:
  - security
  - automerge
related_code:
  - app/scripts/security-automerge.sh
  - app/test/security-automerge.bats
source:
  kind: observation
related_docs:
  - docs/runbook-prod.md
---

**Commits:**
- app `cebc233` — "fix: read security automerge CI from Actions runs"
- app `6b74402` — "Merge task/security-automerge-check-runs-pat"


# Security automerge молча пропускает PR: fine-grained PAT не читает check runs

**Status:** done
**Last checked:** 2026-12-06

## Goal

Security automerge в приватных подключённых репо видит реальный результат CI
кандидата. Если CI прочитать нельзя, это видно как сбой, а не как тихий пропуск.

## Context

- 2026-12-05, задача `03-12-26-app-07-alerts-pr-awaiting-human`. Maintenance alerts
  с `RENOVATE_TOKEN` (fine-grained PAT) получили
  `Resource not accessible by personal access token (HTTP 403)` на
  `repos/<repo>/commits/<sha>/check-runs` в приватном репо. Runbook сам пишет, что
  Checks не входит в права fine-grained PAT. Alerts перешли на Actions runs, токену
  добавлено право Actions: Read.
- `security_merge_ci` в `app/scripts/security-automerge.sh` тем же `RENOVATE_TOKEN`
  читает `check-runs` и `check-suites`. Оба endpoint требуют Checks. Любая ошибка даёт
  `reason=ci_incomplete; skip`, и run завершается `success`. Если 403 подтвердится,
  ни один security PR в приватном репо не смёржится, и никто об этом не узнает.
- Логи последних 10 запусков `security-automerge.yml` (с 2026-11-29 по 2026-12-05):
  только `reason=policy_selected`, до `security_merge_ci` не дошёл ни один кандидат.
  Дефект пока латентный, сработавших пропусков нет.
- Не подтверждено: 403 видели на check-runs в alerts. На check-suites его не проверяли.
- Гейт также требует `app.slug == "github-actions"` у check runs и suites. Actions runs
  отдают ту же информацию (workflow run = check suite от github-actions).

## Non-goals

- Не ослаблять гейт: missing, pending, skipped, cancelled и failed по-прежнему блокируют merge.
- Не менять policy-режимы (`verified`, `dependencies-only`, `manual`) и eligibility Issue/PR.
- Не трогать Maintenance alerts.

## Invariants

- Merge только при успешном CI на точном head SHA, повторно прочитанном перед merge.
- Неполные или усечённые ответы API никогда не разрешают merge.
- Ошибка чтения CI не выглядит как «CI ещё не готов». Она видна в выводе run как
  отдельная причина (`ci_unreadable`) или роняет run, чтобы сработал workflow-alert.

## Change Budget

- Не больше 1 production-файла: `app/scripts/security-automerge.sh`. Тесты и runbook
  не считаются.
- Без новых зависимостей и абстракций.

## Verification

```bash
bash app/scripts/verify.sh
```

Тесты в `app/test/security-automerge.bats`:

- успешные Actions runs на head SHA при успешных statuses разрешают merge;
- failed, pending и missing runs, а также чужой SHA блокируют merge;
- 403 или неполная пагинация дают ненулевой код или `ci_unreadable`, но не тихий skip.

## Done When

- [x] Тесты из `Verification` проходят, существующие гейты automerge не ослаблены.
- [x] Ручной запуск `security-automerge.yml` после деплоя проходит без 403 на чтении CI
      (вывод run, номер в приватном репо).
- [x] Runbook («Security PR Automerge») описывает источник CI и нужное право Actions: Read.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task`.
- [x] Дифф в пределах `Change Budget`.

## Progress (2026-12-05)

- Commits: app `cebc233` — "fix: read security automerge CI from Actions runs"
  (merged to `main` as `6b74402`, pushed = deployed); workspace `f5907f6` —
  "docs: describe security automerge CI source and Actions read".
- `bash app/scripts/verify.sh`: exit 0, bats 258/258, lint and renovate checks green.
- Review pass (ran once): one `high` fixed — a workflow run is ~14 KB, so ≥10 runs
  on a head SHA exceeded Linux's 128 KB argv limit for `jq --argjson` and gave
  permanent `ci_unreadable`. Fix: project runs to `{id,head_sha,status,conclusion}`;
  regression test "security automerge reads Actions runs larger than one argv string"
  failed before the fix, passes after. No other findings.
- Done When item 2, not yet evidenced: dry-run `security-automerge.yml` run
  47571280685 on `6b74402` — `success`, no 403, but only `reason=policy_selected`;
  no candidate reached the CI read. Indirect: alerts run 47568425479 (same
  `RENOVATE_TOKEN`, same `actions/runs?head_sha=` endpoint) succeeded.
  Owner decision 2026-12-05: keep the task open until a real security PR reaches the
  CI read without `ci_unreadable`; record that run number, then `/complete-task`.
- Observation outside this contract: `ci_check` in `app/bin/mw` still reads
  `commits/<sha>/check-runs`; with a fine-grained PAT it would hit the same 403.

## Verification Evidence

- Тесты: `bash app/scripts/verify.sh` на `main` `637f211` (2026-12-06) →
  `OK: all configured gates passed`; на `6b74402` (2026-12-05) bats 258/258. Гейты не
  ослаблены: failed/pending/missing runs и чужой SHA блокируют merge (тесты
  `app/test/security-automerge.bats`).
- Реальный кандидат 2026-12-06: ручной `security-automerge.yml` dry-run run
  47680662635 — `reason=policy_verified`, `dry-run: would merge` на точном head SHA, без
  403 и без `ci_unreadable`; затем ручной live run 47680719222 — `merged PR` на том же
  SHA, Issue закрыта (номера в приватном репо worker).
- Runbook: `docs/runbook-prod.md` → «Security PR Automerge», абзац «CI gate» — источник
  CI (Actions runs на head SHA + statuses) и право Actions read для `RENOVATE_TOKEN`
  (workspace `f5907f6`).
- Ревью: один проход 2026-12-05, один `high` (argv-лимит `jq --argjson`) исправлен с
  регрессионным тестом; других находок нет. Повторно не запускалось.
- Change Budget: 1 production-файл `app/scripts/security-automerge.sh` + тесты.

[Short summary](../short/05-12-26-app-security-automerge-check-runs-pat.md)
