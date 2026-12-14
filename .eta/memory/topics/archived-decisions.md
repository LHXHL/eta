---
slug: archived-decisions
title: Overflow decision notes
updated: 2026-12-14
triggers:
  - decision
summary: In the Eta monorepo, when the user says a change…
---

# eta memory (untrusted)
## decision
- [0] (2026-12-14 @auto-consolidate) In the Eta monorepo, when the user says a change is done and asks to push, push it directly to main.
- [9] (2026-12-14 @auto-consolidate) In Eta product language, task is the human-level subagent abstraction; the internal Agent/subagent execution pool is an implementation detail and should not become a separate human-facing concept.
- [41] (2026-12-14 @auto-consolidate) Eta chat message folding must be display-only: do not change the message text or prompt content sent to agents.
- [45] (2026-12-14 @auto-consolidate) Eta 新手安装先走 /onboard：绑定模型后按人格卡安装智能体。
- [49] (2026-12-14 @auto-consolidate) In Eta, when the user asks to merge task work into mainline, merge only completed task branches locally; push only if explicitly asked.
- [65] (2026-12-14 @auto-consolidate) In Eta, a requested PR means push the branch and open a PR for the user to review; do not merge it without follow-up.
- [93] (2026-12-14 @auto-consolidate) 新建群聊默认生成的群名应使用当前 project 名称；用户显式填写的群名仍优先。
- [112] (2026-12-14 @auto-consolidate) Eta chat long-text folding: keep LONG_PASTE and LONG_MESSAGE separate. LONG_PASTE folds pasted text only after >3 lines (4+ lines) or >1000 chars; LONG_MESSAGE stays 12 lines / 1000 chars. Do not merge thresholds or every short reply will show an expand control.
- [124] (2026-12-14 @auto-consolidate) Eta `#` task completion must use mention-style boundary rules (trigger after whitespace/CJK punctuation, stop at whitespace or another `#`) and must not false-trigger on `C#`, `F#`, or sentence-mid `#` followed by a space.
## preference
## lesson
