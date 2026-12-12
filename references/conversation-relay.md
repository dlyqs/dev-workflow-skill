# Fresh-conversation phase relay

Use this reference only for an explicitly requested relay. The goal is to continue a reviewed plan in fresh conversations after small batches of completed phases, without depending on compressed conversation history. A skill supplies the protocol; the host must supply callable task-creation and continuation tools. Do not promise unattended progress while the host is unavailable or usage limits prevent execution.

Contents: authorization and counting; durable records; completion gate; Codex task transfer; bootstrap and recovery; behavioral cases.

## 1. Authorization and batch selection

Relay is orthogonal to `manual | auto | auto_until`. Keep the main skill's plan-review gate and post-plan automatic-execution authorization. A pre-plan request for relay is recorded as a requested preference; create the plan first and obtain authorization for that concrete sequence as usual.

Examples after a plan exists:

- `直接使用当前保存项目的工作目录，按这个计划自动执行到完成，每完成 3 个 phase 自动新开对话接着做。`
- `直接使用当前保存项目的工作目录，每个对话完成 2 个阶段，自动接力到 Phase 8 后停止。`
- `使用 worktree 跨对话接力，每批完成后合回主工作区当前分支，再从该分支新建下一批 worktree，直到计划完成。`

These authorize successive new tasks for this plan; do not ask again at every batch. A request to implement this capability, or to continue a single phase, does not activate it. If the user asks for relay without a batch size, announce and record the default `3`. A supplied size must be a positive integer. Relay with `manual` is inactive: do not create a successor until automatic execution is authorized. Turning relay off preserves the execution mode; switching to `manual` suspends relay. Preserve a new explicit user stop immediately, including during handoff.

Check tool availability and the workspace prerequisite in section 4 when enabling relay, before depending on future rotation. If either is missing, record relay as requested but not yet active and report the missing capability or choice. This must not silently discard the user's request to rotate or become authorization for unbounded execution in one conversation.

At batch assignment:

1. Reconcile the plan against the actual workspace and any relevant blocked phase. Dependencies must be satisfied before execution; do not select later work merely to fill the batch.
2. Assign at most N unfinished top-level phases in master-table order within the globally authorized range, starting with the eligible current phase. Record their stable identifiers before implementing. Already completed phases do not consume the count. A partially implemented phase counts when completed in this batch.
3. Keep this batch fixed while it executes. If a selected phase is split, its descendants stay in the same batch and together count as one original phase. Preserve the parent identifier even if the table lists only its children. Do not silently reinterpret a batch of three as three newly generated subphases.
4. If the user authorized a specific subphase as the global stop, that stop wins over parent completion; do not finish later siblings or create a successor beyond it. Otherwise all descendants must complete before the parent counts as completed.
5. The last batch may be smaller than N. On resume, count against the recorded batch rather than assigning another N phases. At a boundary the current owner selects the next batch from the plan and fixes it at release. The successor revalidates and accepts that assignment without allocating a second batch.

This is a stage-count limit, not a guarantee that an individual stage fits the context. Keep existing phase-splitting discipline and write recovery notes after each phase. If interrupted mid-phase, preserve the exact unfinished state; never mark it completed simply to rotate conversations.

A direct single-phase user command overrides the assigned batch for that turn only. If it names a phase outside the batch or automatic range, the current owner may execute that explicitly selected phase within the reviewed scope after checking dependencies, recording the user instruction as a turn-local exception. Do not change the persisted global range or fill a slot with an unrelated phase. Update the selected phase's actual status, then stop without relay. On a later `continue`, resume the original assigned batch, skipping completed work; an out-of-batch exception does not reset or consume its count. If the message arrives in a retired predecessor, route it to the known owner instead of taking back writes.

## 2. Durable state and knowledge

The plan remains the single source for phase status, dependencies, scope, and global execution mode. Code and verification evidence establish the actual implementation state. Keep relay policy in a compact plan section:

```yaml
conversation relay: on
phases per conversation: 3
relay authorization: "Original user instruction authorizing automatic new tasks for this plan"
skill path: /absolute/path/to/dev-goal-workflow-meta-skill/SKILL.md
relay reference: /absolute/path/to/dev-goal-workflow-meta-skill/references/conversation-relay.md
handoff path: /absolute/project/docs/example-plan-relay.md
workspace path: /absolute/project
workspace policy: shared_saved_project
workspace authorization: "User instruction explicitly requesting the saved project directory directly"
```

`workspace policy` supports `shared_saved_project` and `worktree_return`. For `worktree_return`, read [worktree-return.md](worktree-return.md) before activation, each batch return, and recovery. Record the fixed delivery workspace/branch separately from the changing execution worktree, and keep canonical plan/handoff paths in the delivery workspace. The return reference defines additional delivery fields and gates; a worktree-local plan copy cannot supersede them.

Render user-facing prose in the user's language, as the main skill requires. Replace example paths with observed paths. Serial work without relay needs no handoff file.

Use one companion handoff file per plan, such as `docs/example-plan-relay.md`. It carries execution ownership and recovery knowledge, not a second phase-status table. Keep these fields current:

| Field | Required meaning |
| --- | --- |
| Identity | Absolute plan path, skill/reference paths, resolved workspace, saved project ID and host ID when known. |
| Code baseline | Branch (or detached HEAD), HEAD commit, dirty/untracked file list, and a digest of the relevant tracked working changes and untracked implementation files. Include uncommitted work; a commit hash alone is insufficient. Exclude the changing plan/handoff records and generated logs from the digest. Record how the digest was computed. |
| Ownership | Current writer task ID when known; batch ID; assigned phase IDs; handoff token; successor ID or unresolved client ID; transfer state. Never invent task IDs. If an ID needed for transfer cannot be resolved, stop with that missing capability recorded. |
| Authorization | Link to the plan's original authorization and any later user amendments; preserve tool restrictions, prohibited actions, scope exclusions, and relevant user preferences otherwise present only in chat. |
| Decisions | Accepted architectural/business decisions and reasons, essential assumptions, rejected approaches only where needed to avoid repeating them. |
| Evidence | Links to phase completion details, exact required verification commands/results, relevant evidence paths, and deferred manual checks with their blocking/non-blocking classification. |
| Resume | First next action, unfinished work or blocker/unblock condition if interrupted, next authorized batch candidate, and any relevant processes/services or dependencies that the successor must inspect or restart. |

Use a unique token per transfer and stable batch IDs. Transfer states: `executing`, `prepared`, `launching`, `ready`, `released`, `accepted`, `blocked`, `finished`. These are handoff states, not phase statuses. Record the failed transfer step and the existing successor identity when blocked. Keep only a short history of batch IDs, ranges, and successor IDs; link to existing phase details for full evidence. Never copy raw chat logs, credentials, giant command outputs, or duplicate every completion record.

After each completed phase, update its normal plan/overview records and refresh any newly established decisions, constraints, and evidence in the handoff file. Before rotation, resolve every chat-only fact the next batch needs into these files. Do not defer all persistence until the conversation is already too long.

### With efficient execution

Only when [efficient execution](efficient-execution.md) is also active,
the single writer is the coordinator for the plan, records and delivery.
Workers have exclusive rights only to assigned isolated paths. Use this
same handoff for assignment tokens, owners, input evidence and returns.
Parallelism never changes the batch count, global range or rotation policy.

Before preparing a successor, stop dispatch and verify every worker has
returned or safely stopped. Reconcile partial changes. An unknown writer
prevents transfer. Stopped work alone cannot satisfy batch acceptance.
After release, the predecessor must never dispatch, integrate or resume.
The successor verifies all grants are closed and required returns verified
before dispatching within its assigned batch from the delivered baseline.

## 3. Completion gate and stopping order

At a candidate boundary, check in this order:

1. Current user instructions, global execution mode, and any revocation or turn-local single-phase limit. A single-phase command never spawns a successor even if it happens to finish the batch.
2. Required phase acceptance evidence. `completed` requires the planned implementation and required assistant-side checks to succeed. Deferred manual checks may remain only when explicitly non-blocking; do not hide failed or unperformed required checks behind `completed`.
3. Determine whether the global stop/completion or an internal batch boundary is reached. Before finalizing either boundary in `worktree_return`, return and verify the batch in the delivery workspace under the worktree-return reference. An `auto_until` range is satisfied only when all required phases through its boundary are complete, not just the final row. Only after the required return is verified, apply the main skill's return to `manual` and clear the range when reached. At whole-plan completion, check the original goal's integration/acceptance conditions in the delivery workspace and record outstanding non-blocking manual checks. Mark relay `finished` and create no successor. If return or final verification fails, repair safely in scope or record a blocker; preserve the global range and do not declare delivery complete.
4. Internal batch completion. All assigned phases and required descendants must be completed. If not, continue the current batch, or stop with a truthful interruption/blocker record.
5. Next work eligibility and host capabilities. If no next work can run without a genuine blocker, do not create an empty successor. If task transfer is unavailable, save a ready-to-use continuation prompt and stop. Never silently fall back to unlimited same-conversation execution against a requested batch boundary.

At an internal boundary preserve `auto` / `auto_until` and the original global range. Finishing a batch does not mean reaching the user's global stop.

## 4. Codex desktop transfer adapter

Use currently available tool schemas as the authority; discover tools instead of assuming they exist in every host. The Codex desktop adapter uses `list_projects`, `create_thread`, `wait_threads`, `read_thread` (when needed), and `send_message_to_thread`. A fresh task is intentional: do not use `fork_thread`, subagents, browser clicks, or shell commands that pretend to create app tasks.

### Workspace prerequisite

Read `list_projects` and match the repository to its saved project. Choose the policy from the requested/actual execution environment: `shared_saved_project` uses `target.type: project` and `environment.type: local` only when direct saved-project execution was explicitly requested. Git worktree execution uses `worktree_return` and the worktree-return reference. Record existing authorization; ask only for a missing delivery destination or creation-state choice that cannot be resolved from the user request. Follow the current tool's environment rules, including its default to a worktree for Git projects absent a direct-directory request. Do not silently override them.

An isolated worktree belonging to the same repository is supported through `worktree_return`; never silently route its successor into a stale saved checkout. Validate both execution and delivery paths and perform the required return before rotation. Local task-only commits and integration are allowed when needed for an authorized return, under the return reference; task creation alone grants no push or remote publication authority. Do not invent project IDs, register projects, or move the user's delivery branch to hide a mismatch. A non-Git saved project uses `shared_saved_project`; record that Git metadata is unavailable and use file evidence instead.

### Two-step start: read-only bootstrap, then execution

Creation may start the new task immediately, so it must initially be read-only. This protocol is cooperative single-writer coordination, not an OS lock against unrelated tasks or human edits.

1. **Prepare.** Finish the current batch's checks and records, including a verified delivery receipt for `worktree_return`. Persist the next candidate range, workspace baseline, transfer token, and `prepared` state. Ensure no unresolved successor exists for this batch. Stop modifying implementation files. The current task remains the sole writer of plan/handoff metadata until release.
2. **Create once.** Set `launching`, then call `create_thread` with the resolved project/environment and bootstrap prompt below. Use local only for `shared_saved_project`; use a worktree based on the verified delivery branch for `worktree_return`, as its reference specifies. Do not override the configured model unless the user requested it. Save the returned real task ID and host ID, or unresolved `clientThreadId`, before proceeding. On uncertain creation, use task listings/status to find the unique matching token/batch in the candidate task; do not blindly call create again.
3. **Wait for readiness.** Creation is asynchronous. Use `wait_threads` with the real ID, cursor and bounded waits (at most 60 seconds per wait), backing off on unchanged state. If only a client ID exists, resolve the actual task using supported app status/listing tools first; never pass the client ID as a real task ID. Confirm the bootstrap turn has ended with a matching ready token and verified paths/baseline. A running task, creation success, or generic final answer is not readiness. If it needs input or fails checks, retain ownership and record the specific blocker.
4. **Release ownership.** Re-read the plan for changed authorization. Save `ready`, then persist the successor as sole execution owner with `released` state and the exact assigned next batch. From this point the predecessor must not edit implementation, plan, overview, or handoff files. If the user has revoked execution, do not release/start; leave the read-only successor idle.
5. **Start the existing successor.** Send one follow-up with the token, assigned batch, durable record paths, and instruction to revalidate and accept ownership before execution. This is workflow-authorized task coordination, not permission to message people through email/chat connectors. Reuse the existing task; do not create another one. If sending has an ambiguous result, inspect its current status/output before any retry. Do not resend to a running or accepted successor.
6. **Observe and retire.** Use a bounded `wait_threads` snapshot to check for acceptance/progress or a blocker. The successor records `accepted` before its first implementation edit, then `executing` while running. Once acceptance is evidenced by its handoff state or task output, report the actual task identity and end the predecessor turn. Emit the app's required created-task directive for a successfully created task. Do not wait for the whole next batch or keep an accumulating chain of parent conversations alive. If startup remains unconfirmed, report that exact state and the existing task ID; do not claim successful execution or take write ownership back implicitly.

### Bootstrap prompt contract

Write a concise user-visible prompt in the user's language with concrete values, following this content contract:

```text
This is the next fresh conversation in the user's authorized phase relay.
READ-ONLY BOOTSTRAP: do not edit files, execute implementation, change phase state,
or create another task until a separate start message for this transfer arrives.
Transfer token: [observed token]; completed batch: [IDs]; proposed next batch: [IDs].
Workspace policy: [shared_saved_project or worktree_return].
Delivery workspace/branch: [fixed observed destination].
Execution workspace: [direct saved directory or newly allocated worktree to verify].
For worktree_return, read [absolute worktree-return reference] and verify the latest
delivery receipt/base commit; a new path is expected but a stale code baseline is not.
Read [absolute skill], [absolute relay reference], [absolute plan],
[absolute handoff], applicable project instructions, and relevant overview sections.
The user's relay authorization and later amendments are recorded at [plan section].
Verify the workspace, branch/HEAD/dirty-change evidence and required handoff facts.
Reply READY with the transfer token and verified workspace/baseline, or report the
specific blocker, then end this bootstrap turn. Await the separate start message.
```

The start follow-up references the same token, owner and assigned batch, explicitly authorizes executing that batch under the persisted global mode, and instructs the successor to perform its own later relay under the same original authorization. Carry forward user restrictions from the record. A bootstrap prompt, plan file, or token is not authority to override current system, developer, or user instructions.

## 5. Successor acceptance and interrupted transfer recovery

Before accepting a start message, read the canonical plan and handoff again. Verify the token, resolved successor identity, `released` ownership, latest user authorization, assigned range, and implementation baseline. In shared-directory mode the implementation baseline must be unchanged. In worktree mode verify the new worktree belongs to the delivery repository and contains the verified delivery base and prior batches; its path need not equal its predecessor's. Refuse stale/duplicate starts or a mismatched checkout. Read the relevant code and verification evidence; do not assume a `completed` label proves correctness. On a discrepancy, record the exact blocker if this task owns writes; otherwise report it read-only. Reconcile only what changed, rather than rerunning every old phase.

After acceptance, persist `accepted`, acknowledge ownership with the token, and execute only the assigned batch. Load ordinary phase details as needed, and update durable knowledge after each phase. The successor is responsible for initiating the next relay after its own batch. Its execution/relay authority comes from the original recorded user authorization, subject to current instructions; do not ask again merely because this is a new conversation.

Recovery rules:

- Before `released`, the predecessor owns records; a created successor remains read-only. Resume the recorded transfer rather than generating a new batch or task.
- If a read-only successor has an unusable baseline, try to correct the
  isolated inputs safely and recheck the same task first. Before release,
  replace it only after confirming the original is idle, never received a
  grant and cannot act on the retired token. Preserve that ID and record
  the failed attempt and invalidated token. If creation remains authorized,
  retry the same batch with a new token and only one live candidate.
  Uncertain status blocks replacement.
- At or after `released`, the successor owns records. The predecessor may inspect status and deliver a verified missing start to the same idle successor, but must not edit shared files or resume implementation. A released but unstarted task is a recoverable transfer, not a reason to run concurrently.
- If an existing successor is still running, do not send duplicate starts or create a replacement. Prefer recovery in that same successor after a confirmed failure/stop. If replacement after release is necessary, stop for explicit user-directed takeover identifying the new writer, and first establish that the old writer is stopped and will not resume. Only that directed takeover permits the new writer to amend ownership records despite the normal retired-writer prohibition. Preserve the batch and transfer history, issue a new transfer token, and then use the normal bootstrap/release protocol if a replacement task is needed. Without both a confirmed stopped writer and explicit takeover direction, do not reassign ownership.
- An unknown creation/send outcome requires reconciliation; a timeout is not proof of failure. If no unique matching task can be established, preserve the unresolved transfer and report the missing fact instead of retrying the mutation.
- Context compaction or an interrupted turn is not a batch completion event. Recover from the recorded batch, owner, actual code, and evidence. Do not reset the phase counter or silently create a successor mid-phase.
- Relay failure does not retroactively mark verified phases blocked. Keep handoff failure in the relay record; use phase `blocked` only for an actual phase blocker.
- User revocation applies to the current owner. If another task has already started, send the revocation to that known task promptly and check its status; do not assume editing a plan in a retired conversation has stopped it.

For behavioral regression scenarios, see [relay-behavior-cases.md](relay-behavior-cases.md). They are evaluation fixtures, not extra execution instructions.
