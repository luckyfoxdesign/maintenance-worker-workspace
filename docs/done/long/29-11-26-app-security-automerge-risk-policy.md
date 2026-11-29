---
type: done_long
status: done
project: app
created: 2026-11-29
area:
  - security
  - automerge
related_code:
  - app/bin/mw
  - app/scripts/security-automerge.sh
  - app/scripts/security-automerge-policy.sh
  - app/test/security-automerge.bats
  - app/test/security-automerge-policy.bats
related_docs:
  - docs/product/architecture/maintenance-worker.md
  - docs/runbook-prod.md
source:
  kind: discussion
---

**Commits:**
- app `7a7adac` — "feat: add per-repo security automerge risk policy"
- app `1d7f0c4` — "Merge task/security-automerge-risk-policy"
- workspace `fd1e0b4` — "docs: document security automerge risk modes"


# Явно задавать допустимые изменения для security automerge

**Status:** done
**Last checked:** 2026-11-29

## Goal

Для каждого repo можно явно выбрать текущий режим «проверенные security fixes»,
ручной merge или более узкий режим «только обновления зависимостей». В dry-run
видно, какое правило разрешает или запрещает слияние конкретного PR.

## Context

Пользователь разрешил автоматическое слияние security PR с успешными тестами,
включая исправления Claude. Сейчас merger не различает изменение бизнес-кода
и major зависимости. Эта задача добавляет управляемые ограничения, но сама не
отменяет согласованный режим и не включает более строгие правила на live repo.
Предположение: legacy/отсутствующий policy сохраняет текущий `verified` режим;
изменения режима конкретного проекта требуют отдельного явного выбора владельца.

## Non-goals

- Не менять Renovate patch/minor/major политику и skill исправления зависимостей.
- Не ужесточать автоматически все существующие проекты и не выполнять deploy.
- Не строить универсальный dependency parser для всех экосистем.
- Не ослаблять guard, CI, target identity, provenance и SHA checks.

## Invariants

- В registry добавляется optional per-repo `security_automerge` map с режимами
  `verified`, `dependencies-only`, `manual`; неизвестные repos/режимы/ключи и
  некорректная структура отклоняются до любых GitHub writes.
- Отсутствующий mode полностью сохраняет текущую eligibility. `manual` запрещает
  все автоматические слияния security PR независимо от зелёного CI.
- `dependencies-only` разрешает только tracked npm package.json/package-lock.json
  внутри доверенного source target. Scripts, application code, Docker/Actions,
  новые targets, удалённые файлы, изменения symlinks и неизвестный менеджер требуют
  ручного решения. Одного имени файла для допуска недостаточно.
- В package.json допускаются только изменения версий уже существующих direct
  dependencies/devDependencies/optionalDependencies; scripts, lifecycle hooks,
  metadata, добавление/удаление пакетов и смена источника registry/git/path запрещены.
  Direct major и minor в 0.x не допускаются; неизвестные ranges/protocols ведут
  к ручному решению. Транзитивный lockfile major не выдаётся за direct major:
  lockfile проверяется на соответствие manifests, без установки/выполнения кода.
- Compare/file lists берутся для точных base/head SHA, полностью пагинируются;
  truncated, API error и неустановимая классификация никогда не разрешают merge.
- Базовые ограничения действуют во всех автоматических режимах. Mode и head/base
  перепроверяются перед SHA-guarded merge; branch rules не обходятся.
- Dry-run выводит mode и стабильный reason code без writes. `verified` не означает
  гарантию отсутствия бизнес-ошибок или подтверждение выкладки на сервер.
- Runtime остаётся Bash 3.2 + git/gh/jq/POSIX, только REST; private names вне public docs.

## Change Budget

- Не более 5 production-файлов app/: bin/mw, scripts/security-automerge.sh,
  scripts/security-automerge-policy.sh и до 2 существующих integration-файлов.
- Не более 4 test-файлов и 3 docs/maps; 0 live registry mode changes.
- 0 новых зависимостей и сервисов, максимум 1 command-specific classifier module,
  необходимость которого доказывает boundary test.
- Неподдерживаемая экосистема не расширяет scope: в строгом режиме manual с reason.

## Verification

```bash
bash app/scripts/verify.sh
docker compose --project-directory app --env-file /dev/null run --rm test bats test/security-automerge-policy.bats test/security-automerge.bats
app/bin/mw security-automerge --dry-run
```

## Implementation Steps

1. Добавить registry validation и backwards-compatible default policy.
2. Реализовать read-only классификацию SHA-bound diff для узкого npm режима.
3. Подключить policy перед существующим допуском/merge и добавить reason codes.
4. Проверить все режимы и описать явный opt-in/rollback без live смены режимов.

## Done When

- [x] Fixtures доказывают legacy verified parity, полный запрет manual и разрешение
  допустимого npm dependency-only patch/minor после всех существующих gates.
- [x] Code/script/hook/metadata changes, direct major/0.x minor, unknown range,
  registry/git/path changes, lock drift и unsupported stacks не мержатся в строгом режиме.
- [x] Подмена repo/target/SHA, неполные API pages, гонка изменений и dry-run имеют
  regressions; API error не превращается в разрешение merge.
- [x] Владельцу видно mode и конкретное основание решения; текущие live проекты
  и Renovate policy сохранены, способ изменения режима документирован.
- [x] Все Verification commands и применимые gates/analyzers прошли; build/types
  учтены через repo gate. Нет blocker/high из ровно одного evidence-only review.
- [x] Diff в Change Budget; 0 новых зависимостей, секретов и production операций.

## Related

- [Required verification](29-11-26-app-security-automerge-required-verification.md).
- [GitHub notifications](29-11-26-app-maintenance-github-notifications.md).

## Execution Evidence — 2026-11-29

- User approved the frozen contract and four-step plan. `bash scripts/task-branch.sh start app security-automerge-risk-policy` created the task branch from published main. No commits, publication or live mode changes are part of this implementation stage.
- `security_automerge` accepts only registered repo keys and the three exact mode strings. Absent entries retain verified eligibility; manual refuses before candidate processing. Dry-run reports mode and stable policy/eligibility reasons, including on an empty queue.
- The command-specific classifier is required by same-path boundary fixtures: dependency version edits pass, but manifest scripts/hooks/metadata and source/protocol changes in the same filenames fail. It uses immutable base/head trees and compare pages, reads only manifest/lock blobs, and never checks out, installs or executes candidate code.
- Confirmed external API constraint: REST compare exposes files only on the first page, up to 300. Full non-truncated trees establish the exact changed-file set independently; all reported commit pages and SHA bindings must also be complete. Source: https://docs.github.com/en/rest/commits/commits#compare-two-commits.
- Bounded supported format is npm lockfile v3, canonical npmjs tarballs with integrity metadata, and stable exact/caret/tilde version triples retaining the operator. Lock v1/v2, prereleases, other ranges/protocols, workspaces, alternate managers/shrinkwrap and other uncertain classifications require manual review. Direct root manifest/lock correspondence is checked without reimplementing dependency installation or graph resolution; existing project verify remains mandatory. Format reference: https://docs.npmjs.com/cli/v11/configuring-npm/package-lock-json/.
- Direct dependency/dev/optional upgrades preserve major; 0.x preserves minor. Existing package sets and all non-dependency manifest fields remain unchanged. Root lock ranges and direct resolutions must match; transitive version changes are not misidentified as direct major upgrades. Same-version source/integrity replacement is refused.
- Mode and trusted target are checked before/after classification and again after the final fresh-base read. Publication, required workflows, CI and SHA-guarded merge remain mandatory. Concurrency fixtures switch mode or target during the final classification and prove no write; base/head drift fixtures retain the existing guards.
- `app/bin/mw security-automerge --dry-run` exited 0 with both current registered repos still using `verified`; there were no eligible security candidates or GitHub writes. `git -C app diff --exit-code -- registry.json renovate .github/workflows` confirms zero live policy/Renovate/workflow changes. Private identifiers remain outside public task evidence.
- Budget: 3 production paths (`bin/mw`, `scripts/security-automerge.sh`, new `scripts/security-automerge-policy.sh`), 1 new test file, and 3 docs/maps including this WIP record. Zero dependencies/services or general abstraction layers; one command-specific classifier module. Repo map remains 7158 bytes, within 7168.

## Review Evidence

- Exactly one evidence-only review, after the initial full gate passed 203 Bats, ShellCheck and 12 Renovate policy checks. Separate intervention decision: **intervene only for the reproduced policy-boundary violation below**; no rewrite or unrelated refactor.
- Finding `high`: violated invariant — only version changes to existing manifest dependency groups are permitted; unknown structures require manual handling. Region: `app/scripts/security-automerge-policy.sh`, `groups` and the manifest comparison (pre-fix lines 101 and 123–125). Reproduction: add `.devDependencies={}` to an otherwise permitted patch fixture; prior normalization treated absent/null/false as an empty object and allowed the dry-run merge. `bats --filter "manifest scripts hooks metadata" test/security-automerge-policy.bats` failed with the new expected-refusal fixture; log `/tmp/mw-policy-review-reproduction.log`.
- Minimal fix: distinguish absent groups from invalid values, require object types, and preserve each dependency-group key presence between base/head. The same boundary loop also covers new `null` and `false` sections. No other working code changed during review. Affected regressions, full gate and no-write dry-run are rerun after the fix; their final results are recorded below. No second review is required or performed.

## Final Verification Evidence

- Done When 1–3: `docker compose --project-directory app --env-file /dev/null run --rm test bats test/security-automerge-policy.bats test/security-automerge.bats` — exit 0, 31/31 after the review fix; log `/tmp/mw-policy-after-review-targeted.log`. Covers implicit/explicit verified, manual, patch/minor/0.x patch, dev/optional/scoped/nested inputs, lock-only/transitive upgrades, metadata/hooks/new groups, forbidden protocols/ranges, direct major/0.x minor, drift, pagination, unsupported formats, API errors and mode/target/head/base races. Synthetic successful merge fixtures still require all original eligibility/publication/CI gates.
- Done When 4: `app/bin/mw security-automerge --dry-run` — exit 0; both registered repos report unchanged `verified` mode with `policy_selected`; no eligible security candidates or writes. Log `/tmp/mw-policy-after-review-dry-run.log` contains private identities and stays outside public docs. `git -C app diff --exit-code -- registry.json renovate .github/workflows` passed. Runbook documents mode selection, supported classification bounds, reason codes and reverting an entry to verified without altering Renovate or enabling live modes.
- Done When 5: `bash app/scripts/verify.sh` after the review fix — exit 0; ShellCheck, 203 Bats and 12 Renovate policy tests; typecheck/build explicitly not configured for the Bash worker. Log `/tmp/mw-policy-after-review-gate.log`. `bash scripts/verify.sh` also passed workspace context/frontmatter/contracts/flow gates; log `/tmp/mw-policy-workspace-final.log`.
- Single review disposition: the one admitted high finding above is resolved by the minimal comparison/type fix and the passing regression loop; no confirmed blocker/high remains. No second review ran. Completion must reuse this review and fix evidence unless new external evidence appears.
- Done When 6: 3 production paths, 1 test file and 3 docs/maps, zero dependencies/services/live mode changes. Tracked `git -C app diff --check` passed; new-file whitespace comparisons emitted no whitespace diagnostics (their no-index exit 1 denotes differing files). App `registry.json`, Renovate and workflows are unchanged. No secret values, application code or production were touched.
- Final six-path implementation/documentation snapshot: `/tmp/mw-policy-final-snapshot.sha256`, SHA256 `c2c2c983582cf3757eb4423fdd0822d5cc8f0d1e497ddcf17171ea6122f7c9aa`; `shasum -a 256 -c /tmp/mw-policy-final-snapshot.sha256` verifies the reviewed/fixed result. WIP evidence edits are excluded from this manifest. At implementation handoff no commits, push or branch finish had been performed; completion results follow.

## What Changed

- Added validated per-repo verified/dependencies-only/manual policy with legacy verified default, stable reason codes and mode/target rechecks before merging.
- Added a bounded read-only npm classifier for immutable SHA-bound diffs, stable direct patch/minor upgrades and manifest/lock correspondence; unsafe or unsupported changes require manual handling. Existing publication, CI, required workflow, fresh-base and head-SHA gates remain mandatory.
- Added synthetic acceptance/refusal/concurrency regressions and documented supported formats, owner-selected mode changes and rollback to verified. No live registry modes, Renovate policy, application or production changes.

## Verification Evidence

- Completion reran all three frozen commands: full app gate passed ShellCheck, 203 Bats and 12 Renovate policy tests; targeted policy/automerge suites passed 31/31; real automerge dry-run exited 0 with the two current repos still verified, no eligible security candidates and no writes. Logs: `/tmp/mw-policy-completion-gate.log`, `/tmp/mw-policy-completion-targeted.log` and private `/tmp/mw-policy-completion-dry-run.log`.
- Exactly one review reused: its high finding was already resolved and regression-proven before completion. All six reviewed/fixed snapshot paths match; no code was changed during closure and no second review ran. No confirmed blocker/high remains.
- Budget and safeguards: 3 production paths, 1 test file, 3 implementation docs/maps; staged app diff contains 5 files. Staged-path guards and whitespace checks passed. Registry, Renovate and workflows remain unchanged; no secrets were read or committed and no production operation occurred. Full workspace strict gate passed before and after finalization; final log `/tmp/mw-policy-completion-workspace-final.log`. Long/short done records and done index created; WIP original deleted.
- App implementation `7a7adac`, local main merge `1d7f0c4`; `task-branch.sh finish` deleted the task branch. Main tree equals the tested feature tree, and the six-path manifest still matches after merge. Workspace runbook `fd1e0b4` is separate from completion records. No push; unrelated workspace changes remain outside task commits.

[Short summary](../short/29-11-26-app-security-automerge-risk-policy.md)
