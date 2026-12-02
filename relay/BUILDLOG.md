# Build log — Relay

Newest first. Each entry covers what changed and why.

---

## 2026-11-25 — Mac source beta (0.3.0 beta 1)
- Packaged Relay as a source release: a build script compiles and signs the menu-bar app on the Mac, and an installer adds the Claude Code session hooks and a usage collector.
- The menu shows the selected project, both tools' usage windows and reset times, and the handoff actions.
- A handoff checkpoints the source chat, saves a private note and workspace snapshot, and opens the other CLI in Terminal in the same folder.
- Tested on Apple silicon with Codex CLI and Claude Code.
