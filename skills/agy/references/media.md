# Recordings and other media

## Who listens to a recording

agy listens by default; `gemini-api transcribe` is a paid call, only for a user who wants nothing but
the words.

| The user wants | Do |
| --- | --- |
| Something understood from it: a meeting, call or discussion to act on, someone's feedback, who said what, what happened today | agy, `staffer` on `gemini-4-neon` / `high` |
| The voice judged: pronunciation, speaking practice, a rehearsed talk | agy, same |
| A file dropped with no instruction | agy, same: topics, decisions, action items, who said what. Do not ask what it is for; say that a verbatim transcript is one `transcribe` away |
| Only the words: a transcript, captions, srt | `gemini-api-run transcribe` |

A recording that comes with a coding or research task is its requirements: have agy listen first, then
work from its report. A request that needs both understanding and a transcript is one agy run.

If `transcribe` returns `server_error` or `rate_limit_error`, stops partway, or writes the wrong script
(Simplified for Traditional), hand the recording to agy once. Do not retry the same model again and
again or cut the audio into pieces. For srt or captions, say that agy's timestamps are rough.

## The brief for a recording

agy opens audio files itself (wav, m4a). Send the recording whole, in one run: a 67-minute one worked, so
length is no reason to cut it. Besides what SKILL.md asks for, give it:
- the file's absolute path, its rough length, and what the occasion was;
- names and terms that may come up, spelled correctly, marked as spelling help and not as evidence that
  they were said. Read the mail, slides or script that came with the recording first and take them
  from there;
- for a rehearsal, the script's path: ask for lines dropped, added or changed against it, time per
  section, fillers and restarts, and the 3-5 fixes that matter most;
- for a meeting or call: decisions, action items (who, by when), and who said what with the quote and
  rough time;
- "label speakers A, B, C unless the audio itself names them, and mark unclear words instead of guessing".

In your reply keep an unidentified speaker unidentified: offer your guess as a guess and ask. Check
what agy heard against the accompanying documents before acting on it.

If agy reports `binary file type ... is not supported by the current model`, rerun with a brief that
allows `gemini-api-run analyze` ("at most 6 gemini-api calls").

## gemini-api

For other media call the CLI directly, without agy, unless the user names agy. It bills a paid API key
per call, so run it only when the user asked for the asset, and preview an unfamiliar call with
`--dry-run`.

| Need | Command (default model) |
| --- | --- |
| voiceover, narration, TTS | `gemini-api-run tts "<text>"` or `-f <file>` (`gemini-3.8-flash-tts`) |
| transcript or captions of audio/video | `gemini-api-run transcribe -i <file> --format md\|text\|json\|srt` |
| questions about a PDF, video, YouTube URL | `gemini-api-run analyze -i <file or URL>` |
| music, video | `gemini-api-run music`, `gemini-api-run video` |

- `gemini-api-run` is a wrapper on the user's machines that injects the key into `gemini-api` (same
  arguments). Never put the key in a file or argv. Over SSH into a Mac it fails with Doppler
  `exit status 36`: the keychain is locked, the key is fine.
- Images go through the imagine skill, unless the user names Gemini (then `gemini-api-run image`).
- `--out` is a file path unless it ends in `/`: `--out subtitles` writes `subtitles.srt`. Report the
  path the command prints.
- Other flags: Google's `gemini-api-cli` skill if installed, else `gemini-api <command> --help`. Not
  installed: `curl -fsSL https://raw.githubusercontent.com/google-gemini/gemini-api-cli/main/scripts/install.sh | bash`.
