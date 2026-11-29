---
type: done_long
status: done
project: app
created: 2026-11-28
campaign: server-maintenance
area:
  - security
  - registry
  - routines
related_code:
  - app/bin/mw
  - app/registry.json
  - app/scripts/security-scan.sh
  - app/scripts/security-sync.sh
  - app/scripts/security-report.jq
  - app/test/security-targets.bats
related_docs:
  - docs/runbook-prod.md
  - docs/product/architecture/maintenance-worker.md
source:
  kind: observation
---

**Commits:**

- app `447be6b` — "test: prove native nested security scan and repair"
- app `cead9ab` — "feat: isolate security scan and repair by trusted targets"
- app `9e6ddd0` — "fix: block security publication before invalid target side effects"
- app `c40a9cf` — "docs: record approved source lockfile preparation"
- app `6e2ff1a` — "feat: record verified security target acceptance"
- app `9e4629b` — "Merge task/explicit-security-scan-targets"
- workspace `a4b9919` — "docs: document trusted security scan targets"
- connected-source `b0ed0a3` — "fix: allow tracked npm lockfile in security scans (verified PR head)"
- connected-source `6a11053` — "fix: allow tracked npm lockfile in security scans (published main)"


# Явные директории security scan: registry → Issue → fix → guard

**Status:** done
**Last checked:** 2026-11-29

## Goal

Добавить в worker явные цели сканирования внутри одного репозитория, чтобы
Docker в корне и npm-приложение в поддиректории проверялись независимо.
Одна и та же доверенная цель должна определять scan, идентичность Issue,
исправление и обязательный rescan перед публикацией fix PR.

## Context

Пользователь выбрал вариант с явными директориями в worker вместо изменения
структуры приложения или автоматического поиска компонентов в Vuelta.
Живой onboarding выявил пробел: scan корня успешно выбрал `stack=docker`,
`input_categories=[docker-manifest]`, все findings были image; вложенный npm
manifest/lock этим запуском не проверялся. Частные репозитории, реальные
пути компонентов и ссылки на evidence определяются по private matrix активной
fleet-задачи, не включаются в публичные workspace docs.

Текущий runner передаёт Vuelta только корень checkout. `security-report.jq`
добавляет scope `packages` даже Docker-only отчёту; такому отчёту нельзя
разрешать закрытие package Issues. `security-fix` и guard также используют
корень после `fix_checkout`, поэтому одного дополнительного scan недостаточно.

Принятый Vuelta уже имеет `--directory`, отдельные JSON results, read-only scan
и fix; менять его исходники, версию или checksum в этой задаче не планируется.
Способность принятого бинарника работать с tracked вложенным npm-корнем нужно
доказать реальным scan/fix/rescan на синтетической fixture до rollout.
Это отдельный контракт: schema/CLI изменения выходят за бюджет fleet onboarding.

## Non-goals

- Не менять Vuelta, scanner pin/config, Docker/tooling dependencies или стек приложения.
- Не переносить файлы приложения; не добавлять рекурсивный поиск компонентов,
  отдельный scanner image/service, второй registry или вторую routine на компонент.
- Не менять Renovate policy, automerge, production/deploy, SSH, TLS, firewall,
  cloud Setup, secrets, API triggers или расписания.
- Не исправлять существующие image findings и не выполнять массовую миграцию,
  переписывание, закрытие или удаление существующих Issues.
- Connected-app exception approved by the user after the reproduced ignored-lock
  blocker: add exactly one root `.gitignore` negation for the selected tracked npm
  lock, verify and publish that source-only fix. No other connected-app changes.
- Не публиковать worker main и не запускать live sync/fix на подключённых
  репозиториях для приёмки: реальные pipeline runs используют dry-run,
  реальные repair проверки — только синтетический временный репозиторий.

## Invariants

- Сохранить `schema_version: 1`, прежние поля, уникальность repos и старые команды.
  Новый optional `scan_targets` внутри project — map от repo из его `repos[]`
  к 1–8 целям. Отсутствующий map/key сохраняет неявную цель `root` с path `.`
  и прежним autodetect. Пустые списки и неизвестные поля отклоняются до writes.
- Каждая явная цель имеет стабильный lowercase kebab-case `id`, нормализованный
  относительный `path`, ожидаемый `stack` (`docker` или `node`); для `node`
  обязателен `package_manager: npm`. ID `root` зарезервирован для `.`;
  ID и paths уникальны в пределах repo. Явные новые Python/другие adapters
  вне scope; существующие проекты с неявным root продолжают работать.
- Проверять path до scanner/repair: запрет absolute paths, `..`, пустых сегментов,
  управляющих/shell-метасимволов, secret-like путей и symlink в любом компоненте.
  Не следовать symlink; цель должна существовать внутри выбранного checkout.
  Missing/invalid target не заменяется корнем. Сохраняются tracked input и secret exclusions.
- Пример конфигурации ниже синтетический; реальные имена остаются в private app.

```json
{
  "scan_targets": {
    "example/nested-app": [
      {"id": "root", "path": ".", "stack": "docker"},
      {"id": "frontend", "path": "frontend", "stack": "node", "package_manager": "npm"}
    ]
  }
}
```

- Один checkout на repo, последовательный scan каждой цели, отдельный JSON на
  `(repo, target ID)`. Один общий scanner/config/DB cache; подготовка image не
  переносится внутрь target loop. Ошибка цели видна в результате всего run;
  отчёты успешных целей сохраняются. Urgent API request остаётся максимум один на project.
- Сверять отчёт с ожидаемой целью/stack/manager и подтверждёнными input categories.
  Для npm нужны tracked manifest и lock; пустой Docker-only результат не доказывает
  отсутствие npm CVE. Failed/partial/malformed/missing отчёт не закрывает Issues своей цели.
- Для вложенных пакетов scope включает стабильный target ID, например
  `packages:frontend`; одинаковые CVE/package в разных целях не смешиваются.
  Закрытие разрешает только полный повторный scan той же цели и того же типа
  входов. Docker-only scan не объявляет package coverage и не закрывает package Issues.
- Сохранить существующие root package/image keys, resolved digest/platform scopes,
  Issue numbers, attempts, lease и downstream labels. Legacy Issue без target metadata
  разрешается только как прежний root; отсутствие npm coverage не вызывает миграцию
  или закрытие legacy package Issues. Равный root report не порождает дубли/лишние writes.
- Новые Issue содержат target identity; путь исполнения берётся из доверенного
  registry, не из произвольного Issue text. Неизвестный target, подмена или drift
  его path/stack/manager блокируют repair/publication до явного решения о миграции.
- `security-fix` и guard выбирают тот же target из registry и запускают Vuelta
  в нём. Git checkout/branch/diff и полный `scripts/verify.sh` остаются от repo root.
  PR разрешается только после полного rescan выбранной package-цели с отсутствующим
  ID/alias и package. Чистый другой target, зелёный verify или partial этого не заменяют.
  Image remediation остаётся ручным handoff; root compatibility не даёт image автоfix.
- Bash 3.2, REST через gh api, Docker-only gates, checksum pin и отсутствие новых
  credentials сохраняются. Ни JSON отчёты, ни argv/logs не раскрывают secrets.

## Change Budget

- Не более 8 production/config files, 8 test/support files и 6 docs/context files;
  суммарно не более 22 файлов. Approved paths перечислены ниже.
- 0 новых runtime/dev dependencies, сервисов и abstraction layers; переиспользовать
  существующий CLI/runner и общую проверку целей. Публичная npm dependency
  синтетической repair fixture — тестовые данные, не dependency worker.
- Не более 8 целей на repo; миграция ровно 1 уже зарегистрированного private repo
  с root Docker и одной вложенной npm-целью. Другие registry entries не менять.
- 0 live Issue writes/closures, 0 live fix PR, 0 production operations.
  Новая CI fixture работает на native Linux/amd64 с Contents read, без пользовательских
  secrets; права на скачивание принятого worker release используются только там.
- Within the existing numeric limits, count the approved connected-app root
  `.gitignore` as one production file (exact private repo recorded in the matrix).
  Connected-app Docker verification and exact-source CI are required for it.

## Task Paths

Production/config:
- `app/bin/mw`
- `app/registry.json`
- `app/scripts/security-scan.sh`
- `app/scripts/security-sync.sh`
- `app/scripts/security-report.jq`
- `app/ops/maintenance/onboarding.json`
- `app/.github/workflows/security-targets-acceptance.yml`
- `app/scripts/update-project-map.sh`
- Root `.gitignore` of the single connected private app identified in the private
  matrix, limited to the user-approved lockfile negation.

Tests/support:
- `app/test/mw.bats`
- `app/test/security.bats`
- `app/test/security-runner.bats`
- `app/test/security-cache.bats`
- `app/test/security-targets.bats`
- `app/test/security-targets-acceptance.sh`
- `app/test/stubs/gh`
- `app/test/renovate.cjs`

Docs/context:
- `app/AGENTS.md`
- `app/PROJECT_MAP.md`
- `app/SECURITY-SCAN.md`
- `app/.claude/skills/fix-dependency/SKILL.md`
- `docs/runbook-prod.md`
- `docs/product/architecture/maintenance-worker.md`

## Verification

```bash
bash app/scripts/verify.sh
app/bin/mw list
bash app/test/security-targets-acceptance.sh --check-fixture-ci
bash app/test/security-targets-acceptance.sh --workflow-dry-run
bash /private/tmp/mw-lock-ignore.eqh8pL/scripts/verify.sh
```

Создать acceptance helper и CI workflow в указанных Task Paths. Workflow запускает
native Linux/amd64 fixture на PR и вручную; helper проверяет CI/artifacts точного
HEAD, а для уже существующего security workflow dispatch делает только dry-run
на текущей опубликованной task branch. Poll — REST, до 15 минут, без автоматического
повторного dispatch; pending/timeout/failed не считается success. Не читать полные
сырые CI logs: сохранять allowlisted machine JSON, command/exit/SHA/run IDs и metrics
в private evidence. Synthetic fixture не получает connected-repo credentials.

Обязательные проверки:
- Docker Bats: валидные/невалидные targets, duplicates, unsafe/symlink/missing paths,
  отсутствующий lock, ложный stack/manager, no writes до validation; legacy registry
  и Renovate allowlist работают без миграции.
- Scope regression: одинаковая CVE/package в двух npm-целях; устранение только в одной
  сохраняет вторую. Clean Docker не закрывает npm; partial/malformed target не закрывает
  его Issues. Legacy root keys, attempts/leases/labels и повтор без дублей сохраняются.
- Fix/guard regression: доверенный target выбран и для fix, и для rescan; root verify
  обязателен. Подменённый/drifted ID/path, исчезнувшая цель, другой чистый target,
  оставшаяся CVE/alias или неполный rescan блокируют publish.
- Реальная CI fixture с принятым checksum-pinned Vuelta: tracked root Docker и
  вложенный npm manifest/lock; scan подтверждает правильные inputs, native package fix
  меняет только выбранные manifest/lock, затем rescan подтверждает устранение finding.
  GitHub Issue metadata для проверки worker fix/guard подменяется локально; реальные
  GitHub writes/push/PR и production данные не используются. Stub-only успех недостаточен.
- Dry-run на одном private repo: root Docker report и отдельный `node/npm` report с
  package-manifest/package-lock inputs, общий scanner ID и DB reuse между целями.
  Пустой npm findings допустим только при доказанной package coverage. Existing root
  Issue identities не меняются; dry-run не пишет Issues и не вызывает routine.

## Implementation Steps

1. Зафиксировать legacy fixture/Issue keys и доказать scan/fix вложенной tracked npm
   fixture принятым Vuelta; выявленный backend blocker не обходить копированием manifest.
2. Добавить optional schema, единый resolver/validation и backward-compatible root default.
3. Протянуть target identity через runner, отчёты и scope-aware Issue sync/closure.
4. Протянуть доверенный target в security-fix/guard, сохранив root Git/verify и image handoff.
5. Добавить regression/real CI acceptance, настроить targets одного private repo,
   выполнить dry-run и записать evidence; обновить инструкции и карты.

## Stop Conditions

- Нужны изменения Vuelta/binary pin, новая dependency/service/abstraction, иной schema
  version, >8 targets, второй мигрируемый real repo или выход за любой file budget —
  остановиться и пересмотреть контракт по конкретному новому внешнему факту.
- Принятый native scan/fix не поддерживает tracked вложенный корень, недоступен точный
  CI/binary/artifact или required gate красный/pending — записать blocker; не выдавать
  stub/другой stack/другой SHA за приёмку и не ослаблять проверки.
- Legacy keys/leases нельзя сохранить без массового изменения Issues, target mapping
  требует неоднозначной миграции либо необходимы secret values/production access —
  остановиться; не читать credentials и не делать live cleanup для получения зелёного отчёта.

## Done When

- [x] Все команды Verification прошли; native scan/fix/rescan nested fixture подтверждён точным CI SHA и artifacts, не только stubs.
- [x] Optional targets валидируются до writes; legacy registry/команды/Renovate работают; unsafe/missing/drifted targets отвергаются.
- [x] Один private repo имеет отдельные доказанные Docker и npm scopes, общий scanner/cache и успешный no-write/no-trigger dry-run.
- [x] Scope-isolated closure, защита partial/unknown coverage и одинаковой CVE в разных целях проверены; existing root Issues не дублируются и не теряют state.
- [x] Fix и guard используют выбранный target, полный repo-root verify и требуемый rescan; false-green/подмена/retarget блокируют publish.
- [x] Нет connected-app изменений кроме отдельно одобренного lockfile ignore exception; нет production, secret, schedule или live Issue изменений; public docs без private имён; private matrix/evidence обновлены.
- [x] Diff в Change Budget; каждый критерий имеет воспроизводимое evidence; ровно один evidence-only review без подтверждённых blocker/high.

## Related

- [Worker architecture](../../product/architecture/maintenance-worker.md).
- [Verification contract](../../product/architecture/verification-contract.md).
- [Production runbook](../../runbook-prod.md).

## Execution Evidence — 2026-11-28

- User confirmed the frozen contract and five-step plan. Created app branch
  `task/explicit-security-scan-targets` from `d7e9410`; app working tree was clean.
- Added only the native synthetic prerequisite fixture and its PR/manual workflow.
  Worker schema, registry, Issue synchronization, fix/guard and scanner pin are
  unchanged until that prerequisite is demonstrated. Local Docker is Linux/arm64;
  native Linux/amd64 evidence must come from CI.
- `bash app/scripts/verify.sh`: exit 0; ShellCheck, 113 Bats, 9 Renovate tests.
  Additional Docker ShellCheck for `test/security-targets-acceptance.sh`: exit 0.
- Published the fixture on the task branch as `447be6b` and opened a draft worker
  PR for native CI. Exact private run/PR identities and downloaded legacy reports
  are retained outside these public docs in
  `/private/tmp/mw-targets-evidence.lU90lt`. No worker-main publication or live
  connected-project security action was performed.

## Execution Evidence — 2026-11-29

- Native prerequisite on the fixture commit passed: tracked nested npm inputs,
  selected CVE repair limited to nested manifest/lock, and complete rescan proving
  that finding absent while unrelated remaining CVEs stayed visible. Bounded
  artifacts are retained in the private evidence directory above.
- Implemented trusted target schema/resolver, per-target runner/report metadata,
  coverage-aware scoped synchronization and registry-selected fix/guard. Preserved
  legacy root identity/body/state on equal reports and protected duplicate closure
  by coverage scope. Added regression coverage and real worker fix/guard fixture.
- Configured exactly one private registered repo with Docker root and nested npm.
  No other registry entries changed. Source app code and scanner pin/config are
  unchanged. Private acceptance matrix: `app/ops/maintenance/onboarding.json`.
- `bash app/scripts/verify.sh`: exit 0; ShellCheck, 129 Bats, 10 Renovate/policy
  tests. Extra Docker ShellCheck for the acceptance helper and focused runner
  checks passed. `app/bin/mw list`: exit 0. Diff/staged path checks passed.
- Published app implementation commit `cead9ab` only to the existing task branch
  to obtain final exact-HEAD native CI and workflow dry-run evidence. No main
  merge/publication or connected-project Issue/routine/production action.
- Review pass has not run; it remains the single mandatory completion pass.
- A new negative publication regression reproduced a draft-push attempt after a
  target disappeared. Added publication preflight before failure-flow side effects;
  the test now proves zero pushes and zero Issue writes. Preserved manual exported
  image handoff when explicit source targets omit root. Reject `.npmrc` presence
  by metadata before scanner inspection under the workspace secrets policy.
- Native worker fix/guard succeeded on implementation SHA `cead9ab`; artifact
  checker initially missed existing ZIP members because `grep -q` could cause
  SIGPIPE under `pipefail`. Replaced early-exit pipeline matching and successfully
  rechecked the same bounded native artifact. This was a checker failure, not a
  native scan/fix failure; no raw CI logs were read.
- Published minimal fixes as `9e6ddd0`. Full local gate: exit 0, 130 Bats and
  10 policy tests; focused target regressions and helper ShellCheck passed after
  the final metadata-only validation addition. Final native CI and exactly one
  no-write workflow dry-run are running on that exact SHA. Diff remains 17 app
  files plus the two approved workspace docs, within all frozen limits.
- Final native CI on exact SHA `9e6ddd0`: success. Bounded `result.json` proves
  Linux/amd64, stage complete, exit 0; `worker.json` proves real worker fix/guard,
  root verify required, target drift rejected and zero GitHub writes. The helper
  `--check-fixture-ci` returned 0. CI also ran the complete Docker gate on that SHA.
- The single real `--workflow-dry-run` on the same SHA returned 1. Retained mode
  JSON proves dry-run true; routine job skipped and no request artifact exists.
  Root Docker scan succeeded with 351 image findings; nested npm report is
  `invalid_target`, so npm coverage and the complete real acceptance remain unproven.
- New external fact: connected default-branch tree contains the npm manifest and
  lock as regular tracked blobs, but root `.gitignore` ignores `package-lock.json`.
  Tarball reconstruction with `git add --all` therefore omits the lock from the
  fresh index. The resolver also intentionally rejects ignored tracked inputs;
  force-adding does not repair that policy conflict. Synthetic Docker reproduction
  returned 0 and proves both rejection paths. Actual source SHA and exact run IDs
  are stored only in the private matrix/evidence.
- Stop at the frozen connected-app boundary. Do not alter the connected `.gitignore`,
  drop ignore rules, force-admit ignored inputs, copy manifests, change Vuelta/pins,
  retry dispatch automatically, publish main or claim acceptance. A proposed
  one-line exception for the selected npm lock is prepared only as a private patch
  at `/private/tmp/mw-targets-evidence.lU90lt/fix-ignored-lock.diff`; applying and
  publishing it requires separate connected-app scope. Review pass remains zero.
- User explicitly approved the prepared one-line connected-app exception. Scope
  amendment is based on the observed default-branch ignored tracked lock; existing
  numeric budgets, scanner policy and no-production/no-live-Issue constraints stay
  fixed. Use an isolated source checkout; verify before publication, then rerun
  acceptance only after the new source commit is available. No new backlog task
  is required for an ordinary fix under the connected workspace instructions.
- Approved source exception is one line in root `.gitignore`; isolated checkout
  `/private/tmp/mw-lock-ignore.eqh8pL`. Full local Docker gate returned 0, and
  `git ls-files --cached --ignored --exclude-standard` no longer lists the lock.
  Exact source PR CI passed; outgoing diff rechecked as one file, one addition,
  zero deletions. Source-only PR was merged after those checks. Private matrix
  retains source commit/PR/CI identifiers; no worker-main publication occurred.
- Worker evidence checkpoint `c40a9cf` records the approved source preparation.
  Runtime code remains exactly the previously verified implementation. Native
  fixture runs on that exact checkpoint; one new dry-run dispatch was started
  only after confirming the approved source commit on default main. Previous
  failed dry-run is retained as historical blocker evidence, not overwritten.
- Final native helper on exact worker HEAD `c40a9cf`: exit 0, Linux/amd64,
  complete real worker scan/fix/guard and root verify; full worker Docker gate
  passed in that CI (130 Bats, 10 policy checks). Source merged commit CI also
  passed; source main was unchanged before/after the real dry-run.
- Final `--workflow-dry-run`: exit 0. Docker root and independent node/npm target
  both produced successful vulnerability reports with required input categories.
  npm report contains 61 findings (not a clean result), package manifest/lock
  coverage, shared pinned scanner and DB hit with zero download attempts. Scanner
  archive restored with zero pulls/builds. Routine job skipped, dry mode true,
  no routine artifact or live Issue writes. Exact run IDs and bounded artifacts
  reside in the private matrix and the native/dry `c40a9cf` evidence directories.
- Compared actual Docker report identities against the pre-task normalizer:
  all 351 root keys match exactly. Scope/state/no-extra-write regressions are
  covered by `test/security.bats` and `test/security-targets.bats`.
- Final diff budget: 8 production/config files (including the approved connected
  `.gitignore`), 6 test/support, 6 docs/context; 20 total. No new dependency,
  service or abstraction layer. Final private matrix updated; review pass remains
  deferred to `/complete-task`, so the task stays WIP and no done record is created.

## Verification Evidence

- Completion reran all five Verification commands successfully: worker Docker gate
  (130 Bash 3.2 Bats, 10 policy checks), registry listing, exact-HEAD native fixture
  artifact check, retained workflow dry-run check, and connected-source Docker gate.
  No new dispatch was needed. Private completion logs and machine JSON are under
  `/private/tmp/mw-targets-evidence.lU90lt/completion` and the recorded evidence dirs.
- Optional schema, unsafe/missing/ignored/symlink inputs and target drift: executable
  cases in `app/test/security-targets.bats`; legacy/Renovate compatibility additionally
  checked by `app/test/mw.bats` and `app/test/renovate.cjs` in the passing gate.
- Same CVE/package across targets, scope closure, partial/unknown coverage and legacy
  attempts/state/body preservation: `app/test/security-targets.bats` and
  `app/test/security.bats`. Actual root key comparison matched all 351 keys.
- Native exact-SHA fixture proves accepted-binary nested scan, selected manifest/lock
  repair, requested finding absence, real worker guard and full root verification.
  Actual dry-run proves independent Docker/npm inputs, 61 npm findings, shared pinned
  scanner/DB hit (zero download attempts), zero image pulls/builds and skipped routine.
- User-approved source exception: exactly one `.gitignore` addition; local Docker,
  source PR CI and merged source main CI passed. Source SHA was stable throughout
  dry-run; private matrix carries source commit/PR identities. No other connected
  source, production, secret, schedule, live Issue or vulnerability-fix PR changes.
- Single evidence-only review at completion: intervention not warranted; no admissible
  blocker/high; result `NO_BLOCKING_FINDINGS`. Runtime code unchanged by review.
  Reviewed full task delta from app base `d7e9410`, current evidence metadata, tests,
  native/dry artifacts and approved source-only patch against the amended contract.
- Final implementation budget: production/config 8, test/support 6, docs/context 6,
  total 20; dependencies/services/abstraction layers added 0. All Done When items
  have the command, path or bounded machine artifact evidence listed above.

## What Changed

- Optional validated registry targets and shared directory resolver; one checkout,
  separate target reports, shared scanner/config/DB and no root fallback.
- Target-aware Issue scope/metadata and closure; legacy root keys and state retained,
  Docker-only and incomplete scans cannot clear package Issues.
- Registry-selected fix/guard/rescan with repository-root Git/verify and publication
  preflight; image remediation remains manual. Native CI and regression coverage.
- One registered private repo now has root Docker and nested npm targets. The
  separately approved source-only ignore exception was verified and published.
  Runbook, architecture, app context/map and private evidence updated.
- Completion commits: app acceptance `6e2ff1a`, guarded local merge `9e4629b`,
  workspace implementation docs `a4b9919`; earlier task commits are recorded below.
  Local task branch removed safely after unsetting its stale upstream tracking;
  worker remote main was not pushed. Approved connected-source main fix is
  `6a11053` (tested source PR head `b0ed0a3`); identities remain in private matrix.

[Short summary](../short/28-11-26-app-explicit-security-scan-targets.md)
