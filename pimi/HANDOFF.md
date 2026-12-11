# Handoff — Pimi

Updated 2026-12-11. Read this first, then the [README](README.md) and the [architecture](ARCHITECTURE.md).

## 1. Where it stands

- **What it is.** A local desktop app that puts a UI in front of Claude Code for my short-video pipeline. Every button sends Claude Code the request I used to type, with the same skills, memory and sign-in.
- **Status.** Building: runs my real pipeline end to end; topic research, scripting and finishing a reel tested through the app
- **What works.** Topic research, scripting, and finishing a reel from a HeyGen export to "Ready to post" in 19 minutes, plus approvals, questions, follow-ups and uploads.
- **Not tested yet.** The keyword-DM buttons, asking for a thumbnail, and the notification toggle.
- **Not built yet.** Recording through the HeyGen API, the script and reel approvals and the `ready` status that [ARCHITECTURE.md](ARCHITECTURE.md) describes. Today the export is still dropped in on the Record step.
- **Two repositories.**
  - Private `nicorudu/pimi`: the working home, with the code and the design system.
  - Public `nicorudu/projects`, folder `pimi/`: this write-up and screenshots of the real app. No source.

## 2. Next

1. A second finished reel, checking that every progress line ticks at the right moment and that the frame review shows.
2. Try a thumbnail change and the keyword-DM buttons once each.
3. Turn on Windows notifications and check them with a short run.
4. Record as a phase of the skill, through the HeyGen API, with my approval of each script before any credits are spent and of each reel before it posts.
5. A finished reel made through Pimi, linked here and in the README as the walkthrough.
6. Idea noted, not started: "Finish all", for when I hand over several HeyGen videos at once. Today the app finishes one reel per button press.

## 3. Rules

1. **The process lives in the reel skill.** The app never does a step itself; it sends the request I would have typed.
2. **Files are the state.** The app reads the reel index and reel folders and keeps no copy.
3. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, this page and the top-level README the same.
4. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
5. **No secrets or raw data here.** No content, run history or keys in this folder, and no HeyGen account details, avatar or voice ids, or social account tokens. Screenshots go in `media/web/` as WebP files and are retaken when a screen changes.

## 4. Refreshing the pictures

- **`app-01-pipeline.webp` to `app-04-post.webp`** are screenshots of the running app, taken with `tools/shot.mjs` in the private repo and saved as WebP. They show my face and the titles of reels that are not posted yet. Retake them when a screen changes.
- **`pimi-01-brand.webp`** is the brand card made by `tools/brand-card.mjs` from the traced logo and the mascot poses.
- **`mascot-search.webp`, `mascot-clapper.webp`, `mascot-thumbs.webp`** are the three mascot poses with their soft-white sticker edge, cut out of the supplied artwork by `tools/brand.py`.
- **`architecture-system.svg` and `architecture-batch.svg`** were drawn for [ARCHITECTURE.md](ARCHITECTURE.md) in Pimi's colours and checked by rendering them in Chrome. They show the full setup, with HeyGen through its API. The README redraws the app as built in Mermaid.
- **The sync tool.** `tools/sync-portfolio.mjs` in the private repo copies `showcase.json`, `ARCHITECTURE.md`, `BUILDLOG.md` and `media/web/` into this folder. The README and this page are written by hand. The build log and `showcase.json` here were restructured into build steps on 2026-12-11: copy them back into the private repo before the next sync, or the sync will overwrite them.
