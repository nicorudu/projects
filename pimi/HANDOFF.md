# Handoff — Pimi

Updated 2026-12-15. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** Pimi for any creator: it finds topics in your niche, writes the script, records you with a teleprompter (or takes an upload) and edits every take in one of seven looks. You approve the topic, the script and the final reel.
- **Status.** Building: desktop demo out; waitlist open at pimivideo.com
- **Public.** The waitlist site [pimivideo.com](https://pimivideo.com) and the 40-second desktop demo in `media/web/`.
- **Repositories.**
  - Private `nicorudu/pimi-app`: the version for creators. This folder follows it.
  - Private `nicorudu/pimi`: my own version, which made my Shorts. It is no longer the source of this folder.
  - Public `nicorudu/projects`, folder `pimi/`: this write-up and pictures of the real app. No source.

## 2. Rules

1. **This folder describes the version for creators.** My own version stays private and is only mentioned as where Pimi started.
2. **Don't run the old sync tool.** `tools/sync-portfolio.mjs` in `nicorudu/pimi` copied that version's write-up here and would put it back.
3. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
4. **No secrets, prices or plans here.** No keys, no pricing, no unbuilt features. Only what pimivideo.com or the app already shows.
5. **Keep the status line the same** in `showcase.json`, this page and the top-level README.

## 3. Refreshing the pictures

- **`pimi-desktop-demo.mp4`** is the desktop demo, re-encoded for the web (H.264, 1080p, 40 s). `showcase.json` lists its SHA-256: change both together.
- **`pimi-cover.webp`** is the demo's cover, used as the hero and the video's poster.
- **`app-01-topics.webp` to `app-06-ready.webp`** are stills from the demo, one per step.
- **`pimi-01-brand.webp`** and the three `mascot-*.webp` poses are the shared brand art.
