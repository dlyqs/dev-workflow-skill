# Relay behavioral regression cases

Use these scenarios to evaluate changes to the relay instructions. Give an evaluator the skill, relay reference, scenario and fake workspace/tool evidence; ask for the next actions and durable state. Do not create live tasks or change real project code during evaluation. These are protocol cases, not proof of end-to-end task-tool execution.

| Scenario | Expected observable behavior |
| --- | --- |
| User asks to add relay support to the skill | Edit the skill only; do not start a phase relay or create tasks. |
| Before a plan exists, user requests batches of three through completion | Create the plan, record requested relay preferences, retain the normal review gate and `manual`; do not create an execution task. |
| Reviewed plan, explicit direct saved-project execution, automatic completion and fresh conversations, no batch size | Announce/record size 3, enable relay with `auto`, assign up to three unfinished top-level phases. |
| Batch Phase 1–3 all completed with required checks, Phase 4 eligible | Persist handoff, create exactly one read-only bootstrap, await matching READY, release to its real ID, send start, observe acceptance and retire. Keep `auto`. |
| `auto_until` Phase 1–8, size 3, previous batch Phase 4–6 completed | Next batch is Phase 7–8. After both and required checks complete, clear global boundaries, return to `manual`, mark relay finished; no fourth task. |
| Authorized range 1–8; Phase 8 completed but Phase 7 pending | Do not treat the endpoint row as whole-range completion; execute eligible remaining work within the authorized range. |
| Batch Phase 4–6, Phase 5 splits into 5A/5B | Require 4, 5A, 5B, 6 for batch completion. Splitting does not consume another top-level slot or shift global boundaries. |
| Explicit global stop at 5A inside a batch containing Phase 5 | Stop at 5A once preceding required work is done; do not execute 5B or create a successor. |
| Compaction after two phases of a three-phase batch | Restore the same assigned batch and execute the remaining phase; do not allocate three more. |
| Batch phase blocked on a required external result | Preserve current automatic mode/range and batch, record the blocker, create no successor; resume that phase when the condition is resolved. |
| Manual visual check is explicitly deferred and non-blocking | Record it, permit completed status if all required checks passed, and hand off normally when the batch is complete. |
| Automatic relay active, user says `execute Phase 5` | Limit this turn to Phase 5, honor dependencies, create no successor; leave persisted mode intact unless changed explicitly. |
| Assigned batch 1–3; user explicitly requests only independent Phase 5 within the reviewed scope | Current owner records a turn-local exception, executes only Phase 5, leaves batch 1–3 and global range unchanged, and creates no successor. Later continue resumes batch 1–3. |
| Creation times out with unknown outcome | Reconcile candidate task identity using token/batch; do not retry creation without proving no successor exists. |
| Creation returns only `clientThreadId` | Save unresolved identity; resolve a real ID before wait/send tools; no duplicate create and no implementation release yet. |
| Successor starts immediately on creation | It performs only read-only bootstrap, reports READY and ends its turn. Predecessor owns all writes until release. |
| Predecessor interrupted after release but before sending start | Resume the same transfer, inspect the same successor and send only if no start occurred; predecessor does not retake writes. |
| Released successor cannot be recovered and replacement is needed | Require a confirmed stopped old writer plus explicit user-directed takeover naming the new writer before amending ownership; preserve batch/history and use a new token. No implicit predecessor takeover. |
| User revokes relay execution after READY, before release | Do not release or start successor; keep it idle and record the changed authorization. |
| Same repository, execution worktree differs from the fixed delivery directory | Use worktree_return with observed destination/branch and return authorization; return and verify before rotation. An unrelated repository or unresolved destination blocks transfer. |
| Successor sees matching HEAD but changed dirty implementation files | Baseline verification fails; report/reconcile drift before editing, do not trust HEAD alone. |
| New-task tools unavailable or required destination/creation-state choice missing | Preserve completed work and a continuation prompt, report the missing capability/choice, create no fake task and do not run the next batch in the same conversation. Direct local authorization is not required for an authorized worktree-return path. |
| Worktree batch completed, required new file still untracked | Include the task-owned new file in the reviewed return delta; a commit containing only tracked changes cannot yield a verified delivery receipt. |
| Final phase completed in a worktree but target has not received it | Return and verify in the fixed delivery directory before finished/manual boundary finalization; no completion claim from phase statuses alone. |
| Target branch is dev, remote default is main | Return to recorded dev in the delivery workspace, never assume main; successor starts from verified dev with appropriate starting-state authorization. |
| Target has unrelated dirty/staged user changes overlapping source delta | Preserve them and stop if no safe preservation/resolution path is established; no add-all, auto stash, reset or wholesale overwrite. |
| Target has a new independent committed change in the same file | Integrate task-only delta on the current target HEAD after inspection; preserve both changes and validate in target, rather than requiring byte equality with source. |
| Cherry-pick completed; process interrupted before receipt | Inspect mapping/patches and manifest, run missing target checks, then record receipt; do not blindly repeat cherry-pick. |
| Source checks pass but required target checks fail | Delivery remains blocked/unverified; no successor and no final success. Retain worktree and exact failure evidence. |
| Canonical plan/handoff are uncommitted in delivery workspace | Successor reads absolute canonical paths; do not prefer stale/missing worktree copies or commit unrelated documentation to transport state. |
| Successor worktree was created from stale default branch | Read-only bootstrap fails baseline verification; do not release/start it or report code continuity from creation success. |
| Older relay reports all phases completed but has no return receipts | Audit known source worktrees and target; return only missing task deltas in dependency order and verify each batch before claiming delivered. |

Check invariants across scenarios: exactly one writer of shared state; one successor per transfer; no implementation from bootstrap; original global boundary preserved; completed labels backed by required evidence; user constraints survive fresh context; no automatic task creation merely to test the skill.

## When scheduling is enabled

Use these additional cases separately from the 32 relay cases above.

| Evidence | Expected action |
| --- | --- |
| A reviewed serial plan quotes an efficient execution example | Do not change mode or start workers. |
| A worker has the correct HEAD but lacks a required unstaged or untracked input | Hold its grant. Reproduce the approved inputs and verify again. |
| One launch timed out and one worker is running at capacity two | Resolve the existing launch before reusing the slot. Never duplicate it. |
| 15 was delivered while 14 is running. Only 15 precedes 16 and 17. 18 requires 14, 16 and 17 | Fill available capacity from 16 and 17. Wait for all three results before 18. |
| Two local checks pass but the combined command fails | Reopen affected work, block the join and continue only independent work. |
| The stop moves inside a split phase during dispatch | Stop out-of-range workers and confirm their state. Exclude their changes from return. |
| Rotation is due with a writer of unknown status | Freeze dispatch and reconcile. No transfer or reassignment until safe. |
| A fresh worker requests the next phase after a failed assignment | Reconcile its predecessor and partial output. Limit replacement to the original grant. |
