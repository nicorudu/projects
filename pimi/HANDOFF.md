# Handoff — Pimi

Updated 2026-12-03. Read this first, then the [README](README.md) and the [architecture](ARCHITECTURE.md).

## 1. Where it stands

- **What it is.** A local desktop app that puts a UI in front of Claude Code for my short-video pipeline. Every button sends Claude Code the request I used to type, with the same skills, memory and sign-in.
- **Status.** Building: runs my real pipeline end to end; topic research, scripting and finishing a reel tested through the app.
- **What works.** Topic research, scripting, and finishing a reel from a HeyGen export to "Ready to post" in 19 minutes, plus approvals, questions, follow-ups and uploads.
- **Not tested yet.** The keyword-DM buttons, asking for a thumbnail, and the notification toggle.
- **Two repositories.**
  - Private `nicorudu/pimi`: the working home, with the code and the design system.
  - Public `nicorudu/projects`, folder `pimi/`: this write-up and screenshots of the real app. No source.

## 2. Next milestones

1. A second finished reel, checking that every progress line ticks at the right moment.
2. Try a thumbnail change and the keyword-DM buttons once each.
3. Turn on Windows notifications and check them with a short run.

## 3. Rules

1. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, the README and the top-level README the same.
2. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
3. **No content, run history or keys in this folder.** Screenshots go in `media/web/` as WebP files and are retaken when a screen changes.
