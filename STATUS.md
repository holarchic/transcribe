**Updated:** 2026-12-31

v0.1 published: https://github.com/holarchic/transcribe (public) and in daily use. The project files (AGENTS, SPEC, TASKS, NOTES, STATUS) and ARCHITECTURE.md are tracked in this repository.

The CI matrix's 3.9 leg runs on `ubuntu-24.04`, because setup-python has no 3.9 build for Ubuntu 26.04 (`ubuntu-latest`).

| Gate | State |
|------|-------|
| Tests | 39 tests, passing in CI (3.9 on ubuntu-24.04, 3.13 on ubuntu-latest and macos-latest); the real whisper.cpp test is skipped where it isn't installed |
| Lint | ruff clean (project config) |
| Plugin | `claude plugin validate --strict` passes; installs and runs in plugin and manual modes |
| Codex plan review | GREEN (round 3) |
| Codex phase review | correctness GREEN + architecture GREEN (round 4) |
| Pre-commit | local hook runs ruff + the full suite |
