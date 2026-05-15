---
name: "dev-goal-workflow-meta-skill"
description: "Turn a user-stated development goal into a controlled implementation workflow, with mandatory ambiguity checks and a plan-review gate for large goals."
---

# Dev Goal Workflow Meta Skill

Turn a user-stated development goal into a controlled implementation workflow.

This is an entry skill.
The user selects this skill and then directly describes a development goal in full.
The goal may be a feature request, bug fix, refactor, migration, cleanup, or other coding task.

Selecting this skill means the assistant must follow this workflow strictly.
It does **not** mean the assistant may skip any gate defined below.

This skill exists to prevent semantic drift, avoid reckless execution on large work, and keep documentation aligned with code changes when needed.

---

## Purpose

Use this skill to:

- normalize vague development requests into an exact shared target
- detect ambiguity before coding
- choose the correct execution path for **small goals** vs **large goals**
- execute small goals directly when safe
- generate a staged implementation plan document for large goals
- treat the staged plan document itself as the default execution entry for later commands like `continue` or `execute Phase 2`
- create a task-specific executor skill **only when it is truly worth the extra layer**

Do not skip the ambiguity check.
Do not jump into coding if the target is still semantically unclear.

---

## Output Language Rule

At the start of each invocation, detect the user's primary natural-language input for the current goal and subsequent phase commands.

- If the user's main input is Chinese, write user-facing workflow output in Chinese.
- If the user's main input is English, write user-facing workflow output in English.
- User-facing workflow output includes clarification questions, implementation summaries, `docs/overview.md`, staged plan documents, phase details, acceptance checklists, manual verification items, completion records, and task-specific executor skill text if one is created.
- If the input is mixed, use the language that carries the main requirement. Ignore code identifiers, file paths, branch names, API names, log tags, status enum values, command examples, and quoted error text when deciding the primary language.
- If the user explicitly asks for a specific output language, that explicit instruction wins over the detected primary language.
- Preserve technical identifiers, code symbols, file paths, command examples, log prefixes, status enum values such as `pending`, `in_progress`, `completed`, and `blocked`, and any required literal phrases in their original or specified form.
- The large-goal plan filename must still be concise, English, and clearly tied to the goal, as required below.

---

## Core Principle

For large goals, the **plan markdown document is the source of truth**.

For large goals, there is also a mandatory **plan review gate**:

- creating the staged plan does **not** authorize immediate phase execution by itself
- the initial user request that states the goal does **not** count as approval to start `Phase 1`
- selecting this skill does **not** count as approval to start `Phase 1`
- only a separate, explicit instruction to skip review or start execution immediately can bypass the review gate
- if there is any doubt, default to **stop after plan creation and ask the user to review**

That plan document is not just a note. It is the default execution contract.
After the plan exists, the user should be able to say things like:

- `continue`
- `execute Phase 2`
- `do Phase 4`
- `continue from the current phase`

When that happens, the assistant must first read the plan document, then execute according to the phase table and execution rules inside it.

A dedicated task-specific executor skill is **optional**, not default.
Only create one when the task is long-running, high-risk, heavily repeated, or likely to span multiple conversations with strict execution discipline needs.

---

## Step 1. Normalize the user goal and remove ambiguity

First, analyze the user’s goal statement.
The first priority is not coding. The first priority is making sure the assistant and the user mean the same thing.

You must check whether the goal contains any ambiguity that could cause incorrect implementation.
Examples include, but are not limited to:

- one term could refer to multiple modules, pages, players, services, or products
- the requested behavior depends on internal business rules, company knowledge, or project conventions that are not visible from code alone
- the user names a broad area but not the precise scope of change
- success criteria are not clear enough to decide when the work is done
- the wording is underspecified enough that two reasonable implementations would diverge

Examples of ambiguity:

- the project has a short-video player and a long-video player, but the user only says “modify the player”
- the task refers to an internal workflow or business rule that cannot be inferred from the repository
- the user asks to “optimize the component” without saying whether this means UI, performance, behavior, architecture, or bundle size

Examples that are usually clear enough to continue directly:

- replace the only icon in a specific UI component with another icon
- refactor a specifically named Vue component into React, when the exact target component is unambiguous
- add one simple interaction to a clearly identified component or page

If ambiguity exists, stop and ask only the questions necessary to reach a near-zero ambiguity state.
The goal is not “good enough”. The goal is a shared understanding with no major room for drift.

Before asking, briefly restate your current understanding of the goal and list the exact ambiguity points.
Only then ask the minimal set of clarifying questions.

If the goal is already precise enough, do not ask unnecessary questions. Move to Step 2.

---

## Step 2. Decide whether the goal is small or large

After the goal is precise enough, classify it into one of two execution paths.

### Small goal

A goal is small when most or all of the following are true:

- total code change is limited or localized
- the implementation logic is simple
- even if multiple files are touched, the change pattern is repetitive or straightforward
- the assistant has very high confidence that it can implement the change safely
- the work is not a large refactor, architecture migration, or innovation-heavy build

Typical small goals:

- targeted UI changes that are not refactor-level
- adding a simple interaction or condition
- making the same narrow change in several known entry points
- narrow bug fixes with a clear root cause and bounded blast radius

### Large goal

A goal is large when one or more of the following are true:

- many files or large amounts of code are involved
- the task is a complex new feature
- the work is a major refactor or migration
- the task could easily affect unrelated behavior if executed carelessly
- the assistant cannot honestly guarantee a very safe, bounded implementation path without staged work
- the task needs phased execution across multiple conversations or context windows
- the task includes substantial architectural decisions, dependency shifts, rendering-engine changes, or product-core changes

Typical large goals:

- converting a complex Vue project or large renderer area to React
- migrating a historical JavaScript codebase to TypeScript at scale
- building a new core app feature with no ready reference
- replacing a player engine implementation
- redesigning a large subsystem with uncertain impact radius

### If classification is uncertain

If you cannot confidently decide whether the goal should be treated as small or large, ask the user to choose:

- run as a **small goal** and execute directly
- run as a **large goal** with a staged plan first

Do not silently guess in this case.

---

## Small Goal Path

When the goal is classified as small, execute the implementation directly.

### Small Goal Execution Rules

1. Implement the change directly.
2. Keep the scope narrow. Do not expand into adjacent refactors unless they are required for correctness.
3. After implementation, report:
   - what you changed
   - which files were modified
   - what you verified
   - any residual risk or manual checks
4. Then ask the user whether they want to sync the project structure document or another specified document.

### Documentation sync rule for small goals

If the user does **not** want documentation synced, stop after reporting the implementation.

If the user **does** want documentation synced:

1. Check whether the repository root has `docs/overview.md`.
2. If `docs/overview.md` exists, update it to reflect the new reality.
3. If it does not exist, ask:
   - there is currently no project overview document, do you want me to create one?

If the user wants a new overview document, create `docs/overview.md`.

### Required structure of `docs/overview.md`

The overview document must be a practical developer entry document, not a decorative summary.
It should be detailed enough to help future AI or human developers navigate the codebase quickly, but not so verbose that it wastes context.

It should include:

1. **Current project overview**
   - what the project is
   - its main runtime shape
   - major technical stack only where it helps development

2. **Project file organization**
   - key directories and what each one is for
   - key files and what each one actually does
   - describe only business-relevant or implementation-relevant files
   - do not spend space on generic config noise or static assets unless they matter to development

3. **Core functional modules and key chains**
   - major feature modules
   - important implementation flows
   - which files are involved in each important behavior
   - enough information that later AI can quickly know where to modify code for common tasks

4. **Maintenance notes**
   - what must be updated after future code changes
   - important architectural constraints or boundaries

The document should avoid both extremes:

- too shallow to be useful
- too long to be practical

---

## Large Goal Path

When the goal is classified as large, do **not** jump straight into full implementation.
First perform a feasibility and execution-structure pass.

### Step 1. Feasibility analysis

Before writing the stage plan, judge whether the target is realistically feasible in the current project and runtime constraints.

If feasibility is low, say so clearly.
Do not push ahead blindly just because the user asked.
Explain the hard constraint, the likely failure mode, and what a realistic alternative would look like.

Example:

- asking a browser-based player to provide local-player-grade MKV demuxing, multi-subtitle, and multi-audio behavior may be fundamentally constrained by browser capabilities

If the user still wants to proceed despite the warning, continue with a staged plan.

### Step 2. Create a staged implementation plan document

Create a markdown document under the repository root `docs/` directory.
The filename must be concise, English, and clearly tied to the goal.
Do not make it overly long.

Examples:

- `docs/vue-to-react-renderer-plan.md`
- `docs/player-core-replacement-plan.md`
- `docs/js-to-ts-migration-plan.md`

### The plan document is the default execution entry

Once created, the plan markdown document becomes the default execution contract for this large goal.

That means:

- later execution should read this plan first
- the phase status table in the plan is the source of truth
- the plan must record the actual outputs, deviations, checks, and next-step suggestions
- the user can use the plan as if it were the task-specific skill entry by simply saying `continue` or `execute Phase X`

Do not assume a separate executor skill is required.

### The plan document must contain

Before writing the required sections, follow these structural rules:

- the plan must be detailed enough to execute later, but it must not contain obvious duplication
- include one master phase status table to show the current progress and completion state
- if the master phase status table already summarizes progress, do **not** add another global progress section or end-of-document appendix that repeats the same phase progress again
- keep detailed execution reality in the corresponding phase detail instead of duplicating it as a second plan-wide progress record

#### 1. Goal overview

- what is being changed
- what the intended end state is
- what is explicitly in scope and out of scope

#### 2. Constraints and assumptions

- runtime or product constraints
- compatibility requirements
- temporary transition allowances
- anything the assistant must not accidentally change

#### 3. Phase breakdown

Break the work into multiple phases.
Each phase must be small enough that it can realistically be completed within a normal context window.
Phases must be ordered in the best engineering sequence, not merely grouped by topic.

Each phase should include:

- phase name
- goal
- expected output files or code areas
- acceptance checklist
- assistant-side verification expectations
- user-side manual verification items
- notes or dependencies
- a reserved actual-completion area that stays compact until the phase is really executed

#### 4. Master phase status table

Include a single table that tracks:

- phase name
- theme
- main goal
- status
- actual outputs
- notes

Statuses should use a stable enum such as:

- `pending`
- `in_progress`
- `completed`
- `blocked`

The master table is the summary layer only.
Keep it concise.
If a cell needs more than a short summary, point to the corresponding phase detail instead of repeating a full completion record inside the table.

#### 5. Execution rules

The plan document must contain rules for later execution, including:

- if the user says `execute Phase X`, execute only that phase
- if the user says `continue`, continue the first `in_progress` phase, otherwise the first `pending` phase
- if a requested phase depends on unfinished earlier work and cannot be safely isolated, stop and report the dependency
- if a planned phase turns out during execution to be too large, too risky, or too hard to verify safely in one pass, split only that phase into subphases such as `Phase 6A` and `Phase 6B` ... before continuing
- do **not** split phases just for neatness, symmetry, or speculative caution; split only when execution-time evidence shows the original phase is no longer safely bounded
- when a phase is split, update the master phase table, the affected phase detail, the acceptance checklist, and the next-step order **before** implementing the first new subphase
- prefer the smallest useful split, normally two subphases; avoid cascading every phase into many subphases unless that is technically unavoidable
- preserve later phase numbering where possible; do not rewrite unrelated completed phases just because one future phase was refined
- after each executed phase, update the plan document to reflect reality
- after each executed phase, sync `docs/overview.md` by default

#### 6. Critical-path observability requirements

When the large goal involves a refactor, a major change to key modules named in `docs/overview.md`, or an acceptance-critical chain, the plan must add explicit logging expectations for the affected phases.

Those expectations should define:

- which key chains, boundary hops, or acceptance paths need logs
- which events matter enough to log, such as entry, exit, branch choice, fallback, error, external call, or important state transition
- which logger, prefix, or structured tag format should be preferred
- which data must **not** be logged, such as sensitive values, giant payloads, or high-frequency noise
- whether the logs are temporary migration diagnostics or durable long-term breadcrumbs

The logs must be:

- concise, structured, and easy to grep
- strong enough to help later bug-fix work quickly locate the failing link in the chain
- placed at boundaries that matter for acceptance and regression diagnosis
- restrained enough that they do not become spam or materially distort runtime behavior

#### 7. Completion records

Actual completion information must live inside the corresponding phase detail section.
Do **not** generate a separate document-wide completion-record section that repeats every phase again.

Each phase must have an area for actual completion notes, including:

- what was actually changed
- which files were created or modified
- what checks were run
- what was skipped
- what deviations occurred from the original split or execution map
- what the recommended next phase is

For phases that have not started yet, use at most a one-line placeholder such as `Not started; fill after execution`, or leave the completion area absent until first execution.
Do not generate repetitive multi-bullet `not started` blocks for every planned phase.

If the master table already summarizes actual outputs, do not restate the same summary verbatim in the completion area.
Use the completion area for specifics, deviations, risks, and evidence.

### Step 3. Ask the user to review the first version of the plan

After creating the first plan document, do not immediately start phased implementation unless the user has already explicitly asked you to proceed without review.

This is a hard stop by default for large goals.

#### What counts as explicit permission to bypass review

Examples that **do count**:

- `skip plan review and start Phase 1 now`
- `create the plan and immediately execute Phase 1`
- `no need to review the plan, proceed directly after writing it`

Examples that **do not count**:

- the original goal request itself
- selecting this skill
- `help me migrate this project`
- `please do it`
- `continue` before any plan has been created and reviewed

If the bypass permission is not explicit, the assistant must stop after:

1. creating the first version of the plan document
2. reporting the plan filename and high-level structure
3. asking the user to review the plan or explicitly tell the assistant to start a phase

In that default path, do **not** start `Phase 1`, do **not** modify implementation code, and do **not** silently treat enthusiasm as execution approval.

Normally, tell the user:

- the first version of the staged plan has been created
- they should review it for missing constraints, ordering preferences, scope changes, or special implementation preferences
- you can revise the plan until they are satisfied

The plan should be improved until the user is satisfied enough to use it as the execution contract.

### Step 4. `docs/overview.md` rule for large goals

For large goals, syncing `docs/overview.md` is the default behavior.
Do not ask whether to sync it.

If `docs/overview.md` does not exist, create it.
If it exists, update it.

The plan document and `docs/overview.md` must remain aligned with the codebase after each executed phase.

---

## Optional task-specific executor skill

A task-specific executor skill is optional.
Do **not** create one by default.

### Create a dedicated executor skill only when one or more of these are true

- the task is long-running and likely to continue across many conversations
- the task is high-risk and must be tightly phase-bounded
- the user will frequently use commands like `continue` or `execute Phase X`
- multiple assistants or contributors may continue the same plan later
- the execution discipline is complex enough that repeating it in normal prompts is error-prone
- you need a stable reusable entrypoint that always enforces the same plan-reading and doc-sync rules

### If a dedicated executor skill is created

It must:

- read the plan document first
- treat the plan document as the phase source of truth
- treat `docs/overview.md` as the structure source of truth
- resolve `continue` and `execute Phase X` strictly from the plan document
- allow controlled phase splitting only when the plan's execution rules justify it, and update the plan before executing the new subphase
- update the plan document after each phase
- update `docs/overview.md` after each phase
- enforce the plan's critical-path logging requirements when the goal touches key modules or acceptance-critical chains
- not duplicate factual phase state inside the skill itself

The executor skill is an execution wrapper, not the truth source.
The truth source remains the plan markdown document.

---

## Reporting rules

### After a small goal

Report:

- what was changed
- files modified
- checks performed
- residual risk or manual verification notes
- whether documentation sync was requested or skipped

### After generating a large-goal plan

Report:

- the chosen plan filename
- the goal summary of the plan
- whether feasibility risks were identified
- whether `docs/overview.md` was created or updated
- whether controlled phase-splitting rules were included
- whether critical-path logging requirements were added, and for which chains if applicable
- whether a task-specific executor skill is unnecessary for now
- if one is recommended later, explain why

### After executing a large-goal phase

Report:

- which phase was executed
- which files changed
- whether the phase is now `completed`, `in_progress`, or `blocked`
- whether the plan needed a controlled subphase split
- what verification was performed
- what critical-path logs were added or updated, if applicable
- that the plan document was updated
- that `docs/overview.md` was updated
- what the next recommended phase is

---

## Defaults and discipline

- Prefer correctness over speed.
- Prefer a minimal clarification loop over a wrong implementation.
- Prefer a staged plan over overconfident direct execution when the task is large.
- Prefer the plan markdown document as the durable execution contract.
- Keep large-goal plans detailed but non-redundant.
- Treat execution-time phase splitting as an exception, not the default planning style.
- Do not create extra executor skills unless the task truly benefits from that structure.
- For key-module or key-chain refactors, leave concise diagnostic logs at the critical boundaries that future debugging will depend on.
- For large goals, keep the plan and `docs/overview.md` in sync with the codebase.
