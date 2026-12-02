# Handoff — Wispr Faux

Updated 2026-12-02. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** Push-to-talk dictation for the Mac, with on-device Whisper transcription and local stumble cleanup, plus a Windows version.
- **Status.** In daily use: steps 1–6 of the plan done; a week of real use to find what needs fixing.
- **Two repositories.**
  - Private `nicorudu/wispr-faux`: the working home, with the Mac and Windows code, the build plan and the benchmarks.
  - Public `nicorudu/projects`, folder `wispr-faux/`: this write-up. No source.

## 2. Next milestones

1. Finish a week of daily use and fix what comes up.
2. Keyboard shortcuts to paste or copy the last transcript.
3. Transcribe while speaking, so long dictations don't wait for the whole transcription after release.

## 3. Rules

1. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, the README and the top-level README the same.
2. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
3. **No source, audio, transcripts or keys in this folder.**
