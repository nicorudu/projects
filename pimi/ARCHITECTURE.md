# Pimi: how the whole system fits together

This page covers the whole system behind my reels. It starts with the single-purpose skills at the bottom, then the reel skill I built on top of them, the folders that hold my references and every reel, the engine, and the app I press buttons in. It ends with a normal day: a batch of reels from topic research to posting.

HeyGen is connected through its API on the Premium plan, so the avatar videos are made from inside Pimi. Nothing gets downloaded from HeyGen's website and dropped into the app by hand.

![Pimi's architecture in five layers: me, the Pimi app, the Claude Code engine, the skills, and the workspace folders, with Instagram, FewChat, the open web and the HeyGen API outside the PC](media/web/architecture-system.svg)

## The short version

| Layer | What it is | Its job |
|---|---|---|
| Building-block skills | last30days, humanizer, create-viral-content, HyperFrames, media-use | One craft each: research, plain writing, hooks and captions, video, media and HeyGen |
| The reel skill | `nicorudu-reels`, my own skill | The process: which block runs when, in what order, under which rules |
| The workspace | The `NicoRudu.AI` folders | Taste (reference reels, breakdowns, the locked style) and state (the reel log and one folder per reel) |
| The engine | Claude Code, driven through the Agent SDK | Runs the skill with my sign-in, my memory and my tools |
| Pimi | A local app on my PC | Turns each step into a button, shows every reel, and stops where I have a say |

Four services sit outside the PC: HeyGen makes the avatar video, the open web is where research and screenshots come from, FewChat sends the keyword DMs, and Instagram is where the reels go.

Two rules hold it together:

- **The process lives in one skill.** Pimi never does a step itself. Each button sends Claude Code the request I would have typed in a chat, and the skill decides how the work gets done. A chat and the app produce the same reel.
- **Files are the state.** Every script, beat plan, caption and render is a file in the reel's folder, and the reel log says where each reel stands. The app keeps no copy, so what it shows is always what is on disk.

## 1. The building blocks

Before there was a reel skill, there were single-purpose skills installed in Claude Code. Each one does one thing well and knows nothing about reels.

| Skill | What it does | Where a reel uses it |
|---|---|---|
| **last30days** | Finds what Reddit, X, YouTube, TikTok, Instagram and GitHub said about a topic in the last 30 days, with numbers and links | Finding topics |
| **create-viral-content** | Hooks, titles and captions written for each platform | The hook and the Instagram caption |
| **humanizer** | Rewrites text that reads as machine-written | Every script before it is final |
| **hyperframes** and **hyperframes-cli** | HTML that renders to video, plus the tools around it: capture a web page, transcribe, check a layout, take frame snapshots, render, measure loudness | Screenshots, the edit, the render |
| **media-use** | Gets or makes media for a HyperFrames video, including HeyGen avatar videos, voices and transcripts | Making the avatar video |

One more tool sits beside them: **rea-video**, which takes a reel apart shot by shot (timeline, captions, sound, rhythm). It only comes out when I add a new reference reel (section 3).

On their own, these blocks don't make a reel. Something has to say which one runs when, what its output has to look like, and what counts as done.

## 2. The reel skill: `nicorudu-reels`

`nicorudu-reels` is the skill I wrote to put the blocks to work in one fixed order. It is one file, `SKILL.md` in Claude Code's skills folder, and it is the only place the process is written down. It holds:

- **Where things live:** the workspace, the template, the reel log, the playbook, the research archive and the face shots.
- **The environment:** the shell setup every command needs (FFmpeg, yt-dlp and the HyperFrames command line).
- **The phases,** each as numbered steps.
- **The rules:** the word count, the shape of a script, the truth rule (every claim must be checkable on screen or in the research), the DM length limit, and lessons from earlier reels, such as keeping keyword pops sparse.

Claude Code loads it whenever I ask for anything about a reel ("new topics", "script reel X", "make the thumbnail"), whether that comes from a chat or from a button in Pimi. With one skill there is one way to do each step, and every reel comes out the same shape.

### The phases

| Phase | Starts from | Uses | Produces |
|---|---|---|---|
| **1. Topics** | "I need new topics" | last30days, the reel log, the playbook | Five ranked topics. Each has a hook, the evidence, the free tool to show, the comment keyword, what the DM sends and the proof visual. Then it stops so I can pick. |
| **2. Script** | A picked topic, my own idea, or a video in Topics to Film | HyperFrames capture, FFmpeg, humanizer, create-viral-content, the template | A reel folder with `SCRIPT.md` (110 to 140 words), `reel.json` (the beat plan), real screenshots, `GUIDE.md` (what the DM sends), `POST.md` (the caption), the thumbnail, and a row in the reel log |
| **3. Record** | My OK on the script | media-use, which calls HeyGen | The avatar video: my HeyGen avatar and voice reading the script, saved in the reel folder |
| **4. Finish** | The avatar video | The template, HyperFrames, FewChat | The MP4 at delivery quality and loudness, the keyword DM live, the thumbnail on my phone, and the reel log set to `rendered` |
| **Thumbnail** | "Make the thumbnail" or "change the thumbnail" | The template's thumbnail maker | `out/NN-slug-thumbnail.png`, at any stage |
| **Style change** | "Tweak the look" | The template | A change to the locked style, and the list of reels that would need a rebuild to pick it up |

### Phase 3: Record

Record is a normal step like the others:

1. The skill reads the paste-ready block in `SCRIPT.md` word for word. Numbers and acronyms are already spelled out for the voice ("seventy-six thousand", "A I") because Phase 2 writes them that way.
2. It asks HeyGen for the video through media-use, with my avatar look and my voice. Their ids are written once in the template (`reel-template/heygen.json`), so every reel has the same presenter:

   ```bash
   $H media-use generate --type avatar --avatar <my look id> --voice <my voice id> \
     --script "<the paste-ready text>" --aspect 9:16 --out heygen/NN-slug.mp4
   ```

3. It waits for the job and saves the MP4 in the reel's `heygen` folder, which is where Pimi looks for avatar videos.

Two things protect the credits. Record only starts after I approve the script, so a script I would have thrown out never costs anything. And media-use gives each paid call a key made from what it asks for: sending the same request again picks up the same job instead of paying twice, and every job is logged in the reel's `.hyperframes/heygen-jobs.jsonl`. A new take with different words is a new request, and it only happens when I ask for one.

The video comes back in the same frame and against the same green backdrop as the exports I used to download, so Phase 4's import takes it as it is. A reel I film myself skips Record: the clip goes into the reel folder and Finish starts from there.

### Phase 4: Finish

1. **Import** (`import-clip.mjs`) crops the bars, keys the green backdrop into a head-and-shoulders cut-out for the face card, sets the voice to -16 LUFS, and transcribes it.
2. **Fix the transcript** where a word was misheard, and check that each beat's first words match what was said.
3. **Time the motion to the words,** so each zoom, ring and counter lands on the word that names the thing.
4. **Build** the scenes from `reel.json` (`build.mjs`) and run HyperFrames' **layout check**.
5. **Look at the frames** before rendering: one snapshot per beat, plus the call to action.
6. **Render** at delivery quality and **confirm the loudness**: -16 to -14 LUFS, true peak at -1 dB or lower.
7. **Set up the keyword DM** in FewChat (section 7).
8. **Draw the thumbnail again,** which now also copies it to my phone folder, and set the reel log to `rendered`.

The first reel finished through Pimi took 19 minutes from avatar video to rendered reel, without a single question to me.

## 3. The workspace: taste and state in folders

Everything the skill reads and writes lives in one folder, `NicoRudu.AI`, synced with OneDrive. The research archive sits next to it. The folders hold two kinds of thing: taste, meaning what my reels should look and sound like, and state, meaning where each reel is.

| Folder or file | Kind | What goes in | Who reads it |
|---|---|---|---|
| `Reference Videos - Reels\` | Taste | Reels I want to learn from | rea-video, once per new reference |
| `Breakdowns\<id>\` | Taste | One shot-by-shot breakdown per reference, ending in a `style_spec.md` | The playbook |
| `CONTENT-PLAYBOOK.md` | Taste | What works and why: the formula, the two reference styles, my recording setup, the reel template, what is hot right now | Phases 1 and 2 |
| `reel-template\` | Taste | The locked house style (`STYLE.md`), the scene generator, the import, the thumbnail maker and its kit (face cut-outs, icons, font), sound effects and music | Every phase |
| `Profile Photo\` and the face-shot folder | Taste | My profile photo for the DM pop-up, and the face shots the thumbnails are cut from | The template |
| `Topics to Film\` | State | Videos whose topic I want to cover in my own style | Phase 2, "script from a video" |
| `reels\INDEX.md` | State | One row per reel (number, folder, topic, keyword, status, date), plus the idea shelf | Every phase, and Pimi's board |
| `reels\NN-slug\` | State | One folder per reel (see below) | Every phase, and Pimi's reel page |
| `Last30Days\` | State | Every research run, kept | Phase 1 |

### How a favourite video becomes house style

This is how the look was built in the first place, and how it keeps growing:

1. **Save the reel** in `Reference Videos - Reels\`.
2. **Break it down** with rea-video. The timeline, captions, sound, rhythm, transcript, a storyboard and contact sheets go into `Breakdowns\<id>\`.
3. **Review it by eye.** A review agent reads the breakdown against a fixed brief (`Breakdowns\_review_brief.md`) and writes `style_spec.md`: the script structure, shot mix, captions, graphics, pacing and sound, plus five to eight rules worth copying. The frames are always checked by eye, because without a vision model rea-video labels real camera footage as AI video.
4. **Fold it into the playbook.** `CONTENT-PLAYBOOK.md` collects what all the references have in common and where they differ.
5. **Change the locked style only on purpose.** If a new reference changes what my reels should look like, the change goes into `reel-template` (`STYLE.md`, `build.mjs`, the `reel.json` defaults), and every reel made after that picks it up.

The first seven references, from two creators in my niche, gave the house style its shape: a graph-paper canvas, my face as a cut-out in a selection-box frame, captions of one to three words with green pills on the key words, a sound on every change, and an ending of "comment KEYWORD" with a DM pop-up. I take their structure and pacing. Their footage, faces and voices stay theirs.

### Inside a reel folder

`new-reel.mjs` copies the template into `reels\NN-slug\`, and the phases fill it in:

| File | Written in | What it is |
|---|---|---|
| `SCRIPT.md` | Phase 2 | The paste-ready text, the beat table and the pre-post checklist |
| `reel.json` | Phase 2, re-timed in Phase 4 | The keyword, the pill words, the beats (layout, card, focus, extras) and the thumbnail block |
| `assets\shots\` | Phase 2 | Real screenshots, cropped, each one checked by eye |
| `GUIDE.md` | Phase 2 | What the keyword DM sends |
| `POST.md` | Phase 2 | The caption and the posting checklist |
| `heygen\NN-slug.mp4` | Phase 3 | The avatar video |
| `assets\face.mp4`, `face-card.webm`, `voice.mp3`, `transcript.json` | Phase 4 | The imported take, the cut-out, the voice and the word timings |
| `out\NN-slug.mp4` | Phase 4 | The finished reel |
| `out\NN-slug-thumbnail.png` | Phase 2, drawn again in Phase 4 | The cover for the profile grid |

## 4. The engine: Claude Code through the Agent SDK

Pimi has no AI of its own. It drives Claude Code, the same Claude Code I use in chats, through Anthropic's Agent SDK (`@anthropic-ai/claude-agent-sdk`).

- **One run per button press.** Each press starts one Claude Code session with the Claude Code system prompt, my user settings and all my skills, plus a short note about where it is running.
- **Same folder, same memory.** Runs start in the same working folder as my Claude Code chats, so they share the memory notes. Something I told Claude in a chat holds in the app, and the other way round.
- **My sign-in, no keys.** Runs use my Claude Code login. The app never takes an API key from the environment, and the repository holds none. The HeyGen sign-in lives with the HyperFrames command line on the PC, also outside the repository.
- **Three at a time.** Up to three runs go at once and the rest wait in a queue. When several reels are scripted together, Pimi reserves their numbers first so two runs never take the same one.
- **Lean by default.** Runs load only the tools the pipeline needs. Loading every connector made each run start about four times heavier.
- **Questions come to the app.** When a run needs an approval or a decision, it shows up in the app as buttons and the run waits. I choose how much needs approval: Claude Code's auto mode, ask before commands, or ask before everything.
- **Follow-ups pick up the same session.** Replying in a finished run's thread resumes it.

## 5. Pimi: the app

Pimi is a small local web app that opens in its own window. Its server listens only on 127.0.0.1 (port 4317) and refuses requests from other sites.

| Part | Job |
|---|---|
| **Screens** (Preact, no build step) | The pipeline board, Topics, one page per reel, House style, Activity, Settings, and an ask box on every page |
| **prompts** | What each button says to Claude Code. Deliberately thin: the request I would have typed, plus the few facts the app knows, such as the reserved reel number and file paths |
| **agent** | Starts and streams runs, queues them, and holds approvals and questions until I answer |
| **milestones** | Ticks each step's checklist by watching the commands the skill already runs (`new-reel.mjs`, the HeyGen call, `import-clip.mjs`, `build.mjs`, the HyperFrames check, snapshot and render). Claude is never asked to report progress, so a step that didn't happen can't show as done |
| **workspace** | Reads the reel log and every reel folder from disk, every time |

### What each screen is for

| Screen | What I do there |
|---|---|
| **Pipeline board** | See every reel as a 9:16 frame, grouped by what it needs next. The groups waiting on me come first |
| **Topics** | Find topics and tick the ones to make, or start from my own idea, a video in Topics to Film, or the idea shelf |
| **Reel → Script** | Read the script, edit it by hand, ask for changes, approve it |
| **Reel → Record** | Follow the HeyGen job and watch the avatar video when it lands |
| **Reel → Finish** | Live progress, the frame review, the finished video, and a box for fixes that sets off a re-render |
| **Reel → Post** | Approve the reel, then the caption, the cover, the posting checklist, the keyword DM and Mark as posted |
| **House style** | The locked style, the playbook, the skill itself, and a box for style changes |
| **Activity** | Every run with its full thread; replying carries it on |

### How a reel moves

Pimi works out each reel's stage from its files and its row in the reel log:

| Stage | How Pimi knows | Waiting on |
|---|---|---|
| Scripted | `SCRIPT.md` and `reel.json` exist | Me: approve the script |
| Recording | Its Record run is live | HeyGen |
| Recorded | `heygen\NN-slug.mp4` exists | Finish, which starts by itself |
| Rendered | `out\NN-slug.mp4` exists | Me: approve the reel |
| Ready to post | The log says `ready` | Me: post it |
| Posted | The log says `posted <date>` | Nothing |
| On hold | The log says `on hold: <reason>` | Me, when I'm ready |

## 6. A day's batch, start to finish

![A day's batch in three lanes: Pimi finds topics, I pick three, Pimi scripts them at once, I approve the scripts, Pimi records each with HeyGen and finishes it, I approve the reels or send a fix back, then I post by hand and FewChat answers the keyword comments](media/web/architecture-batch.svg)

A day of reels is one batch with three checkpoints where I decide. Everything between them runs on its own. The example makes three reels, which is how many runs Pimi lets go at once.

**Find topics (Pimi).** I press Find topics. One run does Phase 1: it reads the reel log so nothing repeats, runs last30days on my niche and on the creators I follow when I tick them, and writes the ranked topics to a small file that the Topics screen is drawn from.

**Checkpoint 1: pick.** I tick three topics. Any of them can be swapped for my own idea, a video I dropped into Topics to Film, or something from the idea shelf.

**Script (Pimi, three runs at once).** Each run does Phase 2 for one reel. It checks every fact on the real page, captures and crops the screenshots, writes the script and gives it a humanizer pass, plans the beats, writes the guide and the caption, draws the thumbnail and adds a row to the log. Each run ends with a short report: the word count, the beats, the screenshots, and every fact it dropped or couldn't verify.

**Checkpoint 2: approve the scripts.** The board shows the three scripts waiting for me. For each one I approve it, ask for a change, or put it on hold. A change starts a run that edits the script and keeps the rest of the reel in line with it. No HeyGen credits are spent before this point.

**Record and Finish (Pimi, one run per approved reel).** Approving a script starts its production run. Phase 3 sends the script to HeyGen and waits for the avatar video. Phase 4 then finishes the reel: import, transcript, timing, build, check, frame review, render, loudness, keyword DM, and the cover to my phone. Finish takes about 15 to 20 minutes per reel, on top of HeyGen's time.

**Checkpoint 3: approve the reels.** I watch each finished reel in Pimi, and Approve marks it `ready`. If something is off ("my head is cut off in beat 2"), I write it in the box, and a fix run re-times, rebuilds, looks at the frames again and renders it again.

**Post (me).** On Instagram I upload the MP4 with the caption from `POST.md`, set the cover from my phone folder and turn on the AI-generated label. Then Mark as posted in Pimi writes `posted <date>` into the log.

Claude usage is the budget to plan a batch around: one research run or one script run each used about 6 to 7% of a 5-hour window when measured.

## 7. After posting: the keyword loop

Every reel ends with "Comment KEYWORD, and I'll send you <thing>." FewChat answers those comments. It is an open-source Instagram DM tool that runs on my own Cloudflare account through Instagram's official API.

1. During Finish, the skill writes a flow for the reel's keyword: a teaser message with a "Send it" button, then a short version of `GUIDE.md` with a link button. Instagram limits a message with a button to 640 characters, so the skill's report says what the short version leaves out.
2. It publishes the flow with FewChat's command-line tool and gets a test code I can send from a second account to check it.
3. When a viewer comments the keyword, Instagram's webhook reaches FewChat, which sends the DM in about a second.

## 8. What keeps it consistent

- **One process, written once.** The steps live in the reel skill. The app, a chat and a batch all run the same steps.
- **A locked look.** The reel style and the thumbnail style are fixed in the template and only change when I ask, with `STYLE.md` updated in the same change.
- **The files are the state.** The reel log and the reel folders are the only record. Pimi reads them every time and keeps no copy.
- **Real proof only.** Every screenshot is of the real page, and every claim has to be checkable on screen or in the research. Facts that can't be verified are dropped and named in the report.
- **I decide at three points.** I pick the topics, approve the script and approve the reel. Approvals and questions in between come to the app and wait for me.
- **Credits only after a yes.** HeyGen runs after the script is approved, and a repeated request reuses the same job.
- **Progress from evidence.** Checklists tick from commands that actually ran, never from what Claude says it did.

## 9. Changing things later

| To… | Change | Leave alone |
|---|---|---|
| Learn from a new favourite reel | `Reference Videos - Reels\`, a new breakdown, the playbook, and the template only if the look should change | The app |
| Change how a step is done | The reel skill | The app |
| Change the look of every reel | `reel-template` (`STYLE.md`, `build.mjs`, the defaults) | Single reel folders |
| Change the presenter's look or voice | The ids in `reel-template/heygen.json` | The scripts |
| Add a button or change what one asks | Pimi's prompts, plus a checklist line in milestones if the skill runs a new command | The skill's steps |
| Show a new file on a screen | Pimi's workspace reader | The skill |

More about the app itself: [README](README.md) · [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)
