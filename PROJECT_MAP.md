# Workspace Project Map
<!-- Aggregates repo maps. Repo internals live in <repo>/PROJECT_MAP.md. -->
<!-- Read this before scanning the workspace. -->

Top-level map for the `maintenance-worker` workspace.

## Map Contract

- Workspace `PROJECT_MAP.md` is an aggregator: repos, repo-map links, shared commands, active task pointers.
- Repo-local `<repo>/PROJECT_MAP.md` is the source of truth for repo internals: entrypoints, configs, Docker services, package scripts, key directories.
- Long architecture decisions live in `docs/product/architecture/`, not in generated map sections.
- Scripts may rewrite only generated sections; manual sections are protected.
- Map update scripts are project-specific:
  - workspace aggregator: `scripts/update-project-map.sh`
  - repo-local updater: `<repo>/scripts/update-project-map.sh`

## Workspace Layout

```text
dev/maintenance-worker-workspace/
├── AGENTS.md, CLAUDE.md, PROJECT_MAP.md
├── docs/                     # product docs; docs/wip is gitignored
├── scripts/                  # workspace scripts, including update-project-map.sh
├── .agents/skills/           # shared, model-neutral workspace skills
├── .claude/skills/           # Claude links to shared skills
├── .claude/commands/         # Claude command adapters
├── _templates/sub-repo/      # template for new code repos
├── app/PROJECT_MAP.md        # private worker repo, has its own update-project-map.sh
└── vuelta/PROJECT_MAP.md     # public vuelta-cli repo, has its own update-project-map.sh
```

## Adding A Code Repo

After `git init <repo-name>`, copy the template:

```bash
cp -r _templates/sub-repo/. <repo-name>/
```

Then replace the template placeholders (project name `maintenance-worker`, workspace path `dev/maintenance-worker-workspace`, `[repo-name]`), fill `CLAUDE.md`, `AGENTS.md`, `PROJECT_MAP.md`, and implement or stub `<repo>/scripts/update-project-map.sh`.

## Repos

| Repo | Map | Status |
|---|---|---|
| app | `app/PROJECT_MAP.md` | private; created by task `03-10-26-app-02-worker-repo-and-registry` |
| vuelta | `vuelta/PROJECT_MAP.md` | public `luckyfoxdesign/vuelta-cli`; moved in by task `07-12-26-workspace-vuelta-workspace-merge` |

## app

Worker code: `mw` CLI, project registry, Renovate and vulnerability-scan workflows. See `app/PROJECT_MAP.md`.

```bash
bash app/scripts/verify.sh    # gate: all checks in Docker
app/bin/mw --help             # mw runs on the host: bash, git, gh, jq
```

## vuelta

Vulnerability scan and fix CLI used by the worker. The worker pins a released binary (`app/bin/mw`), not this checkout. See `vuelta/PROJECT_MAP.md`; architecture in `docs/product/architecture/vuelta/`.

```bash
bash vuelta/scripts/verify.sh # gate: lint + test in Docker
```

## Active Tasks

<!-- generated:start active-tasks -->
<!-- generated:end active-tasks -->

## Backlog

<!-- generated:start backlog -->
<!-- generated:end backlog -->
