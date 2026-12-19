# AI Agent Controller

A desk dock with a 4" screen plus a detachable controller with keys, a thumbstick and mics. It lets you watch, approve and talk to AI coding agents (Claude Code first) without switching windows. A Python companion app on the computer bridges it to your tools over USB or Wi-Fi. Inspired by SlashVibe.

![The printed dock in black PLA on my bench mat, beside the dock board and its jumper wires](media/web/photo-01-dock-first-print.webp)

On November 11 a real Claude Code session asked for permission to run a Bash command. The approval popped up on a stand-in for the device, one press of Approve let it run, and the command wrote its file. On December 4 the same screens ran on the real 4" display on my breadboard, fed over USB by the companion app, with live Claude Code, Codex, Cursor, ChatGPT, Claude and Grok sessions on it. The same day I tapped a to-do on the dock, picked Claude Code and a folder, and Claude Code started on it in a new Terminal window. On December 10 the dock's shell came off my 3D printer.

![The approval screen as the dock draws it, shown in the simulator: a Bash command waiting for Approve, Approve for session, Reject or Ask in terminal, with "Send confirms · Cancel rejects" at the bottom](media/web/sim-14-approval.webp)

## Why I built this

It started from SlashVibe, a desk controller for AI coding agents. I wanted my own version, as close to the real product as a 3D printer and off-the-shelf parts allow, built as a personal learning project and not a commercial one.

The use case is running several agent sessions at once: glance at a small screen to see which ones are running, idle or waiting, approve a step without switching focus away from a document or browser, and keep the main display uncluttered. On December 4 I decided I wanted SlashVibe's features as well as my own: a usage-limits header, to-dos, meetings, custom screens, and as many agents as possible.

## Status

Building: voice, Codex approvals and the controller's firmware are written and tested on a computer, and a full reprint of the dock is designed; the bench and the printer are next.

| Area | State |
|---|---|
| Design | Rev 3b: the screen sits in a wedge at a fixed 55° and never folds. The controller still detaches from the dock's front wall. |
| Shell | Print set v0.2 of the dock is printed in black PLA (December 10); its display tabs didn't fit, a mistake in the model. Print set v0.3 (full) replaces every part (designed December 19, not printed yet): the screen opening sits over the picture and the dock board lies upside down, so the jumper wires plug onto its pins with nothing soldered. The controller's shell v0.1 is designed, with four small test prints to try first. |
| Parts | On hand, from a shopping list that names one exact product and quantity per line |
| Companion app | Live status from Claude Code, Codex, Cursor, the ChatGPT and Claude Mac apps and Grok bots, sent to the dock over USB. Approvals from Claude Code and Codex, answered only as the dock showed them; risky Cursor commands show as "Needs you". Claude Code's multiple-choice questions on the dock (switched off until tested on the Mac). A shared to-do list in Apple Reminders; a to-do can be sent to Claude Code or Codex. The voice flow: audio from the controller, text from a copy of my own dictation app. It starts by itself when I log in, and comes back within seconds after a crash |
| Dock screens | Agent list with each app's logo and the Claude usage in the header, detail page, approvals, To-dos, a to-do's page, a folder picker, voice screen, toasts and a disconnect banner run on the real display. New in the simulator, not yet flashed: questions, a Connecting page, a mute button, the pairing page |
| Firmware | The dock board drives the 4" display and its touch layer on the breadboard, talks to the Mac over USB and reconnects by itself. Written and tested on a computer, not yet on the boards: the controller's keys, stick and mics, the encrypted radio through the dock, pairing that asks on the dock, the dock's sound, light and Wi-Fi |
| Voice pipeline, platform plug-ins | Voice written end to end, not yet run on the hardware; Claude Code, Codex, Cursor, ChatGPT, Claude and Grok built |
| Tests | 518 automated tests in the companion app, plus firmware tests and the simulator's touch checks on every change |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The code, CAD and planning notes are in a private repository. This folder holds the write-up and pictures of real output.

## What it looks like

**The printed dock.** Print set v0.2 in black PLA, before anything is mounted in it. The base ring and the bottom plate fit together, and the display's board fits between the screen part's walls; what holds the display is being redesigned.

| Inside the base | The display, from behind |
|---|---|
| ![The base ring with the bottom plate in it, from above: six coin pockets beside the ribbed front strip, and the slot for the dock board's USB-C sockets in the back wall](media/web/photo-02-base-and-bottom-plate.webp) | ![The display laid into the screen part from behind, its board between the side walls, with jumper wires running back to the dock board](media/web/photo-03-display-fit-from-behind.webp) |

**The design.** Print set v0.2 as modelled, with the controller in front. The back leans to a longer foot, 48 nickels sit low in the front, and the dock board sits at the back.

| Front | Back |
|---|---|
| ![Print set v0.2 from the front](media/web/rev3b-print-v02-01-front.webp) | ![The back: a removable panel with speaker slots, and the USB-C slot in the leaning back wall](media/web/rev3b-print-v02-02-back.webp) |

| See-through side | Inside |
|---|---|
| ![See-through side view: the display at 55°, the coin stacks in the front and the dock board at the back](media/web/rev3b-print-v02-04-side.webp) | ![X-ray of print set v0.2 showing where every part sits](media/web/rev3b-print-v02-03-xray.webp) |

**Every agent on one list.** One row per session, with its app's logo, its status, its project and the start of its reply. The header shows how much of the 5-hour and 7-day Claude limits is used.

![The Agents screen: a Claude Code session waiting for permission, an error, a session working on AgentUI.cpp and a finished one, with the usage header on top](media/web/sim-13-agents-app-logos.webp)

**Open a session, or talk to it.** Stick right opens the detail page: how long it worked and its whole last message. The voice screen is drawn and waiting for the controller's mics.

| Detail | Voice |
|---|---|
| ![The detail page for one session: how long it worked and its last message](media/web/sim-03-detail.webp) | ![The voice screen while recording](media/web/sim-10-voice-recording.webp) |

**Send a to-do to an agent.** Tap a to-do to open its page, tap Claude Code, pick a folder, and Claude Code starts on it. The page then shows Claude's logo and how the work is going.

| A to-do's page | Sent, and working |
|---|---|
| ![A to-do added by Jamie, "Order 100 ohm resistors", with its notes, a Back button and "Send to Claude Code"](media/web/sim-15-todo-page.webp) | ![A to-do sent to Claude Code, with Claude's logo and WORKING in the top right](media/web/sim-16-todo-sent-working.webp) |

The screen pictures come from the simulator, which compiles the same screen library as the dock, with demo sessions.

## How it works

```mermaid
flowchart LR
    subgraph desk["On the desk"]
        CT["Controller<br/>keys, stick, mics<br/>(next)"]
        DK["Dock · ESP32-S3<br/>4-inch touch screen, speaker"]
    end
    subgraph mac["Companion app, on the Mac or PC"]
        TR["USB or Wi-Fi link"]
        ST[("State store<br/>every session, every to-do")]
        VB["View builder<br/>sends only what changed"]
        PL["Platform plug-ins"]
    end
    subgraph agents["Agents and lists"]
        CC["Claude Code · Codex · Cursor"]
        CH["ChatGPT, Claude and Grok apps"]
        RM[("Apple Reminders<br/>To-dos")]
    end
    CT -. "ESP-NOW" .-> DK
    DK <--> TR
    TR --> ST --> VB --> TR
    PL --> ST
    CC -- "hooks and logs" --> PL
    CH -- "read from their windows" --> PL
    RM <--> ST
```

- **Glance.** The dock lists every agent session with its status. Resting the stick on a row brings that session's window forward.
- **Flick.** Stick right opens a session, stick left goes back.
- **Approve.** Only Send confirms an approval, so a bump of the stick never approves anything.
- **Speak (planned).** Hold Voice and talk; the companion app will turn it into a prompt for the selected session.

**The rule that shapes everything: the device never answers for me.** Nothing is approved without a deliberate press, and the agent's own prompt is always the way back. In the first full test on the Mac Mini, "Approve for session" also switched Claude Code to "accept edits on", because it applied every suggestion Claude Code offered, including a mode change. Since then it only adds the permission rule, for that session only. If the device is off, I don't answer within 120 s, or Claude Code hangs up, the question goes back to the agent's own prompt. The stick has no click, and Back on the approval page leaves the request waiting instead of rejecting it. The dock itself only draws what it's sent and reports what was pressed or tapped; the companion app decides what that means.

I built it in six layers, software first so most of it could be tried before the parts arrived.

### Step 1: Claude Code approvals from a stand-in device

```mermaid
flowchart LR
    CC["Claude Code session"] -- "hooks" --> REP["hooks/report.py<br/>command hook, silent when the app is off"]
    REP --> SRV["hooks/server.py<br/>local only"]
    SRV --> ATT["platforms/claude_code/attached.py<br/>status + approvals"]
    ATT --> ST[("core/state.py")]
    ST --> VB["view/builder.py"]
    VB --> FD["tools/fake_device.py<br/>stand-in for the dock"]
    FD -- "Send, Cancel, stick" --> IN["core/intents.py<br/>what a press means on each screen"]
    IN --> ATT
```

- **Hooks, not a wrapper.** Status (working with the current tool, waiting, done, error) flows in through Claude Code's hooks. Approvals use the `PermissionRequest` hook, with four options: Approve, Approve for session, Reject, Ask in terminal.
- **A fake device first.** `fake_device.py` speaks the same protocol the real hardware will: arrow keys are the stick, `c` / `v` / `s` are Cancel / Voice / Send.
- **Silent when the app is off.** Claude Code's built-in web hook printed an error line on most events whenever the companion app wasn't running, so every hook runs a small script instead.
- **Answer in either place.** Claude Code shows its own menu while the device waits; the first answer wins, and the device clears as soon as the session moves on.

### Step 2: the shell, checked by its own script

```mermaid
flowchart LR
    R1["rev1-clamshell/shell.py<br/>lid swing, stick clearance"] --> R2["rev2-dock-controller/concept.py<br/>dock + detachable bar"]
    R2 --> R3["rev3-pivot/concept.py<br/>pivoting joystick block"]
    R3 --> T["rev3b-fixed-tilt/print_tilt_v02.py<br/>screen fixed at 55°"]
    SB["stability.py<br/>tip and slide forces"] --> T
    T --> CHK["checks<br/>closed solids, no overlaps, bed fit"]
    T --> F[("two 3MF build plates")]
```

- **Parametric CadQuery, one folder per revision.** Every revision kept its renders, so the earlier designs are all in the [build log](BUILDLOG.md).
- **The model checks itself.** No two parts overlap, every printed part is a closed solid, and both plates fit the 220 × 220 mm bed. The rev 1 checks showed the joystick forced a 24 mm-thick base; the rev 3 checks found the display's pins taller than the room behind them.
- **Stable on purpose.** A calculation showed the first printable dock rolls over at a firm tap on the top of the screen. v0.2 takes about six times the push.
- **What the script missed.** The slicer found two screw blocks that start in mid-air when the screen part lies face down. The script measured surface angles only.
- **What the first print found.** The base, the bottom plate and the back panel fit. The four display tabs don't: the model put each screw post 1.8 mm from the side wall, but a tab needs 3 to 3.5 mm around its hole, so the hole can never reach the post. The tabs were never placed in the model, so its overlap check never saw them.

### Step 3: the screens, one library for the simulator and the dock

```mermaid
flowchart LR
    VB["view/builder.py"] -- "view + patch messages" --> BR["tools/sim_bridge.py"]
    BR --> SIM["firmware/sim<br/>SDL window on the Mac"]
    VB -- "USB link" --> DOCK["firmware/bench/dock_ui<br/>ESP32-S3"]
    LIB["firmware/lib/AgentUI<br/>LVGL screens"] --> SIM
    LIB --> DOCK
    FX[("fixtures/screens.jsonl<br/>demo sessions")] --> SIM
```

- **Templates, filled by small messages.** The companion app sends `view` messages that name a screen and its data, and `patch` messages for single changes. The dock never builds screens from logic.
- **One library.** The simulator and the dock board compile the same `AgentUI` code, so the simulator shows what the display will draw.
- **Tried with real sessions first.** The simulator runs in a window on the Mac, driven by the real companion app, before the display was wired.
- **The dock reports how far a page scrolls**, because only it knows how the text wraps.

### Step 4: the dock on the bench

```mermaid
flowchart LR
    APP["transports/serial_usb.py<br/>finds the dock by its USB chip"] <-- "COBS packets" --> AL["firmware/lib/AgentLink<br/>hello, then a ping every 500 ms"]
    AL --> UI["AgentUI screens"]
    UI --> LCD["esp_lcd SPI driver<br/>pixels by DMA"]
    LCD --> D["4-inch ST7796S display"]
    TC["FT6336U touch layer"] -- "swipes and taps" --> AL
```

- **Board check first.** The ESP32-S3 reported 16 MB of flash and 8 MB of PSRAM, as ordered.
- **A safety check before power.** The display's touch lines sat at 4.65 V on 5 V, too high for the board's pins, so the display runs on 3.3 V.
- **Two screen faults, two fixes.** Coloured stripes took over once rows updated often; sending pictures through the ESP32's hardware display driver fixed it. Rare glitches in the header were the long clock wire ringing; a 100 Ω resistor in that wire, a slower link and a regular repaint fixed them.
- **It finds the Mac by itself** and reconnects when the app restarts or the cable is replugged.

### Step 5: every agent on one list

```mermaid
flowchart LR
    CC["Claude Code<br/>hooks"] --> PL
    CX["Codex<br/>its own logs + one hook"] --> PL
    CU["Cursor<br/>its hooks"] --> PL
    CH["ChatGPT and Claude apps<br/>osx/ax.py, Accessibility"] --> PL
    GK["Grok Bot<br/>its sidebar"] --> PL
    PL["platforms/<br/>one row per session"] --> ST[("state store")]
    SL["hooks/statusline.py<br/>5-hour and 7-day limits"] --> ST
    ST --> AG["Agents screen<br/>logo, title, reply"]
```

- **Each agent is read the way it allows.** Claude Code and Cursor through their hooks, Codex from its own thread logs, the ChatGPT, Claude and Grok Bot apps from their windows through macOS Accessibility.
- **"Needs you".** Risky Cursor commands (deleting, pushing, installing, downloading, deploying) and Codex's Allow/Deny show as WAITING. Until the controller's keys exist, I answer them in the agent's own prompt.
- **Usage in the header.** Claude Code's status line is the only documented place with the plan's limits, so a small status line command forwards them.
- **Rows that stay honest.** A Cursor chat stuck working for 30 minutes turns idle, and a window read that fails while the Mac sleeps is logged once instead of every 2 seconds.
- **Always running.** The Mac starts the companion app at login and restarts it after a crash. The permission to read the ChatGPT, Claude and Grok windows belongs to one small app made for the job, not to Terminal or to every Python script.

### Step 6: a shared to-do list

```mermaid
flowchart LR
    PH["My phone"] <--> RM[("Apple Reminders<br/>list: To-dos")]
    JA["Jamie<br/>assistant bot"] <--> RM
    RM <--> TD["core/todos.py<br/>osx/reminders_script.py"]
    TD --> TW["core/todo_watch.py"]
    TW --> PG["To-dos page<br/>tap a box to tick"]
    PG -- "Send to" --> SD["core/send.py<br/>pick a folder"]
    SD --> CC["Claude Code<br/>new Terminal window"]
```

- **One list for everyone.** My phone, Jamie (the executive-assistant bot), the companion app, the agents and the dock all share one Reminders list, "To-dos".
- **Touch on the dock.** Swipe right from Agents to see the list, tap a box to tick it off (it ticks on the phone too), swipe left to go back.
- **Send to Claude Code.** Pick Scratch (a new folder for that to-do) or a recent project. The to-do's row shows Claude's logo and SENT, WORKING, then DONE, and it stays open until it's ticked.
- **Every page has a way back by touch**, because the dock has no keys until the controller exists.

## Design boards

The rev 3 layout drawing set the size targets for every part. The fixed-tilt mock-up was the option that later won.

| Rev 3 layout | Folding lid vs fixed tilt |
|---|---|
| ![Layout drawing: the controller in line, with the joystick block swung out, and a side view with the lid open](media/web/rev3-01-layout.webp) | ![The folding lid and the fixed tilt side by side: same base, same controller, same footprint](media/web/rev3b-01-compare.webp) |

## How well it works

| Measure | Result |
|---|---|
| Dock board check | 16 MB flash and 8 MB PSRAM reported, as ordered; a 4 MB PSRAM write/read check passed |
| Display on the bench | The touch test and every screen passed on the real display |
| Reconnect after unplugging the cable | About 1 s |
| Push that lifts the front of the dock, at the top of the screen | v0.1: about 1 N. v0.2 with 48 nickels: 6.4 N |
| Push that slides the dock back | Bare plastic 2.0 N; on rubber feet 9.8 N or more |
| Print time, sliced | Plate 1: 3 h 58 min, 59.5 g. Plate 2: 2 h 07 min, 40.6 g |
| First print, fitted by hand | Base ring and bottom plate fit; back panel fits with a tiny gap; the display's board fits; the display tabs don't (a model mistake) |
| Reading the to-do list | About 0.4 s a read |
| Log while the Mac sleeps | Before the fix: 122 MB overnight. After: one line per app through a 25-minute sleep |
| Companion back after a forced crash | About 1 s; the dock live again 2 s after the crash |
| After a full restart of the Mac | The dock went live with nothing started by hand |
| Automated tests | 177 in the companion app |

## Limits

- **No controller yet.** The keys, stick and mics come next, so the dock can show an approval but not answer it. Until then I answer in the agent's own prompt.
- **No voice yet.** The voice screen is drawn; the pipeline behind it is planned.
- **Printed, not assembled.** Nothing is mounted in the shell yet, and the display needs new clips. Part sizes still come from listings, not calipers: the first print is there to find the misfits, and it found one.
- **Mac first.** Reading the ChatGPT, Claude and Grok apps works on the Mac only, and only for chats open in a window. Those apps give no approvals.
- **Reading app windows can break.** When the ChatGPT app renamed its message box in an update, every ChatGPT chat was skipped until I fixed it.
- **Built-in fonts.** Accents are dropped and emoji show as `?`.
- **SlashVibe is the inspiration, not a source.** I learn from how it behaves and write my own code; its software will be AGPL-3.0.

## Built with

ESP32-S3 · Arduino core with ESP-IDF `esp_lcd` · LVGL · arduino-cli · SDL (simulator) · Python (asyncio, aiohttp, websockets, pyserial, PyObjC) · pytest · Claude Code, Codex and Cursor hooks · macOS Accessibility · Apple Reminders · launchd · CadQuery · Creality Print · PLA on a Creality Ender-3 V3 SE.

## Layout

```
agent-controller/
├── README.md       this page
├── HANDOFF.md      where it stands and what's next
├── BUILDLOG.md     build steps, newest first
├── showcase.json   short summary for the portfolio site (nicorueda.com)
└── media/web/      CAD renders, simulator screens, bench diagrams and photos of the print
```
