---
slug: tasks-workflow
title: Tasks & Board Workflow
updated: 2026-12-14
triggers:
  - draft_task
  - task
  - worktree
  - board
summary: Eta draft_task cards must be visually attached t…
---

# eta memory (untrusted)
## decision
- [13] (2026-12-14 @auto-consolidate) Eta draft_task cards must be visually attached to the originating turn/message and be collapsible, so humans can review and confirm them in context.
- [18] (2026-12-14 @auto-consolidate) Eta: do not build a separate mid-turn task-promotion mechanism; when chat-area work needs to become durable task work, reuse existing draft_task confirmation, brief-only handoff, and originating message/turn lineage.
- [33] (2026-12-14 @auto-consolidate) Eta 任务评论必须始终被读取：任务有活跃运行时，评论 steer 当前运行；任务没有活跃运行时，评论必须自动形成 continuation prompt，唤醒同一任务的执行者继续，而不是静默留在时间线或要求用户显式 rerun。
- [46] (2026-12-14 @auto-consolidate) Eta 聊天区只允许信息确认/流转和极短验证；凡会改仓库、跑构建/测试、需人验收、或会跨多轮工具的工作，必须先 draft_task 并由人确认。
- [56] (2026-12-14 @auto-consolidate) Eta TasksPage 任务板主区域不要保留左右内边距；后续调整需保持水平贴边，只保留纵向间距。
- [99] (2026-12-14 @auto-consolidate) Eta chat: publish_artifact/ref cards must render outside ProcessBox in the turn-tasks card layer, same position as draft_task/task_card, on both streaming and persisted message paths.
- [100] (2026-12-14 @auto-consolidate) Eta 侧栏折叠布局：折叠后任务/定时导航只展示图标；群聊/agent 卡片改为上方图标+下方小字名称（竖向排列），折叠 rail 宽度要刚好容纳图标+小字；折叠态 SidebarHeader 只显示紧凑 logo（点击可展开），不要把 logo 和折叠按钮硬塞在同一行；折叠/展开按钮移到分区列表最上方，顺序为 折叠→设置→任务→定时。展开态保持页眉右侧折叠按钮，设置仍排在任务/定时之前。
- [105] (2026-12-14 @auto-consolidate) Eta 任务页 #13：只有任务详情/信息页聊天化（一次运行=带头像发言，日志折进发言，状态/系统事件细行，需要人动作按钮卡，底部输入框常驻且发送即续跑；标题下用 chip 替代右侧属性 aside/四格，去掉活动 tab，长描述收成第一条折叠块）；任务列表/看板/面板任务列表保持原样且行内不加验收按钮；整页与面板详情共用一个 TaskThread 组件。
## preference
- [19] (2026-12-14 @auto-consolidate) For Eta task/draft_task features, user considers human-reviewed draft_task sufficient and prefers minimal UI/lineage changes (attach cards to originating turn, collapse/expand) over redesigning subagent/background concurrency.
- [24] (2026-12-14 @auto-consolidate) For Eta draft_task underuse, user prefers a first fix that only rewrites the draft_task tool description with explicit triggers and boundaries, leaving base prompt/policy changes for a later measured step.
- [25] (2026-12-14 @auto-consolidate) Measure draft_task usage relative to chat-area tool activity after prompt/tool changes before expanding scope.
- [34] (2026-12-14 @auto-consolidate) Eta 任务评论续跑优先复用同一任务已有会话上下文，避免全新失忆 rerun；运行键/归属要确保续跑仍属于同一任务。
- [35] (2026-12-14 @auto-consolidate) Eta draft_task 卡片折叠后，折叠标题仍要显示待确认/attention 标记，避免需要用户动作的卡片静默消失。
- [36] (2026-12-14 @auto-consolidate) Eta draft_task 确认后产生的 task_card 仍留在产生它的 turn 附近显示实时状态，不要跳走。
- [58] (2026-12-14 @auto-consolidate) Eta draft_task 工具描述应以可自检硬触发开头（改文件 / 跑构建测试 / 需人验收 / 多轮工具），并区分聊天区、mention、会话 todo 与看板 task；避免淡化紧迫感的措辞。
- [110] (2026-12-14 @auto-consolidate) Eta 任务详情/TaskThread 的线程区应使用固定高度、盒内自滚动，底部留言条在滚动框外；优先复用聊天 ProcessBox/共用固定高滚动框，面板与整页高度用 CSS 变量分档，避免双层纵向滚动。
- [113] (2026-12-14 @auto-consolidate) In Eta, when user says '这是一个任务', '新建任务', or '新建一个任务' about a change, create a board task rather than directly implementing the change in chat.
## lesson
- [14] (2026-12-14 @auto-consolidate) Before proposing new Eta task/promotion behavior, check whether existing draft_task already covers it; a request to make a card 'in the turn' may mean visual grouping/folding, not a change to execution timing or task semantics.
- [20] (2026-12-14 @auto-consolidate) In Eta, tool descriptions are sent in every request, so agent underuse of draft_task is not a visibility problem; check competing prompts and decision-point policy first.
- [61] (2026-12-14 @auto-consolidate) Eta 长任务反复死于 `Assistant message stream emitted error before start` 时，应视为 provider/stream 稳定性问题单独检查，不要当测试 flake 或直接假设可重跑成功。
- [86] (2026-12-14 @auto-consolidate) Eta task comment continuation must key sessions to the task and carry the established session across runs; run-level keys make continued context and finish_task/working-run attribution brittle.
- [96] (2026-12-14 @auto-consolidate) Eta web 聊天里 tool call 自带的卡（ActivityRefCard：artifact / PR）由 ToolActivity 画在固定高度的 ProcessBox 过程盒内，会被一起折走；draft_task / task_card 不在过程盒里，它们走 Turn 的 `turn-tasks` 卡片层（画在答案旁边）。要让 tool 的产物卡常驻可见，就必须画进 turn-tasks 那一层，而不是留在过程盒里。
- [106] (2026-12-14 @auto-consolidate) 修 Eta 聊天/侧栏 ActivityRefCard 宽度时，同步检查同一 turn-tasks 列里的 .task-fold max-width，避免 ref 卡铺满而 draft_task/task_card 折叠行仍限宽造成视觉错位。
- [107] (2026-12-14 @auto-consolidate) 合并 Eta 任务分支前检查工作区是否干净；若有未提交的本地改动，先单独提交或清理，避免脏工作区影响合并或把无关改动卷入。
- [120] (2026-12-14 @auto-consolidate) Eta long runs can end as empty successful responses after large context (e.g., input >250k, output 1), appearing as missing finish_task; inspect provider usage and assistant turns before rerunning or blaming the agent.
- [122] (2026-12-14 @auto-consolidate) If an Eta task died dirty without finish_task, first classify the cause; if it looks like context overflow but the code/tests are otherwise sound, finish small gaps manually rather than blindly rerunning.
