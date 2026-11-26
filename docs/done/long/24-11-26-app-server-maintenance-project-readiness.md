---
type: done_long
status: done
project: app
created: 2026-11-24
campaign: server-maintenance
task_id: SM-07
labels:
  - server-maintenance
area:
  - security
  - maintenance
related_code:
  - app/bin/mw
  - app/test/mw.bats
source:
  kind: discussion
---

**Commits:**
- app `4519d4e` — "feat: enforce project readiness checks and dry-run onboarding"
- app `e1fc2fa` — "Merge task/server-maintenance-project-readiness"
- workspace `30335fe` — "docs: define readiness gates and pilot handoff"


# SM-07 — Готовность проектов к подключению

**Status:** done
**Last checked:** 2026-11-26

## Goal

Определить gates подключения проектов, подготовить один пилот и оформить отдельные задачи подготовки остальных в их workspace.

## Context

Worker workspace публичный: конкретные проекты и registry contents сюда не копировать. Реальные данные — в разрешённом приватном registry/инвентаре. Здесь только общий onboarding; изменения каждого приложения имеют собственную repo-local задачу.

Зависимости: [SM-01](../../../../traefik-apps/docs/done/short/24-11-26-server-maintenance-inventory.md) для подготовки реального пилота; общий контракт и фикстуры можно готовить независимо.

После readiness обслуживание пилота включает [SM-06d](../../backlog/todo/server-maintenance/26-11-26-app-server-maintenance-pilot-activation.md). Repo-local задачи остальных проектов должны различать stateless и stateful gates; фактические rollout-этапы — SM-09b/SM-09c в traefik-apps. Создание задач не даёт права подключать или деплоить эти проекты в рамках SM-07.

## Non-goals

Не менять произвольные приложения из worker, не подключать production, не создавать secrets/routines и не включать automerge; не ослаблять CI ради зелёного статуса.

## Invariants

Для подключения обязательны lockfile и scripts/verify.sh: Docker-only, без реальных секретов, CI вызывает его на PR. Для web/API нужен содержательный smoke/health. БД/миграции проверяются отдельно. Пилот один, merge ручной. Приватные имена и registry не публикуются.

## Change Budget

Не более 4 production-файлов app/, 0 новых зависимостей, 1 пилот. Изменения приложений — в собственных задачах; 0 generic plugin/verification framework.

## Verification

```bash
bash app/scripts/verify.sh
```
Bats fixtures: lockfile/verify/CI готовы — успех; отсутствие обязательного условия — конкретный отказ. Repo-local задача пилота выполняет bash scripts/verify.sh из его корня, Docker test/build/smoke с синтетическими настройками. Сначала синтетический registry и dry-run; красный CI блокирует подключение.

## Implementation Steps

1. Сверить существующий mw add и добавить только отсутствующие readiness gates.
2. По закрытому инвентарю создать задачи каждого приложения у него в workspace: пути CI/verify/lockfile/health и точные checks.
3. Подготовить пилот, проверить gates на fixtures и сухом прогоне.
4. Записать порядок подключения и передачу digest-метаданных без публикации частного списка.

## Done When

- [x] bash app/scripts/verify.sh проходит; положительные и отрицательные readiness fixtures проверены. — Evidence: `/tmp/sm07-worker-verify.log`: ShellCheck + 30 Bats PASS.
- [x] У пилота зелёный CI и Docker verify с синтетическими настройками. — Evidence: `/tmp/sm07-pilot-verify-final.log`, `/tmp/sm07-pilot-ci.log`: 90 browser tests + production smoke PASS locally and in PR CI; exact SHA/run linkage in private readiness record. Main onboarding remains blocked until manual merge and fresh main CI.
- [x] У остальных проектов есть repo-local задачи с конкретными пробелами; частные имена не опубликованы. — Evidence: seven existing task paths, eight application repos accounted for in private readiness record; new-task validator warnings: 0.
- [x] Пилот без automerge и production-доступа. — Evidence: draft PR autoMergeRequest=null; read-only contents permission; no deployment/secret/registry/routine calls; isolated Docker verification.
- [x] Нет подтверждённых blocker/high после одного review; diff в бюджете; каждый критерий имеет evidence. — Evidence: Review Evidence below, unchanged diff hash; four worker paths, five pilot paths, 0 new package dependencies/frameworks.

## Related

[Индекс программы](../../backlog/todo/server-maintenance/README.md). Метка: `server-maintenance`.

## Implementation Evidence

- `app/bin/mw`: dry-run performs only readiness reads; lockfiles include npm/uv/Bun/Go; verify must contain a direct Docker command or command array; PR workflow must invoke verify; latest workflow run must be successful for the resolved default-branch commit. Incomplete Git trees and missing/unavailable/stale/red/pending CI fail closed. YAML/shell preflight is intentionally bounded; actual Docker isolation, CI conditions and meaningful smoke/data behavior require repo-local evidence as documented in `docs/runbook-prod.md`.
- `bash app/scripts/verify.sh`: PASS — ShellCheck and 30 Bats tests on Bash 3.2. Positive/negative fixture registry, dry-run no writes, missing requirements, comment/echo/push-only workflow, host-only verify, stale/failed/cancelled/skipped/pending CI, Bun lockfile, and incomplete tree covered. Log: `/tmp/sm07-worker-verify.log`.
- Four changed app paths: `bin/mw`, `compose.yml`, `test/mw.bats`, `PROJECT_MAP.md`; no dependencies/framework added. Test scratch `/tmp` is bounded to 64 MiB tmpfs after observed Docker ENOSPC; no additional service or persistent volume.
- Seven application preparation tasks created in their own workspaces: separate stateless/stateful contracts, concrete existing paths/gaps, exact verify command, CI/smoke and data gates, numeric budgets. Their existing validators report no warnings for the new files. One single-repo project has no validators; mandatory sections/frontmatter/commands checked directly. Unrelated pre-existing document warnings remain untouched.
- One pilot is implemented in its own WIP task and task branch with a draft PR. Exact private project/task paths, source SHA, CI URLs, inventory coverage and explicit exclusions are only in `$HOME/.local/share/traefik-apps/maintenance/sm07-readiness-20261126.json` (0600), outside Git.
- Real default-branch preflight with a temporary synthetic registry correctly refuses the still-unprepared main branch, without registry writes. Manual pilot merge and fresh main CI remain prerequisites before any later onboarding; branch CI evidence does not bypass this guard.
- Generic onboarding order, stateless/stateful gates and the distinction between local image ID, registry manifest digest, source SHA and observed production digest are documented in `docs/runbook-prod.md`.
- No actual registry entry, secret, routine, schedule, automerge or production changes. Pilot draft PR explicitly has automerge disabled. No production SSH access required.

## Review Evidence

Decision before changes: no intervention required. One evidence-only review against the frozen contract; `NO_BLOCKING_FINDINGS`.

Worker HEAD: `267191d3ba98fd1d9b2162416c1c72a4ac15383b`; SHA-256 of diff for the four approved paths: `37b2479be69fe571e344acac2055e5a659341eb506e0e5ec277b277dee861640`. Pilot snapshot and CI linkage are recorded in the private readiness record. No implementation changes after this review.

Final verification: local pilot Docker verify PASS with 90 tests and production-image smoke; PR CI PASS on the final task head. Tested local platform is linux/arm64; CI platform is linux/amd64. Actual CI/source/image IDs remain in the private record. Manual pilot merge/main CI and activation are separate from completed readiness preparation.

## What Changed

- Добавлены readiness gates и `mw add --dry-run`: lockfile, прямой Docker invocation, PR verify workflow, успешный CI для точного default-branch SHA; неподтверждённое состояние блокирует подключение.
- Подготовлен один пилот в его собственной задаче и семь задач остальных приложений, с отдельными restore/migration gates для stateful. Частные имена и metadata остаются во внешнем закрытом inventory.
- Документирован порядок подключения и передачи source/image/digest metadata. Main merge пилота и последующая активация остаются отдельными действиями.

## Verification Evidence

- Завершающий `bash app/scripts/verify.sh` прошёл: ShellCheck и все 30 Bats tests на Bash 3.2; typecheck/build неприменимы этому Bash CLI. Лог: `/tmp/sm07-worker-completion-verify.log`.
- `bash scripts/verify.sh` прошёл: context budget, flow ownership, docs frontmatter и task contract. Лог: `/tmp/sm07-workspace-completion-verify.log`.
- У пилота сохранены и подтверждены 90 browser tests + production image smoke локально (linux/arm64) и в успешном CI (linux/amd64). Точный head/tested merge SHA и CI run находятся в приватном readiness record; сам record проверен, все семь task paths существуют, CI success и выключенный automerge повторно подтверждены при закрытии.
- Один review сохранён без повторного запуска: `NO_BLOCKING_FINDINGS`. Commit `4519d4e` содержит проверенный snapshot; локальный merge `e1fc2fa` имеет идентичное дерево. Бюджет: четыре app paths, пять pilot paths, 0 новых package dependencies/frameworks.
- Worker commit `4519d4e` локально слит в main как `e1fc2fa`; task branch удалена. Публичный runbook закоммичен отдельно как `30335fe`. Push/deploy/активация не выполнялись; draft PR пилота остаётся для ручного merge, затем нужны свежий main CI и dry-run перед подключением.
- Каждый критерий Done When выше содержит evidence; отсутствие private names в публичном результате проверено по outgoing diff. Несвязанные workspace изменения в коммиты закрытия не включены.

[Short summary](../short/24-11-26-app-server-maintenance-project-readiness.md)
