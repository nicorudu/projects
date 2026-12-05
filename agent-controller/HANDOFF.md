# Handoff — AI Agent Controller

Updated 2026-12-04. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** A desk dock with a 4" screen and a detachable controller for watching, approving and talking to AI coding agents, with a Python companion app on the computer.
- **Status.** Building: the dock's display runs on the bench, showing live Claude Code, Codex, Cursor, ChatGPT, Claude and Grok sessions and a shared to-do list; shell ready to print.
- **What works.** The dock board drives the real 4" display and its touch layer on the breadboard and shows live sessions sent over USB by the companion app: Claude Code, Codex, Cursor, ChatGPT and Claude chats, and Grok bots, each with its app's logo. The dock has a To-dos page that shares one Apple Reminders list with the phone and Jamie, the assistant bot. Print set v0.2 of the dock passed its CAD checks.
- **Two repositories.**
  - Private `nicorudu/agent-controller`: the working home, with the code, firmware, CAD, parts lists and planning notes.
  - Public `nicorudu/projects`, folder `agent-controller/`: this write-up and pictures of real output. No source.

## 2. Next milestones

1. Send a to-do from the dock to Claude Code, which starts working on it in a new folder.
2. Print dock set v0.2 and check the fit.
3. Design the controller's printable shell.
4. Measure every part with calipers and update the CAD for v0.3.
5. Later: meetings (they need the mics and speech to text) and custom screens.

## 3. Rules

1. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, the README and the top-level README the same.
2. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
3. **No source, CAD, firmware or parts lists in this folder.** Pictures go in `media/web/` as small WebP files.
