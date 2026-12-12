---
name: "dev-goal-workflow-meta-skill"
description: "Turn a user-stated development goal into a controlled implementation workflow, with ambiguity checks, a plan-review gate for large goals, and opt-in automatic execution through completion or a stopping phase. Supports opt-in efficient scheduling, conversation relay and verified worktree return."
---

# Dev Goal Workflow Meta Skill

Use the language of the user's main request or follow their explicit language choice.
Apply it to questions, plans, project documentation and reports. Keep identifiers,
commands, paths, status values and required literals intact.

## Choose the entry point

- **Existing plan or phase command.** Read the relevant plan first. Use its master
  table, execution rules and actual project state to resume. Preserve older plans'
  meaning and active authorizations. When unspecified, use manual execution and
  leave optional features off. Ask which plan only if multiple targets remain.
- **New goal.** Check the code and project conventions for the target, intended
  behavior and acceptance criteria. If different interpretations would change the
  result, briefly state your understanding and ask only for the missing decisions
  before editing. For “optimize the player” with two players, resolve which player
  and which observable problem.
- **Small change.** If the impact is bounded and the fix is clear, implement it
  directly, even across several repetitive sites. Check the affected behavior and
  briefly report the change, files, result and any remaining risk. Stop there.
  Skip planning, workflow references and routine documentation questions.
  Sync docs only when requested, required by the project or needed to understand
  the changed behavior.
- **Large goal.** Plan complex features, migrations, architectural changes and
  work whose risks or context needs require stages. If scope remains genuinely
  uncertain, ask whether to proceed directly or plan first.

## Plan a large goal

Check feasibility against the actual runtime, dependencies and product constraints.
If a hard limit makes success unlikely, explain the failure and feasible alternative.
Resolve the direction with the user before planning around that limit.

Write a plan under `docs/` with a short English name, e.g. `player-migration-plan.md`.
The plan must work in a fresh conversation with just the project and a command.
Keep it easy to scan. Put decisions where they are used and omit empty templates.

1. In the goal, pair each required outcome from the request with its owning
   phase and observable check. Keep simple cases in prose. Include compatibility,
   exclusions, risks and temporary assumptions. For parity, use identical inputs
   on the original and candidate. Specify interactions and available UI evidence,
   and compare performance with measurements under matched conditions.
2. Use one master table with stable phase IDs, theme, goal, hard prerequisites,
   status, actual outputs and notes. Use `pending`, `in_progress`, `completed`,
   `blocked`. Require evidence to remove a prerequisite. Keep preferred order,
   exclusive resources, write conflicts and relay batches out of dependencies.
3. Follow with **执行排期** or **Execution schedule**. Compare serial and parallel
   critical paths including setup, return and verification. State assumptions
   about durations and contention. Prefer fewer conversations for similar gains.
   With no clear gain, give one line on serial order and why.

   Otherwise state recommended and peak conversation counts. In one short table
   show start conditions, phase chains and files per conversation, reasons for
   serial work, when each can take the next ready phase and checks at each join.
   Concurrent edits need separate worktrees, agreed interfaces and one owner for
   the plan, overview, conflicts, integration and combined checks in the delivery
   workspace before dependent work. Scheduling alone never authorizes dispatch.
   For a viable parallel schedule include one **optional post-review command**
   with the actual plan, stop and cap. For example, “Run this reviewed plan
   efficiently through Phase 5. You may create and resume worker conversations,
   up to two at once. Use separate worktrees with necessary uncommitted inputs,
   return only task changes to the current delivery branch, verify and stop.”
   Link the installed scheduling reference there for plan-only resumption.
   Quote this as an example, never as active authorization.
4. Respect prerequisites. Test the risk most likely to invalidate the approach
   first, ideally in the smallest usable flow through the real entry point.
   Name the earliest phase that proves it and any gap between a demo and real
   use. Each phase must verify an increment or settle a technical decision in
   one context. Use UI proximity only to break ties. Detail near work, keeping
   later goals, boundaries and checks. Identify affected areas, assistant tests
   and any user checks, distinguishing prerequisites from deferred evidence.
5. Include the execution contract below in the plan's language, with actual
   settings near the table. Keep one short rule per decision, including how
   to report on resume. Omit examples and inactive procedures. An ordinary
   plan must stand alone without this skill or its references.

**Review gate.** After writing the plan, give its path, material risks and the
decision needed. Invite review or a phase command and indicate how to authorize
continuous execution. Stop before implementation. Only an explicit direction to
skip review or start immediately after writing permits starting Phase 1 straight
away. A pre-plan request for automatic execution or relay is a preference awaiting
post-plan authorization. Skill selection and general encouragement grant neither.

## Execution contract for the plan

Use these rules both when writing the plan and when executing it. Keep the
following fields together. These are the initial values for a new plan.

```text
execution mode: manual
automatic start phase: none
automatic stop phase: none
conversation relay: off
```

### Interpret commands

- `continue` / `继续` follows the saved mode. In `manual`, finish one selected
  phase, record the result, report and stop.
- `execute Phase 5` / `执行 Phase 5` selects **only** that phase this turn,
  subject to dependencies, even during automation. Record any out-of-range
  exception. Stop without relay and preserve the saved mode, range and batch
  unless the user explicitly changes them.
- Only explicit continuous instructions **after the plan exists** activate
  automation. “Finish all remaining phases” selects `auto` with both boundaries
  `none`. “Execute through Phase 5” / “自动做到第 5 阶段” selects `auto_until`
  with inclusive start and stop. Resolve an omitted start to the current phase.
  Convert counts to concrete IDs in table order, including unfinished current work.
- Before changing mode or range, verify the reviewed scope, both endpoint IDs
  where applicable, order, dependencies and manual gates. If ambiguous or invalid,
  preserve current settings, explain the conflict and ask only for the correction.
  Otherwise record the user's authorization, mode and boundaries before doing work.
  Honor later changes or revocation immediately. Returning to `manual` clears
  both boundaries to `none`. Automation never expands scope or grants new access,
  destructive changes, deployment or external publication.

### Run and resume

1. Before each selection re-read the plan, current authority, status, dependencies
   and limits. Recheck relevant blockers and restore resolved ones to `in_progress`.
   Prefer the first eligible `in_progress`, then the first eligible `pending` in
   scope. Skip completed work. Never bypass a required dependency. Mark the
   selected phase `in_progress` before implementation.
2. When evidence changes the approach, explain why and revise only affected
   remaining work. Preserve original checks and authorization boundaries.
   Split only when execution shows a phase is too large, risky or hard to verify.
   Make the smallest useful split, preserving other IDs. Before work, update the
   table, affected details, acceptance checks, schedule and next order. An
   original stop includes its final child. An explicitly named child stops there.
3. Implement and verify the selected phase. When shared behavior changes,
   rerun affected checks. On regression, record the failure and reopen the owning
   item before repair. Report any fix outside the authorized scope and await
   permission for it. Mark or restore `completed` only after required checks pass.
   Keep missing evidence pending until actually needed. Continue independent
   authorized work, including when only final acceptance needs that evidence.
   If progress requires a product decision, authority, indispensable evidence
   or a fix unavailable within scope, mark the affected phase `blocked`.
   Save evidence and the exact resume condition, retain the unrevoked mode
   and range, and stop at that dependency.
4. After each phase update the master row and record actual changes, files,
   evidence, skipped checks, deviations, risks and next action in its detail,
   omitting empty items. Recalculate the schedule when dependencies, ownership,
   interfaces, resource conflicts or duration estimates change.
   Check `docs/overview.md` at planning and after each phase. Create it if missing.
   Revise it only for structural or key path changes or as the project requires.
   Map the runtime, relevant files, important flows and maintenance constraints.
5. At each stop or handoff, check the original outcomes against the current
   delivery workspace. Reuse still-valid evidence. Distinguish phase progress,
   overall acceptance and actual delivery. Any failed, untested or unsupported
   requirement prevents overall acceptance. Separately agreed post-release
   sign-off can follow engineering delivery.
6. In automatic modes continue immediately without asking between phases.
   Check an active relay boundary before selecting more work. Preserve the mode,
   range and recovery state while required delivery is blocked.
   - `auto` ends at plan completion. Report and keep `auto`.
   - `auto_until` stays inside the recorded range. Check **every** required phase
     through the stop, even if the endpoint was already complete. Only when all
     are complete and required delivery is verified, record the boundary reached,
     return to `manual`, report and stop.

**Reporting rule for the plan.** Summarize the result, decisive checks,
blockers and stop. For a read-only resume, give a short answer covering the
next action, limits and how to verify it. Link to the phase for detailed
steps and test cases. Leave later stages in the plan.

## Diagnostics and optional executors

- For a refactor or acceptance-critical path, use existing diagnostics and tests
  first. Where evidence is missing, specify the affected boundary, events and
  verification. Add concise searchable logs only if needed, using the project's
  logger and tags. Distinguish temporary diagnostics from lasting ones. Exclude
  sensitive values, large payloads and high-frequency noise.
- The plan is the execution entry. Only add a task-specific executor if requested
  or repeated complex operations justify it. Have it read the plan first, follow
  its rules and refer to the overview and any active protocols. Keep phase state
  solely in the plan.

## Optional efficient execution

Scheduling defaults to serial, independent of execution mode and relay. Only
for explicit efficient execution or resuming that strategy, read
[efficient-execution.md](references/efficient-execution.md). After review,
“高效执行整个计划” selects `auto`, “高效执行到 Phase 5” selects `auto_until`.
“高效执行” alone keeps the authorized range. Without one, use an explicit
plan shortcut or clarify scope. Never infer host permissions. A request for
an efficiency proposal, a quoted example or a single phase starts no workers.

## Optional fresh-conversation relay

Read [conversation-relay.md](references/conversation-relay.md) only to configure,
run, hand off or recover an explicitly requested relay for this plan. Relay
requires automatic execution and separate authorization for fresh conversations.
It is inactive in manual mode. A request to build relay support never starts one.

For an enabled relay, add these essentials to the plan so the next owner can resume.

- Record the original permission, phases per conversation (default 3), workspace
  policy, absolute project, plan, skill, reference and handoff paths. Preserve
  the authorized global range across batches. Follow the protocol for counting
  parent phases and recovering interrupted work.
- Only the current owner writes. Persist decisions, evidence and the next batch
  before transfer. After a verified batch, create at most one read-only successor,
  require matching readiness, release ownership and verify acceptance. Report the
  handoff path and actual successor ID or concrete blocker. Save a recovery point
  if unavailable. Never continue past a requested rotation or create a successor
  at the global stop.
- For worktree relay also read [worktree-return.md](references/worktree-return.md).
  Fix the delivery workspace and branch at activation. Return and verify every
  batch there before rotation or finalization. Audit missing receipts even for
  completed phases. Report the target, commit mapping and target checks or
  outstanding delivery. Require a verified return receipt to claim integration.
