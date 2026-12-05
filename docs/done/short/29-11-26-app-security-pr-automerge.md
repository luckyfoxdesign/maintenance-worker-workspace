---
type: done_short
status: done
project: app
created: 2026-12-05
---

# Security PR automerge

**Commits:**
- app `c31b245` — "feat: automatically merge verified security fixes"
- workspace `292186d` — "docs: describe verified security PR automerge"

## What Changed

- `mw security-automerge` и workflow `security-automerge.yml` (раз в 30 минут) сами
  мержат fix-PR worker'а для открытых security Issues. Условия: `mw guard` зелёный для
  опубликованного SHA, весь CI успешен, а head и base повторно проверяются перед merge.
- Если CI отсутствует, красный, pending, пропущен или не читается, PR не мержится.
  Dry-run ничего не пишет, routine сама не мержит.
- Политика и откат описаны в `docs/runbook-prod.md` и в архитектуре. Расписание включается
  переменной `SECURITY_AUTOMERGE_ENABLED`.

## Verification Evidence

- `bash app/scripts/verify.sh` → OK (262 Bats, 17 Node); strict-проверки workspace → OK.
- `mw security-automerge --dry-run` → exit 0 на обоих репо, записей нет.
- Живая активация 2026-11-29: CI PR, ручные dry-run и live-проход → `success`. Настоящий
  security PR этим путём ещё не смержен.
- Ревью: один проход, `NO_BLOCKING_FINDINGS`.

---
[Full plan](../long/29-11-26-app-security-pr-automerge.md)
