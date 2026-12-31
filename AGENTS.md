# transcribe — batch video and audio to local transcripts, as a Claude Code skill
**Phase:** running

## Rules

- Public repo (github.com/holarchic/transcribe, MIT), these files included: nothing personal, no keys or tokens, and no names or paths of other private projects in tracked files.
- Never push to main.
- The script stays stdlib-only Python ≥ 3.9: no pip dependencies and no Python bindings. Shell out to CLIs and parse their output.
- Transcription stays local: no cloud STT, no LLM/API calls from the script. No env vars, no secrets.
- Never install dependencies from the script; detect and print the install command.
- Never commit transcripts, models, or `.part` downloads.
- Stringify only at the output boundary: result lines on stdout, progress on stderr. Keep shell strings ASCII.

## Run and test

```bash
brew install ffmpeg whisper-cpp yt-dlp   # Homebrew yt-dlp pulls in deno (needed for YouTube)

skills/transcribe/scripts/transcribe.py -o <dir> <url-or-file> ...   # transcribe
python3 -m unittest discover -s tests -v                             # test
uvx ruff check .                                                     # lint
claude plugin validate --strict .                                    # validate plugin

# verify end to end
skills/transcribe/scripts/transcribe.py -o "$TMPDIR/t" /opt/homebrew/share/whisper-cpp/jfk.wav && grep -qi "ask not what your country" "$TMPDIR"/t/jfk*.txt
```

- The default model `large-v3-turbo-q5_0` auto-downloads (574 MB) to `${XDG_CACHE_HOME:-~/.cache}/transcribe/models/`.
- Pre-commit hook (`.git/hooks/pre-commit`, local): ruff + the full unittest suite.

## Where things are

- `SPEC.md` — contract: objective, non-goals, decisions, acceptance criteria, failure modes
- `ARCHITECTURE.md` — as-built structure
- `TASKS.md` — status and open work
- `NOTES.md` — dated decisions
- `skills/transcribe/` — the skill and its script
- `.claude-plugin/` — the repo is its own single-plugin marketplace
