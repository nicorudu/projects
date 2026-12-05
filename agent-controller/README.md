# AI Agent Controller

A desk dock with a 4" screen plus a detachable controller with keys, a thumbstick and mics. It lets you watch, approve and talk to AI coding agents (Claude Code first) without switching windows. A Python companion app on the computer bridges it to your tools over USB or Wi-Fi. Inspired by SlashVibe.

![Print set v0.2: the dock with its screen fixed at 55°, and the controller in front](media/web/rev3b-print-v02-01-front.webp)

## Status: in build

Building: the dock's display runs on the bench, showing live Claude Code, Codex, Cursor, ChatGPT, Claude and Grok sessions and a shared to-do list; shell ready to print.

| Area | State |
|---|---|
| Design | Rev 3b: the screen sits in a wedge at a fixed 55° and never folds. The controller still detaches from the dock's front wall. |
| Shell | Print set v0.2 of the dock is ready: five parts, no supports, with coin weights low in the front so a tap on the screen cannot rock it back. The controller's printable shell is next. |
| Parts | Mostly ordered, from a shopping list that names one exact product and quantity per line |
| Companion app | Live status from Claude Code, Codex, Cursor, the ChatGPT and Claude Mac apps and Grok bots, sent to the dock over USB. Approvals from Claude Code; risky Cursor commands show as "Needs you". A shared to-do list in Apple Reminders |
| Dock screens | Agent list with each app's logo and the Claude usage in the header, detail page, approvals, a To-dos page, voice screen, toasts and a disconnect banner. They run on the real display and in a simulator |
| Firmware | The dock board drives the 4" display and its touch layer on the breadboard, talks to the Mac over USB and reconnects by itself. The controller's keys and stick come next |
| Voice pipeline, platform plug-ins | Planned |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The code, CAD and planning notes are in a private repository for now. This folder holds the write-up and pictures of real output.

## The dock

| Front | Back |
|---|---|
| ![Print set v0.2 from the front](media/web/rev3b-print-v02-01-front.webp) | ![The back: a removable panel with speaker slots, and the USB-C slot in the leaning back wall](media/web/rev3b-print-v02-02-back.webp) |

| See-through side | Inside |
|---|---|
| ![See-through side view: the display at 55°, the coin stacks in the front and the dock board at the back](media/web/rev3b-print-v02-04-side.webp) | ![X-ray of print set v0.2 showing where every part sits](media/web/rev3b-print-v02-03-xray.webp) |

## The screens

The dock's screens are one library that both the simulator and the dock board compile, so the simulator shows what the display will draw.

| Agents | Approval |
|---|---|
| ![The agent list: one row per session with its app's logo, its status and the start of its reply](media/web/sim-13-agents-app-logos.webp) | ![An approval on the dock screen, waiting for Send](media/web/sim-14-approval.webp) |

| Detail | Voice |
|---|---|
| ![The detail page for one session: how long it worked and its last message](media/web/sim-03-detail.webp) | ![The voice screen while recording](media/web/sim-10-voice-recording.webp) |

## How it works

```
controller ──(ESP-NOW)──► dock ──(USB or Wi-Fi)──► companion app ──► Claude Code and other agents
   keys, stick, mics        4" screen, speaker        on the Mac / PC: status, approvals, voice
```

- **Glance.** The dock lists every agent session with its status. Resting the stick on a row brings that session's window forward.
- **Flick.** Stick right opens a session, stick left goes back.
- **Approve.** Only Send confirms an approval, so a bump of the stick never approves anything.
- **Speak (planned).** Hold Voice and talk; the companion app will turn it into a prompt for the selected session.

## Earlier designs

Every revision kept its renders. Rev 1 was a clamshell, rev 2 split it into a dock and a detachable controller, and rev 3 added the pivoting joystick block before the screen was fixed in place.

| Rev 1 | Rev 2 | Rev 3 |
|---|---|---|
| ![Rev 1: the clamshell, open](media/web/rev1-01-clamshell-open.webp) | ![Rev 2: dock and controller, docked and open](media/web/rev2-01-docked-open.webp) | ![Rev 3: docked, screen open](media/web/rev3-02-device-open.webp) |
