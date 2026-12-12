# Efficient execution

The current conversation coordinates the reviewed plan. Keep its execution
mode, boundaries, review and acceptance rules. Relay has separate authorization.

## Activate only within scope

- Record the user's instruction, `scheduling: efficient`, `worker limit`, allowed
  operations, fixed delivery path and branch, and absolute reference and
  handoff paths when needed. If no cap was given, use at most two workers
  within existing permission. Keep phase status in the plan. When dispatching,
  use one `<plan>-relay.md` for assignments and returns, even without relay.
- Check the live host's creation, observation, follow-up and workspace tools
  and actual permission to use them. Never substitute another project,
  silently register one or treat a subagent as a desktop conversation.
- Compare the estimated time saved with preparation, handoff, waiting, return
  and combined checks. Use the fewest useful workers within both limits.
  If there is no clear gain or dispatch is unavailable, do authorized work
  serially in the coordinator when allowed. If independent conversations are
  required, save the missing capability and next action at that boundary.
  With read-only access, inspect and report only. Never claim execution.
  No background availability is assumed.

## Dispatch and collect

1. Only the coordinator edits the plan, overview, handoff and delivery
   workspace. Check the current authorization, dependencies, workspace and
   conflicts. Select eligible phases inside the range and any active relay
   batch. Mark work in progress. Allocate isolated worktrees using
   [worktree-return.md](worktree-return.md). Confirm the same required
   inputs, file boundaries, interfaces and tests.
2. Before creating a worker, persist a unique assignment token, phase,
   coordinator and host, authorized files, checkout, baseline and checks.
   Keep one row per assignment with its grant, last observed state and
   receipt. Record the conversation ID or unresolved client ID immediately.
   Use the host's supported project and environment. For an explicitly
   authorized standalone workspace, a projectless chat can use the supplied
   absolute worktree if the host supports access. Never assume the default
   directory is safe.
3. Bootstrap **read-only**. Supply the token, absolute paths, baseline,
   allowed files, interface, checks and stop. Require a final READY with
   matching token, actual repository, path, HEAD and dirty-input evidence.
   Check actual identity and distinct worktrees. Recheck authority and inputs
   before recording the grant and sending one start to that same ID. Include
   the token, authorized work, restrictions, acceptance checks and stop.
4. The worker rechecks the grant and baseline, implements only the assignment,
   tests, then stops writing and reports token, changed paths including new
   files, delta, checks and gaps. No further dispatch, plan edits, target
   writes, self-integration or independent rotation. A start is valid once.
5. Observe progress with bounded waits. Match the stopped worker, grant and
   actual diff. Return one reviewed delta at a time under the return protocol.
   Check the destination and update its receipt. Test the combined result
   through the user entry point before releasing dependent work. A worker's
   report alone never establishes completion.

## Reconsider the next start

Run this loop after a result, blocker, authorization change or restart.

- Re-read current instructions, range, split phases and any fixed relay batch.
  Count starting, running and unresolved workers against the lower of the
  user's and host's limits. Count coordinator implementation against a cap
  on simultaneous development. Respect any limit on total conversations.
- From the remaining phases take only those with **all their own** prerequisites
  verified in the delivery workspace. Exclude occupied files, interfaces and
  resources. Recalculate the longest remaining chains including integration.
  Fill a free slot when it shortens delivery. For dispatch, prioritize the
  critical chain, then an earlier join, then ordinary plan order. Otherwise
  stay serial or idle. Limit waiting work to useful read-only preparation.
- A failure holds that branch and its dependents. Keep other eligible work
  moving. A verified predecessor can release multiple successors before an
  unrelated branch finishes. A join waits for every required input and their
  combined checks. Recheck previously accepted behavior affected by new changes.
  Start each follow-up from the latest verified destination, including required
  uncommitted inputs. Use a new token and recheck even a reused worker.
- At a stop, audit the whole range, receipts, combined checks and outstanding
  writers before closing it. Use the plan's automatic stopping rules. End
  dispatch when the range ends and restore serial scheduling. Keep the
  user's settings during a temporary single-phase override. A new range
  needs its own authorization.

## Interruptions and ownership

- For an unknown create or send outcome, reconcile host status, token, ID,
  grant and actual files. A timeout does not free a slot. Resolve a client ID
  to a real task before sending. Never duplicate a launch or grant. If still
  uncertain, quarantine the assignment and save the first missing fact.
- On cancellation or narrowing, immediately stop new launches. Notify affected
  workers via authorized controls, verify they stopped and record their last
  state. Do not integrate revoked work, reassign unconfirmed workspaces or
  undo user changes. Recompute remaining authorized work. Turning off parallel
  work alone preserves a valid serial range. A full stop revokes the grants
  and automatic execution. Where recording is allowed, return to manual,
  clear the boundaries and retain history. A later “continue” alone cannot
  revive those permissions.
- On host loss, persist the last confirmed facts where possible. Reconnect to
  the same tasks and verify the canonical plan, writer, branch, dirty inputs,
  receipts and outstanding changes before resuming. If a required rotation
  cannot run, save a continuation prompt, missing condition and exact next
  action. Stop at that boundary.
- On a host switch, verify access to the authoritative records and fixed
  destination on the original host or a confirmed shared mount. Compare
  repository identity, receipts and the full input manifest. Matching paths
  and HEAD on a different host are insufficient. If unreachable, keep the
  checkpoint. Changing destination requires the user's direction.
- Worker replacement or rotation stays within the original assignment. Only
  the coordinator can authorize it, after confirming the old writer stopped
  and accounting for partial output. Reuse the same assignment history, a new
  token and the read-only start check. An executor never relays itself.
- For an explicitly enabled coordinator relay, follow
  [conversation-relay.md](conversation-relay.md). Freeze grants and reconcile
  all workers before transfer. Only the accepted coordinator may resume
  dispatch. Without relay, resume in the same coordinator unless the user
  explicitly directs a safe takeover.
