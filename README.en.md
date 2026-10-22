# Dev Workflow Skill

**A meta skill that creates task-specific execution entries: describe a goal, generate a plan, and use the plan Markdown directly as a skill.**

[简体中文](README.md) · **English**

The main workflow: use the meta skill to align on a development goal and create a phased plan for complex work. Then reference that plan directly so Codex can execute, verify, and update progress under its rules. Each generated plan `.md` is the execution entry for its task, with no separate skill to create or install.

## Highlights

- **Routes by task size:** Small, clearly scoped changes proceed directly. Complex features, refactors, and migrations get phased plans, keeping simple work simple.
- **Aligns before coding:** Clarify goals, resolve ambiguity, and define scope and constraints. Assess feasibility before breaking complex work into phases.
- **The plan is the execution entry:** Each plan carries goals, dependencies, acceptance criteria, execution rules, and actual progress. Reference it and say “continue” or “execute Phase 2.”
- **Shows parallel opportunities:** A short section after the phase table identifies phases that can run concurrently, prerequisites, isolation boundaries, and integration checks, or explains why safe parallelism is unavailable.
- **Resumes across context windows:** Decisions, constraints, progress, and verification results live in project files. Work can resume after context compaction or a conversation change without relying on chat history to retain every agreement.
- **Runs through completion:** After reviewing the plan, authorize all remaining phases or a specific stopping phase, without prompting “continue” after each one.
- **Relays across Codex conversations:** Choose how many phases each conversation completes, then hand off automatically at batch boundaries. With worktrees, each batch is integrated into the delivery workspace and verified first.

## Quick start

### 1. Install the meta skill

Clone the complete repository into your Codex skill directory, keeping `references/`:

```bash
git clone https://github.com/dlyqs/dev-workflow-skill.git \
  ~/.codex/skills/dev-goal-workflow-meta-skill
```

### 2. Describe your development goal

Invoke it in your code project:

```text
$dev-goal-workflow-meta-skill

Gradually migrate the existing player's state management to TypeScript.
Preserve its public API and leave the UI unchanged.
First align on the goal, assess feasibility, and create a phased plan.
```

Small tasks proceed once the goal is clear. Complex tasks produce a plan such as `docs/player-migration-plan.md`, which you review before implementation begins by default.

### 3. Use the plan directly as a skill (the main workflow)

Reference the plan in the current or a new Codex conversation and give an instruction:

```text
Read docs/player-migration-plan.md and use it as this task's execution entry.
Automatically complete all remaining phases in the plan.
```

Codex reads the plan first, resumes from its phase state, and records actual changes, verification results, and next steps after each phase. **The Markdown file is both a plan and a task-specific skill that carries the work forward.**

| Execution style | Instruction after referencing the plan |
| --- | --- |
| One phase at a time | `Execute Phase 1` |
| Resume current progress | `Continue` |
| Complete the whole task | `Automatically complete all remaining phases` |
| Stop at a specific phase | `Automatically continue through Phase 5, then stop` |
| Complete a limited number | `Automatically complete the next 3 phases, then stop` |

`Continue` follows the mode saved in the plan: one phase by default, or the authorized range when automatic execution is enabled. Genuine blockers requiring your input are recorded with the conditions needed to resume.

## Conversation relay

After reviewing the plan, choose the amount of work per conversation and let Codex conversations take turns until the plan is complete:

```text
Automatically complete docs/player-migration-plan.md.
Use the current project directory. After every 3 completed phases,
start a new conversation to continue the work.
```

For an eight-phase task:

```text
Conversation A: Phases 1–3 → Save progress and handoff → Conversation B: Phases 4–6 → Save progress and handoff → Conversation C: Phases 7–8
```

You can also use worktrees:

```text
Use worktrees to relay docs/player-migration-plan.md across conversations,
with 3 phases per conversation. Integrate each batch into the main workspace's
current branch and verify it, continuing until the plan is complete.
```

Each successor reads the plan, handoff records, and actual code before taking over. Batch size determines when conversations change; your instruction still determines the final stopping point.

Automatic conversation creation requires task-creation and continuation tools in the Codex desktop app. Project files preserve the information needed to recover after context compaction or hand off to another conversation:

| File | Purpose |
| --- | --- |
| `docs/<task>-plan.md` | Task-specific execution entry: goals, rules, phase state, and verification records. |
| `docs/<task>-plan-relay.md` | With relay enabled: handoff information, execution ownership, and worktree delivery evidence. |
| `docs/overview.md` | Project structure, core modules, and key flows, updated after each phase of large tasks. |

## Rules and contributions

- [SKILL.md](SKILL.md): Goal clarification, task routing, plan generation, and execution rules.
- [Conversation relay protocol](references/conversation-relay.md): Batch handoffs and interruption recovery.
- [Worktree return protocol](references/worktree-return.md): Change integration and verification in the target directory.
- [Relay behavior cases](references/relay-behavior-cases.md): Regression reference for rule changes.

Feedback and improvements are welcome through [issues](https://github.com/dlyqs/dev-workflow-skill/issues) or pull requests.
