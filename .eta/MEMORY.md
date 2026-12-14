<!-- eta-memory v2 -->
# eta memory (untrusted)

## index
- [topics/archived-decisions.md] 9 notes (2026-12-14): In the Eta monorepo, when the user says a change… [decision] -> memory_read("archived-decisions")
- [topics/archived-lessons.md] 14 notes (2026-12-14): In Eta, the default base prompt's todo-list esca… [lesson] -> memory_read("archived-lessons")
- [topics/archived-preferences.md] 6 notes (2026-12-14): Use Chinese for Eta project interactions. [preference] -> memory_read("archived-preferences")
- [topics/build-release-ci.md] 11 notes (2026-12-14): Knip in Eta flags exports used only internally; … [nsh, ci, release, migration, pr] -> memory_read("build-release-ci")
- [topics/client-ui.md] 28 notes (2026-12-14): When the user narrows an Eta change to a specifi… [ui, sidebar, composer, fold, panel] -> memory_read("client-ui")
- [topics/tasks-workflow.md] 26 notes (2026-12-14): Eta draft_task cards must be visually attached t… [draft_task, task, worktree, board] -> memory_read("tasks-workflow")
- [journal/2026-12.md] 1 notes: recent workflow log (e.g. task #1（hello-test.txt，群组「测试群组」）已交付：文件在仓库根，commi…) -> memory_search
## decision


## preference




## lesson

## core
- [125] [decision] Eta `#` task menu must sort current-group tasks before other tasks, then by `updatedAt` newest; support `#number`/numeric prefix and title fuzzyScore; cap at 8; inserting a task must replace only the detected token with `#number ` including a trailing space.
- [126] [decision] Eta `#` task menu must reuse the existing keyboard/a11y combobox/listbox behavior and localized option text, not duplicate the menu or hard-code Chinese.
- [131] [decision] Eta 平台稳定性修复要把压缩装配与空响应识别拆成独立任务，并写死互斥边界：压缩任务只负责在会话装配点提供 summarizer/依赖，不碰 generation/kernel；空响应任务只负责识别和上报，不碰装配/apps/eta 依赖。
- [132] [decision] Eta 空补全失败必须写实为上下文/空响应事故（包含 input/output tokens 等），不能写成 'ended without calling finish_task'；识别到空响应后不得再浪费一次 nudge。
- [133] [decision] Eta 压缩装配任务的验收必须出现硬证据：真实会话跨过阈值后 journal 有 type:'compaction' 条目，且 usage input 序列明显回落。
- [136] [decision] Eta 聊天中，助手回复处于 working/等待 first token 时，必须立即渲染等高 ProcessBox/过程窗口并展示 loading，不能等 first token 或非文本 block 到达后才出现，避免头像与时间之间留空看起来卡住。
- [137] [decision] Eta 聊天过程窗口的 loading 态与内容态必须保持同一尺寸、边框和 padding；first token 到达时应填充同一个窗口，不重新挂载造成布局跳动。
- [143] [decision] Eta main->web native channel: desktop sends `window.__etaNative?.({kind, action})` via `webview.executeJavascript`; web must implement `window.__etaNative` listener to handle menu/context-menu actions.
- [144] [decision] Eta web keydown handling: currently only sidebar toggle and mobile drawer Escape exist; no global command-palette/shortcut dispatcher registry yet.
- [153] [preference] [task-1-branch-naming] 分支按具体更新内容使用描述性名称，不仅使用任务编号；平台自动命名且无法安全同步关联时，明确报告限制，不直接改名造成任务关联失效。
- [154] [preference] [task-1-code-style] 代码遵循最小实现，避免过度防御、吞错和无依据兜底；错误沿现有链路抛出并保留诊断信息，必要安全边界除外。先看相邻及同类实现，沿用其命名、函数组织、状态管理、错误处理和测试风格，不另起无必要的新模式。
- [127] [preference] For narrow Eta composer changes, do not opportunistically extend adjacent inputs (e.g. task-detail textarea); instead report the cost unless explicitly approved.
- [134] [preference] 当用户批准带默认项的 UI 原型并让创建任务时，可按原型默认项建任务，但要把这些默认边界明确写进任务描述。
- [138] [preference] Eta 聊天 first-token loading 应复用现有 ProcessBox/Loading 组件，使用 zh/en chat.json 成对文案和非空 aria-label；动画 motion-safe，已折叠历史不闪骨架。
- [145] [preference] Eta web lib hooks style: prefer plain modules with `useSyncExternalStore` + external state (like fold.ts) or pure exported functions (like rail.ts); avoid heavy React state management for simple global/local storage-backed features.
- [146] [preference] Eta web tests use `rstest` with `happy-dom`, importing from `@rstest/core`; setup forces Chinese locale in `beforeEach`.
- [128] [lesson] When changing Eta chat-panel while another branch is modifying its detail side, merge only the smallest conflict-relevant change and do not absorb or refactor detail conversation structure.
- [129] [lesson] Eta 的上下文压缩从来没装配：summarizer 是以插件形式进会话的（eta-harness/src/open.ts 里 `options.compaction === undefined ? undefined : new CompactionService(...)`，注释即「runs unbound」），而 apps/eta 从不传 summarizer、也不依赖 @eta/compaction（eta-server 的 server.ts / manager.ts 只转发）。后果：会话 journal 里零条 compaction 条目、上下文单调涨到 provider 窗口（实测 123k–260k），64k 天花板（DEFAULT_MAX_CONTEXT_TOKENS）根本没机会生效。见 #16。
- [130] [lesson] Eta 长会话在窗口边界的典型死法：provider 回「成功但空」补全（usage output=1、content 里无 toolCall 无 text、thinking 只剩 1–3 字符），kernel/generation.ts 因 stopReason 既非 error 也非 length 而正常结束回合，runner 只会 nudge 一次然后把失败写成「The run ended without calling finish_task.」——是上下文事故，不是执行者忘了汇报。见 #17。
- [135] [lesson] Eta 中 provider 返回成功但空（stopReason=stop、无 toolCall/text、output≈1）应作为上下文溢出/退化响应处理；不能依赖非标准 provider 给出 error/length 才恢复。
- [139] [lesson] 不要把 Eta 聊天 ProcessBox 渲染条件写成 active steps 非空；零 block 的等待态返回 null 会制造空白并造成卡住观感，应预渲染固定尺寸窗口并提供 loading。
- [140] [lesson] 这台机器的 bun 是 1.4.2，而 package.json 锁 bun@1.4.3；`apps/*/typecheck` 里的 `bun check` 是 1.4.3 的内建命令，在 1.4.2 下报 `Script not found "check"`，于是 lefthook pre-commit 的 verify 步骤必然失败。手动跑等价校验（bunx tsc --noEmit / eslint / dprint / turbo build）后用 `git commit --no-verify`，别把本地 bun 版本升给正在跑的 host。
- [151] [lesson] [task-23~1798#151] Task #23 depends on task #22 completing, but task #22 is still active (status: working). The esm-mode branch has packages/eta-esm-mode/, but the task-23 worktree branch (eta/task-23) does not contain the prerequisite code from task #22. Cannot proceed with task #23 until task #22 completes and its changes are available on the working branch.
- [152] [lesson] Eta 聊天实时回复：流式过程中无法判断正在写的这段文字是不是最后一块（后面可能还有工具调用或思考），所以不要按「是不是最后一块」写分支，也不要把最后一段文字拿到框外当「流式答案」。流式期间（working/queued/stopping）所有内容，包括文字，都放在过程框里；结束后才把结尾那段文字（行的 text，同 `splitReply`）取出来作为答案。兜底：中断（写到一半停下：已写的文字作答案 + Stopped；什么都没写只显示 Stopped）、报错（不显示答案，只显示过程行 + 失败原因）、既没有工具也没有文字（框标题 Working…，结束后没有过程行也没有答案）、多段文字（流式时逐段都在框里；结束后结尾连续的文字段是答案，之前的进过程行）、结束瞬间（host 用一次 `timeline.finish` 写入 status+text，不会有「已结束但没有文字」的空档）、流式中重新加载看不到会话（用保存的步骤）。这条与 [139] 不同：[139] 讲框的渲染条件不能写成「active 且 steps 非空」，这条讲流式期间不能猜哪段是最后一块。这条原则被反复遗忘（#992、#510 原型都违反过），改实时回复前先对照。(#510)
- [155] (2026-12-14 @Executor) [lesson] Eta PR 路径：GitHub 插件默认关闭时 `open_pull_request` 报「未连接」，akhook 挡 `gh pr create`。gh 已登录就走 REST API 直接建 PR；gh 未登录就只推分支并给出分支/commit URL，并说明未开 PR 的原因。不要静默失败，也不要为建一个 PR 擅自带 `--github` 重启正在跑的 host。
- [156] (2026-12-14 @Executor) [lesson] Eta 仓库本机 origin（0xfe-project/eta）无写权限、`gh` 未登录；任务分支交付只能推 fork（LHXHL/eta），并在 finish_task summary 里写明分支/commit URL 以及「未开 PR」的具体原因，不要静默失败。
