# Production Runbook

Operational reference for `maintenance-worker`. The worker has no servers and is never deployed to one: it runs in GitHub Actions of the worker repo `app/` and in Claude routines, and never touches production of connected projects. Design: `docs/product/architecture/maintenance-worker.md`.

## Where It Runs

| Component | Runs in | Starts |
|---|---|---|
| Renovate, self-hosted | GitHub Actions of `app/` | daily; manual run with dry-run |
| Vulnerability scan, vuelta | GitHub Actions of `app/` | daily |
| Project routine | Claude cloud routine, one per project | weekly on the project's day; API trigger for urgent fixes |
| CI of a connected repo | GitHub Actions of that repo | every PR |
| `mw` | host, routine VM, workflows of `app/` | by hand or as a step |

- Workflows and routines take the worker code from `main` of `app/`: a push there takes effect on the next run.
- A routine works through the claude.ai GitHub connection, so its commits and PRs carry the owner's GitHub user. Routines get none of the secrets below; do not add them to routine environments.
- GitHub Free: private repos have no branch protection and get 2000 Actions minutes a month. Routine runs draw down the Claude subscription (`claude.ai/settings/usage`).

## Secrets

Worker tokens live only in GitHub Actions secrets of `app/`: never in git, `.env`, logs, or Issue bodies.

| Secret | Used by | Token and access |
|---|---|---|
| `RENOVATE_TOKEN` | Renovate workflow | fine-grained PAT for all owner repos: write — Contents, Pull requests, Issues, Workflows; read — Checks, Commit statuses |
| `SECURITY_TOKEN` | vulnerability scan | fine-grained PAT: read — Contents; write — Issues |
| `ROUTINE_TOKEN_<PROJECT>` | vulnerability scan, to fire the project routine | API token of one routine; it can only start that routine |

```bash
cd app
gh secret list                     # names and update dates, never values
```

### Rotation

Give each PAT an expiration date and rotate `RENOVATE_TOKEN` and `SECURITY_TOKEN` before it:

1. Create a new fine-grained PAT with the same repository access and permissions.
2. In `app/`, run `gh secret set <NAME>` and paste the value at the prompt; `gh` does not echo it.
3. Run the workflow that uses it manually (Renovate in dry-run) and check the run: `gh run list --workflow <file> --limit 3`.
4. Delete the old token in GitHub settings.

Routine token: on `claude.ai/code/routines`, open the routine → **Edit** → API trigger → **Regenerate**, copy the token (it is shown once), then run `gh secret set ROUTINE_TOKEN_<PROJECT>` in `app/`.

Suspected leak: revoke first (delete the PAT in GitHub settings, or **Revoke** in the routine's API trigger), then create a new token as above.

## Connecting A Project

1. Prepare the project in its own workspace: CI calls `scripts/verify.sh`; verify runs in Docker without secrets; the repo has `package-lock.json` or `uv.lock`.
2. Run `app/bin/mw add <owner/repo>... --name <name> --day <mon…sun> [--context-repo <owner/repo>]`. If a repo is not ready, `mw` prints what is missing and changes nothing. Otherwise it creates labels, adds the project to `registry.json`, and opens an onboarding PR with `renovate.json`.
3. Get the `registry.json` change onto `main` of `app/`: workflows read the registry from there. Merge the onboarding PR in the project repo.
4. Create the project routine by hand on `claude.ai/code/routines` or with `/schedule`; there is no API for it:
   - repositories: the project repos, the worker repo, and the project's workspace repo if it has one;
   - schedule: weekly on the project's day; prompt and environment: from the `app/` docs;
   - connectors: remove every connector the routine does not need, since all are included by default;
   - API trigger: web only, after the routine is saved: **Edit** → **Add another trigger** → **API** → **Generate token**. The token is shown once.
5. Save the token: `gh secret set ROUTINE_TOKEN_<PROJECT>` in `app/`.
6. Check that `app/bin/mw list` shows the project.

Disconnecting: run `app/bin/mw remove <name>` and get the registry change onto `main`; delete the routine on `claude.ai/code/routines`; run `gh secret delete ROUTINE_TOKEN_<PROJECT>` in `app/`; remove `renovate.json` from the project repo through a PR.

## Pre-Deploy Checks

Deploy here means a push to `main` of `app/`. Before it:

```bash
bash app/scripts/verify.sh
git -C app log -p origin/main..HEAD    # review for secrets, debug leftovers, weakened guards
```

For changes to the Renovate config or workflows, run the workflow manually in dry-run mode first.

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
```

Then switch the project routines off on `claude.ai/code/routines`. Resume with `gh workflow enable` and the routine switch.

## Health

- `app/bin/mw status`: Issues by state, red Renovate PRs, and open fix PRs across projects.
- `gh run list --status failure --limit 10` in `app/`: failed workflow runs.
- Routine runs are listed on the routine page. A green run only means the session had no infrastructure error; open it to see what Claude did.
- If the claude.ai GitHub connection expires, routines skip runs for up to 72 hours and then turn off. Reconnect GitHub and switch them back on.
