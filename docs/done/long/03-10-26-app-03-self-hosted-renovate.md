---
type: done_long
status: done
project: app
created: 2026-10-03
area:
  - renovate
  - github-actions
related_code:
  - app/renovate/default.json
  - app/.github/workflows/renovate.yml
  - app/bin/mw
related_docs:
  - docs/product/architecture/maintenance-worker.md
campaign: server-maintenance
task_id: SM-05
labels:
  - server-maintenance
---

**Commits:**
- app `048b029` — "feat: run self-hosted Renovate with manual pilot onboarding"
- app `151cdf3` — "feat: activate stable dependency automerge after pilot acceptance"
- workspace `d5cf197` — "docs: document Renovate pilot token and automerge opt-in"


# SM-05 — Self-hosted Renovate и общий preset

**Status:** done
**Last checked:** 2026-11-27

## Goal

Renovate работает в GitHub Actions репо worker'а только по репо из registry: новые PR открывает в недельное окно проекта, на пилоте оставляет все PR для ручного merge; после отдельного включения общей политики зелёные patch и minor мержит на ближайшем ежедневном прогоне, major оставляет на ручное решение. `mw add` открывает в подключаемом репо onboarding-PR с `renovate.json`.

## Context

- Политика — раздел «Политика Renovate» в `docs/product/architecture/maintenance-worker.md`.
- Self-hosted выбран вместо GitHub App от Mend. Запуск — официальный action `renovatebot/github-action` с закреплённой версией.
- Workflow запускается ежедневно: на приватных репо GitHub Free нет защиты веток, поэтому зелёные PR Renovate мержит сам на следующем прогоне. Окно создания PR задаёт `schedule` в `renovate.json` проекта по его дню из registry.
- Токен — fine-grained PAT с доступом к worker и подключаемым репо (на пилоте — только worker и пилот): Contents, Pull requests, Issues, Workflows, Commit statuses — чтение и запись. Отдельного разрешения Checks у fine-grained PAT нет. Хранится в секрете `RENOVATE_TOKEN`. Обрабатываются только репо из registry.
- PR будут от аккаунта владельца токена, поэтому дальше Renovate-PR определяются по префиксу ветки `renovate/`, а не по автору.
- Preset лежит в репо worker'а (`renovate/default.json`). Проекты подключают его через `"extends": ["github>luckyfoxdesign/maintenance-worker-app//renovate/default"]`.
- Security-PR Renovate выключены: уязвимости ведёт vuelta.
- Главный расход минут Actions — CI на PR, поэтому non-major группируются в один PR на репо за неделю.

## Non-goals

- Обработка красных PR — задача `03-10-26-app-05-renovate-failures-to-issues`.
- Уязвимости — задача `03-10-26-app-07-vulnerability-scan`.
- Подготовка самих проектов (CI, verify, lockfile'ы) — задачи в их workspace'ах.

## Invariants

- Renovate трогает только репо из registry.
- Токен не попадает в логи; репо worker'а приватный.
- На пилоте automerge выключен для всех PR; далее сохраняется запрет для major, minor в 0.x и major stateful-образов.

## Change Budget

- Не больше 7 production-файлов в `app/`, не считая тестов и документации. Пользователь отдельно согласовал седьмой файл `app/registry.json` для живой приёмки пилота.
- Renovate — официальный action и образ с закреплённой версией; других зависимостей нет.

## Verification

```bash
bash app/scripts/verify.sh
```

`scripts/verify.sh` дополняется проверкой preset и глобального конфига через `renovate-config-validator` в Docker.

Приёмка: ручной запуск workflow в режиме dry-run по пилотному проекту показывает ожидаемые PR и группы и ничего не записывает.

## Implementation Steps

1. `renovate/default.json` с политикой из architecture doc.
2. Глобальный конфиг self-hosted: репо из registry, `onboarding: false`, токен из секрета.
3. Workflow: ежедневный cron и ручной запуск с параметром dry-run.
4. `mw add`: onboarding-PR с `renovate.json` — preset и `schedule` по дню проекта.
5. Проверка конфигов в `scripts/verify.sh`.
6. Dry-run по пилотному проекту.

## Done When

- [x] Dry-run и реальный пилотный PR подтверждают отсутствие автоматического merge — dry-run `45910414805` and live run `45910932872` completed with repository `result: done`, `exitCode: 0`; real update PRs #3 (non-major) and #4 (checkout major) remain open with `auto_merge: null`, `merged_at: null`, and the bot's explicit `Automerge: Disabled by config` notice. The pinned policy tests also verify that the pilot force override defeats repository rules enabling automerge for every update type.
- [x] Команды из `Verification` проходят — `bash app/scripts/verify.sh`, 2026-11-27, exit 0 with the alternate pilot registry; lint, 34 Bats tests, strict preset/global validation and 8 Renovate policy/workflow tests passed.
- [x] Dry-run по пилотному проекту показывает PR по политике: одна группа non-major, отдельные major, без security-PR — alternate-pilot run `45910414805` completed with Renovate `result: done`, `exitCode: 0`; previewed `renovate/non-major`, separate `renovate/actions-checkout-7.x` and weekly `renovate/lock-file-maintenance`; no security branch. Sorted before/after branch, PR and Issue snapshots are identical.
- [x] `mw add` открывает onboarding-PR с `renovate.json` — alternate pilot onboarding PR #2 created on 2026-11-27 and manually merged after exact-head CI; main worker registry remains empty pending successful dry-run acceptance. The earlier pilot's onboarding PR #3 is retained as historical evidence.
- [x] Нет подтверждённых `blocker`/`high` из одного прохода `/review-task` — one evidence-only code review on 2026-11-26: `NO_BLOCKING_FINDINGS`; live acceptance remains pending, not waived.
- [x] Дифф в пределах `Change Budget` — the six production paths listed in Execution Evidence plus the user-approved `app/registry.json`, tests/documentation; no additional runtime dependency outside the pinned official action/image.
- [x] Ревью проходило не больше одного раза — one pass on 2026-11-26, after the final full verification run.

## Execution Evidence — 2026-11-26

- Plan confirmed by the user. Branch: `app` → `task/03-self-hosted-renovate`.
- Frozen contract: existing Non-goals, Invariants, Change Budget and Verification retained. Six production paths: `app/bin/mw`, `app/compose.yml`, `app/scripts/verify.sh`, `app/renovate/default.json`, `app/renovate/config.cjs`, `app/.github/workflows/renovate.yml`.
- New external facts: registry is empty; the GitHub Actions secrets list for the worker is empty (names only inspected); selected pilot fails the existing read-only `mw add --dry-run` readiness check because it lacks a recognized direct Docker invocation and a PR workflow invoking verify. No remote writes or registry entries were made. Pilot preparation remains outside this task's Non-goals.
- The user added `RENOVATE_TOKEN` directly to GitHub Actions. A names-only REST check confirms it exists, with `updated_at: 2026-11-26T21:04:16Z`; its value was not read. This confirms storage, not token permissions. Live workflow acceptance and a real pilot PR remain pending pilot readiness.
- Version selection: official action v47.0.0 pinned by commit, Renovate 45.1.0 pinned by tag and multi-platform image digest. Reviewed official release notes for the major changes and published Renovate/action security advisories. Validator requires object syntax for `dependencyDashboard` in this version.
- New external fact during token setup: the user reports no Checks permission in the fine-grained PAT form. [Official Renovate documentation](https://docs.renovatebot.com/modules/platform/github/#running-using-a-fine-grained-token) confirms a separate permission list for PATs: no Checks, Commit statuses read/write. Corrected the token instructions and narrowed pilot repository selection. This is a documentation correction, with no runtime change or additional review pass.
- After secret creation, repeated the selected pilot's read-only `mw add --dry-run` preflight: exit 1, unchanged gaps (no recognized direct Docker invocation and no PR workflow running verify). The existing repo-local preparation task is `makemechart-workspace/docs/backlog/todo/26-11-26-makemechart-server-maintenance-readiness.md`; it covers Docker gates, CI, production smoke and stateful restore/migration evidence. It is outside this task's frozen Non-goals. No registry activation or remote writes were made.
- `bash app/scripts/verify.sh` → exit 0 on 2026-11-26: ShellCheck; 34 Bats tests on bash 3.2; strict `renovate-config-validator` on the repository preset and global config; 8 Node tests in the pinned Renovate image. Tests cover generated onboarding config validation, every registered weekday, failure/retry handling, unexpected branch edits, registry allowlisting, workflow YAML/defaults, dry-run parsing, grouping and forced manual merge.
- `git -C app diff --check` and workspace `git diff --check -- docs/runbook-prod.md` → exit 0. Diff inspection covers the three new production files as well as tracked changes. No credential values were read or added.
- One review pass: first decided whether intervention was justified against the frozen contract; inspected production diff, failure tests, pinned action source/mount semantics and successful gate output. `NO_BLOCKING_FINDINGS`. Missing live dry-run, actual onboarding/pilot PR and manual-merge observation still block task completion. No deployment, remote PR creation or registry activation performed.
- Docker disk was full during the first policy test run. The verification service now uses a bounded tmpfs and a read-only root filesystem. Ran only `docker image prune -f --filter "dangling=true"` for cleanup, as required by workspace policy; no named volumes or other resources were pruned.
- Completion request on 2026-11-26: reran `bash app/scripts/verify.sh` (exit 0; all 34 Bats and 8 Renovate tests and config validators passed) and the selected pilot's read-only readiness preflight (exit 1; same Docker verify/PR CI gaps). Closure is blocked by the three unchecked live acceptance items. No second review pass, commits, branch merge or done records; the task remains in WIP under the existing completion contract.

## Resumed Execution — 2026-11-26

- User confirmed the continuation plan. Existing `app` branch `task/03-self-hosted-renovate` retained; `task-branch.sh start` refused the existing uncommitted implementation, which was preserved without reset/stash or a new branch.
- New external fact: the pilot preparation task is now completed in its own workspace. The current real `mw add --dry-run` preflight exits 0 against the pilot's default branch. Earlier readiness blockers above are historical and resolved.
- `bash app/scripts/verify.sh` passed again: ShellCheck, 34 Bats tests, both strict config validators and 8 Renovate tests. `git diff --check` and staged-path guard passed. The existing single review pass was not repeated.
- Real `mw add` with an isolated temporary registry created eight missing labels and onboarding PR #3 (head `578d233726acf75c57b96d815adeab4c7327a08e`). The generated config uses Thursday in Europe/Madrid, the shared preset, and explicit manual merge for all pilot updates. PR `auto_merge` and `merged_at` were null when inspected. Real worker registry remains empty.
- Implementation commit: `app` `048b029` — `feat: run self-hosted Renovate with manual pilot onboarding`. Published to the worker's private default branch with an empty registry to bootstrap the first `workflow_dispatch`; the remote previously contained only its initial commit and no workflow. Prior local prerequisite commits were included. No routine or production application deployment was performed.
- Requested an explicit budget decision: pilot activation also changes `app/registry.json`, making seven production/config paths rather than the frozen six. No real registry write is authorized until that decision arrives.
- Bootstrap workflow run `45904633534` completed/success for commit `048b029c9df308bd0325e67c88712db8f17010c2`: manual input `dry-run: true`, empty registry; checkout, registry validation and Renovate steps all succeeded. This proves the installed workflow runs, but does not satisfy pilot grouping/PR acceptance. Only run/job metadata was inspected, not secret values or raw token-bearing command logs.
- Onboarding PR CI run `45904540596` completed/success for exact head `578d233726acf75c57b96d815adeab4c7327a08e`. PR remains open, mergeable/clean, with `auto_merge: null` and `merged_at: null`. No merge performed pending pilot registry budget decision. `app` working tree is clean and the real registry still has zero projects.
- After Docker verification, removed only dangling images with `docker image prune -f --filter "dangling=true"` (1.285 GB reclaimed).

## Pilot Activation — 2026-11-26

- User explicitly approved increasing the production/config budget from six to seven paths, solely to include `app/registry.json` for the pilot. Other frozen Non-goals, Invariants and Verification remain unchanged.
- Real `mw add` populated `app/registry.json` and reused the existing onboarding branch/PR, creating no duplicate labels or PR. The only registry entry is the selected pilot, scheduled Thursday in Europe/Madrid, with its context repo.
- After verifying successful exact-head CI and an onboarding diff adding only `renovate.json`, merged onboarding PR #3 manually with a head-SHA guard. Merge SHA `38d14cab86af99a678629a5ebc84b35da8f1b284`; exact-main CI run `45905075726` completed/success. This was an operator merge of onboarding, not an automatically merged Renovate update.
- Full `bash app/scripts/verify.sh` passed with the populated registry: lint, 34 Bats tests, two strict configuration validators, 8 policy/workflow tests; no optional build/typecheck gates are configured. Staged-path guard and `git diff --check` passed.
- Registry commit: `app` `477eee7` — `feat: register the Renovate pilot with manual merge`. Published to `task/03-self-hosted-renovate` first; the worker default branch still has the empty registry pending the required live dry-run. Dry-run run `45905170477` uses this exact commit, explicitly selects the registered pilot, and sets `dry-run: true`.
- Saved branch/head, PR state and non-PR Issue metadata snapshots before the dry-run's repository processing in the owner-only temporary evidence directory `/tmp/mw-sm05-evidence.FndXth`; no tokens, Issue bodies or private production data were read.
- Pilot dry-run `45905170477` completed with GitHub conclusion `success`, but Renovate reported repository `temporary-error`, internal `exitCode: 6`, after a 15-minute child-process timeout interval. Acceptance failed despite the green job. Before/after branch, PR and non-PR Issue snapshots are byte-identical. Extraction found 24 dependencies across npm, Dockerfile, Compose and GitHub Actions; the log previewed an individual TypeScript major branch but did not finish grouping/PR acceptance.
- This new runtime evidence requires a minimal fix without a second review pass: global `exitCodeForErrors: true` makes repository failures fail Actions ([official option](https://docs.renovatebot.com/self-hosted-configuration/#exitcodeforerrors)). Verified by the pinned strict global validator and extended existing policy check. Full verification remains green (34 Bats/8 Node tests).
- Diagnostic branch commit `0139367` adds that failure propagation plus temporary debug logging and a two-minute child-process limit; diagnostic dry-run `45907098337` is pending. These diagnostic environment overrides must be removed before publishing the final populated registry to main. No pilot update PR or real Renovate run has been authorized by acceptance yet; registry on main remains empty.
- Diagnostic run `45907098337` completed/failure as expected: `npm install --package-lock-only --no-audit --ignore-scripts --before=2026-11-23T22:49:36.968Z` timed out during lock-file maintenance. This confirms that repository errors now propagate to the workflow. The actual npm output reports repeated peer resolution involving a Vite version older than the manifest's lower bound.
- Confirmed external prerequisite from the official npm registry: `vite@8.4.0` was published `2026-11-26T10:59:36.131Z`; pilot default-branch `package.json` requires `>=8.4.0 <9`. That range has no version before the three-day cutoff. The earliest age eligibility for that version is `2026-11-29T10:59:36.131Z`; the next configured Thursday window is 2026-12-03. Other dependencies must still be checked on the next attempt. [Renovate documents the npm `--before` interaction with fresh existing dependencies](https://docs.renovatebot.com/key-concepts/minimum-release-age/). No release-age bypass, dependency downgrade, project-source change or schedule change was made.
- Removed the temporary debug and two-minute timeout overrides in `36ed54f`. Final populated-registry task tree passes the complete gate again: lint, 34 Bats, strict preset/global validation and 8 policy/workflow tests; diff check passed. No second formal review pass was run.
- Isolated safe default-branch fix `a310d8b` — `fix: fail Renovate workflow on repository errors`: only `exitCodeForErrors: true` and its existing configuration assertion, retaining an empty registry and normal info logging. Exact safe tree passed the full Docker gate and empty-registry dry-run `45907768576` completed/success before publication to main. The task branch incorporates this fix with a merge; pilot registration stays only on the task branch pending acceptance. No real Renovate update run or update PR was created, and no routine was activated.

## Alternate Pilot — 2026-11-27

- User explicitly approved switching the single pilot to the alternative static landing and manually merging its ready readiness PR #1. Other frozen invariants and the seven-file worker budget remain unchanged. No application dependency changes, production deployment, routine or post-pilot automerge policy are included.
- Candidate readiness PR head `f17bdd022675059b3ef98fc7b4785ac893dfb0b8` has successful CI runs `45876716433` and `45876709204`; 90 browser tests and isolated production smoke. Rechecked the five-file diff, exact head and mergeability, marked the draft ready, then merged with a head-SHA guard. New main SHA `9c73811b100ff36de292bb50e9bf4ea2088b32ab`; exact-main verification run `45909225345` is pending.
- The candidate's two exact direct dependencies were published on 2026-11-05 and 2026-10-14, before the three-day cutoff. This removes the known fresh direct dependency blocker; actual full dry-run is still required to prove lockfile handling and grouping.
- Preserved the previous local registry in the owner-only evidence directory `/tmp/mw-sm05-truv.CGMMDQ`, then removed the previous pilot using `mw remove`. Default-branch registry remains empty. The replacement will be the sole registered pilot, with a Friday window in Europe/Madrid for current acceptance; all updates retain manual merge.
- Exact-main CI `45909225345` completed/success. Real `mw add --dry-run` passed, then `mw add` created eight labels and onboarding PR #2 (head `8ced1c64695ca5a85a5ae9f0b7ae101690a6747a`) and populated the task-branch registry with only the alternate pilot. Onboarding adds only `renovate.json`, preserves the shared preset, sets Friday for both dependency updates and lockfile maintenance in Europe/Madrid, and appends the all-packages `automerge: false` rule. PR `auto_merge` and `merged_at` are null. Its push/PR CI runs `45909847733` and `45909853685` are pending.
- Asked the user to confirm or add the private replacement repository in the existing fine-grained PAT's selected repositories. Token value is not needed or read; actual cross-repository access remains to be verified by Actions. Full worker verification with the new registry is in progress.
- Full `bash app/scripts/verify.sh` passed with the replacement registry: lint, all 34 Bats tests, both strict configuration validators and all 8 policy/workflow tests. Staged-path guard and diff check passed; production budget remains seven paths. Registry switch commit `7e8525e` is published only on the task branch.
- Onboarding CI runs `45909847733` and `45909853685` completed/success for exact head `8ced1c64695ca5a85a5ae9f0b7ae101690a6747a`. Manually merged onboarding PR #2 with a head-SHA guard, producing main SHA `11383b190017d6f9d1eb7e6796e4d0fb7c36681d`. Main CI `45910381635` is pending; the readiness-only main had already passed before registry onboarding.
- Saved sorted branch/head, PR state and non-PR Issue snapshots in `/tmp/mw-sm05-truv.CGMMDQ` before dispatching full dry-run `45910414805` for exact worker commit `7e8525ec364dadc1cf9a8eb7c19124366e671f54`, explicitly selecting the registered replacement pilot. Both pilot automerge overrides remain false; no live Renovate update run has been performed.
- Full alternate-pilot dry-run `45910414805` completed/success, job `140217156153`: cloned and processed the selected private repository and shared private preset; extracted nine dependencies across eight files; previewed exactly one non-major group, the separate checkout major and lockfile maintenance, then Dependency Dashboard and cache handling. Repository result `done`, exit code 0, duration 38173 ms, with no logged warning/error. No release-age override was needed. The runtime confirms PAT read access without inspecting its value; the earlier access question no longer blocks this read-only acceptance.
- All sorted before/after branch/head, PR state and non-PR Issue snapshots compare equal. The outgoing worker diff against main is only the single alternate-pilot registry entry; no diagnostics or policy changes remain. Waiting for successful exact-main onboarding CI `45910381635` before default-branch publication and a live update run.
- Exact-main onboarding CI `45910381635` completed/success for `11383b190017d6f9d1eb7e6796e4d0fb7c36681d`. Published verified worker commit `7e8525e` to main after the successful full gate, dry-run and final registry-only diff inspection. Main registry contains only the replacement pilot; the old pilot is excluded. No routine, vulnerability scan, post-pilot automerge policy or application production deployment was activated.
- Live run `45910932872`, job `140218839033`, completed/success: repository result `done`, exit code 0, duration 84732 ms, with no logged warning/error. Created non-major PR #3 (head `be108fbdd38e213f871590e6cc4d185e5db095ba`, package manifest/lockfile only), separate checkout-major PR #4 (head `4dd3e78b12d70cc64bd697470873b5454a39b653`, verify workflow action reference only), and Dependency Dashboard #5. This also confirms the actual PAT can create branches, PRs, a workflow update and an Issue without exposing its value. No security PR was created. Lockfile maintenance was previewed by dry-run and remains enabled; this live run created the two update PRs above.
- Actual bot-generated PR notices for both #3 and #4 explicitly say `Automerge: Disabled by config. Please merge this manually once you are satisfied.` Both PRs are open with `auto_merge: null` and `merged_at: null`. This is the requested live manual-merge evidence, independent of CI success; the frozen acceptance does not require every proposed dependency update to pass CI.
- Downstream update limitation: non-major CI runs `45911033143` and `45911113533` failed. The first run's job `140219174132` shows Playwright updated to 1.65.1 while the test image remains `mcr.microsoft.com/playwright:v1.64.1-noble`, so all 90 browser tests fail at browser launch. This is a proposed-update compatibility failure, not a failing worker gate or selected-default-branch readiness check. Handling red update PRs is the explicit Non-goal owned by task `03-10-26-app-05-renovate-failures-to-issues`; no downstream fix or update merge was made here. Checkout-major CI runs `45911114188` and `45911120871` are still running at the recorded inspection.
- All SM-05 Done When items now have evidence. No second formal review was run; no further code behavior changed after the verified error-handling fix, only the user-approved registry replacement. Task remains in WIP for explicit `/complete-task` closure; acceptance does not claim the proposed dependency updates are green or merged.
- Final acceptance snapshot: checkout-major CI runs `45911114188` and `45911120871` both completed/success. Both update PRs still remain open with `auto_merge: null` and `merged_at: null`, including the green major PR. Worker main is exactly `7e8525ec364dadc1cf9a8eb7c19124366e671f54`; its registry has exactly one project with Friday scheduling. Local app working tree is clean; `git diff --check e1fc2fa..HEAD` passed. After local Docker verification, cleaned only dangling images with the prescribed prune command (1.285 GB reclaimed). Non-major CI failures remain explicitly recorded above and outside SM-05 remediation scope.

## Approved Stable Automerge — 2026-11-27

- After successful manual-pilot acceptance, the user explicitly requested enabling the previously described stable patch/minor automerge policy and publishing the changes. This is the separate approval required by the original pilot contract; historical manual-pilot evidence above remains valid. The seven-file worker budget, three-day release age, repository allowlist, daily workflow, major/0.x exclusions and security-PR exclusions remain in place. Red-PR remediation remains outside scope.
- Worker commit `151cdf3` removes only the all-package `force.automerge: false` guard, preserves the forced security exclusions, updates the existing policy tests to run against the actual active global configuration, and updates the app map. New onboarding still emits an explicit manual-merge rule; no CLI behavior changes were needed.
- Full `bash app/scripts/verify.sh` passed: lint, all 34 Bats tests, strict preset/global validation and 8 policy/workflow tests. Actual matcher tests verify stable patch/minor automerge, manual major/0.x/pin/digest/lockfile updates and retained per-repository manual overrides. The proposed repository config also passed the pinned strict validator in Docker with no network or secret inputs.
- Repository opt-in commit `14fdda1` removes only its all-package manual-merge rule, preserving the preset, timezone and Friday schedules. PR #6 is created; exact-head CI runs `45912429590` and `45912433748` are pending. The global override remains on worker main, so merging this config cannot activate automerge before the separately verified worker release.
- Initial use of the target workspace's staged-path guard was rejected for missing explicit scope. Re-ran it with `--allow renovate.json`; it passed before any commit or push. No scope or guard bypass was used.

- Both exact-head configuration CI runs `45912429590` and `45912433748` passed for repository opt-in commit `14fdda1e4678b2f98bad41cca381b9bc7001cf85`. Merged approved PR #6 with a head-SHA guard, producing main SHA `5225d33acf3388a0a088977213b4c584d1aeeef2`; its exact-main CI `46001074590` also completed/success.
- Final combined-policy dry-run `46001170586`, job `140512887358`, used exact worker commit `151cdf3ace672ed74743f04afd01d0a0ba4d0a1c` against the opted-in repository main. It completed/success with repository `result: done`, `exitCode: 0`, duration 91001 ms. It planned a PR #3 metadata update and lockfile maintenance, with no merge. Sorted before/after branch/head, PR state and non-PR Issue snapshots are identical; evidence is stored in the owner-only directory `/tmp/mw-automerge-evidence.4cTYcy`.
- After the full local gate, strict target config validation, successful repository CI, successful combined dry-run and final diff inspection, published worker commit `151cdf3` to main. The final worker delta is the global guard removal, the matching existing policy tests and the app map; no dependency, workflow schedule or registry change was made in this rollout.
- Live verification run `46001941298`, job `140515544069`, completed/success with repository `result: done`, `exitCode: 0`, duration 96095 ms. It updated PR #3 and created the already-configured weekly lockfile-maintenance PR #7 (head `2c05bed792080c9afd6d7ec5d69af491bb963f56`). No update was merged.
- Actual PR #3 now displays `Automerge: Enabled`. Its head remains `be108fbdd38e213f871590e6cc4d185e5db095ba`; it remains open and unmerged while its existing CI is red. PR #4 (major) and PR #7 (lockfile maintenance) explicitly display `Automerge: Disabled by config` and remain open and unmerged. This confirms selective activation rather than blanket automerge. GitHub `auto_merge` remains null because platform automerge stays disabled and Renovate owns the merge decision on later runs.
- Approval, implementation, local verification, exact-main CI, combined dry-run and live status validation are complete. The earlier failed dependency-update CI remains outside remediation scope and was not bypassed. No second formal SM-05 review was run; the post-pilot behavior change was explicitly requested and validated against the existing shared policy. Docker cleanup used only the prescribed dangling-image prune; no dangling data remained (0 B reclaimed).

## Related

- Architecture: `docs/product/architecture/maintenance-worker.md`
- Предыдущая задача: `03-10-26-app-02-worker-repo-and-registry.md`; следующая: `03-10-26-app-05-renovate-failures-to-issues.md`

## Server maintenance

Программа `server-maintenance`, этап `SM-05`. Зависимости: [SM-07](24-11-26-app-server-maintenance-project-readiness.md).
Первый проект подключается с `automerge: false` для всех PR; автоматический merge включается только отдельным решением после пилота. Проверить dry-run и реальный пилотный PR.
[Индекс программы](../../../../../traefik-apps/docs/backlog/todo/server-maintenance/README.md).

## Verification Evidence

<!-- Fill with command, diff/path, or commit evidence for every Done When item. -->

[Short summary](../short/03-10-26-app-03-self-hosted-renovate.md)
