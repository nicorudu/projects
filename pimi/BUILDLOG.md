# Build log — Pimi

Newest first, one entry per build step.

## Step 6 · The whole system on one page

*2026-12-03.* [ARCHITECTURE.md](ARCHITECTURE.md) walks through everything behind the reels, bottom to top: the single-purpose skills, the reel skill that puts them in order, the folders where reference reels turn into the house style, the engine, the app, and a day's batch from topic research to posting.

It comes with two diagrams in `media/web/`: the five layers with the services outside the PC (`architecture-system.svg`), and a day's batch in three lanes with its three checkpoints (`architecture-batch.svg`). Both are SVG in Pimi's colours, checked by rendering them in Chrome. The page describes the full setup with HeyGen connected through its API on the Premium plan: Record becomes a phase of the skill, and I approve each script before any credits are spent and each reel before it posts.

![Pimi's five layers, from the single-purpose skills up to the app, with the services outside the PC](media/web/architecture-system.svg)

## Step 5 · The first reel finished through the app

*2026-11-28.* It worked end to end. One reel went from a HeyGen export to "Ready to post" in 19 minutes with no question to me: import, transcript, timing, build, check, frame review, render, loudness, keyword DM, thumbnail to my phone folder, index.

A surprise it handled itself: the export had white bars instead of black, so the first import kept the bars and made no cut-out. The run noticed it in the frames, taught the import script to look for bars on the inverted picture too, and imported again.

What the run showed, fixed the same day:

- The Finish step showed no frame review when a review was split into two contact sheets.
- Three checklist lines were off: transcript and timing stayed unticked when done with a script, and the keyword DM ticked on a mere listing. Replaying the real run through the new rules ticks every line at the right moment.
- The Finish button said "About five minutes". It now says 15.
- Reels scripted earlier still carried the old import script. They have the fixed one now, and the skill checks for it before importing.
- The skill allowed 1,000 characters for the DM; the DM tool refuses more than 640 with a button.

Known limit: a checklist line ticks when its command starts, so render and loudness can show as done while the render is still running in the background.

![The Finish step: one frame per beat, as checked before rendering, and the finished video](media/web/app-03-finish.webp)

## Step 4 · Every reel gets its cover

*2026-11-28.* The profile grid is the shop window. The covers used to be whatever frame the video opened on; now every reel gets the same kind of cover: my face, the tool's logo, two short lines.

It lives in the process, not in the app. The reel skill has a new step after the caption: it writes two lines, the name on top and two icons into the reel's data file, and one script in the reel template draws the cover. The script uses the browser already on the PC, so nothing new is installed. In the app, the Post step shows the thumbnail next to what it says, with a button to reveal the file and a box to say what should change. The scripting checklist ticks "Make the thumbnail" when it sees the script run. As always, the app only sends the request and the skill does the work.

Later the same day the finish checklist got one more line, "Copy the thumbnail to the phone folder", which ticks when the skill runs its thumbnail script again after the render. At the time it hadn't been seen live, because no reel had been finished through the app yet.

Checked: the script itself (covers for fifteen reels, and a sheet that shows them the way the grid will), the new checklist steps, and the Post screen. Not tested: asking for a thumbnail through the app, because a live run costs usage.

![The Post step: the caption, the thumbnail with its two lines, and the finished reel](media/web/app-04-post.webp)

## Step 3 · Two homes, and pictures of the real app

*2026-11-28.* Saved to GitHub with two homes: a private repo holds the working copy, and this folder in the portfolio repo is a snapshot of it. Nothing is left in temp folders. The logo and mascot artwork as supplied is in `brand/source/`. The scripts that build the assets (`tools/brand.py`, `tools/brand-assets.mjs`) and take UI screenshots (`tools/shot.mjs`) are in `tools/`. The logo is now rebuilt straight from the source files, which gives a cleaner trace than the first pass, and rebuilding from source reproduces exactly what the app uses.

The README and the site data now show the app itself: the pipeline board, and the Script, Finish and Post steps of one reel. They are taken from the running app with `tools/shot.mjs` and saved as WebP in `media/web/`, and get retaken when a screen changes. The main picture for Pimi in `showcase.json` became the pipeline board instead of the logo card.

The next step after this one was the first real "finish a reel" run through the app.

![The Script step: the text to paste into HeyGen, and what is on screen in each beat](media/web/app-02-script.webp)

## Step 2 · A name, a face and a colour

*2026-11-28.* Content Machine became Pimi everywhere: window, launcher, shortcuts, folder.

- **Persona.** Inside the app the assistant goes by Pimi, powered by Claude. Asked who it was, it answered: "I'm Pimi, your studio sidekick, powered by Claude and running through Claude Code on your PC." Labels that describe the real engine (sign-in, usage, model) still say Claude.
- **Look.** Midnight workspace, slate panels, electric coral for Pimi and the next action, soft white for words. Three state colours on top: mint for done, amber for "needs you", and a pinker red for errors so a failure never reads as the brand coral. Headings moved to Poppins, which matches the round shapes of the wordmark. Reel frames keep their own ivory and green, because they are content, not chrome.
- **Logo.** The supplied artwork was traced into vector paths, so the twin-arch mark and the wordmark stay sharp at any size. The app icon is the mark on a midnight tile.
- **Mascot.** Three poses, one job each: magnifying glass while research runs, clapperboard when a script is ready to film, wink and thumbs-up when a reel is ready to post. The dark outline and arms vanish on midnight, so each pose got a soft-white sticker edge.
- **Pimi's eyes.** The two dots of the logo are the activity signal: they look around while a job runs, look up when Pimi needs me, and wink when it is done.
- **Reload.** An open window now reloads itself when the app restarts after an update.

After the rename, the title bar and the taskbar still showed the old green icon, although every icon file was the new one. The app window is an Edge window, and Edge remembers a window's icon by its address for days. The server now adds a stamp of the icon file to the icon links in the page and in the manifest, so a new logo gets a new address and shows up the next time the window loads. I checked it on the real window: the title bar, the taskbar, and a fresh start from the shortcut. The Desktop and Start-menu shortcuts were already right.

Then a bigger logo in the icon: the mark now fills 80% of its tile instead of 66%, so it reads at taskbar and title-bar size. `tools/brand-assets.mjs` rebuilt the icon files, the window picked up the new icon by itself thanks to the stamp, and the shortcuts were refreshed.

![The Pimi logo above the mascot in its three poses](media/web/pimi-01-brand.webp)

## Step 1 · A control room for the pipeline

*2026-11-28.* The first version worked end to end, still named "Content Machine".

The decision was a standalone local app, not a hosted page. A hosted page can't run FFmpeg, HyperFrames, the research scripts or the DM tool on my machine. A local app that drives Claude Code keeps all of it, with the same skill, memory and sign-in as the chats. The process was not rewritten: each button sends the request I would have typed. The only addition is where to put a result a screen needs (the ranked topics as a small JSON file).

Built: a pipeline board of 9:16 frames grouped by what's next; Topics (research, pick, script several at once, or start from my own idea, a reference video or the idea shelf); a page per reel with Script → Record → Finish → Post; a live thread panel with approvals and questions answered in place; an ask box on every page; House style; Settings with a health check. Progress comes without asking for it: the checklists tick by watching the commands the skill already runs, so a step that never happened stays unticked.

Tested live through the app:

- Topic research: 5 ranked topics with evidence, keywords and cautions. It flagged overlap with two existing reels on its own.
- Scripting: the top topic became a full reel (133 words, 8 beats, 5 real screenshots, DM guide, caption, index row). It dropped a claim it couldn't verify.
- The mechanics: approvals, questions, stop, a follow-up in a finished thread, background tasks (how renders run), uploads, the desktop launcher.

Not tested then: finishing a reel from a HeyGen export, and the keyword-DM buttons. Measured: loading every connector made each run start about four times heavier on usage, so the default loads the pipeline's tools only.

![The pipeline board in Pimi: every reel as a frame, grouped by what it needs next](media/web/app-01-pipeline.webp)
