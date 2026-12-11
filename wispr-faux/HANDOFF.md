# Handoff — Wispr Faux

Updated 2026-12-11. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** Push-to-talk dictation for the Mac, with on-device Whisper transcription and local stumble cleanup, plus a Windows version.
- **Status.** In daily use: steps 1–6 of the plan done; a week of real use to find what needs fixing.
- **What works.** Hold Control, speak, release: Whisper large-v3 turbo on the Neural Engine, release to pasted text in 1.2–1.7 s for 12–27 s dictations. Stumble cleanup with Qwen3 1.7B on the Mac (22 of 25 bench cases, about 0.55 s), behind a guard that only lets it remove words. Lists and emails laid out, Spanish and French detected. Clipboard-safe paste, password-field protection, history of the last 100 transcripts. Installed in /Applications, opens at login, relaunches after a crash. A C#/.NET Windows version with the same features.
- **Two repositories.**
  - Private `nicorudu/wispr-faux`: the working home, with the Mac and Windows code, the build plan and the benchmarks.
  - Public `nicorudu/projects`, folder `wispr-faux/`: this write-up and recorded results. No source.

## 2. Next

1. Finish a week of daily use and fix what comes up.
2. Keyboard shortcuts to paste or copy the last transcript.
3. Transcribe while speaking, so long dictations don't wait for the whole transcription after release.
4. **Pictures for this folder.** Screenshots of the status pill (*Listening* with the level meter), the menu bar menu (*Recent*, *Paste Last Transcript*), Settings → Clean up stumbles with a *Test* result, and the Windows tray menu. Set the first as `hero` in `showcase.json`.
5. **Later, from the plan.** A history window, a custom dictionary and vocabulary, start and stop sounds, a mic picker on the Mac, and a per-app opt-out list.

## 3. Rules

1. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, this page and the top-level README the same.
2. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
3. **No secrets or raw data here.** No source, audio, transcripts or keys in this folder.

## 4. Refreshing the pictures

There are no pictures yet: the private repository has no screenshots, and the README's diagrams are Mermaid drawn from its real module names. When adding screenshots, put them in `media/web/` as `.webp` (at most about 1600 px wide), and check that no real dictation text, history entries, names or API keys are visible. Use a test sentence like the bench's "Let's meet on Thursday, no wait, Friday afternoon."
