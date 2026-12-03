---
type: done_short
status: done
project: app
created: 2026-12-04
area:
  - routine
  - security-scan
related_code:
  - app/bin/mw
  - app/routine/setup.sh
  - app/ROUTINE.md
source:
  kind: observation
related_docs:
  - app/SECURITY-SCAN.md
  - docs/runbook-prod.md
---

# `vuelta fix` в облачной routine: причина `package_environment_unavailable` вынесена в vuelta

**Commits:**
- app `48bf02e` — "fix: note that MW_BASE_IMAGES does not cover the vuelta repair toolchain"

## What Changed

- Причина установлена по исходникам vuelta: сборка repair toolchain идёт с
  `docker build --pull` и `# syntax=docker/dockerfile:1.7` (Docker Hub, 429) и без CA
  прокси; `MW_BASE_IMAGES` её не покрывает. Egress proxy тоже собирается с `--pull`.
- Исправление вынесено в bug vuelta `03-12-26-app-toolchain-build-forced-pull`.
- `app/ROUTINE.md`: примечание, что `MW_BASE_IMAGES` не покрывает toolchain vuelta.
- Fix-PR через routine перенесён в `03-12-26-app-04c-routine-vuelta-toolchain-adoption`.

## Verification Evidence

- `bash app/scripts/verify.sh` → `OK: all configured gates passed`.
- Один проход ревью: `NO_BLOCKING_FINDINGS`; дифф 1 файл, +1 строка.

---
[Full plan](../long/03-12-26-app-04b-routine-vuelta-fix-environment.md)
