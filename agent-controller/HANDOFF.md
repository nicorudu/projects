# Handoff — AI Agent Controller

Updated 2026-12-11. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** A desk dock with a 4" screen and a detachable controller for watching, approving and talking to AI coding agents, with a Python companion app on the computer.
- **Status.** Building: the dock's display runs on the bench, showing live Claude Code, Codex, Cursor, ChatGPT, Claude and Grok sessions and a shared to-do list; shell ready to print.
- **What works.** The dock board drives the real 4" display and its touch layer on the breadboard and shows live sessions sent over USB by the companion app: Claude Code, Codex, Cursor, ChatGPT and Claude chats, and Grok bots, each with its app's logo. Claude Code approvals reach the dock; Codex and risky Cursor commands show as "Needs you". The dock has a To-dos page that shares one Apple Reminders list with the phone and Jamie, the assistant bot, and a to-do can be sent to Claude Code from the dock. Print set v0.2 of the dock passed its CAD checks and is sliced. 162 automated tests in the companion app.
- **Two repositories.**
  - Private `nicorudu/agent-controller`: the working home, with the code, firmware, CAD, parts lists and planning notes.
  - Public `nicorudu/projects`, folder `agent-controller/`: this write-up and pictures of real output. No source.

## 2. Next

1. **Print dock set v0.2 and check the fit.** Supports on the screen part only. Confirm which printer and filament are used: the slicer is set up for one printer and PLA, while the notes said another printer and PETG.
2. **Try Approval's Back on a real approval.** It's built and tested, not yet seen live.
3. **The next agent for "Send to…".** Codex, Cursor, a chat app or Grok, one small plan each.
4. **Agents add to-dos themselves.**
5. **The controller.** Its keys, stick and mics on the breadboard, then its printable shell. Then the USB vs Wi-Fi speed test.
6. **Measure every part with calipers** and update the CAD for v0.3, including the screw blocks the slicer flagged.
7. **Later:** meetings (they need the mics and speech to text) and custom screens.

## 3. Rules

1. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, this page and the top-level README the same.
2. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
3. **No source, CAD, firmware or parts lists in this folder.** Pictures go in `media/web/` as small WebP files.
4. **No secrets or raw data here.** Keys stay in the OS keychain on the private side; this folder holds write-ups and pictures only.
5. **The device never answers for me.** Nothing is approved without a deliberate press, and the agent's own prompt is always the fallback.
6. **Credit SlashVibe as the inspiration.** Learn from how it behaves; don't copy its code, and don't put its wordmark on the print.

## 4. Refreshing the pictures

- **`rev1-*`, `rev2-*`, `rev3-*`, `rev3b-*`:** renders from the CadQuery scripts in the private repo, one dated folder per revision under `hardware/renders/`, converted to WebP. They are design renders, not photos. `rev3b-print-*` is print set v0.1 and `rev3b-print-v02-*` is print set v0.2; `rev3b-print-v02-05-plate1` is build plate 1 as laid out in its file, before the slicer asked for supports.
- **`sim-*`:** snapshots from the dock simulator (`firmware/sim/snapshots/`), which compiles the same screen library as the dock. The sessions and to-dos in them are demo data from the simulator's fixtures, not real sessions. `sim-13` and `sim-14` are the agent list and approval after the app logos were added; `sim-15` and `sim-16` are a to-do's page before and after it was sent.
- **`dock-01-clock-wire-resistor`:** the wiring diagram for the 100 Ω resistor on the display's clock wire (`firmware/bench/dock_ui/`). **`dock-02-breadboard`:** the same instructions drawn over a photo of my breadboard.
- There are no real photos of the finished dock yet. When the print is done, add photos to `media/web/` and use them for the hero.
