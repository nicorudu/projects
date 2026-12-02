# Handoff — Relay

Updated 2026-12-02. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** A macOS menu-bar app that warns when Codex or Claude Code passes 90% of a usage window and hands the work off to the other agent with a checkpoint.
- **Status.** Mac source beta (0.3.0 beta 1), tested with Codex CLI and Claude Code on Apple silicon.
- **Two repositories.**
  - Private `nicorudu/relay`: the working home, with the code, the install guide and the beta release.
  - Public `nicorudu/projects`, folder `relay/`: this write-up. No source.

## 2. Rules

1. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, the README and the top-level README the same.
2. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
3. **No source, checkpoint notes, snapshots or keys in this folder.**
