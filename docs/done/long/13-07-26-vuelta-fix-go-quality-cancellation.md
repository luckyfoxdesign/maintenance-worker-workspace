---
type: done_long
status: done
project: vuelta
created: 2026-07-13
---

**Commits:**
- app — no commit (folder-only changes, explicitly authorized)

---
type: task
status: todo
project: vuelta
created: 2026-07-13
area:
  - go
  - testing
  - developer-experience
related_code:
  - vuelta/internal/gitops/gitops.go
  - vuelta/internal/scanner/scanner.go
  - vuelta/internal/updater/updater.go
  - vuelta/internal/updater/updater_stacks.go
  - vuelta/internal/updater/updater_docker_image.go
  - vuelta/internal/notify/notify.go
  - vuelta/compose.yml
related_docs:
  - AGENTS.md
source:
  kind: observation
---

# Привести Go-операции и проверки к правилам качества

## Goal

Все долгие внешние операции отменяемы через родительский context, исходники
отформатированы, а обязательные проверки включают работающий race detector.

## Context

Updater и digest resolver создают `context.Background()`, а git-команды не
получают context вовсе. `gofmt -l` сообщает `internal/notify/notify.go`, а
текущий Docker test service не позволяет выполнить `go test -race ./...`
из-за отключённого CGO.

## Implementation Steps

1. Добавить первым параметром `context.Context` в API updater/git/scanner,
   передать context от `pipeline.RunWorkspace` до `exec.CommandContext`.
2. Определить семантику отмены для update, manifest lookup, fetch и worktree
   операций; добавить тесты cancellation/timeout.
3. Отформатировать весь Go-код с `gofmt` в Docker.
4. Настроить отдельную Docker-проверку race с включённым CGO и необходимым
   compiler toolchain, не заменяя ею обычные быстрые тесты.

## Definition Of Done

- [x] Нет production-вызовов `context.Background()` ниже CLI boundary.
- [x] Все внешние git/docker операции завершаются при отмене родительского context.
- [x] `gofmt -l` не выводит файлов.
- [x] `docker compose` команда для `go test -race ./...` проходит успешно.
- [x] Добавлены тесты основных failure, timeout и cancellation путей.

[Short summary](../short/13-07-26-vuelta-fix-go-quality-cancellation.md)
