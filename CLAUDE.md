# maintenance-worker Workspace

This repo stores shared LLM context, task docs, and product docs for `maintenance-worker`: it keeps dependencies of connected projects updated and fixed with Renovate, vuelta, and Claude routines. Design: `docs/product/architecture/maintenance-worker.md`.

Code repos, each a separate git repo ignored by the workspace repo: `app/`, the private worker repo (`mw` CLI, registry, workflows), and `vuelta/`, the public scanner CLI `vuelta-cli`. The workspace is not deployed. Its repo is public, so docs never name connected projects or show registry contents.

## Source Of Truth

| Topic | File |
|---|---|
| Worker architecture | `docs/product/architecture/maintenance-worker.md` |
| Workspace map and repo commands | `PROJECT_MAP.md` |
| Task and docs rules | `docs/folder-rules.md` |
| Verification contract | `docs/product/architecture/verification-contract.md` |
| `/create-task`, `/start-task`, `/review-task`, `/complete-task` flow | `AGENTS.md` |
| Where the worker runs, secrets, connecting projects | `docs/runbook-prod.md` |
| Local development and `mw` on the host | `docs/runbook-local.md` |
| App context | `app/CLAUDE.md`, `app/AGENTS.md` |
| vuelta context | `vuelta/CLAUDE.md`, `docs/product/architecture/vuelta/` |
| Completed tasks | `docs/done/short/` |

## Rules

Docker-only for code work: tests, lint, dependency operations, and service commands run through Docker. Git and `mw` run on the host (bash, git, gh, jq).

After Docker builds, clean only dangling layers when needed:

```bash
docker image prune -f --filter "dangling=true"
```

Never run `docker system prune -a`, `docker volume prune`, or remove named volumes unless explicitly requested.

Always search code with an explicit repo path:

```text
Grep("pattern", path: "app")
```

## Local Permissions

- Do not read `.env`, `.env.*`, or private key material (`.ssh/`, `id_rsa*`, `*.pem`, `*.key`).
- `.env.example` may be read and edited.
- Never run `rm -rf`, `git push --force`, `git reset --hard`, `chmod 777`, `sudo rm`, or `curl/wget ... | bash`.

## Security

- Never hardcode or log secrets; worker tokens live only in GitHub Actions secrets of `app/`, local ones in untracked `.env`; new variables go to `.env.example` as placeholders.
- Before deploy (a push to `main` of `app/`): run pre-deploy checks from `docs/runbook-prod.md` and review the outgoing diff for secrets and debug leftovers.
- On the server: inspect before modifying; do not touch firewall, sshd, TLS, or server `.env` unless the task explicitly asks.
- Full policy: `AGENTS.md` → Security.

## Runtime

No servers: the worker runs in GitHub Actions of `app/` and in Claude routines, and never touches production of connected projects. Operations: `docs/runbook-prod.md`. Local setup: `docs/runbook-local.md`.
