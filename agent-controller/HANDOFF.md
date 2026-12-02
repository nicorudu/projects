# Handoff — AI Agent Controller

Updated 2026-12-02. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** A desk dock with a 4" screen and a detachable controller for watching, approving and talking to AI coding agents, with a Python companion app on the computer.
- **Status.** Building: first shell ready to print (screen fixed at 55°, weighted so it stays put); dock screens run in a simulator; display test next.
- **What works.** The companion app shows live Claude Code status and answers approvals from a stand-in device. The dock's screens run in a simulator driven by the real app and compile for the dock board. Print set v0.2 of the dock passed its CAD checks.
- **Two repositories.**
  - Private `nicorudu/agent-controller`: the working home, with the code, firmware, CAD, parts lists and planning notes.
  - Public `nicorudu/projects`, folder `agent-controller/`: this write-up and pictures of real output. No source.

## 2. Next milestones

1. Print dock set v0.2 and check the fit.
2. Bench-test the 4" display and its touch layer, then run the dock screens on the real display.
3. Design the controller's printable shell.
4. Measure every part with calipers and update the CAD for v0.3.

## 3. Rules

1. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, the README and the top-level README the same.
2. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
3. **No source, CAD, firmware or parts lists in this folder.** Pictures go in `media/web/` as small WebP files.
