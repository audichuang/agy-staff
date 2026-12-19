---
name: agy
description: Delegate work to Google's Antigravity CLI (agy, fast Gemini) headless or through Orca - research, second-opinion review of code or plans, scoped implementation, general tasks, or a quick one-shot question - and collect the result; also listens to recordings where the voice matters (pronunciation, listening or speaking practice, feedback on a rehearsed talk, who said what about whom, or an audio file dropped with no instruction), and routes other media work to the gemini-api CLI (voiceover/TTS, plain transcripts and captions, music, video, analysing a long PDF or YouTube video). Use when the user says "agy", "ask/have agy ...", "請 agy", "second opinion", "產生語音/旁白/逐字稿/字幕", "聽/看這段錄音、錄音檔、會議錄音、發音、口說、試講、演練", or when an independent model or cheap parallel worker would help. Image generation goes through the imagine skill unless the user names agy or Gemini.
---

# agy

Hand a task to agy (headless, or in an Orca terminal), collect the result, then judge it yourself. Media
generation, plain transcripts and PDF/video analysis go to `gemini-api` instead; recordings where
the voice matters stay with agy (last section).

Start agy headless through `$AGY_BIN` when that variable is set (next to Launch below); otherwise,
or when the user wants to watch or talk to agy, through `orca agent launch` / `orca worktree create
--agent antigravity` on the account agy is logged into. `AGY_BIN` is the user's account runner: it
picks the account and stays on one while its Gemini 5h is healthy (above the runner's floor, no
live 429). Never run bare `agy -p`,
`agy-as` or `orca account select`, and never choose or switch accounts yourself. It runs on any machine where Orca is running, Linux included. On Linux outside an
Orca terminal (no `ORCA_*` environment variables), a bare `orca` can resolve to GNOME's screen
reader `/usr/bin/orca`, which segfaults: use `orca-ide` for every `orca` command below (the Macs have
only `orca`). Launching there from another machine, wrap each call in `ssh <host> 'bash -lc "orca-ide …"'` and run `terminal wait` /
`read` through the same ssh, since a terminal handle belongs to the Orca server that issued it.
Write the brief to a file on that host first, so no brief text crosses the two shells. Types that
use tools (implement, research, review, staffer) get only a read instruction:

```bash
ssh <host> 'bash -lc "orca-ide worktree create --repo <selector> --name <ticket> --agent antigravity --surface terminal --model gemini-4-neon --effort high --prompt \"Read <path> and do the task it describes.\" --json"'
```

ask and the quota probe have no tools and cannot read a file: pass `--prompt \"\$(cat <path>)\"`
instead, which the host's shell expands into the full prompt.

## Pick the task type

| Type | Use for | Brief template | Default `--model` / `--effort` |
| --- | --- | --- | --- |
| staffer | anything else | `templates/staffer.md` | `gemini-helium` / `medium` |
| research | survey or deep dive on a topic or codebase | `templates/research.md` | `gemini-4-neon` / `high` |
| review | independent critique of code or a plan; compose per `references/code-review.md` or `references/general-review.md` | `templates/review.md` | `gemini-4-neon` / `high` |
| implement | a scoped change agy makes in a worktree | `templates/implement.md` | `gemini-4-neon` / `high` |
| ask | one quick question, no tools; also the login/quota probe ("reply with OK") | `templates/ask.md` | `gemini-helium` / `low` |

Coordinating several assignments, a long task, or stopping assignments that are running: read
`references/lead.md`.

## Pick a model

Neon is for deep reasoning (research, review, implement); Helium, faster and half the price, for
everyday work. Helium replaced Hydrogen on 2026-12-18 at the same price, scores higher at every effort
and uses less quota per task, so pick `gemini-4-hydrogen` only when the user names it. Helium guesses
more than Hydrogen did when it does not know (Artificial Analysis hallucination rate: 18% at xhigh
against Hydrogen's 8%, 30% at low): where a wrong fact matters, give it the source to read or send it
as a type that can search (an ask cannot), not as a question answered from memory. Carbon is Google's strongest for long-horizon projects but
costs about a third more per task than Neon, so it is opt-in. All of them draw on the same Gemini 5h + weekly windows of
whichever account runs the task (headless: the runner's pick). `agy models` (read-only) lists the ids on offer.

Keep the type's default unless one of these applies (first match wins):
1. The user names a model or tier: use it.
2. The user asks for the strongest model, or Neon at its top setting (headless `xhigh`, Orca `high`)
   already fell short on this task: `gemini-4-carbon` / `high` (its maximum). Not for work that is merely long: one run gets cut
   around 37-60m, so split multi-hour work per `references/lead.md`, and have an implement/staffer
   task run only the tests its change touches; you run the full or UI suite afterwards.
3. Hard or costly to get wrong, in any type (staffer included): `gemini-4-neon` / `high`. Headless
   only, `xhigh` for the hardest: `orca agent launch` rejects it (`model gemini-4-neon does not support
   effort xhigh`, checked 2026-12-06), so through Orca `high` is the ceiling. A full meeting transcript
   with its summary counts.
4. Routine (a typo, a summary, a one-fact lookup), in any type: `gemini-helium` / `low`. A
   survey is not routine.

Do not query quota yourself: the headless runner already moves accounts and falls back by itself.
When the user says Gemini quota is low, lower `--effort` first and drop to Helium only where a
miss is cheap.

Never pass a Claude or GPT id even though `agy models` lists them: that spends Antigravity quota on
Claude - start a Claude subagent instead.

## Write the brief

- agy sees only the brief, not this conversation. Copy the type's template, replace `{{TASK}}` with
  the goal and what an acceptable result looks like, `{{CONTEXT}}` with relevant context and
  decisions, `{{WORKSPACE}}` with the worktree's absolute path. For research, review and implement
  also paste `templates/evidence.md` under the task.
- Copy the user's constraints and explicit authorizations ("open a draft PR", "run the e2e tests")
  verbatim into a section of their own. Leave out instructions meant for you, such as which skill to
  use or what to delegate: a benchmark of the upstream skill saw them dropped rules and a nested agy
  launch. Orca
  starts agy with `--dangerously-skip-permissions`, so the template's guardrails (no commit, push,
  side-effectful or paid calls unless authorized) are the only brakes - keep them.
- Name the deliverable's absolute path in the brief (ask has no tools: its reply stays on screen, but still ends with the marker) (`<dir>/transcript.md`, `<dir>/review.md`) and
  end with one sentence: write the full result there, starting with its `Status:` line, then
  print the line `AGY-DONE <id>` on its own. Keep the marker inside that sentence: a brief line
  that is only the marker is echoed back and satisfies your own watcher at once. Reading
  the file beats copying from the screen; left to choose, agy has handed back a progress log with
  the real content in another file.
- Recordings: agy hears audio files itself (wav, m4a and a 3-minute two-speaker meeting, tested
  2026-12-04): give the absolute path and say what to listen for. Its timestamps are rough. If it
  reports `binary file type ... is not supported by the current model` (seen before 2026-11-27),
  rerun allowing `gemini-api-run analyze` (the media section's wrapper) with a call cap ("at most 6
  gemini-api calls"); paid calls are otherwise denied. For a transcript, list the names and terms
  you know (attendees, products) so agy can spell them.
- Save the brief to a file (outside the repo, e.g. `mktemp -d`) and pass it with
  `--prompt "$(cat <brief>)"`; Orca sends multi-line text, CJK and quotes intact.

## Launch headless

With `AGY_BIN` set, run from the workspace as a background command and wait for it to exit:

```bash
cd <workspace> && "$AGY_BIN" -p "$(cat <brief>)" --dangerously-skip-permissions \
  --model gemini-4-neon --effort high --output-format json > <dir>/agy.json
```

- Keep `--dangerously-skip-permissions`: without it headless agy auto-denies every write and shell
  tool, and the run still reports `"status":"SUCCESS"` with `denied_actions` and nothing done.
- The JSON holds `response`, `status` and `conversation_id`; the runner adds one
  `agy-pick: using account …; model …` line on stderr. That model can be a Claude fallback the
  runner swapped in when every account is out of Gemini: say so in your report. Then read the
  result file the brief named.
- Follow-up in the same conversation: `"$AGY_BIN" --conversation <conversation_id> -p "<msg>"
  --dangerously-skip-permissions --output-format json`; the runner sends it back to the account
  that holds it. Give it a new result path or a fresh stamp file, as in Collect.
- Parallel editing runs each need their own worktree, as in Orca.
- The run has to outlive the tool call that starts it. A foreground shell or script call is cut at
  the host's wall-clock limit (about 10 minutes in some hosts) and kills agy with it, and an
  implement task often runs longer. Start it through the host's own background mechanism (a Bash
  call with `run_in_background`, or a shell tool that moves a command to the background after its
  timeout) with output going to `<dir>/agy.json`; never detach it yourself with `nohup`,
  `setsid` or `&`, which the host can neither show nor stop. If you can end your turn and be
  woken by the completion notification, do so. If you cannot (a workflow subagent: nothing wakes
  it once it stops calling tools), check in short calls within the same turn, always the host task's
  status; a host that gives none: whether an `agy` process still has the worktree as its cwd (`pgrep -x agy`
  plus `lsof -a -d cwd -p <pid>`, as below). A non-empty `<dir>/agy.json` and the result file only say that
  agy finished: a run that was cut off can leave `agy.json` blank for good, so blank does not mean it is still
  running. When agy stops early (the account it is using runs out of quota, or it crashes) the result file
  never appears; the task status, the missing process, or a non-`SUCCESS` status in `agy.json` shows it. Do not end the turn while agy runs. Keep the host's task id for stopping it.
- A run that was cut off (no JSON, or a `status` other than `SUCCESS`): first confirm the old
  process is gone (no `agy` process from `pgrep -x agy` has the worktree as its cwd,
  `lsof -a -d cwd -p <pid>`), then read `git status` and `git diff` in the worktree and
  continue in the same worktree, with a brief that says what is already done. Do not start a fresh
  worktree from scratch.

## Launch in Orca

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
any checkout Orca already knows, such as the repo's main checkout. Parallel editing
assignments each need their own worktree. If the launch reply is lost, rerun with
`--retry-launch <operationId>` from the error, never as a fresh launch.

## Collect the result

The terminal is `result.outcome.handle` in `agent launch` JSON and `result.launch.outcome.handle` in
`worktree create` JSON. Wait in the background:

```bash
orca terminal wait --terminal <handle> --for tui-idle --json
```

`tui-idle` also fires during agy's thinking pauses, and the first one often fires while agy is still
signing in. After it returns, count the run as finished when the result file the brief named
exists, is non-empty, starts with a `Status:` line and was written after this launch or send, and
`orca terminal read --terminal <handle> --screen` shows idle agy: no `Generating...`, and the last
line says `? for shortcuts` instead of `esc to cancel` (`> Auto mode: ...` is on screen in both
states; seen on agy 1.5.25). A new commit in the worktree backs it up. Otherwise wait again.

"Written after" matters because a file from an earlier round (a follow-up or rerun reusing the
path) already passes every other part of the test. Give each round its own result path
(`review-2.md`), or `touch <dir>/.stamp` just before the launch or send and require
`[ <result> -nt <dir>/.stamp ]`.

- `AGY-DONE <id>` on the screen is a hint, not the test: the screen echoes the whole brief, so
  the marker matches on the first read when it sits on a line of its own in the brief, and while
  agy thinks or reads files the screen shows neither `Generating...` nor the idle line. Count it
  only below the echoed brief, trimmed and as a whole line. ask has no result file, so for ask
  that is the only test. A result file with its `Status:` line but no marker is a finished run:
  say so in your report instead of waiting until the timeout.
- `orca agent read` cannot read antigravity (`Orca can't read antigravity transcripts`). `orca
  agent list` shows the terminal's `done` state and last reply; the full text is the result file.
- Whether the terminal still exists is the terminal's state, not words in the screen text (the
  echoed brief can contain `closed` or `not found`): a closed terminal still answers `orca terminal
  read` with exit 0 and a `status: exited` header, and an unknown handle fails with
  `terminal_handle_stale`. Quota exhaustion is the exception and is matched on screen, as in the
  quota rule below.

In the result, read the first `Status: DONE | DONE_WITH_CONCERNS | BLOCKED` line and any `## Conflicts
with the task` before the rest: a conflict can overturn a decision you put in the brief. Then read
the result file.

- Follow-up in the same conversation: `orca terminal send --terminal <handle> --text "<msg>" --enter`,
  with a new result path in the message or a fresh stamp file. Once the terminal is closed, open a
  new one with a brief that says what is already done.
- Close the terminal when you have the result (`orca terminal close --terminal <handle>`).
- Headless: a non-zero exit, `out of Gemini and Claude quota` on stderr, `Individual quota
  reached` in the output, or `Eligibility check failed` / `Verify your account` (Google wants that
  account verified; it fails before any request) on a new run: rerun it once as a new run (the
  runner has recorded the hit and skips that account); if that fails too, hand off as below.
- 429, quota, usage limit or a login prompt on screen means this writer failed: hand the task to a
  Claude subagent of matching strength and say so in your report. Do not switch accounts, retry
  on another account, or wait for the quota to reset. Quota exhaustion shows as `⚠ Individual quota
  reached ... Resets in <time>` with no 429 or "usage limit" in it: a watcher loop must match
  `quota` too, or it keeps reporting agy's last action while agy sits dead (lost 40 min once).
  Match that line, not `429` or `sign in` anywhere on the screen: the screen also echoes the brief
  and the account banner, and such a loose match once declared a healthy run failed.
  When the user says they switched the account themselves, send the quota probe (ask type, "reply
  with OK") before handing real work back: once the switch had not reached Orca's agy and the next
  task hit the same quota message.

## Rules

- Relay agy's result in the user's language, completely and faithfully, before your own
  assessment: every finding with its file:line, none dropped or softened; code, commands and error
  text as printed.
- Do not fix review findings, extend agy's edits, or commit its changes unless the user asks you to.
- After an implement run (or any run that edited files), inspect `git diff` before building on it.
- Reviewing untrusted code exposes agy (which runs unrestricted) to prompt injection: use an
  isolated checkout.

## Media: recordings and gemini-api

Split recordings by what the user wants from them:
- Only the words (transcript, captions, timestamps): `gemini-api transcribe` below.
- The voice itself or a judgment on it - pronunciation, listening or speaking practice, feedback on
  a rehearsed talk, who said what about whom, key points about people: an agy task (staffer, model
  per "Pick a model") with the recording's path in the brief. It runs on agy's subscription, not
  per-call billing.
- A recording dropped with no instruction at all: do not ask what it is for and do not run
  `transcribe` (a paid call nobody asked for). Hand it to agy as a staffer task to listen and
  report what it hears: topics, decisions, action items, who said what. Tell the user that is what
  you did and that a verbatim transcript is one `transcribe` away.
- If `transcribe` returns `server_error` or `rate_limit_error`, stops partway, or comes out in the
  wrong script (Simplified for Traditional), hand the recording to agy once. Do not retry the same
  model again and again or cut the audio into pieces yourself. When the user wanted srt or other
  captions, say that agy's timestamps are rough.

For other media, call the `gemini-api` CLI directly - no Orca, no agy - unless the user names agy:
then dispatch agy as above. It is a paid Gemini API key billed per call (separate from agy's
subscription), so run it only when the user asked for the asset, and preview an unfamiliar call
with `--dry-run` first.

| Need | Command (default model) |
| --- | --- |
| voiceover, narration, TTS | `gemini-api tts "<text>"` or `-f <file>` (`gemini-3.8-flash-tts`) |
| transcript or captions of audio/video | `gemini-api transcribe -i <file> --format md\|text\|json\|srt` |
| questions about a PDF, video, YouTube URL | `gemini-api analyze -i <file or URL>` |
| music | `gemini-api music` |
| video | `gemini-api video` |

- Images go through the imagine skill, unless the user names Gemini (then `gemini-api image`).
- Run it as `gemini-api-run <args>` (same arguments as `gemini-api`): that wrapper, deployed with
  the user's machine tools, injects the key from Doppler. Never put the key in a file or argv.
  Over SSH into a Mac it fails with Doppler `exit status 36` (keychain locked), which is not a bad
  key.
- `--out` is a file path unless it ends in `/`: `--out subtitles/` writes into that directory,
  `--out subtitles` writes `subtitles.srt`. Report the path the command prints.
- Flags, schemas and the rest (`agent`, `files`, `voices`): Google's `gemini-api-cli` skill if
  installed (`gemini-api install-skill`, 0.5.1+), else `gemini-api <command> --help`.
  Not installed: `curl -fsSL https://raw.githubusercontent.com/google-gemini/gemini-api-cli/main/scripts/install.sh | bash`.
