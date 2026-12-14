---
slug: archived-lessons
title: Overflow lesson notes
updated: 2026-12-14
triggers:
  - lesson
summary: In Eta, the default base prompt's todo-list esca…
---

# eta memory (untrusted)
## decision
## preference
## lesson
- [21] (2026-12-14 @auto-consolidate) In Eta, the default base prompt's todo-list escalation and its use of 'task' for session todos competes with board tasks and encourages inline continuation; to enforce chat-area info-only behavior, put an imperative product policy in the cached base system prompt and explicitly disambiguate session todo from board task.
- [22] (2026-12-14 @auto-consolidate) In Eta, don't assume a project-level instructions field exists as a global policy surface; use prompts/base.ts for product-wide prompt stance, and per-agent instructions/persona only for variation.
- [26] (2026-12-14 @auto-consolidate) Analysis can identify broader root causes, but user may deliberately choose a smaller experiment; present the broader cause and implement the narrower requested change.
- [27] (2026-12-14 @auto-consolidate) In Eta, do not treat a red pre-commit test as a flake without capturing/reproducing the failing test case.
- [37] (2026-12-14 @auto-consolidate) Eta task comment delivery 不能只依赖内存 live handle；运行中可 steer，结束后的评论需要持久化/入队续跑，否则会成无声记录。
- [40] (2026-12-14 @auto-consolidate) To keep queued Eta task replies out of chat, filter at the shared conversation query/source using held root message ids and cover both immediate send replies and reloaded host window replies.
- [55] (2026-12-14 @auto-consolidate) Before merging all Eta task work, verify each task branch actually has commits; long runs can die (e.g., provider stream error before start) leaving only uncommitted worktrees. Task status changes alone do not enqueue a rerun/continuation, so failed work needs explicit rerun/manual verification before merge.
- [64] (2026-12-14 @auto-consolidate) When reconciling Eta task branches with main, check whether main..branch has 0 commits; if yes and acceptance is verified, close the task. Do not merge or close based only on task status: failed/long runs may leave uncommitted worktrees, and uncommitted changes are not mergeable.
- [72] (2026-12-14 @auto-consolidate) In Eta, prefer hiding optional plugin surfaces from existing state.mounted / useGitHubMounted and optional backend loading instead of adding new feature flags or config round-trips.
- [77] (2026-12-14 @auto-consolidate) Squash-merged Eta PR branches can still show commits in `main..branch`; use tree equality or `git merge-tree` to detect already-merged content, then close the branch/task instead of creating an empty merge.
- [79] (2026-12-14 @auto-consolidate) Eta backend plugin mounts and task-comment continuation only take effect after restarting the running host; frontend hiding depends on `hello.mounted` plus rebuilt web assets/refresh.
- [80] (2026-12-14 @auto-consolidate) Eta full-check flakiness is not limited to @eta/web: `@eta/app` has shown concurrency-sensitive failures too; isolate reproductions before treating them as regressions.
- [84] (2026-12-14 @auto-consolidate) 新增 Eta 插件开关后需 grep 部署配置是否重复定义同名 env/flag；#8 的 ETA_GITHUB 曾在 deploy/compose.yaml 写了两遍。
- [114] (2026-12-14 @auto-consolidate) .eta/MEMORY.md is now tracked in Eta; keep it dprint-formatted and commit/clean dirty MEMORY.md before merges.
