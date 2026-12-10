# Production Runbook

Operational reference for `maintenance-worker`. The worker has no servers and is never deployed to one: it runs in GitHub Actions of the worker repo `app/` and in Claude routines, and never touches production of connected projects. Design: `docs/product/architecture/maintenance-worker.md`.

Required security verification is an optional project `security_verification` map
from registered repo to a nonempty unique list of trusted workflow paths, for
example `{"acme/web":[".github/workflows/verify.yml"]}`. Configure one reviewed
pilot after `mw security-verification acme/web <pr-number>` and
`mw security-automerge --dry-run` succeed with API-confirmed access. Publishing
the worker registry follows the normal release procedure. Unconfigured repos
retain legacy CI checks. No merge/risk mode is enabled by this setting.

Configured workflows must be active, present on the default branch and unchanged
at PR HEAD, as must `scripts/verify.sh`. Supported definitions use one direct
`- run: bash scripts/verify.sh` step, with its default GitHub step name, without
conditional execution, custom shell/working directory or failure suppression.
They use one checkout action, with no ref, repository or path override or extra actions.
Other layouts fail closed and need an explicit migration. All required workflows
need a current-head same-repo PR run with successful latest attempt/jobs and an
executed verify step. Runs/jobs paginate fully; reruns and unknown results block
merging. `mw security-verification <repo>` checks default-head push evidence;
adding a PR number checks its exact head without writes. This acceptance command
tests the required-workflow gate; automerge also enforces its existing eligibility,
publication, CI and fresh-base gates.

Keep coverage evidence in private `app/ops/maintenance/security-readiness.json`.
Run `bash app/scripts/check-security-readiness.sh app/ops/maintenance/security-readiness.json`
to validate registry coverage, positive/negative evidence and owned gaps. This is
a structural gate; native CI and source inspection support scenario claims.
Refresh exact SHA/CI evidence when auditing a new source revision. Green verify
does not prove untested behavior, merge-to-deploy delivery or rollback. Missing
coverage stays with existing application tasks; deployment evidence stays with
SM-09. Never copy private repo names, source lists or evidence URLs to public docs.

## Where It Runs

| Component | Runs in | Starts |
|---|---|---|
| Renovate, self-hosted | GitHub Actions of `app/` | daily; manual run with dry-run |
| Vulnerability scan, vuelta | GitHub Actions of `app/` | daily |
| Security PR automerge | GitHub Actions of `app/` | every 30 minutes (GitHub fires every 8–10 hours) and right after a security `mw publish`; a live run repeats up to 8 passes; manual dry-run by default |
| Project routine | Claude cloud routine, one per project | weekly on the project's day; API trigger for urgent fixes |
| CI of a connected repo | GitHub Actions of that repo | every PR |
| `mw` | host, routine VM, workflows of `app/` | by hand or as a step |

- Workflows and routines take the worker code from `main` of `app/`: a push there takes effect on the next run.
- A routine works through the claude.ai GitHub connection, so its commits and PRs carry the owner's GitHub user. Routines get none of the secrets below; do not add them to routine environments.
- `mw` reads CI (`ci_check`: check runs and commit statuses) as whoever runs it: on the host, the owner's `gh auth` (OAuth token, scope `repo`); in a routine, the claude.ai GitHub connection. Both read check runs of private repos (checked 2026-12-05), and `mw` needs no other rights for CI. Do not run `mw scan` or `mw status` with a fine-grained PAT: it cannot read check runs, and the command stops with `cannot read CI`.
- GitHub Free: private repos have no branch protection and get 2000 Actions minutes a month. Routine runs draw down the Claude subscription (`claude.ai/settings/usage`).

## Manual Routine Transition To Main

For an existing routine moving from acceptance configuration to the ordinary process,
save the normal prompt `app/projects/<name>/prompt.txt` in the routine's settings. Remove fixed
worker commits, temporary worker branch selection and old Issue/PR restrictions. Keep
the existing repositories, Setup script and `MW_BASE_IMAGES`. Preserve the current
trigger state and leave the disabled schedule off; schedule/API activation belongs
to SM-06d, separately from this manual transition.

Use **Run now** on that saved routine to create one new session. Its preflight must
preserve a dirty checkout by stopping, otherwise fetch and detach at `origin/main`,
confirm the worker SHA, commands and skill, and run the existing bootstrap with TLS
enabled. Record the session link, worker SHA, bootstrap exit code and ordinary queue
outcome. An empty eligible queue is valid; an infrastructure failure or CI pending
after the existing 15-minute limit does not prove a successful transition. The local
`bash app/scripts/verify.sh` gate does not prove saved cloud configuration, VM
bootstrap, queue processing or schedule/trigger state.

Only after that successful run, refresh worker main and verify that the recorded tip
of the approved temporary worker branch is its ancestor. Delete only that branch
without force, then confirm `git ls-remote --heads` for its exact ref exits 0 with
empty stdout. Keep private project names and session/Issue/PR links in private
evidence, outside these public workspace docs. Record the unchanged schedule and
triggers. This manual transition alone does not activate scheduled maintenance.

## Regular Vulnerability Maintenance

The published worker exposes `security-sync`, `security-setup` and `security-fix`.
The daily `security-scan.yml` schedule runs only when the worker Actions variable
`SECURITY_SCAN_ENABLED` is `true`; manual dispatch defaults to dry-run. Enable
only the explicitly approved registry projects. A passing clean scan proves
scanner access and execution, not the full finding/fix lifecycle; record real
finding acceptance separately when a suitable project is available.

For repos with Docker at root and a nested npm application, declare separate
`scan_targets` in the private worker registry; see `app/SECURITY-SCAN.md` for the
synthetic schema example. A Docker-only report proves no package coverage.
Use stable IDs and tracked npm manifest/lock inputs. Fix/guard resolve the same
trusted target; Git and full verify remain at repo root. Identity/path/stack/
manager drift blocks repair until an explicit migration decision.
The tracked manifest/lock must also be unignored. A lock matching `.gitignore`
is rejected when reconstructing a source checkout; resolve that source policy
under connected-app scope, without forcing ignored inputs through the worker.

Before publishing these targets, require exact-HEAD native synthetic CI evidence
from `bash app/test/security-targets-acceptance.sh --check-fixture-ci`, then run
`bash app/test/security-targets-acceptance.sh --workflow-dry-run` on the published
task branch. It dispatches only the existing dry-run workflow and checks Docker
and npm coverage, shared scanner/cache identity, npm DB reuse, and no routine
request. Failed/pending/unknown evidence blocks rollout. Preserve private JSON
evidence outside public docs; never accept stubs or another SHA as native proof.

The accepted Linux/amd64 Vuelta binary is mirrored in the private worker release
`scanner-vuelta-36ef129`. Consumers verify SHA256
`90eac47fc172d1890cd29734594320d478018bfd4ae0a9ebb4ad6d360638a2e7`
before execution and do not fall back to latest. This permanent mirror removes
the upstream CI artifact retention dependency. Routine download uses its existing
worker repository access; workflow download uses its job token with Contents read.

Save the current `app/ROUTINE.md` prompt in the cloud routine before enabling its
weekly schedule: it takes Issues from `app/bin/mw queue <project>`, which puts red
Renovate PR Issues first, then security Issues by severity, and leaves out pull
requests, `no-fix` and image findings. A routine saved with the older prompt keeps
listing Issues oldest first until the owner saves the new prompt in each routine;
a change in git does not update a saved prompt. The skill runs Vuelta first for package vulnerabilities; guard requires
a complete rescan showing the requested finding absent. Scanner failure and
image/deployment remediation are handed to a human. Source verification does not
prove a running digest was fixed. Cloud settings require the owner when no
connected document session is available; changing a repository file alone does
not update the saved routine.

Scanner scratch directories are removed on exit/error/termination without
following symlinks. Workflow downloads/config/reports are removed by an always
step after report upload. Private report artifacts expire after seven days.
Merged PR branches are removed by the repositories' `delete_branch_on_merge`
setting. Preserve branches supporting open PRs, failed work, and reusable scanner
image/DB caches. Local operational evidence belongs outside public docs; never
delete unrelated workspace changes or production volumes during cleanup.

## Secrets

Worker tokens live only in GitHub Actions secrets of `app/`: never in git, `.env`, logs, or Issue bodies.

| Secret | Used by | Token and access |
|---|---|---|
| `RENOVATE_TOKEN` | Renovate workflow, Maintenance alerts, Security PR automerge | classic PAT with scopes `repo` and `workflow`. A fine-grained PAT cannot read check runs: Renovate then sees every PR in a private repo as pending and never automerges, without an error. The classic token sees all repositories of the owner. |
| `SECURITY_TOKEN` | vulnerability scan | fine-grained PAT: read — Contents; write — Issues |
| `ROUTINE_TOKEN_<PROJECT>` | vulnerability scan, to fire the project routine | API token of one routine; it can only start that routine |

Renovate reads check runs to decide automerge; on 403 it logs only at debug level and treats the branch as pending ([`getBranchStatus`](https://github.com/renovatebot/renovate/blob/45.1.0/lib/modules/platform/github/index.ts)). Hence the classic PAT. Security alerts are disabled by this worker's policy.

```bash
cd app
gh secret list                     # names and update dates, never values
```

### Rotation

Give each PAT an expiration date and rotate `RENOVATE_TOKEN` and `SECURITY_TOKEN` before it:

1. Create a new token of the same kind: classic PAT with `repo` and `workflow` for `RENOVATE_TOKEN`, fine-grained PAT with the same repository access and permissions for `SECURITY_TOKEN`.
2. In `app/`, run `gh secret set <NAME>` and paste the value at the prompt; `gh` does not echo it.
3. Run the workflow that uses it manually (Renovate in dry-run) and check the run: `gh run list --workflow <file> --limit 3`.
4. Delete the old token in GitHub settings.

Routine token: on `claude.ai/code/routines`, open the routine → **Edit** → API trigger → **Regenerate**, copy the token (it is shown once), then run `gh secret set ROUTINE_TOKEN_<PROJECT>` in `app/`.

Suspected leak: revoke first (delete the PAT in GitHub settings, or **Revoke** in the routine's API trigger), then create a new token as above.

## Connecting A Project

Use `/connect-project <local path | owner/repo>` (`.claude/skills/connect-project/SKILL.md`): the agent surveys the project, asks for one "yes" on a plan, then runs the steps below as phases with `mw doctor` after each, and creates the routine through the routines API. The owner only generates the routine API token in the web and stores it with `gh secret set` (plus creating a cloud environment when no existing one fits). The steps below are the manual reference for that flow.

1. Prepare the project in its own workspace: PR CI calls `scripts/verify.sh`; verify runs in Docker without real secrets; the repo has a committed lockfile (`package-lock.json`, `uv.lock`, `bun.lock`, `bun.lockb`, or `go.sum`, including subdirectories). A dependency manifest alone is insufficient. Verify the lock actually matches the install/build commands.
   - Web/API: smoke a built production image, check health and meaningful content/API behavior, including a failed request. A process being running or a constant health response alone is insufficient.
   - Stateful: additionally prove backup restore and migrations against disposable synthetic data; define data-compatible rollback separately. Never use a production volume or secret in CI.
   - During initial pilot acceptance, preserve manual merge and disable automerge for every update. Enabling stable patch/minor automerge afterwards requires explicit approval and verified configuration changes. Subsequent stateless rollout is SM-09b; stateful rollout is SM-09c. Neither is authorized by readiness.
   - Inspect the workflow: the direct verify step must be required, run on PRs without paths/branch filters excluding relevant changes, and must not suppress failure with conditions, `continue-on-error`, shell fallbacks, or an unrelated checkout. `mw` requires a direct Docker command or a Bash command array starting with `docker compose`/`docker run` in verify; host-only npm and comment/echo mentions fail. Wrapped/indirect invocations need an explicit entrypoint in verify. This source check does not prove that every gate uses Docker or that real secrets are excluded. `mw` recognizes conventional unquoted `on` scalar/list/block triggers and direct inline/block `run` commands; it is not a YAML/shell interpreter and does not certify these semantics or Docker isolation.
   - CI must be successful for the exact default-branch commit in that verify workflow. Missing, failed, cancelled, skipped, queued, or stale runs block connection; rerun and inspect CI rather than weakening a gate.
   - First use a synthetic registry with fixtures. Then use `MW_REGISTRY=<private-empty-registry> MW_PROJECTS=<empty-folder> app/bin/mw connect <owner/repo> --name <name> --day <day> --dry-run`; this performs only REST reads and leaves labels, registry and settings folders unchanged. Keep actual names and evidence in the private inventory, never these public docs.
2. Run `app/bin/mw connect <owner/repo>... --name <name> --day <mon…sun> [--context-repo <owner/repo>] [--network none|limited|full] [--base-image <image>]...`. It does the whole local part in one run, and a re-run continues from the first step not yet done without duplicating anything:
   - preflight and `add`: if a repo is not ready, it prints what is missing and changes nothing; otherwise it creates labels, opens an onboarding PR with `renovate.json`, and adds the project to `registry.json`. A project already registered with the same repos, day and context repo skips this step; different ones stop the run without changes.
   - `app/projects/<name>/routine.json` (format and defaults: `app/ROUTINE.md` → Project settings folder), with base images from the `FROM` lines of the repos' Dockerfiles; a `FROM` with a variable stops the run until `--base-image` is given. An existing file is only checked, never overwritten.
   - `prompt.txt` and `setup.sh` through `routine-config`, then the output of `mw doctor <name>`.
   `--dry-run` checks everything and prints the `routine.json` it would write, with no writes. `mw add` remains for registering without a settings folder; the verify gate fails while a registry project has no folder, and `connect` creates it.
3. Get the `registry.json` change together with `app/projects/<name>/` onto `main` of `app/`: workflows read the registry from there. Merge the onboarding PR in the project repo.
   - Onboarding sets the project's weekday in `Europe/Madrid`, including lockfile maintenance, and disables automerge with final package rules: one by package name, one for lock file maintenance, which has no package name. After an explicit approval, removing those repository rules opts the project into the shared stable patch/minor automerge policy. The initial global pilot override was removed after live manual-merge acceptance; security-PR exclusions remain forced globally.
   - Existing Renovate configs block connection before any writes; migrate them explicitly rather than overwriting them. A failed onboarding leaves the registry unchanged but may leave labels/branches/PRs. Retry reuses only a matching onboarding branch whose diff adds just `renovate.json`; inspect other partial branches manually.
4. Create the project routine through the routines API (`RemoteTrigger`, as `/connect-project` does), on `claude.ai/code/routines`, or with `/schedule`. The API cannot create a cloud environment (the routine references an existing `environment_id`) or generate the API token; both are web only:
   - repositories: the project repos, the worker repo, and the project's workspace repo if it has one;
   - schedule: weekly on the project's day; prompt, Setup script and environment: `prompt.txt`, `setup.sh` and `routine.json` of `app/projects/<name>/`;
   - connectors: remove every connector the routine does not need, since all are included by default;
   - API trigger: web only, after the routine is saved: **Edit** → **Add another trigger** → **API** → **Generate token**. The token is shown once.
5. Save the token and the trigger id in `app/`: `gh secret set ROUTINE_TOKEN_<PROJECT>`, then `gh variable set ROUTINE_ID_<PROJECT> --body trig_…` (the id from the trigger URL). The vulnerability scan needs both to start urgent runs; without the variable it fails silently for this project.
6. Run `app/bin/mw doctor <name>`. It only reads and prints one `<ok|fail|wait|skip> <check> <detail>` line per check: `registry`, `files`, `base-images`, and per repo `ci`, `onboarding`, `labels`, then `routine-token`, `routine-id`, `schedule`, `heartbeat`. `base-images` fails when a `FROM` image on a default branch is missing from `base_images` in `routine.json`, which happens after Renovate updates a base image tag: fix `base_images`, run `mw routine-config <name>`, then upload `setup.sh` to the routine environment and update its `MW_BASE_IMAGES` on claude.ai (`app/ROUTINE.md` → Prepare the Setup script). Each `fail` is followed by `  next:` with the step to take. Exit `0` means fully connected, `1` a fail, `3` only waits remain (CI still running, no heartbeat before the first routine run). Without a name it prints one line per project. Alerts (`TELEGRAM_TOPICS`, `MAINTENANCE_ROUTINE_SCHEDULES`) are not checked.

Disconnecting: run `app/bin/mw remove <name>`, delete `app/projects/<name>/` in the same commit, and get the change onto `main`; delete the routine on `claude.ai/code/routines`; run `gh secret delete ROUTINE_TOKEN_<PROJECT>` in `app/`; remove `renovate.json` from the project repo through a PR.

### Readiness Handoff

Keep readiness evidence and inventory coverage outside this public workspace: inventory snapshot/date, one pilot, source commit and exact CI run, local Docker verify/smoke outcome, repo-local preparation task paths for every remaining in-scope application, and explicit exclusions/unknowns. No real registry entry, routine, secret, or schedule is created by readiness; activation belongs to SM-06d after its dependencies pass.

Hand off CI image metadata (source SHA, immutable digest, platform, scan result) separately from the observed production digest and inventory collection time. A passing source check does not prove which image runs in production. SM-08a supplies scan evidence; SM-09 proves deployment/rollback and refreshes the production export; SM-06d performs the final comparison. Unknown/mismatched provenance blocks activation.

## Pre-Deploy Checks

Deploy here means a push to `main` of `app/`. Before it:

```bash
bash app/scripts/verify.sh
git -C app log -p origin/main..HEAD    # review for secrets, debug leftovers, weakened guards
```

For changes to the Renovate config or workflows, run the workflow manually in dry-run mode first.

The workflow uses `RENOVATE_TOKEN` (never `GITHUB_TOKEN`) for cross-repository access. On its first installation, the workflow must exist on the default branch for `workflow_dispatch`; do not enable a populated registry until pilot readiness and the required dry-run pass. The shared preset must also be available on the worker default branch before a project can resolve it.

In the Actions UI choose **Renovate → Run workflow**, keep **dry-run** enabled, and optionally select one `owner/repo` already present in the registry. Empty selection processes the registry; an unknown repo fails before Renovate starts. A scheduled run is live, while a manual run defaults to the full no-write preview. PR creation follows the project's weekly window; use its configured day for acceptance. New onboarding retains manual merge until explicitly approved. Opted-in projects use Renovate-managed PR automerge for green stable patch/minor updates and npm lock file maintenance on a subsequent run; major and 0.x updates remain manual, and failing CI blocks merging. GitHub platform automerge remains disabled.

## Security PR Automerge

Optional project `security_automerge` maps registered repos to `verified`,
`dependencies-only` or `manual`, for example `{"acme/web":"dependencies-only"}`.
Absent entries preserve `verified`: all existing security eligibility and CI gates
still apply, including configured required workflows. `manual` blocks every
automatic security merge. Changing a live repo mode requires an explicit owner
choice; introducing this configuration alone does not change existing modes.

CI gate (every mode): all Actions runs on the exact PR head SHA must be
`completed`/`success` (no runs counts as missing), and the latest commit status of
every context must be `success`. The reader is `RENOVATE_TOKEN`, which needs Actions
read on project repos: fine-grained PATs cannot read check runs or suites. Checks
from other GitHub Apps are covered only through `mergeable_state == "clean"`.
CI still running (or not started) on a head committed less than 60 minutes ago,
with nothing failed, skips with `reason=ci_pending`; other non-green CI skips with
`reason=ci_incomplete`. A live run repeats the full pass up to 8 times, 240 seconds
apart (job timeout 45 minutes), while a pass reports `merged PR`,
`branch update requested` or `reason=ci_pending`; dry-run makes one pass. A failed, malformed or truncated
read is `reason=ci_unreadable` and fails the run, so the workflow alert fires.

`dependencies-only` classifies exact base/head trees, every compare commit page
and the complete changed-file list without checkout, install or code execution.
Only modifications to existing regular `package.json`/`package-lock.json` in the
trusted npm target qualify. Other files, added/deleted/renamed files, symlinks,
Docker targets, workspaces, alternate managers and shrinkwrap require manual
review. It supports lockfile v3 and stable exact, caret or tilde three-part
versions (up to six digits per part), retaining the range operator. Only existing
direct dependencies/devDependencies/optionalDependencies may change version:
same-major upgrades, with only patch upgrades in 0.x. Manifest metadata, scripts,
hooks, package additions/removals and other version protocols/ranges are refused.
The lock root must match the manifest; direct locked versions must satisfy it and
obey the same upgrade bounds. Registry tarballs must use canonical npmjs URLs
and integrity metadata; links and same-version integrity/source replacement are
refused. Transitive version changes are not treated as direct major upgrades.
Project verify remains responsible for installation and full dependency-graph
semantics. Unsupported formats and uncertain classification never authorize merge.

Dry-run emits `mode` and stable `reason` codes. Policy success reasons are
`policy_verified` and `policy_dependencies_only`; refusals include `policy_manual`,
`policy_unsupported_target`, `policy_diff_unclassified`, `policy_npm_unclassified`,
`policy_read_error`, `policy_changed` and `policy_target_changed`. Mode/target are
re-read around classification and immediately before the SHA-guarded write.
Full trees detect compare file truncation: GitHub returns changed files only on
the first page, up to 300 ([REST compare documentation](https://docs.github.com/en/rest/commits/commits#compare-two-commits)).
Lock formats and root package entries follow [npm documentation](https://docs.npmjs.com/cli/v11/configuring-npm/package-lock-json/).

After owner selection, edit only that repo entry, run `app/bin/mw list` and
`app/bin/mw security-automerge --dry-run`, then publish through the normal worker
procedure. To restore the previous eligibility, remove that entry or explicitly
set `verified`; `manual` pauses this repo without changing scan/fix routines.
These modes do not alter Renovate policy or certify business correctness or deploy.

`security-automerge.yml` runs every 30 minutes when the worker Actions variable
`SECURITY_AUTOMERGE_ENABLED` is `true`, against the validated registry,
using the existing `RENOVATE_TOKEN` (Contents/Pull requests write, Issues and
Commit statuses read). It never checks out candidate PRs, approves reviews or
bypasses repository rules. No additional routine or token is needed.

A successful security `mw publish` also dispatches one live run (`ref=main`,
`dry-run=false`) in the worker repo (`MW_WORKER_REPO`, default this worker) through
the routine's GitHub connection, so the PR merges about when its CI turns green.
A failed dispatch only prints a warning; the schedule remains the fallback.
Every live run, scheduled, dispatched by `mw publish` or manual, is skipped unless
`SECURITY_AUTOMERGE_ENABLED` is `true`; a manual dry-run always runs.

`mw publish` records successful project verify and complete vulnerability rescan
for the exact published SHA/Issue/target in an Issue comment. Only the PR author's
publication comment with OWNER/MEMBER/COLLABORATOR association is accepted.
The merger requires an open security Issue in fix-proposed, matching same-repo
worker PR, successful check runs, GitHub Actions suites and latest commit statuses
on that SHA. Missing, pending, skipped, cancelled and failed results block merge.
Application-code fixes and security major updates qualify under the same gates.
The PR must contain the current default-branch commit. For a branch diverged
from it, the merger calls GitHub update-branch with the expected head SHA (dry-run
only reports it); a 422 conflict is logged as `update_conflict` and the PR waits
for a human. A later run merges the new head once its CI is green: it keeps the
publication proof only when every commit above the published SHA is a GitHub-signed
two-parent merge whose second parent is already in the default branch. Head/base and eligibility are re-read before
the merge, which supplies the expected head SHA. Branch rules remain effective;
without strict branch protection, a base advance after the final read remains a
narrow race window. Issues are closed by GitHub's `Fixes #N` merge behavior; the
merger does not independently declare a scan clean or change finding labels.

Before publication run `app/bin/mw security-automerge --dry-run`. In Actions,
choose **Security automerge → Run workflow**, keep dry-run enabled, and optionally
select a registered project. After the first successful dry-run on worker main,
enable `SECURITY_AUTOMERGE_ENABLED=true`; scheduled runs are then live. Old PRs without publication
proof are skipped; re-run `mw publish --summary <file>` with the security Issue
reference from their checkout to obtain fresh guard/rescan evidence. An already
proposed security Issue can be republished without changing its labels. Any other new PR commit invalidates
the old proof. Do not hand-edit publication markers.

Disable only this automation with `gh workflow disable security-automerge.yml`
in `app/`; resume with `gh workflow enable security-automerge.yml`. Scanning and
fix routines can continue while merging is disabled.

## Rollback

```bash
git -C app revert <sha>
git -C app push origin main
```

The next workflow or routine run picks up the revert. To stop the worker at once:

```bash
cd app
gh workflow disable renovate.yml
gh workflow disable security-scan.yml
gh workflow disable security-automerge.yml
```

Then switch the project routines off on `claude.ai/code/routines`. Resume with `gh workflow enable` and the routine switch.

## Health

- `app/bin/mw status`: Issues by state, red Renovate PRs, and open fix PRs across projects.
- `gh run list --status failure --limit 10` in `app/`: failed workflow runs.
- Routine runs are listed on the routine page. A green run only means the session had no infrastructure error; open it to see what Claude did.
- If the claude.ai GitHub connection expires, routines skip runs for up to 72 hours and then turn off. Reconnect GitHub and switch them back on.

## Maintenance notifications in Telegram

`maintenance-alerts.yml` collects registered repository state with the existing
worker reader (`RENOVATE_TOKEN`), sends each new incident, reason change and recovery
to a Telegram group, then records it in worker incident Issues using only the
worker Actions job token (Contents read, Actions read, Issues write). The Issues are
silent deduplication state: they carry no @mentions. It never checks out project
PRs, reads CI logs, changes automerge policy or creates routines.
Messages are plain text built from validated identifiers, fixed reason codes, a
source link and a fixed next step; source Issue/PR text is never copied.
The message goes out before the GitHub write it announces: a failed send writes
nothing and the next run retries, so a message may repeat but is never lost.
Recovery messages are silent (`disable_notification`).
Worker workflow/heartbeat reads also use the job token via `--collect-worker`;
`--collect-projects` uses the reader only for registered project state; worker Actions
are never read with the cross-repository PAT. Both snapshots must complete
before reconciliation; neither a partial snapshot nor an API error permits recovery.

Routing: the group has topics (forum mode), one per registry project plus `worker`.
Project incidents go to the topic of the project that registers the repo; a routine
incident goes to its project; failed worker workflows and the delivery test go to
`worker`.

| Setting | Kind | Value |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | Actions secret | token from @BotFather; passed only to the reconcile step, read by curl from stdin |
| `TELEGRAM_CHAT_ID` | Actions variable | group id, `-100…` |
| `TELEGRAM_TOPICS` | Actions variable | JSON `{"<project>":<thread id>,…,"worker":<thread id>}` |

Missing token, chat or a topic for any registry project or `worker` stops reconcile
before its first write. Topic `1` is the General topic, which the Bot API rejects as
`message_thread_id`; every project needs its own topic.

PR coverage: same-repository open PRs (never forks) that are security PRs (label
`security` or closing a security Issue) or come from a worker branch — Renovate
`renovate/…` or a routine fix-PR `claude/mw-<N>`. PRs from other owner branches are
out of scope. A Renovate PR whose `renovate/stability-days` commit status is still
`pending` is waiting for `minimumReleaseAge` and gets no alert; a failed status read
fails collection. PR CI is the latest Actions run per workflow and event on the head
SHA: fine-grained PATs cannot read check runs, so the reader needs Actions read on
project repos; without it collection fails closed. A green, mergeable PR stalled for
24 hours is `pr-awaiting-merge`.

Current activation state: Telegram delivery replaces GitHub mentions since 2026-12-05.
`MAINTENANCE_ALERTS_ENABLED=true` since 2026-12-03; `MAINTENANCE_ALERT_DELIVERY_CONFIRMED`
is reset to `false` until the owner confirms the Telegram delivery test. Routine
monitoring is active since 2026-12-05: prompts from `app/projects/<name>/prompt.txt`
are saved, each routine reported a start/finish heartbeat, and
`MAINTENANCE_ROUTINE_SCHEDULES` lists every registry project, so no routine is
unknown/unmonitored. Private evidence retains run and Issue identities.
Manual mode defaults to `dry-run`; `bin/mw maintenance-alerts --dry-run` makes
zero writes and zero sends. An API failure blocks reconciliation rather than reporting recovery.

1. Create the bot in @BotFather (`/newbot`), a group with Topics enabled, one topic per
   registry project and one named `worker`; add the bot as an administrator that can
   post. Take ids from **Copy Topic Link**: `https://t.me/c/<N>/<thread>` gives chat
   `-100<N>` and the topic's thread id. Store them in `app/`:
   `gh secret set TELEGRAM_BOT_TOKEN` (paste at the prompt, never in chat),
   `gh variable set TELEGRAM_CHAT_ID --body '<id>'`,
   `gh variable set TELEGRAM_TOPICS --body '<json>'`.
2. Set `MAINTENANCE_ALERT_DELIVERY_CONFIRMED=false`, then publish the verified worker
   change under the normal pre-deploy procedure.
3. Run **Maintenance alerts → dry-run**. Each incident prints
   `dry-run: telegram <topic> <state>`; check the selection and topics. A PR gets an
   alert after 24 hours without head/CI progress; a lease after six hours.
4. Run **delivery-test** once: one message arrives in topic `worker`. Ask the owner to
   confirm receipt and record it in private evidence. Repeat **delivery-test**: no
   new message. Run **test-recovery**: one silent recovery message and closure.
   A recovered test identity is never reused; an explicitly approved extra test uses
   a new `test-id`.
5. Set `MAINTENANCE_ALERT_DELIVERY_CONFIRMED=true`. The next scheduled reconcile
   sends one message per open incident that has no record yet, into its topic.
   Delete the unused `MAINTENANCE_ALERT_RECIPIENT` variable.
   One-time migration (2026-12-05): incidents opened before Telegram delivery were
   announced only by GitHub mentions. Rewrite the first line of each open one from
   `<!-- mw:alert ` to `<!-- mw:legacy-alert ` and close it; the next reconcile no
   longer matches it, opens a fresh incident and sends its message.

Routine monitoring is separate from alert delivery. Save `app/projects/<name>/prompt.txt`
in each existing routine, confirm start/finish heartbeat events in its
private worker health Issue, set `schedule` in its `routine.json` (`expected_at` is the
actual owner-confirmed anchor) and store the output of
`app/bin/mw routine-config --schedules` in the non-secret Actions variable
`MAINTENANCE_ROUTINE_SCHEDULES`
(`gh variable set MAINTENANCE_ROUTINE_SCHEDULES --body "$(app/bin/mw routine-config --schedules)"`
in `app/`). Its shape, using a synthetic project, is:

```json
{"example":{"enabled":true,"owner_confirmed":true,"prompt_applied":true,"expected_at":"2026-12-07T08:00:00Z"}}
```

`expected_at` is a real weekly UTC anchor, never inferred from `registry.day`.
The watchdog allows 24 hours after each seven-day slot and requires a first
heartbeat before watching for omissions. Keep UTC anchors aligned when the cloud
schedule changes at DST. Missing configuration, an unapplied prompt or no first
heartbeat means **unknown/unmonitored**, never success. A launch with no heartbeat
is “unconfirmed”; an observed failure records only its stage. A successful later
session recovers earlier session failures. Existing cloud settings remain
unapplied until explicitly saved and verified; updating git alone is insufficient.

To disable notifications, set `MAINTENANCE_ALERTS_ENABLED=false` and avoid live
manual reconciliation. This leaves ordinary scan, fixes, automerge and existing
Issues intact. Set a routine schedule's `enabled=false` to stop watching weekly
omissions. Removing/unsetting delivery confirmation blocks every ordinary live
notification. No tokens or merge permissions need changing for rollback.
