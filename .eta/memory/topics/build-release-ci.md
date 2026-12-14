---
slug: build-release-ci
title: Build, Migrations & CI
updated: 2026-12-14
triggers:
  - nsh
  - ci
  - release
  - migration
  - pr
summary: Knip in Eta flags exports used only internally; …
---

# eta memory (untrusted)
## decision
- [68] (2026-12-14 @auto-consolidate) In Eta, GitHub integration is hidden by default: hide all frontend GitHub surfaces via mounted-absence, backend GitHub plugin is not loaded/mounted by default, and existing GitHub data/migrations/copy are preserved rather than deleted.
- [82] (2026-12-14 @auto-consolidate) Eta GitHub 插件启用/关闭应通过后端可选插件开关完成：默认 off，可用 `--github` 或 `ETA_GITHUB=1/true/yes/on` 启用，`--no-github` 强制关闭；关闭时 mounted/pending、GitHub routes/tools/akhook layer 都不出现。
## preference
- [63] (2026-12-14 @auto-consolidate) In Eta task workflow, after task work is verified merged, mark/close the task; if the task branch is already merged (main..branch has 0 commits), close it rather than re-merging or opening another PR.
## lesson
- [3] (2026-12-14 @auto-consolidate) Knip in Eta flags exports used only internally; make internal helpers non-exported (e.g., onboardedStorageKey).
- [11] (2026-12-14 @auto-consolidate) Do not conflate Eta's product mechanism with implementation details: the user's 'subagent' meant task-as-subagent in human workflow, while opaque internal Agent execution may be fine.
- [67] (2026-12-14 @auto-consolidate) In Eta, PRs must go through `open_pull_request`; `gh pr create` is blocked by akhook. If GitHub integration is not connected, fall back to a manual compare URL plus prepared PR body.
- [71] (2026-12-14 @auto-consolidate) When making Eta GitHub plugin optional/off-by-default, exclude GitHub from pending/everyone mount-wait sets; otherwise the disabled plugin still causes MOUNT_TIMEOUT_MS waits.
- [78] (2026-12-14 @auto-consolidate) When Eta's GitHub plugin is disabled, also omit akhook's GitHub layer; otherwise `gh pr create` remains blocked even though GitHub is not loaded/connected.
- [87] (2026-12-14 @auto-consolidate) Optional Eta plugins must also make their configured agent tools visibly unavailable/offline; otherwise agents may try them and fail with configured_tools_unavailable (e.g., GitHub open_pull_request/draft_issue after GitHub is hidden).
- [89] (2026-12-14 @auto-consolidate) Eta GitHub 隐藏/关闭后，若 agent 配置仍引用 open_pull_request 或 draft_issue，会出现 configured_tools_unavailable 并阻塞执行；关闭可选 GitHub 链路时必须同步清理/容错 GitHub-only 工具配置，PR 需走 manual compare URL 或显式启用 GitHub。
- [118] (2026-12-14 @auto-consolidate) If Eta UI changes from whole-page scrolling to fixed inner scrolling, delete now-dead back-to-top components and update tests/knip.
