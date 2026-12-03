# Build log — Pimi

Newest first. Each entry covers what changed, why, and what it showed.

---

## 2026-12-03 — The whole system on one page
- **[ARCHITECTURE.md](ARCHITECTURE.md)** walks through everything behind the reels, bottom to top: the single-purpose skills, the reel skill that puts them in order, the folders where reference reels turn into the house style, the engine, the app, and a day's batch from topic research to posting.
- **Two diagrams** in `media/web/`: the five layers with the services outside the PC (`architecture-system.svg`), and a day's batch in three lanes with its three checkpoints (`architecture-batch.svg`). Both are SVG in Pimi's colours, checked by rendering them in Chrome.
- It describes the full setup with HeyGen connected through its API on the Premium plan: Record becomes a phase of the skill, and I approve each script before any credits are spent and each reel before it posts.

## 2026-11-28 — The first reel finished through the app
- **It worked end to end.** One reel went from a HeyGen export to "Ready to post" in 19 minutes with no question to me: import, transcript, timing, build, check, frame review, render, loudness, keyword DM, thumbnail to my phone folder, index.
- **A surprise it handled itself.** The export had white bars instead of black, so the first import kept the bars and made no cut-out. The run noticed it in the frames, taught the import script to look for bars on the inverted picture too, and imported again.
- **What the run showed, fixed the same day:**
  - The Finish step showed no frame review when a review was split into two contact sheets.
  - Three checklist lines were off: transcript and timing stayed unticked when done with a script, and the keyword DM ticked on a mere listing. Replaying the real run through the new rules ticks every line at the right moment.
  - The Finish button said "About five minutes". It now says 15.
  - Reels scripted earlier still carried the old import script. They have the fixed one now, and the skill checks for it before importing.
  - The skill allowed 1,000 characters for the DM; the DM tool refuses more than 640 with a button.
- **Known limit:** a checklist line ticks when its command starts, so render and loudness can show as done while the render is still running in the background.

## 2026-11-28 — A bigger logo in the icon, the pipeline as the site picture, one more tick
- **Icon.** The mark now fills 80% of its tile instead of 66%, so it reads at taskbar and title-bar size. `tools/brand-assets.mjs` rebuilt the icon files. The window picked the new icon up by itself (the stamp from the entry below), and the shortcuts were refreshed.
- **Site.** The main picture for Pimi in `showcase.json` is now the pipeline board instead of the logo card.
- **Finish checklist.** A new line, "Copy the thumbnail to the phone folder", ticks when the skill runs its thumbnail script again after the render. Not seen live yet: no reel has been finished through the app.

## 2026-11-28 — Screenshots of the app
- The README and the site data now show the app itself: the pipeline board, and the Script, Finish and Post steps of one reel.
- They are taken from the running app with `tools/shot.mjs` and saved as WebP in `media/web/`. Retake them when a screen changes.

## 2026-11-28 — The window shows the right icon
- **What was wrong.** After the rename, the title bar and the taskbar still showed the old green icon, although every icon file was the new one. The app window is an Edge window, and Edge remembers a window's icon by its address for days.
- **The fix.** The server now adds a stamp of the icon file to the icon links in the page and in the manifest. A new logo gets a new address, so it shows up the next time the window loads.
- **Checked** on the real window: the title bar, the taskbar, and a fresh start from the shortcut. The Desktop and Start-menu shortcuts were already right.

## 2026-11-28 — Thumbnails: every reel gets its cover
- **Why.** The profile grid is the shop window. The covers used to be whatever frame the video opened on; now every reel gets the same kind of cover: my face, the tool's logo, two short lines.
- **In the process, not in the app.** The reel skill has a new step after the caption. It writes two lines, the name on top and two icons into the reel's data file, and one script in the reel template draws the cover. The script uses the browser already on the PC, so nothing new is installed.
- **In the app.** The Post step shows the thumbnail next to what it says, with a button to reveal the file and a box to say what should change. The scripting checklist ticks "Make the thumbnail" when it sees the script run. As always, the app only sends the request and the skill does the work.
- **Checked:** the script itself (covers for fifteen reels, and a sheet that shows them the way the grid will), the new checklist steps, and the Post screen. **Not tested:** asking for a thumbnail through the app, because a live run costs usage.

## 2026-11-28 — Saved to GitHub, tools and source art moved into the project
- **Two homes.** A private repo holds the working copy; this folder in the portfolio repo is a snapshot of it.
- **Nothing left in temp folders.** The logo and mascot artwork as supplied is in `brand/source/`. The scripts that build the assets (`tools/brand.py`, `tools/brand-assets.mjs`) and take UI screenshots (`tools/shot.mjs`) are in `tools/`.
- **The logo is now rebuilt straight from the source files**, which gives a cleaner trace than the first pass. Rebuilding from source reproduces exactly what the app uses.
- Next: the first real "finish a reel" run through the app. See the [handoff](HANDOFF.md).

## 2026-11-28 — Renamed to Pimi: new look, logo, mascot and persona
- **Name.** Content Machine became Pimi everywhere: window, launcher, shortcuts, folder.
- **Persona.** Inside the app the assistant goes by Pimi, powered by Claude. Asked who it was, it answered: "I'm Pimi, your studio sidekick, powered by Claude and running through Claude Code on your PC." Labels that describe the real engine (sign-in, usage, model) still say Claude.
- **Look.** Midnight workspace, slate panels, electric coral for Pimi and the next action, soft white for words. Three state colours on top: mint for done, amber for "needs you", and a pinker red for errors so a failure never reads as the brand coral. Headings moved to Poppins, which matches the round shapes of the wordmark. Reel frames keep their own ivory and green, because they are content, not chrome.
- **Logo.** The supplied artwork was traced into vector paths, so the twin-arch mark and the wordmark stay sharp at any size. The app icon is the mark on a midnight tile.
- **Mascot.** Three poses, one job each: magnifying glass while research runs, clapperboard when a script is ready to film, wink and thumbs-up when a reel is ready to post. The dark outline and arms vanish on midnight, so each pose got a soft-white sticker edge.
- **Pimi's eyes.** The two dots of the logo are the activity signal: they look around while a job runs, look up when Pimi needs me, and wink when it is done.
- **An open window now reloads itself** when the app restarts after an update.

## 2026-11-28 — First version works end to end (as "Content Machine")
- **The decision: a standalone local app, not a hosted page.** A hosted page can't run FFmpeg, HyperFrames, the research scripts or the DM tool on my machine. A local app that drives Claude Code keeps all of it, with the same skill, memory and sign-in as the chats.
- **The process was not rewritten.** Each button sends the request I would have typed. The only addition is where to put a result a screen needs (the ranked topics as a small JSON file).
- **Built:** a pipeline board of 9:16 frames grouped by what's next; Topics (research, pick, script several at once, or start from my own idea, a reference video or the idea shelf); a page per reel with Script → Record → Finish → Post; a live thread panel with approvals and questions answered in place; an ask box on every page; House style; Settings with a health check.
- **Progress without asking for it.** The checklists tick by watching the commands the skill already runs, so a step that never happened stays unticked.
- **Tested live through the app:**
  - Topic research: 5 ranked topics with evidence, keywords and cautions. It flagged overlap with two existing reels on its own.
  - Scripting: the top topic became a full reel (133 words, 8 beats, 5 real screenshots, DM guide, caption, index row). It dropped a claim it couldn't verify.
  - The mechanics: approvals, questions, stop, a follow-up in a finished thread, background tasks (how renders run), uploads, the desktop launcher.
- **Not tested:** finishing a reel from a HeyGen export, and the keyword-DM buttons.
- **Measured:** loading every connector made each run start about four times heavier on usage, so the default loads the pipeline's tools only.
