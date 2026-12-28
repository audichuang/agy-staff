# Running agy in an Orca terminal

For when `$AGY_BIN` is unset or the user wants to watch or talk to agy. It runs on the account agy is
logged into. Task type, model, brief and rules are SKILL.md's; `xhigh` is rejected here, so
`high` is the ceiling. End the brief's deliverable sentence with: then print the line `AGY-DONE <id>`
on its own. Keep the marker inside that sentence: on a line of its own the screen's echo of the brief
matches your watcher at once.

## Launch

The worktree must be one Orca knows. A new checkout plus agent in one step:

```bash
orca worktree create --repo name:<repo> --name <ticket> --base-branch origin/<main> \
  --agent antigravity --surface terminal --model gemini-4-neon --effort high \
  --prompt "$(cat <brief>)" --json
```

An existing Orca worktree (a plain `git worktree add` dir that Orca never registered returns
`selector_not_found`):

```bash
orca agent launch --agent antigravity --worktree path:<abs path> --surface terminal \
  --model gemini-4-neon --effort high --prompt "$(cat <brief>)" --json
```

Then `orca terminal read --terminal <handle> --screen`: if the brief is still sitting in agy's input box,
submit it with `orca terminal send --terminal <handle> --enter` (`--wait-submit` is refused
without `--text`). Read-only types (research, review, ask) need no new worktree: launch them in
any checkout Orca already knows, such as the repo's main checkout. Parallel editing assignments each
need their own worktree. If the launch reply is lost, rerun with `--retry-launch <operationId>` from
the error, never as a fresh launch.

On Linux outside an Orca terminal (no `ORCA_*` variables), `orca` can be GNOME's screen reader: use
`orca-ide` for every command. To launch on another machine, write the brief to a file on that host,
wrap each call in `ssh <host> 'bash -lc "orca-ide …"'`, and run `terminal wait` / `read` through the
same ssh, since the handle belongs to that host. Pass `--prompt \"Read <path> and do the task it
describes.\"`; an ask has no tools and cannot read a file, so give it `--prompt \"\$(cat <path>)\"`.

## Collect

The terminal is `result.outcome.handle` in `agent launch` JSON and `result.launch.outcome.handle` in
`worktree create` JSON. Wait in the background:

```bash
orca terminal wait --terminal <handle> --for tui-idle --json
```

`tui-idle` also fires while agy signs in or pauses to think. The run is finished when both hold,
otherwise wait again:
- the result file exists, starts with a final `Status:` line (not `IN_PROGRESS`) and was written after this launch or send. Give
  each round its own path (`review-2.md`), or `touch <dir>/.stamp` just before sending and require
  `[ <result> -nt <dir>/.stamp ]`: an earlier round's file passes every other test;
- `orca terminal read --terminal <handle> --screen` shows idle agy: no `Generating...`, and the last line
  says `? for shortcuts`, not `esc to cancel`.

An ask has no file: its test is `AGY-DONE <id>` as a whole trimmed line below the echoed brief. For the
other types the marker is only a hint; a result file with its `Status:` line and no marker is finished.

- A closed terminal still answers `orca terminal read` with exit 0 and a `status: exited` header; an
  unknown handle fails with `terminal_handle_stale`. Judge by those, not by words like `closed` on
  screen, which the echoed brief can contain.
- Quota exhaustion shows as `⚠ Individual quota reached ... Resets in <time>` with agy sitting idle: a
  watcher must match that line (`quota reached` or `usage limit reached`), not `429` or `sign in`
  anywhere on the screen. That, or a login prompt, means this run failed: hand the task to a Claude
  subagent of matching strength and say so. Do not switch accounts or wait for the reset. When the
  user says they switched the account, send the quota probe (ask, "reply with OK") before real work.
- `orca agent read` cannot read antigravity; the full text is the result file.
- Follow-up: `orca terminal send --terminal <handle> --text "<msg>" --enter`, with a new result path or
  a fresh stamp. Once the terminal is closed, open a new one with a brief that says what is done.
- Close it when you have the result: `orca terminal close --terminal <handle>`.
