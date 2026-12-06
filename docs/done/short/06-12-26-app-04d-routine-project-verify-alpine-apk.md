---
type: done_short
status: done
project: app
created: 2026-12-06
area:
  - routine
  - security-scan
related_code:
  - app/bin/mw
  - app/test/mw.bats
  - app/.claude/skills/fix-dependency/SKILL.md
  - app/ROUTINE.md
source:
  kind: observation
related_docs:
  - docs/runbook-prod.md
---

# Verify проекта в sandbox routine: Alpine apk в стадии, закреплённой по digest

**Commits:**
- app `c69467c` — "fix: pass the machine proxy CA to project verify as BUILD_CA_PEM"
- app `637f211` — "Merge pull request #77 from luckyfoxdesign/task/04d-routine-project-verify-alpine-apk"

## What Changed

- Причина: зеркало Alpine вне allowlist окружения (добавлено владельцем), затем TLS из
  RUN-контейнеров перехватывается сертификатом прокси, а образ под digest нельзя
  снабдить CA снаружи; proxy build args не помогают (proxy на loopback хоста).
- `app/bin/mw`: `mw verify` и guard запускают verify проекта с CA машины в
  `BUILD_CA_PEM` (без CA на машине переменная снимается); общая `proxy_ca_file`.
- Skill вызывает `mw verify`; `app/ROUTINE.md` описывает opt-in проекта (Compose secret
  из `BUILD_CA_PEM`, монтируется только на шаг загрузки пакетов). `routine.json` пилота:
  домен зеркала Alpine.
- Проект пилота (отдельный PR): необязательный secret на шаг `apk upgrade`; pin, TLS и
  release-сборка без изменений.
- Follow-up: requeue Issue с существующей draft-веткой (`04e`).

## Verification Evidence

- `bash app/scripts/verify.sh` → `OK: all configured gates passed` (5 новых тестов).
- Облачные проверки F/G1: `apk_rc=0`, бандл CA образа не изменён.
- Сквозной прогон routine на `637f211`: package Issue → fix-PR, guard green, CVE
  отсутствует после rescan, CI `verify` success.
- Один проход ревью: `NO_BLOCKING_FINDINGS`; `medium` → backlog `04e`. Бюджет расширен
  по новым фактам, записано в полном плане.

---
[Full plan](../long/06-12-26-app-04d-routine-project-verify-alpine-apk.md)
