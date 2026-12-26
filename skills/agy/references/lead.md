# Leading a task with agy

Read this when the user asks you to coordinate a larger task with agy, or when you split one task into
several agy assignments. SKILL.md's rules for briefs, models and
collecting results apply to every assignment; this file adds what changes when there are several.

## Working with agy

1. **Frame the assignment.** Orient just enough to state the outcome and completion criteria. Discovery
   itself can be delegated when the right next step is unclear. State which decisions are settled and which
   are left to the worker, and check the facts a settled decision rests on, such as the project's current
   version, before writing it down. Supply existing authorizations without expanding their scope. When the
   task has a deadline, state it in the brief and ask for the best result available by then.
2. **Default to delegating substantive work.** Use agy to advance the task while you own user communication,
   cross-task decisions, acceptance, integration, and delivery. Delegation saves your context and quota, not
   total time or tokens. Handle work directly when it is small or existing context makes handoff and review
   more expensive. Shape the handoff to the work: noisy exploration whose conclusion is cheap to check hands
   off cleanly; a tightly coupled change stays in one assignment that includes its investigation and
   verification, and the worker reports the design choices it made. Make routine orchestration choices
   within the user's existing authorization. Stay within the requested scope and stage: discussing a
   proposal does not authorize implementing it.
3. **Split by useful independent outcomes.** Keep related context together. Implementation normally includes
   its necessary verification; do not split one change into implement, test, and review handoffs. Split work
   that needs more than about an hour into several assignments. Carbon goes to one assignment at a time,
   never to a batch (SKILL.md, "Carbon limits"). Before parallel assignments that share interfaces, naming,
   or approach, settle those decisions and include them in each affected brief. When editing assignments
   cannot each have their own worktree, run them one at a time and parallelize only reads.
4. **Wait by default.** Wait for each result as SKILL.md ("Launch headless") or `references/orca.md`
   ("Collect") describes. Parallel host work should be an already-identified independent task worth handling
   directly. Idle time is not a reason to open another investigation into the same problem; avoid
   duplicating delegated work or delivering conclusions that depend on unavailable worker results.
5. **Require an assessable result.** Specify the artifacts and evidence needed for acceptance, adapted to the
   task: research findings with sources and uncertainties; implementation changes with verification results,
   consequential choices, and remaining issues; review findings with locations, triggering conditions,
   evidence, and impact, plus coverage limits even when no issues are found.6. **Assess, then decide the next step.** Read every result against the completion criteria, and check for
   conflicting assumptions or interfaces across workers. Inspect relevant diffs and verification for edits;
   make targeted checks of consequential claims without repeating the whole investigation. Check interface
   and public API choices, choices that depart from the brief, and figures the worker reports as verified.
   Fix a small defect you already understand
   directly; turn substantive gaps into focused follow-ups, continuing in the same conversation when its
   context helps and supplying new user decisions. Use a fresh conversation for an independent opinion or
   different context. Take over when another handoff is unlikely to help. Integrate the results, disclose
   material omissions, and complete the requested delivery when the task is satisfied. Add review rounds
   only when they resolve meaningful uncertainty.

## Dispatch and follow through

Dispatch one run per assignment, and keep each host task id, conversation id or terminal handle with its
assignment. Ask a subagent that launches agy to put the handle, pid or host task id in its report.

Let useful running work finish when feedback can wait. For an immediate change in Orca, interrupt
(`orca terminal send --terminal <handle> --text $'\x1b'`; the screen then shows `Interrupted`), confirm on
screen that agy stopped, then send the new instruction. Account for partial work in the worktree after an
interruption.

## Stop agy when work is cancelled

When a brief is voided or the task or workflow above you is cancelled, stopping the host does not stop agy:
an agy a stopped subagent launched keeps working from the old brief and adds commits of its own. Close each
terminal (`orca terminal close --terminal <handle>`) or stop the headless run by its host task id. Before
reusing a worktree, check `git log` for commits made after the cancellation, and `git status`.

**An Orca terminal you have no handle for:**
- `orca agent list --json` (`--worktree <selector>` narrows it) gives each agent's `state` and `paneKey`.
  `working`, `blocked` and `waiting` are still alive.
- `orca terminal list --json` gives each terminal's `handle`, `tabId` and `leafId`. The agent's terminal is
  the one whose `tabId:leafId` or `recordedPaneKey` equals the `paneKey`. (A terminal listed as
  `orphaned: true`, seen right after an agy launch, keeps the key only in `recordedPaneKey`.)
- Close a matched terminal whatever its `state`; `state` only tells you whether agy is still writing.
- A `paneKey` that matches neither does not mean nothing is left: run
  `orca terminal list --worktree <selector> --json` for the cancelled work's worktree, find its terminals
  (an `orphaned: true` one counts), read the screen to confirm it is agy, then close it.
- When every terminal in a worktree belongs to the cancelled work,
  `orca terminal close --worktree <selector> --all` closes them in one call. It kills whatever else runs
  there, so never use it on a worktree you share.

**A headless run you have no task id or pid for** appears in neither Orca list. Find the agy process by its
working directory: `pgrep -x agy` lists them, and `lsof -a -d cwd -p <pid>` shows which worktree each runs in
(macOS prints `/private/tmp/...` for `/tmp/...`). The runner execs into agy, so that one process is the whole
run: `kill <pid>` ends it and its JSON reports `interrupted`. End only the one inside the cancelled worktree.
If you cannot find or confirm it, treat the worktree as still being written to.

## Report

You compose the briefs and synthesize the results here, so SKILL.md's rule to relay agy's result completely
applies to single delegations only. Preserve exact quotes, figures, errors, and evidence references when
integrating results.
