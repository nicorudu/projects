# Relay

A macOS menu-bar app for people who code with both Codex and Claude Code. It watches both tools' usage windows and warns at **90% used**. With one click it asks the current agent to checkpoint its work, saves a private copy of the project, and opens the other agent in Terminal in the same folder, with instructions to continue.

![Relay's warning: Codex is at 90% of its weekly window, with a button to save and hand off to Claude Code](media/web/usage-warning.webp)

*The screenshot shows a simulated reading. The handoff button in the preview runs a real save and transfer.*

Before the beta went out, I ran a full round trip on my Mac through the native menu: Codex handed a temporary Git project to Claude Code, and Claude Code handed it back to Codex. Both destinations confirmed the checkpoint in the original folder. The saved archive held the uncommitted test draft, left out the ignored test cache, and carried the same checkpoint text as the private and project-side notes.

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
| Saves | A versioned note in the project, plus a private copy of the note and a workspace archive for every handoff |
| Install | Source release: a build script compiles and signs the app on the Mac, an installer adds the Claude Code hooks and a usage collector |
| Platform | macOS on Apple silicon; Swift menu bar with a Python backend |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The code is in a private repository for now. This folder holds the write-up and real output.

## What it looks like

**The warning.** When either tool crosses 90%, Relay beeps and puts a small panel near the top right of the screen the pointer is on. It names the tool, the window that's high, and the project, and offers one button: save and hand off to the other agent. The panel doesn't take focus, so whatever I'm typing keeps going. The picture at the top of this page is that panel, taken in Relay's preview mode, which shows the warning for one chosen Codex chat without waiting for a real 90% reading.

**The menu.** Clicking **⇄ Relay** in the menu bar shows the selected project (hover for the full path), **Switch project**, **Save and hand off to Claude Code** or **to Codex**, **Hand off another session** when there's more than one chat, both tools' usage windows with reset times, **Refresh usage** and **Quit Relay**. While a handoff runs, the title reads **⇄ Saving…**. There's no screenshot of the menu yet; that's the next picture to add.

## How it works

```mermaid
flowchart LR
    subgraph tools["The two coding tools, on this Mac"]
        CX["Codex CLI<br/>app server · session logs"]
        CC["Claude Code<br/>status line · hooks · session logs"]
    end
    subgraph backend["Python backend, loopback only"]
        U["relay.py<br/>usage readings"]
        P["projects.py<br/>which folder, which chat"]
        S["popup.py<br/>local service, per-launch token"]
        H["handoff.py<br/>checkpoint, save, launch"]
    end
    M["RelayMenu.swift<br/>menu bar + warning panel"]
    N[("Checkpoint note<br/>+ workspace archive")]
    T["Terminal<br/>the other CLI, same folder"]
    CX --> U
    CC --> U
    CX --> P
    CC --> P
    U --> S
    P --> S
    M <--> S
    S --> H
    H -. "asks the source chat<br/>for a checkpoint" .-> tools
    H --> N --> T
```

**The rule that shapes everything: the agent that did the work writes the checkpoint.** Say Codex is fixing a failing test. It has tried two fixes, ruled one out, and edited a file I haven't committed. Opening the folder in Claude Code gives it the edit, but not which fix failed, which test actually ran, or what to try next. Only the source agent knows that. So Relay never guesses or summarizes a transcript itself. It asks the source chat for a note, waits for the reply, and saves exactly what came back. Everything else Relay does is plumbing around that one request.

I built it in five layers, each sitting on the one before it.

### Step 1: reading both tools' usage

```mermaid
flowchart LR
    CXA["codex app-server<br/>account/rateLimits/read"] --> R["relay.py"]
    SL["Claude Code status line<br/>five-hour + seven-day"] --> COL["relay.py claude-status<br/>collector"] --> CJ[("claude.json<br/>last reading")]
    CJ --> R
    R --> OUT["usage rows<br/>high at 90%"]
    CK["checkpoint.txt<br/>manual request"] --> R
```

- **Codex is asked directly.** Relay starts the Codex app server, reads the rate-limit windows it returns, and shows each with its reset time. A window like `10080m` is seven days. It also reads how many earned resets are available.
- **Claude Code reports through its status line.** A small collector saves the five-hour and seven-day readings to a local file each time the status line updates, with the time it was seen. An idle Claude session can leave an older reading on screen.
- **One threshold.** Any window at or above 90% marks the tool as high. Relay warns when it enters that state, not on every reading, so dismissing the warning lets me keep working.
- **The first handoff was by hand.** This layer started as a terminal monitor. It copied a checkpoint request to the clipboard for me to paste into the chat, then opened the other CLI on the saved note. That clipboard request is still in the menu as **Copy checkpoint request**.

### Step 2: a local service the menu can talk to

```mermaid
flowchart LR
    D["dashboard.py<br/>polls Codex every 60 s"] --> SRV["HTTP server<br/>127.0.0.1 only"]
    TOK["random token<br/>new every launch"] --> SRV
    SRV --> ACT["actions<br/>refresh · reset · continue · quit"]
    ACT --> AS["AppleScript<br/>opens Terminal"]
```

- **Loopback only.** The backend listens on 127.0.0.1 at a random port. Every route sits behind a token made fresh at each launch, and actions also check where the request came from.
- **Spending a reset needs a yes.** Using an earned Codex reset is its own menu item with a confirmation. If the answer is unclear, a retry reuses the same request ID, so it can't spend a second one. Saving and handing off use zero resets.
- **Terminal through AppleScript.** Continuing opens Terminal in the project folder and starts the other CLI with the note. The first time, macOS may ask to let Relay control Terminal.

### Step 3: finding the right project and chat

```mermaid
flowchart LR
    PS["running claude and codex<br/>processes, their folders"] --> DIS["projects.py · every 5 s<br/>live folders first,<br/>then recent activity"]
    LOGS[("local session logs<br/>last 24 hours,<br/>paths + times only")] --> DIS
    DIS --> PICK["selected project<br/>or manual switch"]
    LOGS --> RE["handoff.reachable<br/>can this chat hear a request?"]
    PICK --> POP["popup.py"]
    RE --> POP
```

- **An estimate, ranked.** Relay looks at the working folders of running Codex and Claude Code processes and at the paths and activity times in local session logs. Live folders rank first, then recent activity. Clicking between editor windows alone may not change the pick, so **Switch project** and **Follow active project** are in the menu.
- **Paths and times only.** Discovery takes just each session's ID and folder from the first lines of its log. During a handoff, Relay reads only the new reply in that chat's log.
- **Reachable chats only.** A Codex chat counts if a running Codex process has its log open. A Claude Code chat counts if its Relay hook is listening. With no reachable chat, the menu falls back to **Copy checkpoint request**.

### Step 4: the one-click handoff

```mermaid
flowchart LR
    BTN["Save and hand off"] --> REQ["handoff.py<br/>new ticket ID"]
    REQ -- "queued message" --> CXS["Codex chat"]
    REQ -- "local socket" --> BR["checkpoint_bridge.py<br/>Claude hook wakes the chat"]
    CXS --> WAIT["watch the log<br/>up to 10 minutes"]
    BR --> WAIT
    WAIT --> SAVE["archive + note<br/>check nothing changed"]
    SAVE --> NOTES[(".ai-relay-checkpoints/<br/>+ private copy")]
    NOTES --> GO["Terminal opens<br/>the other CLI"]
```

| Step | What happens |
|---|---|
| **Request** | Relay sends the source chat a checkpoint request. Codex gets it as a queued message in that chat. Claude Code gets it through a hook the session registered, which wakes the chat with the request. Only one handoff runs at a time. |
| **Checkpoint** | The agent finishes its current safe step and writes a note: the goal, what changed, checks actually run, blockers and the first unfinished step. Secrets and raw transcripts are left out. The reply has to start and end with markers unique to this request. |
| **Save** | Relay keeps a private copy of the note and a snapshot of the working files on the Mac. It lists the files before and after archiving and stops if anything changed in between. |
| **Continue** | Terminal opens the other CLI in the same folder with the note's path. It checks the working tree and picks up the first unfinished step. |

The original conversation stays available in its own tool. Both agents work in the same folder, so nothing needs to be copied between them.

- **Every handoff is versioned.** Each save gets a timestamped ID. The project gets `.ai-relay-checkpoints/<save-id>.md` and an updated `.ai-relay-handoff.md` for the latest one. The private copy and `workspace.tar.gz` go in Relay's own state folder, under a key made from the project path.
- **What the snapshot holds.** In a Git folder: tracked files and untracked files that aren't ignored, so an uncommitted draft is in and a build cache is out. Outside Git: every regular file and link, skipping `.git`. Git history isn't in it.
- **Bound to one chat.** The warning's button is tied to the project and chat it showed. If either has changed by the time I click, Relay says so instead of guessing.

### Step 5: a native menu bar app, packaged

```mermaid
flowchart LR
    SW["RelayMenu.swift<br/>AppKit status item"] -- "starts, owns its pipe" --> POP["popup.py"]
    POP -- "address + token" --> SW
    SW --> MENU["⇄ Relay menu<br/>refreshed every 5 s"]
    SW --> PANEL["warning panel<br/>floating, no focus"]
    B["build.sh<br/>swiftc + local signing"] --> APP["Relay 2.app"]
    I["install-claude-hook.py<br/>hooks + collector,<br/>settings backed up"] --> CFG[("Claude Code<br/>user settings")]
```

- **Swift on top, Python underneath.** The menu-bar app starts the Python backend, reads its address and token, and keeps a pipe open for its lifetime, so quitting Relay ends the backend too.
- **A warning that doesn't interrupt.** The title becomes **⇄ Relay · 90%+**, the Mac beeps, and a floating panel appears near the top right of the screen with the pointer. It can't take focus.
- **Built on the Mac it runs on.** A build script compiles the app with Apple's Swift tools and signs it locally. There's no notarized download.
- **The installer leaves my settings alone.** It adds Relay's listeners for Claude Code's `SessionStart` and `Stop` events, backs up the settings file first, and only adds the usage collector if there's no status line yet. If I already have a custom status line, it keeps it, and a short wrapper feeds Relay a copy of the same data.

## How well it works

There's no automated test suite in the beta. These are the checks recorded with the release.

| Check | Result |
|---|---|
| Codex → Claude Code → Codex round trip through the native menu, in a temporary Git project | Completed; both destinations confirmed the checkpoint in the original folder |
| Uncommitted test draft | In the archive |
| Ignored test cache | Left out of the archive |
| Checkpoint text in the private copy, the project note and the archive | The same in all three |
| Release source built in a clean directory | Built |
| Installer on a fresh and an existing Claude configuration | Checked separately |

Tested configuration: Apple silicon, macOS 15.1, Codex CLI 0.151.0 and Claude Code 2.1.323. Other hardware and macOS versions are unverified.

## Limits

- **Everything stays on the Mac.** Usage readings, notes and snapshots all live locally. Relay's menu talks to its local backend over the loopback interface with a per-launch token. Clicking hand off lets the other coding tool read the note and work in the folder under its normal account and permissions.
- **The archive isn't filtered for secrets.** The instruction to leave out secrets applies to the note. The archive follows the file rules above and can hold sensitive project files, and the project-side notes can show up in `git status`. Review before committing or sharing.
- **One Mac only.** The supported transfer is between local sessions on one Mac. Moving a project to another computer, a cloud workspace or another checkout needs its own file-transfer step.
- **Pausing is a request, not a lock.** Relay asks the source agent to pause; it doesn't suspend its process. Let the destination finish checking the working tree before editing in the source chat again. "Opened" means Relay launched Terminal. The destination's own reply confirms it read the checkpoint.
- **Percentages aren't prompts.** The numbers describe the providers' usage windows, not how many prompts are left. The source agent still needs enough room to answer the checkpoint request, and it gets up to ten minutes.
- **Project pick is a guess.** It comes from running processes and recent activity, so it can pick the wrong folder or chat. The manual switch is there for that.
- **Saves pile up.** Every handoff keeps its own archive, and this build leaves cleanup to me, so the saves folder grows with project size and handoff count.
- **Specific tool versions.** It needs a Codex version with `codex queue` and a Claude Code version whose hooks support waking a session. Each tool needs its own signed-in account.
- **Keep the folder where it is.** The hooks and the usage collector point at the source folder by absolute path, so moving it or changing Python installs means reinstalling.
- **Beta.** A source release that builds locally, tested on one setup, with no notarized app.

## Built with

Swift · AppKit · Python 3 (standard library only) · Codex CLI app server and `codex queue` · Claude Code hooks and status line · AppleScript · git.

## Layout

```
relay/
├── README.md       this page
├── HANDOFF.md      where it stands and what's next
├── BUILDLOG.md     build steps, newest first
├── showcase.json   short summary for the portfolio site (nicorueda.com)
└── media/web/      the usage warning screenshot
```
