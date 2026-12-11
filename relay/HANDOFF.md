# Handoff — Relay

Updated 2026-12-11. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** A macOS menu-bar app that warns when Codex or Claude Code passes 90% of a usage window and hands the work off to the other agent with a checkpoint.
- **Status.** Mac source beta (0.3.0 beta 1), tested with Codex CLI and Claude Code on Apple silicon.
- **What works.** Usage readings from both tools, the 90% warning panel, project and chat discovery, the one-click handoff (checkpoint, versioned note, private copy, workspace archive, the other CLI in Terminal), the manual **Continue in…** and **Copy checkpoint request** fallbacks, and the source-release build and installer. A Codex → Claude Code → Codex round trip in a temporary Git project worked through the native menu.
- **Two repositories.**
  - Private `nicorudu/relay`: the working home, with the code, the install guide and the beta release.
  - Public `nicorudu/projects`, folder `relay/`: this write-up and pictures of real output. No source.

## 2. Next

These are the gaps the beta's own guide and release notes name.

- **A notarized app.** The beta builds locally from source and has no notarized download.
- **Wider testing.** Only one setup is verified (Apple silicon, macOS 15.1, Codex CLI 0.151.0, Claude Code 2.1.323). Other hardware and macOS versions are unverified.
- **Save cleanup.** Every handoff keeps its own archive, and this build leaves retention to the user, so the saves folder keeps growing.
- **More pictures.** A screenshot of the menu itself, and a warning from a real 90% reading rather than the preview mode.

## 3. Rules

1. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, this page, the README and the top-level README the same.
2. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
3. **No secrets or raw data here.** No source, checkpoint notes, snapshots or keys in this folder.
4. **The agent writes the checkpoint.** Relay asks for the note and saves what comes back; it doesn't summarize transcripts itself.

## 4. Refreshing the pictures

`media/web/usage-warning.webp` is `docs/relay-usage-warning.jpg` from the private repo, converted to WebP. It shows the warning panel in Relay's preview mode, so the 90% reading is simulated; the handoff button in that panel runs a real save and transfer. Preview mode is turned on by starting the app with the `RELAY_PREVIEW_FOLDER` and `RELAY_PREVIEW_CODEX_CHAT` environment variables set to a project folder and an open Codex chat in it. Keep the "simulated reading" note next to any picture taken this way.
