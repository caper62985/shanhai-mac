# SHANHAI macOS Build Log

See the [cross-platform build log](https://github.com/caper62985/shanhai-build/blob/main/BUILD-LOG.md) for the canonical history and [HANDOFF.md](HANDOFF.md) for macOS requirements.

## Initial snapshot — 2026-12-28
- Run 3 failed: https://github.com/caper62985/shanhai-mac/actions/runs/52228844918
- Cause: Flutter 3.50.3 did not recognize `--no-codesign`.
- Fix commit: `ba3167b942595bc3ba425765828ba90f877d2949`.
- Follow-up run status: refresh from Actions.
- Acceptance: Universal 2 x86_64 + arm64; minimum macOS 13; DMG artifact verified.
- Device test: pending.

Append every later attempt; preserve failures.
