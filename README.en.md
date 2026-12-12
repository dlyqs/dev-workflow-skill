# Dev Workflow Skill

[简体中文](README.md) · **English**

Give Codex a development goal. Small, well-defined changes go straight to implementation and checks. For complex work, Codex writes a Markdown plan for review. Reference that plan to resume in a later conversation.

## Install and start

Keep the complete repository, including `references/`.

```bash
git clone https://github.com/dlyqs/dev-workflow-skill.git \
  ~/.codex/skills/dev-goal-workflow-meta-skill
```

Invoke the skill in your project and describe the observable result.

```text
$dev-goal-workflow-meta-skill

Migrate the default playback engine. Keep the controls and public API.
After a seek, subtitles should be within 50 ms. Recover playback state
after a decoder failure. Show me the plan first.
```

Codex clarifies material ambiguities and stops for review by default on large tasks. Open the generated plan, such as `docs/player-migration-plan.md`. Start with the outcomes and acceptance checks. The master table tracks dependencies and progress. The execution schedule shows who can start, when to pick up more work and where to verify combined changes. It gives a serial order when parallel work offers little benefit.

### Reference the reviewed plan

```text
Read docs/player-migration-plan.md and execute Phase 1.
```

| Instruction with the plan | Behavior |
| --- | --- |
| `Continue` | Follow the saved mode, one phase by default |
| `Execute Phase 2` | Only that phase this turn, no dispatch or relay, saved range preserved |
| `Automatically complete all remaining phases` | Run in `auto` through completion |
| `Automatically continue through Phase 3 and stop` | Run in `auto_until` through Phase 3 inclusive |
| `Automatically complete the next 2 phases and stop` | Count the unfinished current phase and record the endpoint first |

A bounded run returns to manual after all phases in range and required returns are verified. Changes to shared behavior trigger regression checks. Failed items reopen. Missing platform evidence or other required checks remain visible with a resume condition and prevent overall acceptance.

## Optional efficient execution

Execution is serial by default. Ask for an efficient schedule to see a proposal. To start after review, use the command in your plan and adjust the stop to match your project.

```text
Run docs/export-plan.md efficiently through Phase 5. You may create and
resume worker conversations, up to two at once. Use separate worktrees
based on the current delivery branch with necessary uncommitted inputs.
Return only task changes to that branch, verify and stop.
```

“Run the entire plan efficiently” selects the full plan. “Run efficiently” keeps any authorized range. Without one, Codex uses an explicit shortcut in the plan or asks for the missing scope. Quoted examples grant no authority. Host permissions still apply.

The main conversation owns the plan, dispatch, conflict resolution and integration. It checks each worker's identity, directory, baseline and file ownership before granting writes. Verified results in the delivery workspace can release independent follow-up work. Joins require combined checks through the user entry point. Setup, waiting and integration take time. Short tasks and overlapping edits may stay serial. Speedups are workload-dependent.

## Optional conversation relay

Relay controls when the coordinating conversation changes. The worker cap and global stop are independent. After review, you can explicitly request the saved project directory.

```text
Automatically complete docs/player-migration-plan.md.
Use the current project directory directly. After every 3 completed
phases, start a new conversation to continue.
```

For a worktree relay with delivery after each batch, use a request like this.

```text
Use worktrees to relay docs/player-migration-plan.md in batches of 3 phases.
Return each batch to the main workspace's current branch and verify it.
Start the next batch from that branch and continue until complete.
```

Dispatch pauses before transfer while the coordinator accounts for outstanding writers. The successor checks the baseline read-only before taking sole ownership. Creating, observing and resuming conversations requires host support and authorization. If a required rotation is unavailable, the run stops with a recovery point. Progress while the app is closed or the host is offline is not guaranteed.

## Files and maintenance

| File | Purpose |
| --- | --- |
| `docs/<task>-plan.md` | Task entry, authorization, phase state and acceptance evidence |
| `docs/overview.md` | Structure and key flows, updated when they change materially |
| `docs/<task>-plan-relay.md` | One record for ownership, assignments, recovery and returns during dispatch or relay |

See the [skill](SKILL.md), [efficient execution](references/efficient-execution.md), [conversation relay](references/conversation-relay.md), [worktree return](references/worktree-return.md) and [behavioral cases](references/relay-behavior-cases.md). Contributions via [issues](https://github.com/dlyqs/dev-workflow-skill/issues) and pull requests are welcome.
