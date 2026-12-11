# Handoff — RuedaTV

Updated 2026-12-11. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** Our living room TV's own home screen, built on the open-source Free My TV launcher: the week's shared calendar, the weather, a sketch square fed from a phone, a reminders card, an app dock, and an intro when the TV turns on.
- **Status.** In use every day on our TV.
- **What works.** The web home screen on a Google TV stick, light and dark with the sun; the intro on the TV's HDMI-CEC power-on report; sketches and reminders through a Cloudflare Worker on our own account; private links kept on the TV with `tools/send_key.py`; a privacy check before every commit and on every push; and a setup guide (`RUEDATV.md`) that installs it with Claude Code.
- **Two repositories.**
  - Private `nicorudu/ruedatv`: the working home, with the full history. The old fork `nicorudu/free-my-tv` left the Free My TV fork network and is private too, archived as a snapshot.
  - Public `nicorudu/projects`, folder `ruedatv/`: this write-up. No source.

## 2. Next

- **Screenshots.** This folder has none yet. Take two or three of the home screen with nothing private on it (no calendar entries, names or real sketches), for example with the sketch square empty and a calendar that holds only made-up events. Save them in `media/web/` as `.webp` and set `hero` in `showcase.json`.
- **The install link.** `RUEDATV.md`'s install prompt points at `github.com/nicorudu/free-my-tv`, which is now private and archived. Decide where people install from before sharing the setup guide further, and check that [nicorueda.com/ruedatv](https://nicorueda.com/ruedatv) still shows the setup page.

## 3. Rules

1. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, this page and the top-level README the same.
2. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
3. **No calendar links, tokens, names, addresses or photos of the home** in this folder.
4. **No secrets or raw data here.** No sketch relay address, no IP addresses, no `.env` values. This folder holds the write-up only.
5. **Credit Free My TV.** RuedaTV is built on [Free My TV](https://github.com/simbasjungles/free-my-tv) by simbasjungles (MIT). Describe RuedaTV's own parts and credit the rest.

## 4. Refreshing the pictures

There are no pictures in this folder yet. The video thumbnail in the README is loaded from YouTube (`https://i.ytimg.com/vi/8oNfE3YpHss/maxresdefault.jpg`) and changes if the video's thumbnail changes. When screenshots are added, note here where each one came from and what was hidden.
