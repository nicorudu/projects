# Build log — Relay

Newest first, one entry per build step.

The private repository holds one commit: the packaged beta, on 2026-11-25. The earlier steps are the layers in that code, ordered by what each one builds on. They have no dates of their own.

## Step 5 · Mac source beta (0.3.0 beta 1), 2026-11-25

Relay became a native menu-bar app and a source release:

- Packaged Relay as a source release: a build script compiles and signs the menu-bar app on the Mac, and an installer adds the Claude Code session hooks and a usage collector.
- The menu shows the selected project, both tools' usage windows and reset times, and the handoff actions.
- A handoff checkpoints the source chat, saves a private note and workspace snapshot, and opens the other CLI in Terminal in the same folder.
- Tested on Apple silicon with Codex CLI and Claude Code.

The Swift app starts the Python backend and keeps a pipe open to it, so quitting Relay ends both. At 90% the title changes to **⇄ Relay · 90%+**, the Mac beeps, and a floating panel appears that doesn't take focus. The installer backs up the Claude settings file before touching it and keeps any existing status line. A Codex → Claude Code → Codex round trip in a temporary Git project worked through the native menu, the release source was built in a clean directory, and the installer was checked on a fresh and an existing Claude configuration. Tested on macOS 15.1 with Codex CLI 0.151.0 and Claude Code 2.1.323.

![Relay's warning: Codex is at 90% of its weekly window, with a button to save and hand off to Claude Code](media/web/usage-warning.webp)

## Step 4 · One click from warning to the other agent

The handoff stopped being copy and paste. Relay sends the source chat a request with a fresh ticket ID: Codex as a queued message in that chat, Claude Code through a small hook that listens for its own session and wakes it. The agent finishes its safe step and replies with a note between markers unique to that ticket. Relay watches the log for up to ten minutes, archives the working files, checks that nothing changed while it did, writes a versioned note in the project plus a private copy, and opens the other CLI in Terminal on that exact note. Only one handoff runs at a time.

## Step 3 · Finding the right project and chat

Relay works out which project I'm in from the folders of running Codex and Claude Code processes and the paths and times in local session logs from the last day. Live folders come first, then recent activity, rechecked every five seconds. It also works out which chats can actually receive a request: a Codex chat whose log a running Codex has open, or a Claude Code chat whose Relay hook is listening. A manual **Switch project** covers the times the guess is wrong.

## Step 2 · A local service behind a token

The usage readings and actions moved into a small local server on 127.0.0.1 with a random port and a token made fresh at each launch. It polls Codex every minute, opens Terminal through AppleScript, and spends an earned Codex reset only after a confirmation, reusing the same request ID on a retry.

## Step 1 · Reading both tools' usage

Relay started as a terminal monitor. It asks the Codex app server for its rate-limit windows and earned resets, and a small collector saves Claude Code's five-hour and seven-day readings from its status line. Any window at 90% or more rings the bell once. The handoff was by hand: copy a checkpoint request to the clipboard, paste it into the chat, then open the other CLI on the saved `.ai-relay-handoff.md`. That request still lives in the menu as **Copy checkpoint request**.
