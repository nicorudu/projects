# Handoff — AI Agent Controller

Updated 2026-12-19. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** A desk dock with a 4" screen and a detachable controller for watching, approving and talking to AI coding agents, with a Python companion app on the computer.
- **Status.** Building: voice, Codex approvals and the controller's firmware are written and tested on a computer, and a full reprint of the dock is designed; the bench and the printer are next.
- **What works.** The dock board drives the real 4" display and its touch layer on the breadboard and shows live sessions sent over USB by the companion app: Claude Code, Codex, Cursor, ChatGPT and Claude chats, and Grok bots, each with its app's logo. Claude Code approvals reach the dock; Codex and risky Cursor commands show as "Needs you". The dock has a To-dos page that shares one Apple Reminders list with the phone and Jamie, the assistant bot, and a to-do can be sent to Claude Code from the dock. The companion app starts by itself at login and comes back within seconds after a crash. Print set v0.2 of the dock is printed in black PLA: the base ring, the bottom plate and the back panel fit, and the display's board fits between the screen part's walls, but the display tabs don't (a mistake in the model). Written and tested on a computer since (December 13 to 19), not yet on the hardware: approvals answered only as the dock showed them, Codex's approvals on the dock and to-dos sent to Codex, Claude Code's questions on the dock (switched off until tested), the controller's firmware with its mics and an encrypted radio through the dock, voice end to end, a Connecting page and a mute button, and print set v0.3 (full), a complete reprint of the dock. 518 automated tests in the companion app.
- **Two repositories.**
  - Private `nicorudu/agent-controller`: the working home, with the code, firmware, CAD, parts lists and planning notes.
  - Public `nicorudu/projects`, folder `agent-controller/`: this write-up and pictures of real output. No source.

## 2. Next

1. **The Mac.** Update the companion, build the dictation app's copy, test the questions on the Mac, and re-install the Codex hook.
2. **Flash the dock** with the new firmware: the Connecting page, mute, the voice screen and the pairing page.
3. **Measure, then print v0.3 (full).** The dock board, one jumper housing, the display's back and the cable's plug; then two build plates.
4. **The rest of the dock's bench work.** The speaker, the status light and the Wi-Fi link; then the USB vs Wi-Fi speed test.
5. **The controller on the breadboard.** Its keys, stick and mics, pairing with the dock, then voice from the controller. Then its shell's test prints.
6. **Custom screens.** My own pages on the dock, starting with a usage page.
7. **Later:** meetings, more agents for "Send to…" (Cursor, the chat apps, Grok), and agents adding to-dos themselves.

## 3. Rules

1. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, this page and the top-level README the same.
2. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
3. **No source, CAD, firmware or parts lists in this folder.** Pictures go in `media/web/` as small WebP files.
4. **No secrets or raw data here.** Keys stay in the OS keychain on the private side; this folder holds write-ups and pictures only.
5. **The device never answers for me.** Nothing is approved without a deliberate press, and the agent's own prompt is always the fallback.
6. **Credit SlashVibe as the inspiration.** Learn from how it behaves; don't copy its code, and don't put its wordmark on the print.
7. **Photos show only the parts and the bench.** No screens with readable content, no faces, nothing personal. Crop the source photo when needed, and look at every picture before adding it.

## 4. Refreshing the pictures

- **`rev1-*`, `rev2-*`, `rev3-*`, `rev3b-*`:** renders from the CadQuery scripts in the private repo, one dated folder per revision under `hardware/renders/`, converted to WebP. They are design renders, not photos. `rev3b-print-*` is print set v0.1 and `rev3b-print-v02-*` is print set v0.2; `rev3b-print-v02-05-plate1` is build plate 1 as laid out in its file, before the slicer asked for supports. `rev3b-print-v03-full-*` is print set v0.3 (full): the assembled dock and a section through the dock board's pin row.
- **`sim-*`:** snapshots from the dock simulator (`firmware/sim/snapshots/`), which compiles the same screen library as the dock. The sessions and to-dos in them are demo data from the simulator's fixtures, not real sessions. `sim-13` and `sim-14` are the agent list and approval after the app logos were added; `sim-15` and `sim-16` are a to-do's page before and after it was sent; `sim-17` to `sim-19` are the Connecting page, the voice screen with a dictation to send, and the pairing page (December 19).
- **`dock-01-clock-wire-resistor`:** the wiring diagram for the 100 Ω resistor on the display's clock wire (`firmware/bench/dock_ui/`). **`dock-02-breadboard`:** the same instructions drawn over a photo of my breadboard.
- **`photo-*`:** my photos of the printed dock (the private repo's `media/photos/`), cropped to the printed parts and the bench and saved as WebP with no metadata. `photo-01` is the first print beside the bench electronics (December 10), cropped so the live screen is out of the picture; `photo-02` is the base ring with the bottom plate, and `photo-03` the display laid into the screen part from behind (both December 12).
- **The hero is `photo-01`,** a real photo since the print. When the dock is assembled, replace it with a photo of the finished dock.
