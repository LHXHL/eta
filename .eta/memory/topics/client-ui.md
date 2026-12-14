---
slug: client-ui
title: Client UI & Interactions
updated: 2026-12-14
triggers:
  - ui
  - sidebar
  - composer
  - fold
  - panel
summary: When the user narrows an Eta change to a specifi…
---

# eta memory (untrusted)
## decision
- [23] (2026-12-14 @auto-consolidate) When the user narrows an Eta change to a specific tool or file, treat that scope as a hard requirement and do not bundle base prompt, project instructions, or UI changes without explicit approval.
- [38] (2026-12-14 @auto-consolidate) In Eta chat UI, queued/排队的 task runs must be represented only near the composer and must not appear as chat rows/cards in the chat area.
- [54] (2026-12-14 @auto-consolidate) Eta WorkspacePanel/context panel layout must prioritize items worthy of user attention: confirmations/actions needing the user come first; do not keep them buried in the old fixed ordering.
- [74] (2026-12-14 @auto-consolidate) Eta 设置窗口应隐藏「需先确认的工具」approvals tab：只过滤设置 rail/展示入口，不删除 approvals 机制、数据或历史配置；保留 ?settings=approvals 深链逃生口。
- [81] (2026-12-14 @auto-consolidate) Eta 侧栏 AgentCard 的头像必须向上对齐（top-align），不要垂直居中。
- [102] (2026-12-14 @auto-consolidate) Eta ActivityRefCard/artifact/task reference cards in sidebar/workspace panel must fill the available card area and must not impose a local max-width (e.g. max-w-md).
- [108] (2026-12-14 @auto-consolidate) Eta collapsed sidebar rail controls (e.g. SidebarTrigger/settings) must be horizontally centered in the rail.
- [116] (2026-12-14 @auto-consolidate) Eta composer # autocomplete lists tasks only, current group first then recent, inserts #ID with trailing space, and does not include files or group chats.
- [123] (2026-12-14 @auto-consolidate) In Eta composer autocomplete, `#` is a hard-scope task-only trigger reusing the existing `@`/`/` menu; files and group chats must stay out of `#`, and existing `@`/`/` behavior/ordering must not change.
## preference
- [28] (2026-12-14 @auto-consolidate) Eta chat: long pasted text in sent user messages should be folded in-place like the composer paste chip, not only truncated as a whole message.
- [42] (2026-12-14 @auto-consolidate) In Eta chat, long agent replies should also fold to first 12 lines with an expand control, using the same long-text folding pattern as user pasted messages.
- [43] (2026-12-14 @auto-consolidate) Eta chat folding should reuse a shared clamp/fold component and reader open/collapse preferences; default-collapse settled messages, preserve manual expansion, and leave streaming replies unfolded.
- [59] (2026-12-14 @auto-consolidate) Eta 聊天长文本折叠应在用户消息、智能体回复和 ProcessBox answer 间共用同一个 FoldedText / 外部折叠状态，避免同一消息出现两份独立展开状态。
- [62] (2026-12-14 @auto-consolidate) When the user pastes a DOM selector/element snippet to point at a UI problem, treat it as the exact component/layout scope to modify and do not touch adjacent UI unless explicitly named.
- [69] (2026-12-14 @auto-consolidate) Eta WorkspacePanel context panel sections should be ordered by user-attention value, e.g. waiting/confirmations first, then tasks, artifacts, routines, members, goals; avoid duplicating chat confirmations in the panel when chat already requires action.
- [70] (2026-12-14 @auto-consolidate) When hiding an optional Eta integration, hide the whole related surface/flow rather than leaving partially disabled or stale-looking UI.
- [75] (2026-12-14 @auto-consolidate) Eta 隐藏可选设置 tab 时，优先做展示层过滤并保留旧状态/深链的可渲染路径，避免把数据或后端确认机制一起藏掉。
- [94] (2026-12-14 @auto-consolidate) For significant Eta UI redesigns, user prefers reviewing a visual HTML artifact/prototype first before implementation.
- [103] (2026-12-14 @auto-consolidate) For Eta ref-card width issues, remove arbitrary card caps and rely on outer layout bounds instead of adding a new cap or resizing the sidebar.
- [117] (2026-12-14 @auto-consolidate) When adding Eta composer autocomplete triggers, reuse existing composer-menu and keyboard selection logic instead of building a parallel menu; keep @ and / behavior/order unchanged.
## lesson
- [44] (2026-12-14 @auto-consolidate) For Eta long-message folding, reuse the existing fold preference module and shared clamp UI across message types instead of duplicating folding logic in separate render paths.
- [51] (2026-12-14 @auto-consolidate) Removing an Eta WorkspacePanel tab must also remove the now-dead panel branch/container and migrate its tests to the page route; missing panel sections should route to dedicated pages.
- [53] (2026-12-14 @auto-consolidate) To fold pasted text inside sent Eta messages without changing the prompt, store paste-block ranges in message `data.blocks` and render the same chip by interval; legacy messages fall back to whole-message clamping.
- [60] (2026-12-14 @auto-consolidate) Eta web `sidebar-tree.test.tsx` 中按最近活跃排序的用例在并发下可能时间敏感/抖动；遇到红需单独复现后再判断是否回归。
- [73] (2026-12-14 @auto-consolidate) Eta web test matrix can have concurrency-sensitive flakes (including @eta/web#test, not only sidebar-tree recent-activity cases); reproduce isolated before treating a red run as a regression.
- [101] (2026-12-14 @auto-consolidate) Eta 折叠侧栏不要为保住固定 40px header/分隔线而把 logo 和控件挤成一行；折叠态页眉应只留 logo，把交互控件移到导航列表。
- [104] (2026-12-14 @auto-consolidate) Eta shared activity-card `frameClass` can hide width bugs: `max-w-md` looked like sidebar default width but was arbitrary; check shared style strings and both `<div>` vs `<a>/<button>` variants, and pin card fill behavior with tests.
- [109] (2026-12-14 @auto-consolidate) Eta collapsed sidebar rail: Button base is inline-flex, so mx-auto alone does not center it; use `mx-auto flex` or equivalent block flex, and test that the trigger has mx-auto and no residual inline-flex.
