# Build log — AI Agent Controller

Newest first, one entry per build step.

## Step 12 · Voice from the start, Codex, and a full reprint designed

December 13 to 19. This week was mostly at the desk, not the bench. Nothing new is printed or flashed yet, but a lot is written and tested on a computer: in the simulator, which runs the dock's own screen code, and in 518 automated tests in the companion app.

Approvals got safer. A press on the dock now answers only the request and the option the dock was showing. If the request changed underneath, the dock says "Changed, check again" and nothing is answered. Claude Code's multiple-choice questions can be answered on the dock too, but that stays switched off until a few tests on the Mac show how Claude Code behaves while a question waits.

Codex joined Claude Code. When Codex asks Allow or Deny, the dock shows the request with Approve, Reject and Ask in Codex, and after a minute it hands the question back to Codex. A to-do can now go to Codex as well as to Claude Code. On the way I found that a to-do whose title starts with a dash could have been read as a command-line option; that's fixed for both agents.

Voice is in from the start. The controller's firmware is written: its keys, its stick, an encrypted radio link through the dock, and its two microphones. Hold Voice and speak, and short packets of audio go through the dock to the Mac, where a copy of my own dictation app turns them into text. The text shows on the dock, and Send pastes it into the session I picked. A new controller can only pair after I tap Pair on the dock's own page.

The dock also behaves better without the Mac. Instead of demo pictures it says what it is waiting for. It has a mute button for every sound, shows whether it's on USB or Wi-Fi, keeps finished work marked READY until I've looked at it, and moves its highlight to whatever is waiting on me.

And I decided to reprint the whole dock. Print set v0.3 (full) is designed: the screen opening moves 1.7 mm to the left, over the picture, and the dock board now lies upside down so the jumper wires plug straight onto its pins with nothing soldered to it. Every part, screw and wire was checked in the model: nothing overlaps, every wire has a clear path, and no part needs supports. A few parts get measured before it's printed.

![Print set v0.3 (full), assembled: every part new, with the screen opening over the picture](media/web/rev3b-print-v03-full-01-front.webp)

![A section through the dock: the dock board upside down near the bottom, a jumper housing on each of its pins, the display above at 55°](media/web/rev3b-print-v03-full-02-section.webp)

| Waiting for the Mac | A dictation to send | Pairing a controller |
|---|---|---|
| ![The Connecting page: waiting for the companion app over USB or Wi-Fi, with a timer and a hint](media/web/sim-17-connecting.webp) | ![The voice screen: the dictated text, where it goes, and Cancel, Talk and Send](media/web/sim-18-voice-review.webp) | ![The dock's pairing page: a controller wants to pair, its ID and signal, Back or Pair](media/web/sim-19-pair-controller.webp) |

## Step 11 · The dock is printed, and the companion starts by itself

December 10 to 12. Print set v0.2 of the dock came off my printer, a Creality Ender-3 V3 SE, in black PLA: the base ring, the screen part, the bottom plate, the back panel and four small tabs meant to hold the display. The edges came out crisp, the grooves on the front strip are clean, and the coin pockets sit where they should. Nothing is mounted yet; the electronics still live on the breadboard.

On December 12 I tried the parts together. The base ring and the bottom plate fit perfectly, and the back panel drops into the screen part with a tiny gap. The display's board fits between the screen part's side walls, and the live picture shows through the window. The four display tabs don't fit. The model put each screw post only 1.8 mm from the side wall, but a tab needs 3 to 3.5 mm around its hole, so its hole can never reach the post; on one side the display's plugs are in the way too. The tabs were never placed in the model, so its overlap check never saw them. New clips shaped for the printed posts come next, and the four big parts stay as printed.

The same evening the companion app learned to start by itself. Until then it ran only while a Claude Code session kept it alive, and when that session ended the dock fell back to its demo pictures. Now the Mac starts it at login and brings it back after a crash. The permission to read the ChatGPT, Claude and Grok windows now belongs to one small app made for the job, not to Terminal or to every Python script. A forced crash was back in about 1 second, with the dock live again 2 seconds after the crash. After a full restart of the Mac, the dock went live with nothing started by hand.

![The printed dock in black PLA on my bench mat, beside the dock board and its jumper wires](media/web/photo-01-dock-first-print.webp)

![The base ring with the bottom plate in it, from above: six coin pockets beside the ribbed front strip, and the slot for the dock board's USB-C sockets in the back wall](media/web/photo-02-base-and-bottom-plate.webp)

![The display laid into the screen part from behind, its board between the side walls, with jumper wires running back to the dock board](media/web/photo-03-display-fit-from-behind.webp)

## Step 10 · Sending a to-do to Claude Code, and keeping the rows right

December 4 to 9. Tap a to-do on the dock to open its page, tap Claude Code, and pick a folder: a fresh Scratch folder for that to-do or one of my recent projects. Claude Code starts on it in a new Terminal window. The to-do's row then shows Claude's logo and how the work is going, WORKING, then DONE, and it stays open until it's ticked. Confirmed on the real dock. Every page on the dock now has a Back button, so I can always back out. On an approval it only leaves the page: the request keeps waiting, and nothing is approved or rejected.

On December 5, Codex learned to say when it needs me. When Codex stops to ask Allow or Deny, its row turns to WAITING, "Needs you: <the command>", with the alert sound. I still answer in Codex, and the row goes back to working as soon as I do. After the companion restarts, a long Codex task no longer shows as "Ready" while it is still working. Confirmed on the real dock.

On December 6 I fixed a crash loop. When the Mac went to sleep, the companion's readers for the ChatGPT, Claude and Grok Bot apps crashed every 2 seconds until morning, leaving a 122 MB log. They now notice the broken window, skip that look, keep the rows as they were, and write the problem to the log once. A real 25-minute sleep gave one line per app, then "works again" on wake.

On December 9, ChatGPT came back to the dock. Its December 6 update renamed the message box ("Ask ChatGPT" became "Work with ChatGPT"), and the companion uses that box to tell a chat window apart from a Codex thread, so every ChatGPT chat was being skipped. Both names count now, and a streaming reply no longer shows twice or with doubled spaces. Confirmed on the real dock on December 10: ChatGPT and Codex both show. Codex rows had only been missing because no Codex thread was active; a Codex row leaves after an hour of quiet.

![A to-do sent to Claude Code, with Claude's logo and WORKING in the top right](media/web/sim-16-todo-sent-working.webp)

## Step 9 · A shared to-do list, kept by Jamie

December 4. To-dos now live in one Apple Reminders list, "To-dos", which my phone, Jamie, the companion app and the dock all share. The companion app can list, add and tick to-dos, and agents can add their own.

The dock got a To-dos page next to Agents. Swipe right to see the list, tap a box to tick it off (it ticks on the phone too), swipe left to go back. It was the first time the dock's touch screen worked: swipes and taps reach the app. Changes made on the phone or by Jamie show on the dock within a few seconds.

Jamie, the executive-assistant bot, now keeps the list: she adds what I mention, ticks what's done, and covers it in her 6:30 am brief and an evening wrap. Her changes show on the dock. Her row now shows her working even while her chat is open in Grok Bot, and shows WAITING when a bot needs me.

![A to-do added by Jamie, with its notes, a Back button and "Send to Claude Code"](media/web/sim-15-todo-page.webp)

## Step 8 · The real display, and every agent on it

December 4. I wired the 4" display to the dock board on the breadboard. A safety check caught its touch lines at 4.65 V on 5 V, so it runs on 3.3 V. The touch test and every screen passed on the real display. The dock now talks to the Mac over its USB cable and shows the real sessions as they work. It finds the Mac by itself and reconnects when the app restarts.

Two display faults came up. Coloured stripes took over the real display once rows updated often; the dock now sends pictures to the display through the ESP32's hardware display driver. Rare glitches in the screen's header were the long clock wire ringing: a 100 Ω resistor in that wire, a slower display link and a regular repaint fixed them.

The same day the dock filled up with agents. Codex threads (from the Codex command line and the Codex in the ChatGPT app), ChatGPT chats and Claude chats from the Mac apps joined Claude Code, each going from working to done as it answers. Codex was confirmed on the real dock. A chat I worked in today stays on the dock after I move on; one I only opened shows while it is open. Each session shows the logo of the app it runs in: Claude, ChatGPT and Codex, Cursor, Gemini, Grok and Meta AI. Each row shows the session's automatic title on its small line, and on its large line what the agent is doing, then the start of its reply. The Agents header shows how much of the 5-hour and 7-day Claude limits is used, and today's estimated spend.

Cursor's agent chats came next: working, then done, with the start of Cursor's reply and the chat's own title. Risky terminal commands (deleting, pushing, installing, downloading, deploying) show as "Needs you". Until the controller's keys exist, Cursor asks on screen; then the dock will answer. A chat appears once it gets a message, and one stuck working for 30 minutes turns idle.

Then Grok. Every Grok bot shows on the dock by its name while it is working on something, and leaves when it is done. Jamie, the pinned executive-assistant bot, always has a row: working, done or idle, with the start of her latest reply. Both were confirmed on the real dock.

![Agents screen with each app's logo](media/web/sim-13-agents-app-logos.webp)

![The fix: the clock wire runs through a 100 Ω resistor on the breadboard](media/web/dock-01-clock-wire-resistor.webp)

![My breadboard with the resistor placed between columns 10 and 15](media/web/dock-02-breadboard.webp)

## Step 7 · A fixed-tilt screen and the first printable dock

November 29. I chose the screen that never folds, fixed at 55°, with the controller still detachable. Everything sits solidly inside and no display pins get bent.

The first printable version of the dock, print set v0.1, had a base ring, a screen wedge that prints face-down, a removable back panel that holds the speaker, a bottom plate and four display tabs, with no supports needed. The script checks itself: every part is a closed solid, nothing overlaps, both plates fit the 220 × 220 mm bed. Part sizes still come from listings; this print is there to find the misfits.

Then I asked for the crease lines and tight edges of my reference picture, and for a dock that does not rock back when the screen is tapped with the controller off. A calculation showed the first version rolls over at a firm tap on the top of the screen. **Print set v0.2, the same morning:** that look, printable, with a back that leans to a longer foot, 48 nickels as weights low in the front, the dock board at the back and recesses for rubber feet. Lifting the front now takes about six times the push. It replaces v0.1 as the first print. A printable folding-lid base and lid were also worked out the same morning and were not printed.

On December 8 both plates were sliced in Creality Print. The slicer warned of a floating cantilever, and it was right: two upper screw blocks for the back panel start in mid-air when the screen part lies face down. The script's overhang check only measured surface angles. The screen part now gets supports in those spots, and the model gets fixed in the next revision. Sliced, plate 1 takes 3 h 58 min and 59.5 g, plate 2 2 h 07 min and 40.6 g.

![Print set v0.2](media/web/rev3b-print-v02-01-front.webp)

![See-through side view](media/web/rev3b-print-v02-04-side.webp)

![Print set v0.1, the first printable dock: plainer, and it rolled over at a firm tap](media/web/rev3b-print-01-front.webp)

![Print set v0.2, build plate 1 as laid out in the file: the base ring and the screen part](media/web/rev3b-print-v02-05-plate1.webp)

## Step 6 · First firmware, and the screens in a simulator

November 26. Most of the parts arrived. I plugged the dock board (ESP32-S3 DevKitC-1 N16R8) into the Mac Mini and flashed a hello sketch that reports what the chip really has. **It passes:** 16 MB flash and 8 MB PSRAM, as ordered. A 4 MB PSRAM write/read check passed, and `esptool` read 16 MB from the flash chip itself. Chip: ESP32-S3 rev 2, 2 cores, 240 MHz. Toolchain on the Mac Mini: `arduino-cli` 1.6.0 with the Espressif ESP32 core 4.0.0, with Flash Size = 16 MB and PSRAM = OPI PSRAM. The dock board came with its pins soldered. The second ESP32-S3 board (the controller stand-in) came without pins; its headers need soldering before the controller work.

I wrote the bench test for the 4.0" screen (ST7796S) and its touch layer (FT6336U). It fades the backlight, fills the screen red, green and blue, shows a test card, then asks for a tap in each corner. It compiled but waited for jumper wires, two days out. One pin was added to the plan: the touch reset line on GPIO5.

The app's controls now match the reference. Stick right opens a session, stick left goes back, and only Send confirms an approval. The stick click and the Home filters are gone. Resting the stick on a session brings its window to the front after about half a second. The list shows READY and IDLE sessions, and the detail page shows "Worked for 6m 24s" with the whole last message. The fake device follows the new key map, so it was tried the same day with real Claude Code sessions on the Mac Mini. 66 tests pass.

Then the screens, built with LVGL: the agent list, the detail page, approvals, a voice screen, toasts and a "Disconnected" banner. They run in a window on the Mac, driven by the real companion app, so they could be tried with real sessions before the display was wired. Each row is named after its task, then its project folder. The screens are one library that the simulator and the dock both compile, so the simulator shows what the display will draw. It already compiled for the dock board.

![Simulator: the agent list, one row per session with its status](media/web/sim-01-agents.webp)

![Simulator: an approval request with four choices](media/web/sim-02-approval.webp)

## Step 5 · Rev 3: the joystick block pivots

November 18. I went back through every photo in the chat and everything public about SlashVibe: the site, the Kickstarter page, its FAQ, updates and comments, four demo videos and the press coverage. **The joystick block pivots.** It swings out 90° so your thumb rests on the stick while your fingers stay on the keys. The earlier notes said it didn't; my photo shows it does. Other corrections: the key order is Cancel / Send / Voice, the keys are large plates, the stick has no click, there is a small green button on the block, and the dock has four contacts.

That became a new complete plan and blueprint, rev 3: the pivot on a hollow pin, hinged key plates, position sensing so stick directions are always right, and a controller that only talks to the dock. Nothing already bought is wasted; the one new part is small tactile buttons. A second audit of the build steps added six things earlier shopping lists missed: battery lead connectors, a capacitor kit, a full jumper kit, a USB-C power meter, extra breadboards, and a second data cable.

Then the rev 3 concept model: the whole device in 3D with every part in its place, in eight views (open, block swung out, controller off the dock, closed, two x-ray views, and both halves exploded with labels). The model checks that no two parts overlap with the lid closed, the block in line, and the block swung out. It found five tight spots, listed in the blueprint. The main one: the display's pins were taller than the room behind it in the lid. **Decision:** the lid grows from 10 to 13 mm and the display's pins are bent flat. The device is about 35 mm tall when closed.

The same day I mocked up an option, rev 3b, where the screen never folds: it sits in a rigid wedge at 60°, with the same base, the same controller and the same footprint. It removes the hinge, the wires that flex across it, the lid magnets and the pin bending, and gives up closing flat. Not chosen then: the folding lid stayed the plan until November 29.

![Rev 3 concept: docked, screen open](media/web/rev3-02-device-open.webp)

![Rev 3 x-ray](media/web/rev3-05-xray.webp)

![Rev 3 layout drawing](media/web/rev3-01-layout.webp)

![Folding lid and fixed tilt](media/web/rev3b-01-compare.webp)

## Step 4 · Approving Claude Code from a stand-in device

November 11. The companion app became a proper package. It has protocol v1, a Wi-Fi WebSocket transport, the state store, the key map for every screen, and a view builder that sends the dock only what changed. USB packet framing (COBS) was written and tested then, so the USB path only needed the serial port code when the dock arrived. `tools/fake_device.py` is a terminal stand-in for the dock and controller. It speaks the same protocol the real hardware will: arrow keys = stick, `c` / `v` / `s` = Cancel / Voice / Send. 28 automated tests covered the protocol, framing, screens, the handshake, heartbeat timeout, and duplicate-press protection. I also added a handoff file, updated after every step, so the plan survives any chat reset.

**First live approval.** A real Claude Code session asked for permission to run a Bash command. The fake device showed the Approval screen, one press of Approve let it run, and the command wrote its file. Claude Code status flows in through its hooks: working (with the current tool), waiting, done, error. The app sends them to a local hook server on `127.0.0.1:8766`. Approvals use the `PermissionRequest` hook, with Approve / Approve for session / Reject / Ask in terminal. If the device is off, you don't answer within 120 s, or Claude Code hangs up, it falls back to the normal terminal prompt. `python -m companion install-hooks` / `uninstall-hooks` edit `~/.claude/settings.json`; they back the file up first and never touch your other hooks, and `doctor` checks the setup. Send on Home/Detail brings that session's terminal tab to the front (macOS: Terminal and iTerm2 by tab, other apps by name). The v0 `main.py` became `platforms/claude_code/managed.py`, and it no longer skips permissions. 45 automated tests, including every approval path end to end.

Then the full test on the Mac Mini, with a real Claude Code session, the companion app and the fake device in three Terminal windows. **Works:** live status and LED; Approve (Claude Code's own menu closes by itself and shows "Allowed by PermissionRequest hook"); Reject (Claude doesn't retry); Ask in terminal (the normal prompt answers as usual); Send brings the session's window to the front with no macOS permission prompt; a direct curl to the hook server. I also fixed a test that failed every time on the M4: it checked the LED a moment before the device had received it. **Three issues found:**

1. "Approve for session" also switched Claude Code to "accept edits on", because it applied every suggestion Claude Code offered, including a mode change.
2. In interactive mode Claude Code shows its own permission menu while our hook waits, and the first answer wins. Answering in the terminal left a stale Approval screen on the device for 2 minutes.
3. With the companion app off, Claude Code still worked but printed `hook error: connect ECONNREFUSED 127.0.0.1:8766` on most events.

The fixes, the same day:

- **Silent when the app is off.** Every Claude Code hook now runs a small script instead of Claude Code's built-in web hook. When the companion app isn't running, nothing shows in Claude Code. Checked live: 0 error lines.
- **Answer in either place.** If you answer in the terminal, the device clears the question as soon as the session moves on, instead of 2 minutes later.
- **"Approve for session" never changes Claude Code's mode.** It only adds the permission rule, for this session only.
- Status updates run in the background, so Claude Code never waits for the companion app. Late arrivals are put back in order.

54 automated tests. Rechecked on the Mac Mini: all three fixes work there.

## Step 3 · Rev 2: a dock and a detachable controller, and the code plan

November 11. I studied SlashVibe's live Kickstarter: its controller is one rigid bar (3 keys and a stick at one end) that charges through magnetic contacts on the dock. We copied that layout, with a concept model and renders of rev 2 and no part collisions. I added a USB data path (the dock's native USB, controller to dock over ESP-NOW) next to Wi-Fi; both get built and timed head to head. I planned a voice pipeline (local Whisper on the M4, Claude cleanup, a personal dictionary, Send/Cancel) and platform plug-ins: Claude Code first (hooks for status and approvals), then Cursor, the chat apps, and the cloud agents. I fixed the rev 1 pin map: I2S was on GPIO35–37, which the N16R8's octal PSRAM uses. And I organized the repo as a physical-product project: a parts list with order status, a decision log, and folders for wiring, printing, firmware, tests and web images.

Then the software architecture: three programs (companion app, dock firmware, controller firmware), one protocol over USB, Wi-Fi and ESP-NOW, a screen-by-screen button map, the voice pipeline, and the platform plug-in contract. Claude Code approvals would use its `PermissionRequest` hook: the companion app holds the request until you press a key, and if the device is off, Claude Code falls back to its normal prompt. The build order put four milestones (fake device, Claude Code plug-in, voice on the Mac mic, UI simulator) before any hardware arrived.

| Docked, open | Controller off the dock |
|---|---|
| ![Rev 2: dock and controller, docked and open](media/web/rev2-01-docked-open.webp) | ![Rev 2: controller lifted off the dock, showing the charging contacts](media/web/rev2-02-controller-off-dock.webp) |

![Rev 2 exploded controller](media/web/rev2-05-exploded-controller.webp)

## Step 2 · Rev 1: a clamshell, then the pivot

November 9. I wrote a parametric CadQuery clamshell. It checks fit automatically: part overlaps, how far the lid swings (137°), and joystick tilt clearance. The checks showed the PS2 joystick forced a 24 mm-thick base, so I swapped it for a low-profile Joy-Con-style stick. Then I decided to drop the clamshell for a desk dock with a detachable controller, closer to the final v1.

Every revision kept its renders. Rev 1 was a clamshell, rev 2 split it into a dock and a detachable controller, and rev 3 added the pivoting joystick block before the screen was fixed in place.

| Rev 1 | Rev 2 | Rev 3 |
|---|---|---|
| ![Rev 1: the clamshell, open](media/web/rev1-01-clamshell-open.webp) | ![Rev 2: dock and controller, docked and open](media/web/rev2-01-docked-open.webp) | ![Rev 3: docked, screen open](media/web/rev3-02-device-open.webp) |

## Step 1 · The spec, and a companion app that runs Claude Code

November 7 and 8. The first spec: a physical controller for AI coding agents, inspired by SlashVibe (since superseded). A day later the Python companion app received a task over WebSocket, ran Claude Code, and streamed tool and done events back. Tested on Windows. Parts were ordered from AliExpress, keeb.io and Amazon, with a soldering station and multimeter for the bench, and I created the repo.
