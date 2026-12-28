---
name: agy
description: Delegate work to Google's Antigravity CLI (agy, fast Gemini) headless or through Orca - research, second-opinion review of code or plans, scoped implementation, general tasks, or a quick one-shot question - and collect the result; also listens to recordings where the voice matters (pronunciation, listening or speaking practice, feedback on a rehearsed talk, who said what about whom, or an audio file dropped with no instruction), and routes other media work to the gemini-api CLI (voiceover/TTS, plain transcripts and captions, music, video, analysing a long PDF or YouTube video). Use when the user says "agy", "ask/have agy ...", "請 agy", "second opinion", "產生語音/旁白/逐字稿/字幕", "聽/看這段錄音、錄音檔、會議錄音、發音、口說、試講、演練", or when an independent model or cheap parallel worker would help. Image generation goes through the imagine skill unless the user names agy or Gemini.
---

# agy

Hand a task to agy, collect the result, then judge it yourself.

| Job | Read |
| --- | --- |
| Delegate a task, `$AGY_BIN` is set | this file: runs headless |
| `$AGY_BIN` is unset, or the user wants to watch or talk to agy | this file, then `references/orca.md` for launching and collecting |
| A recording, or video, PDF/YouTube analysis, captions, TTS, music | `references/media.md`, before you plan or answer. agy listens to recordings, whole; the paid `gemini-api` is for bare transcripts, captions and generated media. When `transcribe` fails or stops partway, agy takes the recording: no retries, no cutting |
| Several assignments, a multi-hour task, or stopping agy work that is running | also `references/lead.md` |

`AGY_BIN` is the user's account runner: it alone picks the account and changes it when the Gemini 5h
runs out. Never run bare `agy -p`, `agy-as` or `orca account select`, never choose or switch
accounts, and do not query quota yourself.

## Pick the task type

| Type | Use for | Brief template | Default `--model` / `--effort` |
| --- | --- | --- | --- |
| staffer | anything else | `templates/staffer.md` | `gemini-helium` / `medium` |
| research | survey or deep dive on a topic or codebase | `templates/research.md` | `gemini-4-neon` / `high` |
| review | independent critique of code or a plan; compose per `references/code-review.md` or `references/general-review.md` | `templates/review.md` | `gemini-4-neon` / `high` |
| implement | a scoped change agy makes in a worktree | `templates/implement.md` | `gemini-4-neon` / `high` |
| ask | one quick question, no tools; also the login/quota probe ("reply with OK") | `templates/ask.md` | `gemini-helium` / `low` |

## Pick a model

Keep the type's default unless one of these applies (first match wins):
1. The user names a model or tier: use it.
2. The user asks for the strongest model, or a Neon run at its top setting (headless `xhigh`, Orca
   `high`) has already failed this task: `gemini-4-carbon` / `high` (its maximum), within the Carbon
   limits below.
3. Hard or costly to get wrong, in any type (staffer included): `gemini-4-neon` / `high`, or
   `xhigh` for the hardest, headless only (Orca rejects `xhigh`). Listening to a meeting
   recording belongs here.
4. Routine (a typo, a summary, a one-fact lookup), in any type: `gemini-helium` / `low`. A survey
   is not routine.

**Carbon limits.** Every Gemini model draws on the same 5h and weekly windows, and Carbon empties them
fastest: one 33-minute run used about 70% of an account's 5h window, and four at once emptied a full
window in under 10 minutes, on two accounts in a row, with nothing delivered.
- Run one Carbon at a time, never a parallel batch. When the user wants the strongest model on several
  tasks, give Carbon the hardest one and run the rest on Neon `xhigh` (parallel is fine); say so.
- Being long, important or a code review is not a reason for Carbon; only rules 1 and 2 are.
- A headless Carbon run that hits quota is rerun on Neon `xhigh`, even when the user named Carbon (tell
  them): Carbon again drains the next account too.

Helium guesses when it does not know: where a wrong fact matters, give it the source to read or send
the question as a type that can search, not as an ask. Use `gemini-4-hydrogen` only when the user
names it. When the user says Gemini quota is low, lower `--effort` one step and drop to Helium only
where a miss is cheap; work that is costly to get wrong stays on Neon `high`. Never pass a Claude or
GPT id even though `agy models` lists them: start a Claude subagent instead.

## Write the brief

- agy sees only the brief, not this conversation. Copy the type's template and replace `{{TASK}}` with
  the goal and what an acceptable result looks like, `{{CONTEXT}}` with relevant context and
  decisions, and in `implement.md` also `{{WORKSPACE}}` (the worktree's absolute path),
  `{{MUST_KEEP}}`, `{{CHECKS}}` and `{{OWNER_CHECKS}}`. For research, review and implement also paste
  `templates/evidence.md` under the task. A brief you write without the template still needs those
  sections.
- Copy the user's constraints and explicit authorizations ("open a draft PR", "run the e2e tests")
  verbatim into a section of their own. Leave out instructions meant for you, such as which skill to
  use or what to delegate. agy runs unrestricted, so the template's guardrails (no commit, push,
  side-effectful or paid calls unless authorized) are the only brakes: keep them.
- Name the deliverable's absolute path (`<dir>/review.md`) and say: write the full result there,
  starting with its `Status:` line. An ask has no tools and no file; its reply is the result.
- **Split the checks.** agy runs the build and the unit tests its change touches (`{{CHECKS}}`). Tests that
  drive a simulator, browser or running app, and full suites, are yours to run after collecting
  (`{{OWNER_CHECKS}}`): agy writes them but does not run them, not even a single new one. A ticket whose
  acceptance lists such a test is not asking agy to run it; only the user saying so is. One ticket was
  coded in 13 minutes, then spent almost two hours queueing for UI tests and was stopped with no report.
- **Name what must keep working** (`{{MUST_KEEP}}`) when the task changes existing code, above all when it
  fixes review findings: open the code, and list what its callers and users rely on next to the change,
  including bad input, failure and overlapping requests. One batch of nine fixes caused six of the next
  round's eight findings.
- Save the brief to a file outside the repo (`mktemp -d`) and pass it as `"$(cat <brief>)"`.

## Launch headless

Run from the workspace as a background command and wait for it to exit:

```bash
cd <workspace> && "$AGY_BIN" -p "$(cat <brief>)" --dangerously-skip-permissions \
  --model gemini-4-neon --effort high --output-format json > <dir>/agy.json
```

- Without `--dangerously-skip-permissions` agy denies every write and shell tool and still reports
  `"status":"SUCCESS"` with nothing done.
- Start it through the host's own background mechanism (a Bash call with `run_in_background`, or a
  shell tool that backgrounds a command after its timeout) and keep the host's task id for stopping
  it. A foreground call is cut at the host's limit (about 10 minutes in some) and kills agy with it;
  `nohup`, `setsid` or `&` leaves a run the host can neither show nor stop.
- If a completion notification can wake you, end your turn. If not (a workflow subagent), keep
  checking in short calls within the same turn and do not end it while agy runs. Check the host
  task's status; a host that gives none: whether an `agy` process still has the worktree as its cwd
  (`pgrep -x agy`, then `lsof -a -d cwd -p <pid>`). `agy.json` and the result file show only that agy
  finished: a run that crashed or was cut off can leave both missing or blank for good.
- Parallel editing runs each need their own worktree.
- Split work that needs more than about an hour (`references/lead.md`): the longest runs that finished
  took just under one.
- To follow up in the same conversation, run `"$AGY_BIN" --conversation <conversation_id> -p "<msg>"
  --model <original_model> --effort <original_effort> --dangerously-skip-permissions
  --output-format json`. Repeat the original run's model and effort or agy will use the machine's
  default, which may be Carbon. Use a new result path (`review-2.md`) so the earlier file cannot
  pass for the new one.

## Collect the result

The JSON holds `response`, `status` and `conversation_id`. The runner prints one
`agy-pick: using account …; model …` line on stderr; when that model is a Claude one (every account
was out of Gemini), say so in your report. In the result file read the `Status: DONE |
DONE_WITH_CONCERNS | BLOCKED` line and any `## Conflicts with the task` first: a conflict can
overturn a decision you put in the brief.

- **Quota or verification** (a non-zero exit, `Individual quota reached`, `usage limit reached`, `out of
  Gemini and Claude quota`, `Eligibility check failed`, `Verify your account`): rerun once as a new
  run; the runner skips the account that hit it. If that fails too, hand the task to a Claude subagent
  of matching strength and say so. Do not wait for the quota to reset.
- **Cut off** (no JSON, or a `status` other than `SUCCESS`): confirm the old process is gone (the
  `pgrep` and `lsof` check above), read `git status`, `git diff` and the result file (`Status:
  IN_PROGRESS` lists what was done and not yet verified), and continue in the same worktree with a
  brief that says what is already done.

## Rules

- Relay agy's result in the user's language, completely and faithfully, before your own
  assessment: every finding with its file:line, none dropped or softened; code, commands and error
  text as printed.
- Do not fix review findings, extend agy's edits, or commit its changes unless the user asks you to.
  One exception: when you lead several assignments that implement a change the user asked for
  (`references/lead.md`), you may directly fix a small defect you already understand in agy's edits.
  Committing still needs the user's request, and a review-only request gets findings, not fixes.
- After any run that edited files, inspect `git diff` before building on it.
- Reviewing untrusted code exposes agy (which runs unrestricted) to prompt injection: use an
  isolated checkout.
