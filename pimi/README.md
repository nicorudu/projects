# Pimi

Pimi is my studio sidekick: a desktop app that runs my short-form video pipeline. It finds topics, writes the scripts, edits the reels and prepares the post, and I press buttons instead of typing into a chat.

![The pipeline board in Pimi: every reel as a frame, grouped by what it needs next](media/web/app-01-pipeline.webp)

Under the hood it is a UI in front of Claude Code. Every button hands Claude Code the same request I used to type, with the same skills, memory and tools on my PC, and the screens are drawn from the files that work already produces. Inside the app the assistant goes by Pimi, powered by Claude.

It is a personal tool, built for one person and one pipeline (the NicoRudu.AI reels). It runs on my own Claude Code login, on my own machine.

## Why I'm building this

I make short videos about AI tools. The whole pipeline (last-30-days topic research, scripts in a fixed house style, real screenshots, a HeyGen avatar take, the edit, captions and the comment-keyword DM) grew up as one long conversation with Claude Code. It works, and I didn't want to lose any of it. But a chat is a poor control room: with fifteen reels in different stages I was scrolling to find out what was ready to record and what was ready to post.

So the process stayed exactly where it was, in a Claude Code skill, and Pimi became the room around it: a board that shows every reel as a frame, one page per reel that walks Script → Record → Finish → Post, and a panel where I can watch the work and answer when it needs me.

## Status: building

| Area | State |
|---|---|
| App | First version runs my real pipeline ([build log](BUILDLOG.md)) |
| Tested live | Topic research and scripting, end to end through the app |
| Not tested yet | Finishing a reel from a HeyGen export through the app; the keyword-DM buttons; asking for a thumbnail |
| Look | Midnight and coral, with the Pimi logo and mascot ([design system](DESIGN.md)) |
| Platform | Windows 11, Node 20+, Claude Code signed in |

**Picking the project up?** Start with the [handoff](HANDOFF.md): where it stands, what's next, rules and key facts.

**Follow along:** [Build log](BUILDLOG.md) · [Design system](DESIGN.md) · [Handoff](HANDOFF.md)

## What each screen does

| Screen | In chat I would have said | What happens |
|---|---|---|
| **Topics → Find topics** | "I need new topics" | Phase 1 of the skill. Ranked topics appear as a list; tick the ones to script. |
| **Topics → Script my own idea / a video / the shelf** | "Script a reel about…", "I added a video to Topics to Film" | Phase 2, one run per reel, several at once. |
| **Reel → Script** | "Make the hook punchier" | Read and copy the HeyGen text, edit it by hand, or ask for changes. |
| **Reel → Record** | "Here's the HeyGen video" | Drop the export (or save it in the reel folder), then Finish this reel: Phase 3. |
| **Reel → Finish** | "My head is cut off in beat 2" | Live progress, the frame review, the final video, and a box for feedback that triggers a fix and re-render. |
| **Reel → Post** | "Give me a new test code", "change the thumbnail" | Caption, the thumbnail (the cover for the profile grid), the pre-post checklist, the keyword DM, and Mark as posted. |
| **House style** | "Tweak the look" | The locked reel style, the playbook, the skill itself, and a box for style changes. |
| **The box at the bottom** | anything else | A free-form request, exactly like a chat. |
| **Activity** | | Every run, with its full thread. Reply in a thread to carry it on. |

Approvals and questions show up in the thread panel and as a banner, and the run waits until I answer.

One reel, three of its steps:

| Script | Finish | Post |
|---|---|---|
| ![The Script step: the text to paste into HeyGen, and what is on screen in each beat](media/web/app-02-script.webp) | ![The Finish step: one frame per beat, as checked before rendering, and the finished video](media/web/app-03-finish.webp) | ![The Post step: the caption, the thumbnail with its two lines, and the finished reel](media/web/app-04-post.webp) |

## Pimi, the mascot

The coral twin arches are the body and the two dots of the logo are the eyes. Each pose has one job:

| Pose | File | Where |
|---|---|---|
| Magnifying glass | `web/assets/pimi-search.png` | Research is running; nothing has run yet |
| Clapperboard | `web/assets/pimi-clapper.png` | A script is ready to film (Record step, pipeline) |
| Wink and thumbs-up | `web/assets/pimi-thumbs.png` | A reel is rendered and ready to post |

The eyes on their own are the "I'm on it" signal: they look around while a job runs, look up when Pimi needs me, and wink when it is done.

## How it works

```
button ─► local server ─► Claude Code (Agent SDK) ─► the reel skill and its tools ─► files in the content workspace
                │                                                                          │
                └────────────── live activity, approvals, questions ◄────────── screens re-read the files
```

- **Engine.** `@anthropic-ai/claude-agent-sdk` with the Claude Code system prompt, user settings, all skills, and the same working folder as my Claude Code chats, so runs share their memory. One session per button press. It never uses an API key from the environment.
- **The process lives in a skill, not in the app.** The reel skill (topics → script → finish) and the skills it calls (last30days, humanizer, create-viral-content, HyperFrames) are unchanged. `server/prompts.mjs` holds only thin wrappers, and `server/milestones.mjs` ticks progress by watching the commands the skill already runs.
- **Files are the state.** The app keeps no copy of the content. Scripts, beats, captions, guides and renders are read from the reel folders every time, so work done in a chat shows up here too, and the other way round.
- **Approvals.** Three modes, chosen on first run: Claude Code's auto mode, ask before commands, or ask before everything. Anything that needs me waits in the app.
- **Local only.** The server listens on 127.0.0.1, rejects requests from other sites, and only serves files from the content workspace, the research archive and its own data folder.

## Layout

```
pimi/
├── README.md            this page
├── HANDOFF.md           where it stands, what's next, rules — updated after every step
├── BUILDLOG.md          dated progress entries, newest first
├── DESIGN.md            the design system: palette, type, how Pimi appears in the interface
├── showcase.json        short summary for the portfolio site (nicorudu.com)
├── Pimi.vbs             launcher: starts the server hidden and opens the app window
├── start.cmd            the same with a visible console
├── server/
│   ├── index.mjs        web server on 127.0.0.1:4317, API, file serving, uploads
│   ├── workspace.mjs    reads the reel index and each reel folder
│   ├── agent.mjs        runs Claude Code through the Agent SDK, one session per job
│   ├── prompts.mjs      what each button says to Claude Code, and the Pimi persona
│   ├── milestones.mjs   progress checklists
│   └── config.mjs       settings (stored in data/config.json)
├── web/                 the UI: Preact + htm, no build step
│   ├── app/             pages, the thread panel, the store, the logo as vector paths
│   ├── assets/          icon and mascot poses
│   └── styles.css       colours are the tokens at the top
├── brand/               the artwork as supplied, the traced logo, mascot poses without the sticker edge
├── tools/               screenshots for checking the UI, and the scripts that build the brand assets
├── scripts/             creates the Desktop and Start-menu shortcuts
├── media/web/           images for the website and posts
└── data/                run history, research results, settings (local only, never committed)
```

## Start it

Double-click **Pimi** on the Desktop or in the Start menu. It opens in its own window.

- Closing the window leaves it running, so a render keeps going. Open it again from the shortcut.
- It shuts itself down after 20 idle minutes. **Settings → Quit** stops it at once.
- After an update, an open window reloads itself the next time Pimi starts.
- First time on a machine: `npm install` in this folder, then `powershell -ExecutionPolicy Bypass -File scripts\install-shortcuts.ps1`.

## Working on the app

- **Server changes** (`server/*.mjs`) need a restart: Settings → Quit, then the shortcut. **UI changes** (`web/`) only need the window reloaded with Ctrl+R.
- **Check the UI:** `node tools/shot.mjs <name> <route>` saves a full-resolution screenshot to `data/shots/` using the installed Chrome. It starts no Claude job, so it costs no usage. Options are at the top of the file.
- **The screenshots on this page** are made the same way (1440 px wide), then saved as WebP in `media/web/` with `ffmpeg -i <shot>.png -quality 88 media/web/app-NN-<screen>.webp`. Retake them when a screen changes.
- **Brand assets:** the artwork as supplied is in `brand/source/`. `tools/brand.py` traces the logo and cuts out the mascot poses; `tools/brand-assets.mjs` rebuilds `web/app/brand.js` and the icons.
- **Live runs cost Claude usage.** One research run or one script run used roughly 6–7% of a 5-hour window when measured. Test the UI with screenshots, and real jobs sparingly.
- **Changing the process:** edit the reel skill, not the app. Touch `server/prompts.mjs` only if a button should ask for something different, and `server/milestones.mjs` if a step in the skill gets a new command.

## Conventions

- **Dates** are `YYYY-MM-DD` everywhere.
- **No content, media or run history in the repo.** Reels, scripts, HeyGen exports and renders stay in the content workspace; `data/` stays local.
- **No keys.** The app has none: it signs in through Claude Code.
- **Every milestone** gets a build log entry and an update to `showcase.json`, so the website stays current.

## Troubleshooting

- **A run fails immediately with a sign-in message:** open Claude Code once and sign in, then try again.
- **Health check shows something missing:** Settings lists what and where it expected it.
- **Port 4317 is taken:** set `PIMI_PORT` before starting, or change `port` in `data/config.json`.
- **Folder moved:** quit Pimi first, move it, then run `scripts\install-shortcuts.ps1` again.
- **Update the engine:** `npm update @anthropic-ai/claude-agent-sdk` in this folder.
