---
type: done_long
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

**Commits:**
- app `dd3f7e2` — "feat: require trusted full verification for security automerge"
- app `0fb6cd2` — "Merge task/security-automerge-required-verification"
- workspace `bdeabe7` — "docs: document required security verification"


# Перед automerge требовать именно проверки приложения и учитывать их покрытие

**Status:** done
**Last checked:** 2026-11-29

## Goal

Зелёная посторонняя проверка не подменяет успешный запуск полного verify проекта.
Для подключённых repo явно известно, какие важные пользовательские сценарии
проверены, а для пробелов есть конкретные repo-local задачи.

## Context

Сейчас automerge требует успех всех обнаруженных check runs/suites/statuses,
но не связывает их с заранее выбранным workflow полного `scripts/verify.sh`.
Даже настоящий зелёный verify не доказывает непроверенное поведение приложения.
Существующие SM-07 readiness и fleet задачи уже владеют изменениями приложений;
повторно создавать их и считать одно HTTP 200 проверкой всей бизнес-логики нельзя.

Предположение: task внедряет обязательную идентификацию verify workflow и делает
ограниченный аудит покрытия до 20 зарегистрированных repo. Реальные тесты
приложений дополняются в их собственных задачах, не в worker repo. Это не проект
по введению единого процента coverage и не обещание найти все ошибки.

## Non-goals

- Не править код, тесты, workflows и deploy scripts подключённых приложений.
- Не выполнять production запросы с эффектами, использовать реальные данные
  или добавлять секреты в verify/routine.
- Не дублировать readiness tasks и SM-09 deploy/rollback implementation.
- Не менять risk modes из соседней задачи и не включать новые проекты/routines.

## Invariants

- Registry хранит optional per-repo `security_verification` map с непустым списком
  доверенных workflow paths `.github/workflows/*.yml|yaml`; unknown repos, unsafe
  paths, дубли и неизвестные поля не проходят validation до writes.
- Для configured repo каждый обязательный workflow должен иметь полный успешный
  run для текущего head SHA, правильного repo и PR/head branch. Сравниваются
  workflow identity/path и актуальная попытка; одного имени job/check недостаточно.
- Trusted definition берётся из default branch; путь должен существовать и
  запускать полный verify. API reads полностью пагинируются. Missing, disabled,
  queued, skipped, cancelled, failed, старый SHA, чужой fork/run и ошибка доступа
  блокируют automerge; незнакомый результат не считается success.
- Существующие CI/provenance/guard/rescan/base/SHA ограничения сохраняются.
  Неконфигурированный repo сохраняет старый режим до явной миграции.
- Private matrix `app/ops/maintenance/security-readiness.json` для каждого
  зарегистрированного repo содержит exact default SHA/CI, verify workflow,
  1–3 значимых сценария по реальному назначению, положительную и отрицательную
  проверку, границы synthetic data, существующую readiness задачу/новый follow-up.
- Отдельно фиксируется поведение merge→deploy и наличие документированного
  rollback с evidence. Отсутствие доказательства — gap/unknown, не готовность.
- Строки passed требуют исполнимого evidence. Audit complete может иметь gaps,
  но не утверждает, что проекты с gaps безопасны; каждое имеет owner и repo-local
  задачу с точными paths/verification. Недоступный repo явно blocked.
- Source readiness нельзя доказывать production credentials/данными. Public task
  docs не публикуют private matrix, имена проектов и session URLs.

## Change Budget

- Не более 6 production-файлов app/: bin/mw, scripts/security-automerge.sh,
  scripts/check-security-readiness.sh, ops/maintenance/security-readiness.json
  и до 2 command-specific helper/integration файлов.
- Не более 4 test-файлов, 4 docs/maps и 20 records private readiness matrix.
- 0 новых dependencies/services/general abstraction layers; 0 изменений
  application implementation. Создать максимум 1 дополняющую readiness task
  на repo только при отсутствии эквивалентной существующей задачи.
- Смена живой policy выполняется только для 1 явно выбранного готового пилота
  после dry-run и проверки token permissions по результату API, без чтения token.

## Verification

```bash
bash app/scripts/verify.sh
docker compose --project-directory app --env-file /dev/null run --rm test bats test/security-verification.bats
bash app/scripts/check-security-readiness.sh app/ops/maintenance/security-readiness.json
app/bin/mw security-automerge --dry-run
```

Live acceptance: для одного явно выбранного готового пилота сохранить exact-head
workflow metadata и successful dry-run; временно недоступный required run должен
давать refusal. Не ломать live CI для отрицательной проверки: wrong/missing run
показывается синтетическим fixture, а не коммитом неисправности в проект.

## Implementation Steps

1. Связать существующие readiness tasks с конкретными критическими сценариями;
   заполнить private matrix, не выдавая gaps за успешные проверки.
2. Ввести registry-configured required workflows и identity/attempt/SHA validation.
3. Проверить ложнозелёный lint-only случай и остальные boundary fixtures.
4. Провести read-only pilot acceptance; оформить missing application checks через
   существующие repo-local tasks и документировать ограничения покрытия.

## Done When

- [x] Green lint-only/другой workflow больше не разрешает configured-repo merge;
  полный successful verify на текущем SHA разрешает при остальных зелёных gates.
- [x] Missing/failed/skipped/cancelled/old/fork/disabled/truncated/API-error/rerun
  cases и legacy behavior покрыты regressions, dry-run не пишет.
- [x] Все зарегистрированные repo (до 20) отражены в matrix; каждая passed строка
  имеет воспроизводимое evidence, каждая gap/blocked — owner и конкретную task.
- [x] Для 1 пилота есть native exact-head success и no-write acceptance; реальные
  deploy/rollback результаты не выдуманы и относятся к существующим SM-09 задачам.
- [x] Все Verification commands и применимые gates/analyzers прошли; build/types
  учтены через repo gate. Нет blocker/high из ровно одного evidence-only review.
- [x] Diff в бюджете; secret values, приложение и production не затронуты.

## Related

- [Risk policy](../../backlog/todo/29-11-26-app-security-automerge-risk-policy.md).
- [Server maintenance owners, SM-07/SM-09](../../backlog/todo/server-maintenance/README.md).
- [Stateless fleet](../../wip/27-11-26-app-server-maintenance-connect-stateless-fleet.md).

## Execution Evidence — 2026-11-29

- User confirmed the frozen contract and plan. Branch created with `bash scripts/task-branch.sh start app security-automerge-required-verification`; no commits, publication, merges or production changes performed.
- Registry validation accepts optional per-repo `security_verification` arrays and rejects unknown repos, duplicate/unsafe/credential-like paths, malformed types and unknown project fields before API/writes. `security-verification` is a read-only acceptance command using the same required-workflow gate as automerge.
- Required verification binds the default-branch workflow and verify blobs to candidate HEAD, active workflow identity/path, current same-repo branch/PR, newest run and attempt, complete jobs and executed direct verify step. Unsupported/conditional/suppressed definitions, checkout overrides and other actions fail closed. Existing CI/publication/fresh-base/SHA gates remain in place; unconfigured repos retain legacy behavior.
- Private matrix `app/ops/maintenance/security-readiness.json` covers both registered repositories at their exact current default SHA/CI. Five bounded scenarios have native CI and positive/negative source evidence. One browser gameplay/persistence/localization scenario remains a gap owned by an existing app-local cutover task; no duplicate readiness task was created. Merge→deploy and rollback remain unknown with existing SM-09/09b owners, paths and acceptance requirements. Public evidence deliberately omits repo identities and URLs.
- One pilot was explicitly selected in the private matrix. Read-only required-workflow acceptance passed on an existing native PR at its exact head, with successful workflow/run/attempt/jobs. GitHub REST repository permissions and scope response headers confirmed current-actor repo access without reading token values; the separate Actions credential was not exercised. Only this pilot was configured in the local worker registry after successful dry-run. Publication remains pending normal completion/release.
- `app/bin/mw security-automerge --dry-run`: exit 0, no GitHub writes and no eligible security candidates. Native PR acceptance proves the new gate; it does not claim a real security merge was performed. Synthetic fixtures prove missing/wrong run refusal without breaking live CI.
- Regression coverage includes unrelated lint-only green CI, missing/failed/skipped/cancelled/queued/unknown results, stale SHA, foreign repo/fork/branch/PR, disabled workflow, modified workflow/verify, incomplete/duplicate/inconsistent pagination, API failure, failed newer run/rerun, skipped verify step, checkout override, multiple required workflows and legacy behavior. All test data is synthetic.
- Budget: 6 production/config paths (`bin/mw`, automerge helper, verification helper, readiness checker, private matrix and one-pilot registry integration), 4 test/support files, 3 docs/maps including this task; zero dependencies/services/general abstraction layers or application implementation changes. Repo map remains within the 7 KiB context limit.

## Final Verification and Review Evidence

- Done When 1–2: `docker compose --project-directory app --env-file /dev/null run --rm test bats test/security-verification.bats` — exit 0, 13 tests. Log: `/tmp/mw-required-verification-final-targeted.log`. Includes exact-head positive merge/dry-run and all required refusal boundaries, without GitHub writes.
- Done When 3: `bash app/scripts/check-security-readiness.sh app/ops/maintenance/security-readiness.json` — exit 0; 2/2 registered repos, five bounded passed scenarios and one explicitly owned coverage gap. Native exact-default CI and executable positive/negative references are retained privately. Matrix rejection fixtures pass in the full gate.
- Done When 4: native PR acceptance via `app/bin/mw security-verification <private-pilot-repo> <pr-number>` — exit 0 after final checkout guard; metadata retained in private matrix `pilot_acceptance`. `app/bin/mw security-automerge --dry-run` — exit 0, zero eligible security candidates/writes. No live security merge was claimed; synthetic negative-run fixture supplies refusal evidence. Deploy/rollback remain unknown under SM-09/09b.
- Done When 5: `bash app/scripts/verify.sh` — exit 0, ShellCheck, 185 Bats and 12 Renovate policy tests; typecheck/build explicitly not configured for the Bash worker. Log: `/tmp/mw-required-verification-final-gate.log`. Shared fixture separately passed Docker ShellCheck. One evidence-only review on the implementation: decision **no intervention**, outcome `NO_BLOCKING_FINDINGS`; no behavior changes during/after review, no second review. Completion reuses this pass; the staged whitespace correction and affected verification are recorded below.
- Done When 6: `git -C app diff --check` passed; only six production/config and four test/support paths changed. Source/CI reads used explicit safe paths, no secret values or application/production changes. `app/PROJECT_MAP.md`: 7158 bytes, below 7168-byte limit. Unrelated pre-existing workspace changes preserved.
- Reviewed implementation manifest at implementation handoff: `/tmp/mw-required-verification-snapshot.sha256`, SHA256 `f00767a464648d8c1f40fb7394e7ca342fbba52a79f3da321a17b951b71e0772`. All ten production/test paths matched when completion began. Completion evidence and final commit identities follow.

## What Changed

- Optional per-repo required workflows now bind automerge to trusted default definitions and full successful verification for the exact candidate head/attempt. Existing eligibility and legacy CI gates remain.
- Added read-only native verification acceptance, adversarial synthetic regressions and a private coverage matrix covering every registered repo with positive/negative evidence and explicitly owned application/deployment gaps.
- Configured one locally accepted pilot and documented supported workflow layouts, migration and source/deployment evidence boundaries. No application, production or remote worker publication changes.

## Verification Evidence

- Completion reran every frozen command: `bash app/scripts/verify.sh` passed ShellCheck, 185 Bats and 12 Renovate policy checks; `docker compose --project-directory app --env-file /dev/null run --rm test bats test/security-verification.bats` passed 13 tests; the readiness checker passed; `app/bin/mw security-automerge --dry-run` exited 0 with no writes. Logs: `/tmp/mw-required-verification-completion-gate.log` and `/tmp/mw-required-verification-completion-targeted.log`.
- Existing single `NO_BLOCKING_FINDINGS` review reused after manifest comparison. New external evidence from `git diff --cached --check` identified one extra blank EOF line in the extracted shared fixture; removed that line only. Affected automerge/verification suites then passed 26/26, and Docker ShellCheck on the helper passed. Log: `/tmp/mw-required-verification-completion-fixtures.log`. No runtime behavior changed or second review performed.
- Final production/test manifest `/tmp/mw-required-verification-completion-snapshot.sha256` has SHA256 `7fec44ecfe3fbee43373eccfa8fd72e067df8c64c487f13e0d83676b0177cae6`; all ten paths match after local merge. Full workspace strict gate passed both before and after finalization; final log `/tmp/mw-required-verification-completion-workspace-final.log` confirms context budget, canonical flows, docs frontmatter and task contracts. Long/short records and done index created; WIP original deleted.
- `app` implementation commit `dd3f7e2`, local main merge `0fb6cd2`; task branch deleted by `task-branch.sh finish`. Workspace runbook commit `bdeabe7`. Staged-path guards and whitespace checks passed; private evidence remains in app, unrelated workspace changes remain unstaged. No push or production operation performed.

## Publication Acceptance — 2026-11-29

- Separately authorized publication completed after fresh pre-deploy verification: ShellCheck, 185 Bats and 12 Renovate policy checks passed; readiness checker/local automerge dry-run passed; outgoing commit diff inspected for secrets/debug leftovers and weakened guards. Ordinary push published `0fb6cd2da71e9580fe8da72ab0531c17c7a7c9d6` to worker main, independently confirmed through REST.
- Native Security automerge workflow-dispatch run `46261427826`, attempt 1, completed/success at that exact worker SHA. Explicit dispatch input `dry-run=true` selected only the accepted pilot. Its checkout and merge-preview steps completed successfully. Existing automation activation state was preserved; no production operation or live merge was requested.
- Native preview success does not prove a real security merge or independently exercise the required-workflow API gate with the Actions credential when no eligible security candidate exists. The earlier exact-head PR acceptance and synthetic refusal coverage remain the evidence for that gate. Coverage and deploy/rollback gaps remain owned by their existing tasks.
- Private publication metadata, dispatch inputs and job/step results: `/Users/maksimsovenkov/.local/share/maintenance-worker/releases/2026-11-29-required-verification.json`. No token values or CI logs were read.

[Short summary](../short/29-11-26-app-security-automerge-required-verification.md)
