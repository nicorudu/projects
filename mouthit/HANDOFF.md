# Handoff — MouthIt

Updated 2026-12-11. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** Browser silent lip dictation: mouth words at a webcam, with no microphone, and get Raw and Cleaned text with a confidence meter. A personal training studio records mouth crops and builds a personal lexicon so it reads you better.
- **Status.** Building: silent lip dictation in the browser, with a personal training studio
- **What works.** Browser silent lip dictation and a personal training studio are working. Live recognition stays on device; training stores mouth crops only. English decode is live in-browser. Spanish capture and lexicon work; Spanish live decode is not wired yet. The training studio includes a held-out evaluation view once clips exist, export, and one-click install of corrections from an export. A time-limited Colab runner writes corrections; the stock model's raw word error rate on five of my held-out clips was 36%. A private test build is in use behind sign-in.
- **Two repositories.**
  - Private `nicorudu/mouthit`: the code, migrations, Colab runner and fine-tune script.
  - Public `nicorudu/projects`, folder `mouthit/`: this write-up and face-free UI screenshots. No source, no clips and no test URL.

## 2. Next

- **Spanish decode.** Wire a Spanish in-browser ONNX when a redistributable pair is available.
- **More clips, then measure.** Grow the personal clip set and use the held-out evaluation view after lexicon work and any offline fine-tune. Record the adapted number here.
- **Optional: browser extension.** Insert cleaned text into the focused field (clipboard copy works today).
- **Pictures.** A third face-free screenshot (for example the eval view with real numbers, or Raw vs Cleaned filled in with the camera stage cropped out) and a short screen recording.

## 3. Rules

1. **Do not publish the private test URL** (or any deployment address) from here until it is confirmed for public linking.
2. **Face-free images only.** This folder holds UI screenshots, never a face, a webcam frame or a mouth-crop clip.
3. **Recognition stays on device; training stores mouth crops only.** Keep the write-up true to that.
4. **No secrets or raw data here.** Keys and `DATABASE_URL` stay out of both repos' history; clips and exports stay out of this folder.
5. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
6. **Private first, then this folder.** Keep the status line in `showcase.json`, this page and the top-level README the same.

## 4. Refreshing the pictures

Both images are desktop screenshots (1440 × 1000) of the app with the camera off, so no face is in frame: `dictation-desktop.webp` is the dictation desk, and `train-desktop.webp` is the training studio with zero clips. The README redraws the architecture as Mermaid diagrams. When adding new ones, keep the camera off or crop out the webcam stage, and make sure no browser address bar shows the test URL.
