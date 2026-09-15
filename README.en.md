# Dev Workflow Skill

**Turn a large development goal into work you can break down, resume, and verify.**

[简体中文](README.md) · **English**

A personal workflow skill for AI-assisted development, especially refactoring, migrations, and work that spans multiple conversations. It guides Codex to clarify the goal, execute a staged plan, and keep progress, key decisions, and verification evidence in project files—so the next “continue” has a reliable starting point.

**Direct execution for small tasks · Plans for large goals · Optional conversation relay · Verified worktree integration**

[Quick start](#quick-start) · [Conversation relay](#conversation-relay) · [Development and contributions](#development-and-contributions)

## Why use it?

Large tasks involve more than writing individual pieces of code. The challenge is keeping dozens of changes aligned with the original goal.

| A common development problem | How this skill addresses it |
| --- | --- |
| The goal is too large to know where to start. | Classify the task, assess feasibility, and create a plan ordered by dependencies. |
| Changes keep growing and become difficult to review. | Define scope, outputs, and acceptance criteria for each phase; split a phase further only when execution warrants it. |
| Earlier decisions get lost as a conversation grows. | Persist decisions, constraints, and evidence; optionally start a fresh conversation after a completed batch. |
| Every phase needs another “continue.” | Authorize automatic execution through completion or through a specific stopping phase. |
| Work finishes in a worktree but never reaches the main workspace. | Return each batch to a fixed workspace and branch, verify it there, then hand off or finish. |
| Resuming work requires rediscovering the project and its progress. | Record execution outcomes in the plan and maintain project structure and key flows in `docs/overview.md`. |

Particularly useful for:

- Migrating a complex module from JavaScript to TypeScript.
- Replacing a player engine, rendering approach, or another core implementation.
- Refactoring legacy modules in stages while preserving compatibility.
- Building features that span multiple context windows.

Small, clearly scoped fixes also fit. They do not need a large implementation plan.

## Quick start

### 1. Install the skill

Place the complete repository in a skill directory that Codex can discover. With the default personal directory:

```bash
git clone https://github.com/dlyqs/dev-workflow-skill.git \
  ~/.codex/skills/dev-goal-workflow-meta-skill
```

Adjust the destination if you use a custom skill directory. Update an existing installation in place rather than installing a duplicate. Keep `references/`: relay and worktree-return instructions are loaded when needed.

### 2. Describe your goal

Select the skill in your code project, or invoke it by name:

```text
$dev-goal-workflow-meta-skill

Gradually migrate the existing player's state management to TypeScript.
Preserve its public API and leave the UI unchanged.
First assess the impact and create a staged migration plan.
```

Small tasks proceed directly once the goal is clear. Large tasks first produce a plan under `docs/` and wait for your review or an explicit instruction to start a phase. Writing the plan does not automatically start full implementation.

### 3. Choose how to proceed

After reviewing the plan, use natural language:

| How you want to work | Example instruction | Behavior |
| --- | --- | --- |
| Review one phase at a time | `Execute Phase 1` | Execute only that phase, update the records, and stop. |
| Continue through completion | `Automatically complete all remaining phases in this plan` | Enable `auto` and proceed within the authorized scope. |
| Stop at a checkpoint | `Automatically continue from the current phase through Phase 5, then stop` | Enable `auto_until` and return to `manual` after the authorized range is complete. |

`Continue` follows the mode saved in the plan: one phase in the default `manual` mode, or the already authorized range in an automatic mode. Genuine blockers and your new instructions can interrupt automatic progression.

## Conversation relay

For long-running tasks, hand batches of work to fresh conversations. The default is **3 phases per batch**, and you can choose another size.

After reviewing a plan, for example:

```text
Use worktrees for conversation relay, with 3 phases per conversation.
After each batch, integrate it into the main workspace's current branch and verify it.
Create the next batch's worktree from that branch, and automatically continue
until this plan is complete.
```

An eight-phase plan can proceed like this:

```mermaid
flowchart LR
    A["Conversation A · Phases 1–3"] --> B["Integrate into main workspace<br/>Verify and record handoff"]
    B --> C["Conversation B · Phases 4–6"]
    C --> D["Integrate into main workspace<br/>Verify and record handoff"]
    D --> E["Conversation C · Phases 7–8"]
    E --> F["Final integration and goal verification"]
```

The successor first reads the plan, handoff records, and actual code. It takes over only after a read-only check. Goals, constraints, key decisions, verification evidence, and the next action are preserved in files, reducing reliance on a long conversation history.

If you prefer to use the same saved project directory throughout:

```text
Use the current saved project directory directly. Automatically complete this plan,
starting a fresh conversation after every 3 completed phases to continue the work.
```

Batch size controls when the conversation changes; it does not change your final authorized stopping phase. If a phase is split into subphases, those still count as the original phase for batching.

> Automatic conversation creation requires host tools for task creation, status inspection, and continuation. The current relay protocol targets the Codex desktop app; the skill is not a standalone background scheduler. Relay reduces accumulated context, but cannot guarantee that a single oversized phase will never trigger context compaction.

## Finished in a worktree—and delivered to your workspace

Relay records implementation and delivery separately. A phase may be `completed`, but a worktree batch is delivered only when its return receipt is `verified`.

- **A fixed destination:** Record the actual main workspace and target branch. “Main workspace” does not imply a branch named `main`.
- **Complete change accounting:** Check committed and uncommitted changes, new files, deletions, and renames.
- **Verification after every return:** Inspect the integrated result and run relevant checks in the target directory, including for the final batch.
- **Recoverable failures:** Record conflicts or failed checks and preserve the source worktree instead of declaring success.

Integration protects existing user changes in the target directory. Necessary local task commits and integration follow the authorized scope; remote pushes are not automatic.

See the [conversation relay protocol](references/conversation-relay.md) and [worktree return protocol](references/worktree-return.md) for the detailed rules.

## What stays in your project

Large tasks use project files as their durable execution record:

```text
your-project/
└── docs/
    ├── player-migration-plan.md        # Goal, phase status, acceptance, actual outcomes
    ├── player-migration-plan-relay.md  # With relay: handoff, ownership, delivery evidence
    └── overview.md                    # Project structure, core modules, key flows
```

Names vary with the task. The plan owns phase state; the handoff file carries the information needed to resume, without duplicating the entire status table. Large tasks synchronize the project overview by default. Documentation updates for small tasks follow the user's preference.

Workflow output follows the primary language of your request, or an explicitly requested language. Technical identifiers, status enums, and code paths remain unchanged.

## Development and contributions

This repository primarily maintains **AI execution instructions and behavioral examples**. There is no standalone service or application runtime to install. The core workflow is Markdown; the host supplies code editing, Git, and task-management capabilities.

| File | Responsibility |
| --- | --- |
| [SKILL.md](SKILL.md) | Entry point, goal clarification, task classification, planning, and execution modes. |
| [agents/openai.yaml](agents/openai.yaml) | Skill metadata and capability summary. |
| [references/conversation-relay.md](references/conversation-relay.md) | Batches, handoff, execution ownership, and recovery. |
| [references/worktree-return.md](references/worktree-return.md) | Workspace integration, verification, and recovery of missing deliveries. |
| [references/relay-behavior-cases.md](references/relay-behavior-cases.md) | Relay regression scenarios; these are not directly executable automated tests. |

Report real workflow friction through an [issue](https://github.com/dlyqs/dev-workflow-skill/issues), or contribute an improvement. Useful reports include your instruction, execution mode and phase state, expected action, and observed behavior. Remove private code, credentials, and sensitive paths.

When changing rules, check normal progression, explicit stopping phases, context interruption, uncertain handoff outcomes, and failed worktree returns. Prefer changes that improve observable behavior over repeated instructions, and keep both README translations aligned.

## FAQ

**Does every task need a plan?**

No. Small tasks with clear scope and limited impact proceed directly. Complex goals use staged plans.

**Can it complete everything automatically?**

It can progress automatically within a reviewed plan. Ambiguous requirements, required permissions, external dependencies, and verification failures that cannot be safely resolved still need explicit handling.

**Can other AI coding tools use it?**

Goal clarification and staged planning can be adapted to the host's capabilities. Automatic conversation creation and worktree relay use Codex desktop tool contracts; other environments need an adapter rather than an assumption of compatibility.

**How does language switching work?**

Two Markdown files link to each other. The default `README.md` is Chinese; its **English** link opens `README.en.md`, which links back to Chinese. No website, JavaScript, or extra plugin is required. Both versions are maintained together.
