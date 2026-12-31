Public GitHub repo (github.com/holarchic/transcribe, MIT): nothing personal, no keys or tokens, and no names or paths of other private projects in tracked files.
AGENTS.md, SPEC.md, TASKS.md, NOTES.md and STATUS.md are tracked and public, like ARCHITECTURE.md.
The script stays stdlib-only Python ≥ 3.9 — no pip dependencies.
Operator pushes; never push or create the remote.

# transcribe — Batch video → transcript skill for Claude Code

Agent Skills–standard skill + single-plugin marketplace: a batch of video/audio URLs or local files becomes `.txt` + `.srt` transcripts on the local machine (human subtitles when the site has them, whisper.cpp otherwise); the agent reads and summarises them. Contract: `SPEC.md`.

## Quick Reference

| Action | Command |
|--------|---------|
| Transcribe | `skills/transcribe/scripts/transcribe.py -o <dir> <url-or-file> ...` |
| Test | `python3 -m unittest discover -s tests -v` |
| Lint | `uvx ruff check .` |
| Validate plugin | `claude plugin validate --strict .` |

## Verification

```bash
skills/transcribe/scripts/transcribe.py -o "$TMPDIR/t" /opt/homebrew/share/whisper-cpp/jfk.wav && grep -qi "ask not what your country" "$TMPDIR"/t/jfk*.txt
```

Pre-commit hook (`.git/hooks/pre-commit`, local): `uvx ruff check .` + the full unittest suite.

## Environment

```bash
brew install ffmpeg whisper-cpp yt-dlp   # Homebrew yt-dlp pulls in deno (needed for YouTube)
```

- Python ≥ 3.9, stdlib only. Default model `large-v3-turbo-q5_0` auto-downloads (574 MB) to `${XDG_CACHE_HOME:-~/.cache}/transcribe/models/`.
- No env vars, no secrets.

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md).

## Conventions

- Shell out to CLIs; parse their output — no Python bindings.
- Stringify only at the output boundary: result lines on stdout, progress on stderr.
- Keep shell strings ASCII.

## Boundaries

- Transcription stays local — no cloud STT, no LLM/API calls from the script.
- Never install dependencies from the script; detect and print the install command.
- Never commit transcripts, models, or `.part` downloads.

## References

- `SPEC.md` — contract (objective, non-goals, decisions, acceptance criteria, failure modes)
- `ARCHITECTURE.md` — as-built structure
- `TASKS.md` · `NOTES.md` · `STATUS.md`
