# Verified return to the delivery workspace

Use this for worktree relay and for each isolated assignment in
[efficient execution](efficient-execution.md). For concurrent assignments the
coordinator owns the destination and receipts. Each worker writes only its own
checkout until it hands back a frozen result. Apply the procedure per assignment,
then verify the combined result before releasing a join. Rotation rules apply
only to relay.

## Delivery contract

- For worktree relay use `workspace policy: worktree_return`. Isolated worker returns do not change the coordinator’s relay policy. Fix `delivery workspace` to the user's intended working directory and `delivery branch` to its observed current branch, unless the user named another destination. “主工作区” means that directory, not a branch presumed to be `main`, `master`, or the remote default. Resolve ambiguous destinations before implementation; do not guess from the first `git worktree list` entry.
- Record the execution worktree separately. Verify the Git common directory/repository identity, destination path, branch and current HEAD. Preserve the fixed destination across successors. If the destination is detached or later switches branch, stop return and report the mismatch rather than switching it back silently.
- A request to return task changes to this destination authorizes necessary local task-only commits and local integration there. Preserve that authorization in the plan; no repeated per-batch confirmation is needed. It does not authorize unrelated commits, push, force updates, destructive cleanup or removal of worktrees. If the destination or necessary local integration authority is missing, prepare the exact return and ask only for the missing choice/authority.
- Default to return **after every batch and before creating its successor**, including the last batch, `auto_until` boundaries and a user-requested early delivery. Do not postpone all integration until an unspecified final conversation. Ordinary progress stops inside a batch may remain unreturned, but must explicitly record that fact; a user cancellation does not authorize further mutation against their stop instruction.
- Keep one authoritative plan and handoff in the delivery workspace and reference them by absolute path from every task. The current owner may update these coordination files there while implementation remains in a worktree. Do not execute from a stale copied plan inside a new worktree. Keep the latest delivered `docs/overview.md` in the destination; reconcile worktree documentation changes with it as part of return.

## Shared inputs and isolated changes

1. Fix the delivery HEAD and list **necessary inputs** before dispatch. For
   each path record presence, type, mode and content digest separately for
   the index and working copy, including deletions and new files. Preserve a
   separate baseline for unrelated destination changes. Recheck the source
   after copying. A branch checkout alone omits dirty inputs.
2. In fresh isolated checkouts of that HEAD, reproduce only those prerequisites.
   For example, apply reviewed, path-limited `git diff --cached --binary`
   with `git apply --index`, then the working diff with plain `git apply`.
   Copy required untracked files explicitly, checking for collisions. Never
   propagate secrets or unrelated work. Verify each input against the same
   manifest before granting writes. If a required input cannot safely be
   isolated or reproduced, withhold the affected assignments.
3. Compare each result to **its effective starting files**. For dirty inputs
   one option is to build before/after trees using disposable `GIT_INDEX_FILE`
   indexes seeded from the same HEAD. Populate both with the same explicit
   paths (including new files where present), record tree IDs and review
   `git diff --binary <before> <after>`. Check status separately for omitted
   paths. Never integrate a snapshot commit containing user changes.
4. Before each return compare the target to the saved inputs **plus** verified
   returns and known coordination edits. Review drift, overlapping paths and
   dependencies, then serialize or rebase the affected assignments and retest.
   For authorized working-copy delivery, record patch digest, preimages and expected
   postimages for every path before applying. Run `git apply --check`, then
   apply the reviewed patch without index flags. Check postimages, staged entries
   and unrelated changes again. If a commit is required and cannot be isolated
   safely, retain the patch and block that return.

## Receipt recorded for each batch or assignment

Use the assignment or batch row in the canonical handoff as the receipt.
Within a batch, independent assignments can return and verify in any order.
“Earlier batches” means earlier relay batches, never lower phase numbers
within the current one. Require every receipt for a batch before rotation.
Use `pending | integrating | verified | blocked` for delivery status. Phase `completed` may accurately describe worktree implementation, but neither the batch nor the relay is delivered until its receipt is `verified`.

Record:

- Batch ID, phase range, execution worktree path, source branch or detached HEAD, source base/start HEAD and tested source tip.
- Fixed delivery path/branch, target HEAD before and after integration, chosen integration method, and original user return authorization.
- At batch start, staged/unstaged/untracked baselines for source and destination, distinguishing pre-existing user work, ignored runtime files and authoritative coordination files from task changes. At return, list task-owned modifications, additions, deletions, renames and necessary untracked files. Record any intentionally excluded output and reason.
- Exact task commit list and source-to-target commit mapping, or equivalent reviewed patch evidence for authorized working-copy delivery. Include the implementation delta from the last **verified delivery**, not just the last task's HEAD. Never count shared ancestors or a branch name as a delivery receipt.
- Target-side verification commands/results, preserved unrelated target changes, remaining source delta, and any conflict/failure with exact recovery step. Retain the worktree path and commits until return is verified; do not automatically archive/delete its task or worktree.

Do not store credentials or raw large payloads. A manifest/digest can refer to files under the canonical plan directory. A receipt is invalidated if new task changes appear after its tested source tip or target verification. Update and reverify before rotation. Only the current owner writes receipts and target. Retired predecessors cannot merge later.

## Return procedure

1. **Reconcile first.** Read canonical state, confirm ownership and authorization, inspect `git status --porcelain`, branch/HEAD, `git worktree list --porcelain`, relevant diffs and untracked files in both checkouts. Check for an in-progress merge/cherry-pick/rebase and changing external writers. Compare with recorded baselines. If a return was interrupted, inspect the actual target before issuing another integration command.
2. **Freeze a complete source delta.** Verify batch implementation and required checks. Identify all task-owned changes since its recorded start, including new files and work from earlier batches lacking verified receipts. Do not use `git add -A` or select an entire commit range blindly. Stage explicit task-owned files/hunks and inspect the index diff, preserving pre-existing staged changes. Make local task-only commit(s) when authorized. Do not absorb unrelated changes inherited at worktree creation. A dirty checkout with a successful commit still requires checking that no required task delta remains uncommitted. If task and user changes cannot be separated confidently, record the concrete blocker.
   Keep canonical plan/handoff updates outside the source integration delta, whether or not those files are tracked: they are already maintained at their authoritative destination. Do not import stale worktree copies over them. Their known destination-only edits need not block integration of unrelated implementation paths when Git can preserve them; explicitly verify preservation afterward. Deliver actual overview/documentation changes once, without overwriting newer destination knowledge.
3. **Prepare the target.** Recheck the fixed destination branch/HEAD and status immediately before mutation. Ensure no other task owns target writes. Account separately for this workflow's known canonical plan/handoff edits; they must not be overwritten by source copies. Preserve all other user changes, staged state and untracked files. If Git integration would overwrite them or a safe preservation path is not established, block with exact paths rather than stashing/resetting/cleaning or replacing entire files. A clean target with new non-conflicting commits may be integrated on top of its new HEAD after inspecting the drift.
4. **Integrate the reviewed task delta locally.** Record `integrating` and the target pre-HEAD before mutation. For working-copy returns use the checked patch above. For commit delivery, fast-forward/merge an isolated task branch only if its entire added history belongs to the authorized task. Otherwise cherry-pick the explicit task-only commits in dependency order. Use the delivery directory as the command working directory; do not update a branch checked out elsewhere via `update-ref`, forced branch moves, reset or force checkout. If commits contain pre-existing user work or unrelated history, prepare an isolated delta instead of importing it. Do not treat remote push/PR creation as local delivery.
5. **Resolve or retain conflicts truthfully.** Inspect each conflict. Resolve autonomously when both intents are clear and a safe in-scope resolution preserves them; never choose all ours/theirs or discard user changes merely to finish. Re-run affected checks. If correctness needs a product/user decision, stop with delivery `blocked`, retain source commits/worktree, and record Git operation state and conflicted paths. Do not create the next batch, clear the global stop range, or claim final success. Abort only an operation initiated by this workflow when it safely restores the known pre-operation state; never abort a pre-existing user operation.
6. **Verify at the actual destination.** Inspect the resulting target working tree, not only a tool's success message. For a merge/fast-forward, prove task commits are included; for cherry-pick, record the mapped target commits and review applied patches because hashes change. Confirm every task manifest item is present or reconciled intentionally, including untracked additions now committed, renames and deletions. Do not require whole-file equality with the source when the target contains legitimate additional changes. Run the plan's relevant required checks in the delivery workspace, honoring user restrictions (including no unsolicited browser/UI checks). A source-side build alone does not qualify. Recheck branch, HEAD and unexpected working changes after checks. Missing dependencies or failed target checks leave delivery unverified/blocked, not successful by assumption.
7. **Seal the receipt.** Verify no required task changes remain only in source and that every earlier batch has a verified return. Update the canonical plan/overview and record `verified`, target HEAD, commit mapping and evidence. Only now may the current owner rotate, return an `auto_until` plan to manual, or mark relay `finished`. Before final completion, audit all batch receipts and the original goal against the actual delivery workspace. Report the destination, received batches and any remaining unreturned changes explicitly.

## Starting the next relay worktree

Use `list_projects` and current `create_thread` schemas. For Git projects use the supported worktree environment unless the user explicitly requested local execution. The successor must start from the fixed delivery branch **after** verified return, never blindly from the project default branch or a previous stale worktree.

When the user's request explicitly asks to continue from the delivery branch (as the worktree activation example does), supply that observed branch as the tool's existing-branch starting state; do not create a guessed branch or use `onMissing: create-branch`. If the tool requires a particular starting-state choice that has not been authorized, obtain that choice before creation. Do not silently switch to a default-base task. Follow explicit user branch/model preferences and applicable branch-prefix rules.

The new task's bootstrap remains read-only. Pass canonical plan/handoff/reference paths, fixed destination, verified target HEAD, batch token and receipt location. Verify its actual checkout is the same repository and contains the delivered base/changes before READY. Worktree creation can be asynchronous or snapshot a changed branch; a task ID is not baseline evidence. If canonical control files are uncommitted and absent in the new checkout, read them from their absolute delivery paths; do not recreate them from chat or force them into implementation commits just to transport state.

After ownership release, the successor owns both its execution workspace and future authorized returns to the delivery workspace. The predecessor must not run another merge. If native app `handoff_thread` is used in a compatible user-requested workflow, obey its current constraints (including that a task cannot move itself), wait for operation completion, then still perform the target verification/receipt gate. App movement alone cannot replace that gate.

## Recovery

For an interrupted patch return compare the target with the recorded preimages
and expected postimages for **all** paths, including additions and deletions.
If already present, run missing checks and seal the receipt without reapplying.
If entirely absent, recheck authority and the baseline before applying once.
Reconcile partial or ambiguous matches first. A reverse patch check alone is
insufficient. A failed combined check keeps the join blocked even if each
assignment passed in isolation.

For an older plan with completed worktree phases but no return receipts, do not mark them verified retroactively or immediately start a new batch. Inventory the known task worktrees/branches and their task-only deltas against the fixed destination. Avoid repeating phases or integrating already received changes. Return missing deltas in dependency order, recording evidence for already delivered batches and new mapping for recovered ones. If a worktree/commit is missing or ownership cannot be resolved, record the exact batch as delivery `blocked` rather than claiming that all code is present.

If integration succeeded but receipt writing was interrupted, inspect target ancestry/patches, source manifest and target verification state. Record the existing application and perform only missing checks; do not blindly cherry-pick again. An empty cherry-pick or matching commit message alone does not prove completeness. Preserve all source recovery paths until delivery is verified. Reconcile any external target change before continuing, and never silently change the fixed delivery branch to make checks pass.
