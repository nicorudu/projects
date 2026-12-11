# Pimi

Pimi is my studio sidekick: a desktop app that runs my short-form video pipeline. It finds topics, writes the scripts, edits the reels and prepares the post, and I press buttons instead of typing into a chat. Under the hood it is a UI in front of Claude Code. Every button hands Claude Code the same request I used to type, with the same skills, memory and tools on my PC, and the screens are drawn from the files that work already produces. Inside the app the assistant goes by Pimi, powered by Claude.

![The pipeline board in Pimi: every reel as a frame, grouped by what it needs next, with the Pimi mascot saying five reels are ready to post](media/web/app-01-pipeline.webp)

The first reel I finished through Pimi went from the HeyGen export to "Ready to post" in 19 minutes, without one question to me: import, transcript, timing, build, check, frame review, render, loudness, keyword DM, thumbnail to my phone folder, index. The export had white bars instead of black, which the import had never seen. The run noticed it in the frames, taught the import script to look for bars on the inverted picture too, and imported again.

![The Finish step of a reel: one frame per beat, the same frames Pimi checked before rendering, next to the finished 40-second video](media/web/app-03-finish.webp)

## Why I'm building this

I make short videos about AI tools. The whole pipeline (last-30-days topic research, scripts in a fixed house style, real screenshots, a HeyGen avatar take, the edit, captions and the comment-keyword DM) grew up as one long conversation with Claude Code. It works, and I didn't want to lose any of it. But a chat is a poor control room: with fifteen reels in different stages I was scrolling to find out what was ready to record and what was ready to post.

So the process stayed exactly where it was, in a Claude Code skill, and Pimi became the room around it: a board that shows every reel as a frame, one page per reel that walks Script → Record → Finish → Post, and a panel where I can watch the work and answer when it needs me.

It is a personal tool, built for one person and one pipeline (the NicoRudu.AI reels). It runs on my own Claude Code login, on my own machine.

## Status

Building: runs my real pipeline end to end; topic research, scripting and finishing a reel tested through the app

| Area | State |
|---|---|
| App | First version runs my real pipeline ([build log](BUILDLOG.md)) |
| Tested live | Topic research, scripting and finishing a reel, end to end through the app |
| Not tested yet | The keyword-DM buttons; asking for a thumbnail; the notification toggle |
| Record | The HeyGen export is still dropped in on the Record step. Recording through the HeyGen API is designed in [ARCHITECTURE.md](ARCHITECTURE.md), not built yet |
| Look | Midnight and coral, with the Pimi logo and mascot |
| Platform | Windows 11, Node 20+, Claude Code signed in |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md) · [Architecture](ARCHITECTURE.md)

The code and design system are in a private repository. This folder holds the write-up and screenshots of the real app.

## What it looks like

**See every reel at once.** The board at the top of this page is the home screen: every reel as a 9:16 frame, grouped by what it needs next, with the groups waiting on me first.

**Read the script before I record it.** The Script step shows the text to paste into HeyGen, with its word count and length, and what is on screen in each beat. I can copy it, edit it by hand, or ask for changes.

![The Script step: the HeyGen script, 126 words, about 41 seconds, and the seven beats with what is on screen in each](media/web/app-02-script.webp)

**Get the post ready.** The Post step has the caption, the thumbnail (the cover for the profile grid) with its two lines, the pre-post checklist, the keyword DM and Mark as posted.

![The Post step: the caption with a Copy caption button, the thumbnail with its two lines and a box to ask for changes, and the finished reel](media/web/app-04-post.webp)

**Meet Pimi.** The coral twin arches are the body and the two dots of the logo are the eyes. Each pose of the mascot has one job.

![The Pimi logo above the mascot in its three poses](media/web/pimi-01-brand.webp)

| Magnifying glass | Clapperboard | Wink and thumbs-up |
|---|---|---|
| ![Pimi with a magnifying glass](media/web/mascot-search.webp) | ![Pimi with a clapperboard](media/web/mascot-clapper.webp) | ![Pimi winking with a thumbs-up](media/web/mascot-thumbs.webp) |
| Research is running; nothing has run yet | A script is ready to film | A reel is rendered and ready to post |

The eyes on their own are the "I'm on it" signal: they look around while a job runs, look up when Pimi needs me, and wink when it is done.

## How it works

```mermaid
flowchart LR
    ME["Me<br/>buttons and answers"]
    subgraph pc["My PC"]
        subgraph app["Pimi app"]
            UI["Screens<br/>Preact, no build step"]
            SRV["Local server<br/>127.0.0.1 only"]
            MS["milestones<br/>ticks from real commands"]
        end
        CC["Claude Code<br/>through the Agent SDK"]
        SK["nicorudu-reels skill<br/>+ last30days, humanizer,<br/>create-viral-content, HyperFrames"]
        WS[("Content workspace<br/>INDEX.md + one folder per reel")]
    end
    WEB["Open web<br/>research + screenshots"]
    HG["HeyGen<br/>avatar video"]
    FC["FewChat<br/>keyword DMs"]
    ME <--> UI
    UI <--> SRV
    SRV --> CC
    CC --> SK
    SK --> WS
    CC -. "every tool call" .-> MS
    SRV -. "re-reads the files" .-> WS
    SK <--> WEB
    HG -. "export, dropped in on Record" .-> WS
    SK --> FC
```

**The rule that shapes everything: the process lives in the skill, not in the app.** The pipeline grew up as one long chat with Claude Code, and the steps are written down once, in my reel skill. A hosted page couldn't run FFmpeg, HyperFrames, the research scripts or the DM tool on my machine, and with one skill there is one way to do each step. So Pimi never does a step itself. Each button sends the request I would have typed, the skill decides how the work gets done, and a chat and the app produce the same reel.

The whole system, from the skills underneath to a day's batch of reels, is in [ARCHITECTURE.md](ARCHITECTURE.md). I built the app in seven steps.

### Step 1: a button becomes a Claude Code run

```mermaid
flowchart LR
    BTN["A button<br/>or the ask box"] --> PR["prompts.mjs<br/>the request I would have typed<br/>+ APP_CONTEXT"]
    PR --> RM["agent.mjs · RunManager<br/>3 runs at once, the rest queue"]
    RM --> Q["Agent SDK query<br/>claude_code preset, all skills,<br/>my chats' working folder"]
    Q <--> CC["Claude Code<br/>my sign-in, no API key"]
    Q -. "canUseTool" .-> AP["Approvals and questions<br/>wait in the app"]
    RM --> LOG[("data/runs<br/>one thread per run")]
```

- **One session per button press.** `@anthropic-ai/claude-agent-sdk` with the Claude Code system prompt, my user settings and all skills, plus a short note about where it is running. Runs start in the same working folder as my Claude Code chats, so they share their memory.
- **My sign-in, no keys.** It never uses an API key from the environment. The repository holds none.
- **Lean by default.** Runs load only the pipeline's tools. Loading every connector made each run start about four times heavier on usage.
- **Approvals.** Three modes, chosen on first run: Claude Code's auto mode, ask before commands, or ask before everything. Anything that needs me shows up in the thread panel and as a banner, and the run waits. Replying in a finished thread resumes the same session.

### Step 2: files are the state

```mermaid
flowchart LR
    IDX[("reels/INDEX.md<br/>one row per reel")] --> WS["workspace.mjs<br/>readIndex · scanReelFolder"]
    RF[("reels/NN-slug/<br/>SCRIPT.md · reel.json · GUIDE.md<br/>POST.md · out/")] --> WS
    TOP[("data/topics<br/>ranked topics as JSON")] --> WS
    WS --> STG["Stage from the files<br/>scripted · recorded · rendered · posted"]
    STG --> API["server/index.mjs<br/>API for the screens"]
```

- **The app keeps no copy of the content.** Scripts, beats, captions, guides and renders are read from the reel folders every time, so work done in a chat shows up here too, and the other way round.
- **A reel's stage comes from what exists.** A script and a beat plan mean scripted, a video in the reel folder means recorded, a render means rendered. "Mark as posted" writes `posted <date>` into the index, and Hold writes `on hold: <reason>`.
- **One small addition to the skill.** The ranked topics land as a small JSON file, because the Topics screen needs them as a list. That is the only place the process was told where to put a result.
- **Reel numbers are reserved** when several scripts start at once, so two runs never take the same one.

### Step 3: progress from evidence

```mermaid
flowchart LR
    CC["A Claude Code run"] -- "every tool call" --> MS["milestones.mjs<br/>matchSteps"]
    MS --> T["topics<br/>last30days, data/topics"]
    MS --> S["script<br/>new-reel.mjs, ffmpeg crop,<br/>SCRIPT.md to INDEX.md"]
    MS --> F["finish<br/>import-clip.mjs, build.mjs,<br/>hyperframes check, snapshot,<br/>render, audio"]
    T --> CL["Checklist ticks<br/>in the app"]
    S --> CL
    F --> CL
```

- **Claude is never asked to report progress.** The checklists tick by watching the commands the skill already runs.
- **A step that never happened stays unticked**, so the list can't claim work that wasn't done.
- **Only real changes count.** Listing or testing a DM automation doesn't tick "Set up the keyword DM"; only a command that creates or updates one does.

### Step 4: the screens

```mermaid
flowchart LR
    SRV["server/index.mjs<br/>127.0.0.1, own page only"] -- "server-sent events" --> ST["store.js"]
    ST --> PL["pipeline.js<br/>the board"]
    ST --> TP["topics.js"]
    ST --> RL["reel.js<br/>Script · Record · Finish · Post"]
    ST --> TH["thread.js<br/>live runs, approvals"]
    RL -- "changes carry the x-pimi header" --> SRV
```

Each screen replaces something I used to say in chat:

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

### Step 5: a name, a face and a colour

```mermaid
flowchart LR
    SRC[("brand/source<br/>logo and mascot as supplied")] --> PY["tools/brand.py<br/>traces the logo,<br/>cuts out the poses"]
    PY --> LP[("logo-paths.json<br/>+ mascot poses")]
    LP --> BA["tools/brand-assets.mjs"]
    BA --> OUT["web/app/brand.js<br/>+ app icons"]
    OUT --> STAMP["serveWithIconStamp<br/>icon links get a hash"]
    LP --> BC["tools/brand-card.mjs"]
    BC --> CARD["the brand card<br/>in media/web"]
```

- **Content Machine became Pimi.** The supplied logo was traced into vector paths, so the mark and wordmark stay sharp at any size.
- **Midnight and coral.** Coral is for Pimi and the next action. Mint, amber and a pinker red carry done, "needs you" and errors. Reel frames keep their own ivory and green, because they are content, not chrome.
- **The window shows the right icon.** The app window is an Edge window, and Edge remembers a window's icon by its address for days. The server adds a stamp of the icon file to the icon links, so a new logo gets a new address.

### Step 6: every reel gets its cover

```mermaid
flowchart LR
    SK["Reel skill<br/>two lines, the name on top,<br/>two icons into reel.json"] --> TM["thumbnail.mjs<br/>in the reel template"]
    TM --> PNG[("out/NN-slug-thumbnail.png")]
    TM -. "run again after a render" .-> PH["Phone folder"]
    PNG --> WS["workspace.mjs<br/>cover · coverText"]
    WS --> TP["reel.js · ThumbnailPanel<br/>on the Post step"]
    TP -- "change box" --> PR["prompts.mjs<br/>thumbnailPrompt"]
    PR --> SK
```

- **The profile grid is the shop window.** Every reel now gets the same kind of cover: my face, the tool's logo, two short lines.
- **In the process, not in the app.** The skill writes the lines, and one script in the reel template draws the cover with the browser already on the PC, so nothing new is installed.
- **The app only shows it and passes requests on.** The Post step shows the thumbnail next to what it says, with a button to reveal the file and a box to say what should change.

### Step 7: finishing a reel through the app

```mermaid
flowchart LR
    EX["HeyGen export<br/>dropped in on Record"] --> FP["finishPrompt<br/>Here's the HeyGen video"]
    FP --> IM["import-clip.mjs<br/>crop bars, key the green,<br/>voice to -16 LUFS, transcribe"]
    IM --> TI["Fix the transcript,<br/>time the motion in reel.json"]
    TI --> B["build.mjs<br/>+ layout check"]
    B --> SN["Frame review<br/>one snapshot per beat"]
    SN --> R["Render + loudness<br/>-16 to -14 LUFS"]
    R --> DM["Keyword DM<br/>in FewChat"]
    DM --> TH["thumbnail.mjs<br/>cover to the phone folder"]
    TH --> IX[("INDEX.md<br/>rendered")]
```

- **One press, the whole finish.** The Finish button sends the export to the skill's finish phase and the checklist follows each command.
- **It took 19 minutes the first time**, with approvals on auto, and showed five faults that were fixed the same day (see the [build log](BUILDLOG.md)).
- **A fix is one more box.** "My head is cut off in beat 2" starts a run that rebuilds, checks the frames and renders again.

Next, Record becomes a phase of the skill: the script goes to HeyGen through its API after I approve it, and I approve each reel before it posts. That design, with its three checkpoints, is in [ARCHITECTURE.md](ARCHITECTURE.md).

## Design boards

The system board shows the five layers, from the skills up to the app, with the services outside the PC. The batch board shows a day of reels in three lanes with the three points where I decide. Both draw the full setup in [ARCHITECTURE.md](ARCHITECTURE.md), with HeyGen connected through its API.

| The whole system | A day's batch |
|---|---|
| ![Pimi's architecture in five layers: me, the Pimi app, the Claude Code engine, the skills, and the workspace folders, with Instagram, FewChat, the open web and the HeyGen API outside the PC](media/web/architecture-system.svg) | ![A day's batch in three lanes: Pimi finds topics, I pick three, Pimi scripts them, I approve the scripts, Pimi records and finishes each, I approve the reels, then I post by hand and FewChat answers the keyword comments](media/web/architecture-batch.svg) |

## How well it works

These are from live runs through the app, recorded in the build log.

| Measure | Result |
|---|---|
| First reel finished through the app, HeyGen export to "Ready to post" | 19 minutes, no question to me |
| Faults that first finish showed | 5, all fixed the same day |
| Topic research run | 5 ranked topics with evidence, keywords and cautions; it flagged overlap with two existing reels on its own |
| Script run | A full reel: 133 words, 8 beats, 5 real screenshots, DM guide, caption, index row. It dropped a claim it couldn't verify |
| Claude usage, one research or one script run | About 6–7% of a 5-hour window |
| Every connector loaded vs. pipeline tools only | Each run started about four times heavier |
| Thumbnail script | Covers drawn for fifteen reels, plus a sheet that shows them the way the grid will |

## Limits

- **Personal tool.** One person, one pipeline, Windows 11, my own Claude Code login on my own machine.
- **Record is still by hand.** I drop the HeyGen export in on the Record step. The HeyGen API call, the script and reel approvals and the `ready` status from [ARCHITECTURE.md](ARCHITECTURE.md) aren't in the skill or the app yet.
- **Not tested yet.** The keyword-DM buttons, asking for a thumbnail through the app (a live run costs usage), and the notification toggle. Research and scripting weren't re-run after the restyle, which changed names, colours and screens, not the run logic.
- **Ticks can be early.** A checklist line ticks when its command starts, so render and loudness can show as done while the render is still running in the background. The index step is matched loosely, because the row is sometimes added with a shell one-liner.
- **One reel per press.** Finish handles one reel at a time; there is no "Finish all" yet.
- **Live runs cost usage.** Every button press is a real Claude Code run, and it uses my Claude usage.
- **Local only.** The server listens on 127.0.0.1, rejects requests from other sites, and only serves files from the content workspace, the research archive and its own data folder. Reels, scripts, HeyGen exports and renders stay in the content workspace, never in a repository.

## Built with

Node.js · Claude Agent SDK · Claude Code · Preact + htm · marked · DOMPurify · server-sent events · HyperFrames · FFmpeg · Python (brand tracing) · Playwright (screenshots). Services: HeyGen, FewChat, Instagram. Skills: nicorudu-reels, last30days, humanizer, create-viral-content, HyperFrames, media-use.

## Layout

```
pimi/
├── README.md          this page
├── ARCHITECTURE.md    the whole system, from the skills to a day's batch
├── HANDOFF.md         where it stands and what's next
├── BUILDLOG.md        build steps, newest first
├── showcase.json      short summary for the portfolio site (nicorueda.com)
└── media/web/         app screenshots, brand card, mascot poses, two architecture diagrams
```
