# agy-staff

`skills/agy/` is the install payload: agentbutler copies the whole directory to `~/.agentbutler/agy` on every
machine and overwrites it on update, so edit only here and keep anything that isn't payload
(notes, eval workspaces, a second `SKILL.md`) out of it. The one exception is
`evals/must_keep.json`: skillgenie's lint demands it when the description changes; synthetic cases only.

- This repo is public: no user transcripts or verbatim requests, private paths, Doppler
  project/config names or internal host names. Eval sets built from real sessions stay outside the
  repo (both have slipped in before).
- `gemini-api-run` in `references/media.md` comes from the private agent-config repo (`machine/bin/`,
  deployed by its `sync.sh`); rename or change its arguments in both repos together.
- After changing an Orca launch or collect command (`references/orca.md`), run one Helium/low task on a
  Mac following it literally, in a worktree of this repo (a delegated tester once opened it in another
  project's main checkout). Dry-run evals have passed while four of those commands and checks were wrong.
- The skill is text; no code ships. Headless runs go through the user's private runner named by
  `AGY_BIN` (agy-accounts), which alone picks accounts; the skill never selects or switches one, and
  never runs bare `agy -p`.
- After changing model defaults or the "Pick a model" guidance, have a fresh agent read only
  `skills/agy/SKILL.md` and pick task type and model for about ten everyday requests (survey, PR review,
  typo, multi-hour migration, "strongest model", several tasks on the strongest model, low quota).
  Nothing automated catches a wrong pick: this check once found a multi-hour task sent to one Carbon run
  and low quota dropping a security review to the cheapest model.
- When a rule moves from SKILL.md into `references/`, keep its core sentence in SKILL.md's routing table and
  rerun every must-keep case: agents skip the reference. `transcribe-failure-falls-back-to-agy` fell to
  2/3 when the recording rules moved out, and passed 6/6 once the core rule was back.
- Upstream `keli-wen/agy-staff` diverged at 0.7.3: we ship one self-contained skill, not its
  plugin and persona skills. Never merge it (`../agy-accounts/decisions.md`, 2026-11-13). Port only model
  and agy-compatibility changes, plus worker-template and lead guidance that upstream's benchmark backs.
  Its 0.8.0 templates and lead points 1, 2 and 6 are already in; we narrowed its "no further delegation"
  so agy's own subagents stay allowed, so keep that when porting.
- `docs/releases/` holds upstream's plugin release notes, kept as history; their install and persona steps
  don't apply here.
