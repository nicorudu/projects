# Relay

A macOS menu-bar app for people who code with both Codex and Claude Code. It watches both tools' usage windows and warns at **90% used**. With one click it asks the current agent to checkpoint its work, saves a private copy of the project, and opens the other agent in Terminal in the same folder, with instructions to continue.

![Relay's warning: Codex is at 90% of its weekly window, with a button to save and hand off to Claude Code](media/web/usage-warning.webp)

*The screenshot shows a simulated reading. The handoff button in the preview runs a real save and transfer.*

## Why I built this

I code with both agents, and running out of one in the middle of a fix used to mean losing the thread. Opening the folder in the other tool gives it the files. It doesn't tell the new agent which fix already failed, which test actually ran, or what to try next. That context is what makes a switch useful, so Relay asks for it before handing off.

## Status

Mac source beta (0.3.0 beta 1), tested with Codex CLI and Claude Code on Apple silicon.

| Area | State |
|---|---|
| Usage | Codex readings from its app server about once a minute; Claude Code's five-hour and seven-day readings from its status line |
| Warning | A beep and a small panel near the pointer when either tool passes 90%, without stealing focus |
| Handoff | Checkpoint request, private save with a workspace snapshot, then the other CLI opens in Terminal with the note |
| Projects | Picks the active project from running CLIs and recent session activity, with a manual switch |
| Platform | macOS on Apple silicon; Swift menu bar with a Python backend |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The code is in a private repository for now. This folder holds the write-up.

## How a handoff works

| Step | What happens |
|---|---|
| **Request** | Relay sends the source chat a checkpoint request. |
| **Checkpoint** | The agent finishes its current safe step and writes a note: the goal, what changed, checks actually run, blockers and the first unfinished step. Secrets and raw transcripts are left out. |
| **Save** | Relay keeps a private copy of the note and a snapshot of the working files on the Mac. |
| **Continue** | Terminal opens the other CLI in the same folder with the note's path. It checks the working tree and picks up the first unfinished step. |

The original conversation stays available in its own tool. Both agents work in the same folder, so nothing needs to be copied between them.

## Privacy

Everything stays on the Mac: usage readings, notes and snapshots. Relay's menu talks to its local backend over the loopback interface with a per-launch token. Clicking hand off lets the other coding tool read the note and work in the folder under its normal account and permissions.
