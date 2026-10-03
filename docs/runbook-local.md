# Local Development Runbook

Local commands for `maintenance-worker`. The workspace itself is not deployed.

## app

Code checks run only in Docker:

```bash
bash app/scripts/verify.sh       # single gate: every check, in order
cd app
docker compose run --rm lint     # shellcheck
docker compose run --rm test     # bats
```

Exact services and commands: `app/PROJECT_MAP.md`.

## mw on the host

`mw` is plain bash and runs on the host, not in Docker. It needs only these tools:

| Tool | On macOS |
|---|---|
| bash | `/bin/bash` 3.2: `mw` must not rely on bash 4+ features |
| git | `/usr/bin/git` |
| gh | Homebrew; sign in once with `gh auth login` |
| jq | `/usr/bin/jq`, built into macOS 15 |

```bash
app/bin/mw --help
app/bin/mw list
app/bin/mw status
```

`mw` acts as the signed-in `gh` user and calls GitHub only over REST (`gh api`): the same scripts run in Claude routines, where GraphQL is cut down.

Connecting a project and secrets: `docs/runbook-prod.md`.
