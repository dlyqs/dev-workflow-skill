# Dev Workflow Skill

**一个生成任务专属执行入口的 Meta Skill：描述目标，生成计划，直接把计划 Markdown 当作 skill 使用。**

**简体中文** · [English](README.en.md)

核心用法是：先用 Meta Skill 对齐开发目标，为复杂任务生成阶段计划；此后直接引用这份计划，让 Codex 按其中的规则执行、验证和更新进度。每份生成的计划 `.md` 都是对应任务的执行入口，无需再创建或安装一个独立 skill。

## 核心亮点

- **按任务大小分流**：范围清晰的小修改直接做；复杂功能、重构和迁移才进入阶段规划，不让简单任务走一整套流程。
- **开发前先对齐**：明确需求目标、解释歧义、确认范围与约束；复杂任务先分析可行性，再拆解阶段，避免做完才发现方向不对。
- **计划即执行入口**：计划包含目标、依赖、验收标准、执行规则和实际进度。后续引用它说“继续”或“执行 Phase 2”即可。
- **跨上下文，任务可接力**：关键决策、约束、进度和验证结果落盘。上下文压缩或切换对话后，可从文件恢复任务，不依赖聊天历史记住所有约定。
- **自动推进到完成**：确认计划后，可一次完成所有剩余 phase，也可指定做到某个 phase 后停止，无需每阶段反复说“继续”。
- **多个 Codex 对话接力**：可指定每个对话完成多少个 phase，到批次边界自动交接；使用 worktree 时，每批改动先合回目标工作区并验证。

## 快速开始

### 1. 安装 Meta Skill

将完整仓库放入 Codex 的 skill 目录，保留其中的 `references/`：

```bash
git clone https://github.com/dlyqs/dev-workflow-skill.git \
  ~/.codex/skills/dev-goal-workflow-meta-skill
```

### 2. 描述开发目标

在代码项目中调用：

```text
$dev-goal-workflow-meta-skill

我想把现有播放器的状态管理逐步迁移到 TypeScript，保留现有对外 API，
不改动 UI。请先对齐目标、分析可行性，再制定阶段计划。
```

小任务在目标明确后直接执行。复杂任务会生成类似 `docs/player-migration-plan.md` 的计划，默认先由你评审，再开始实施。

### 3. 直接把计划当作 skill 使用（主要用法）

在当前或新的 Codex 对话中，引用计划文件并下达指令：

```text
读取 docs/player-migration-plan.md，把它作为这个任务的执行入口。
按计划自动完成所有剩余 phase。
```

Codex 会先读取计划，根据阶段状态接着做，并在每个阶段完成后写回实际改动、验证结果和下一步。**这份 Markdown 既是计划，也是可持续接力的任务专属 skill。**

| 推进方式 | 引用计划后的指令 |
| --- | --- |
| 逐阶段执行 | `执行 Phase 1` |
| 接着当前进度做 | `继续` |
| 自动完成整个任务 | `按计划自动完成所有剩余 phase` |
| 做到指定阶段 | `从当前进度自动做到 Phase 5，然后停下` |
| 本次只做若干阶段 | `从当前进度再自动完成 3 个 phase，然后停下` |

`继续` 遵循计划中保存的模式：默认推进一个阶段，已开启自动执行时则继续已授权的范围。遇到需要你决定的真实阻塞时，会记录原因和恢复条件。

## 跨对话接力

确认计划后，可以指定每个对话的工作量，让多个 Codex 对话顺序接力，直到计划完成：

```text
按 docs/player-migration-plan.md 自动执行到完成。
直接使用当前项目目录，每个对话完成 3 个 phase 后，自动新开对话接着做。
```

例如，一个 8 阶段的任务：

```text
对话 A：Phase 1–3 → 保存进度与交接 → 对话 B：Phase 4–6 → 保存进度与交接 → 对话 C：Phase 7–8
```

也可以使用 worktree：

```text
按 docs/player-migration-plan.md 使用 worktree 跨对话接力，
每个对话完成 3 个 phase，每批合回主工作区当前分支并验证，直到计划完成。
```

新对话读取计划、交接记录和实际代码后接手。每批阶段数决定何时换对话；任务的最终停止位置仍由你的指令决定。

自动新建对话依赖 Codex 桌面端提供的任务创建与续接能力。上下文压缩后恢复、跨对话接力所依赖的信息保存在项目中：

| 文件 | 用途 |
| --- | --- |
| `docs/<task>-plan.md` | 任务专属执行入口：目标、规则、阶段状态与验证记录。 |
| `docs/<task>-plan-relay.md` | 启用接力后的交接信息、执行归属与 worktree 收回证据。 |
| `docs/overview.md` | 项目结构、核心模块与关键链路，随大任务的阶段执行同步更新。 |

## 规则与贡献

- [SKILL.md](SKILL.md)：目标澄清、任务分流、计划生成与执行规则。
- [跨对话接力协议](references/conversation-relay.md)：批次交接与中断恢复。
- [Worktree 收回协议](references/worktree-return.md)：改动集成与目标目录验证。
- [接力行为用例](references/relay-behavior-cases.md)：修改规则时的回归参考。

欢迎通过 [Issue](https://github.com/dlyqs/dev-workflow-skill/issues) 或 PR 反馈和改进。
