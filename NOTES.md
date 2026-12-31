# Notes

## 2026-12-31 — Project files tracked in Git

AGENTS.md, SPEC.md, TASKS.md and NOTES.md are now in the repository, so it carries its own state. There is no STATUS.md: the status sits at the top of TASKS.md. This replaces the 2026-10-20 decision to keep SPEC.md local.

## 2026-10-20 — CI green again: 3.9 leg pinned to ubuntu-24.04

365c551 moves the CI matrix's Python 3.9 leg from `ubuntu-latest` (now 26.04, no 3.9 build) to `ubuntu-24.04`, which has 3.9.25 in the actions/python-versions manifest. All 4 jobs passed (3.9 on ubuntu-24.04, 3.13 on ubuntu-latest and macos-latest, and lint). When 24.04 runners retire, drop 3.9 or move it to a container image.

## 2026-10-20 — ARCHITECTURE.md tracked, SPEC.md local

a03b530 adds ARCHITECTURE.md (moved out of AGENTS.md `## Architecture`, which is now a breadcrumb), keeps SPEC.md local, and points README and CONTRIBUTING at ARCHITECTURE.md.

CI failed on that commit, but not because of the change: `ubuntu-latest` resolved to Ubuntu 26.04, and setup-python has no 3.9 build for it. Fixed in the entry above.

## 2026-10-13 — README rewrite; CONTRIBUTING; CI SHA-pinned

First screen (badges, factual status, sample run with the --lang en it needs), Why / when not to use it, option and exit-code tables; CONTRIBUTING.md; CI actions pinned to SHAs.

## 2026-10-01 — Phase building → active

v0.1 shipped and in daily use as a maintained tool (cookies passthrough remains on the roadmap).

## 2026-10-01 — First real use: zsh quoting fix; YouTube bot check

dadc28f: the first `/transcribe` failed before the script ran, because zsh read the `?` in the unquoted YouTube URL as a glob ("no matches found"). SKILL.md + README now show and require quoted inputs.

Learned:
- YouTube "Sign in to confirm you're not a bot" blocks the whole IP after a burst of downloads. `--ignore-config` means config-file cookies don't apply — a `--cookies-from-browser` passthrough stays on the roadmap (not built).
- Whisper output varies by speaker: some transcripts unpunctuated lowercase, others fully punctuated.

## 2026-09-28 — First CI run: ruff-action pinned

All three test jobs green; lint failed to start because `astral-sh/ruff-action@v4` has no floating major tag (only `v4.1.0`) — pinned to `v4.1.0`.

## 2026-09-28 — v0.1 built; Codex plan GREEN (r3), phase GREEN both passes (r4)

Build Loop, phase `b3aedc8..53c8665`: skeleton → hardened pipeline → plugin packaging → three phase-review fix rounds. Phase review: correctness GREEN + architecture GREEN. 39 tests (3.14 + 3.9), ruff clean, `claude plugin validate --strict` clean, every review fix mutation-checked (revert → its test fails). Real smokes: jfk.wav; YouTube "Me at the zoo" via human subs; a 23-min video via whisper, 3-input batch 152 s in Low Power Mode; re-run all SKIP; `youtu.be/X` and `watch?v=X` share a stem. The plugin installs and runs in plugin and manual modes.

## 2026-09-28 — v0.1 parsing and identity decisions

- Stems hash the canonical URL / absolute path, not the site id — generic-extractor ids are basenames (collide across hosts) and can contain `/`.
- `parse_srt` is positional: real ffmpeg output puts blank lines inside cues and keeps `-->`, bare numbers, and `<`/`>` in dialogue. Only known formatting tags are stripped.
- Declined in review (settled, not re-raised): Result variant types, structured log levels, export surface for an executable script.

## 2026-09-28 — Learned while building v0.1

- whisper-cli 1.8.4 exits 0 on unreadable audio and writes nothing — check for the output file.
- Skill `allowed-tools` pre-approval applies to a user-typed `/transcribe`, not when the model invokes the skill (observed in `claude -p`, Claude Code 2.1.283). The command must also match the rule's prefix exactly — a quoted path does not.
- Plugin-install checks can run fully isolated with `CLAUDE_CONFIG_DIR=<tmp>`; execution checks via `claude --plugin-dir . -p` load the plugin for one session only.

## 2026-09-28 — Design decisions before the build

- Build a portable skill rather than adopt an existing batch transcriber: the one considered wraps the same yt-dlp + ffmpeg + Whisper stack, its engine (faster-whisper / CTranslate2) is CPU-only on Apple Silicon, and its summaries need a separate OpenAI-compatible key.
- Default model `large-v3-turbo-q5_0` — measured same speed as full turbo (117 s vs 119 s on a 23-min clip, M5 Low Power Mode) at a third of the download.
- Human subtitles only, no auto-captions — the one video sampled had no human subtitles, so the whisper path is the main path.

## 2026-09-28 — Learned before the build: yt-dlp age, whisper language

- yt-dlp 2026.03.17 returned HTTP 403 on YouTube downloads; `pipx upgrade yt-dlp` → 2026.08.19 fixed it. Platform-dependency risk is live, not theoretical.
- `whisper-cli` defaults to `-l en`; non-English audio needs `-l auto`.
