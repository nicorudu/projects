# Handoff — Per My Last Nerve

Updated 2026-12-11. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** A writing desk for teachers: say what you actually mean about a rough day, and a model running in the browser rewrites it into a professional, editable email for the family. The teacher reviews it, copies it and sends it themselves.
- **Status.** Live demo for fictional classroom notes, with an optional account page
- **What works.** The [public demo](https://permylastnerve.nicorueda.com/) with three fictional examples that need no download; typed drafting on the device in a supported WebGPU browser (Qwen2.5-1.5B-Instruct through WebLLM); editing, tone suggestions, copy and Finish & clear; the guest trial; and an optional [Account page](https://permylastnerve.nicorueda.com/account/) with email sign-in through Clerk that saves no drafts. Positive updates and incidents with a family request and a meeting offer held up in the recorded runs. 27 unit checks and 17 Chrome journeys pass.
- **What doesn't yet.** Reported incidents and vague notes fail or error in real runs. Voice capture isn't built; Speak is a preview.
- **Two repositories.**
  - Private `nicorudu/per-my-last-nerve`: the implementation, tests, model configuration, build snapshot, the 30 held-out cases and the full verification record.
  - Public `nicorudu/projects`, folder `per-my-last-nerve/`: this write-up and screenshots from fictional sessions. No source, no evaluation cases.

## 2. Next

- **Attribution and uncertainty.** Preserve who saw what and what's still unknown across a wider range of incidents. Compare against a stronger model and run the 30 held-out cases, plus fresh ones. Check serious incidents in all three tones.
- **Model rights.** Confirm the redistribution and notice terms for the model files before choosing a release model.
- **Voice.** Local transcription for Speak, compared against the typed version of the same recaps.
- **Devices.** Cold and warm timings on a physical iPhone in Safari and a school Chromebook, alongside desktop Chrome.
- **Teachers.** A small pilot with fictional scenarios: their usual way against this one, timed.
- **Walkthrough.** A captioned screen recording of the live path with fictional content. Link it here, in the README and in `showcase.json` once it exists.

## 3. Rules

1. **Fictional only.** Every example, test and screenshot uses invented details. Never publish real student or teacher data.
2. **The rewrite can change the tone, never the facts.** Severity, attribution and uncertainty survive. The teacher decides what to send.
3. **Held-out cases stay held out.** They never go into the prompt, the app or this folder.
4. **No secrets or raw data here.** Keys and hosting details stay in the private repo; this folder holds write-ups and screenshots only.
5. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
6. **Private first, then this folder.** Keep the status line in `showcase.json`, this page and the top-level README the same.

## 4. Refreshing the pictures

All screenshots are of fictional sessions, taken in Chrome and copied from the private repo's `verification/` folder as WebP:

- `desk-desktop`, `desk-kindness-desktop`, `desk-unclear-desktop`: the current desk with each fictional example (`verification/fed-up-examples/`).
- `composer-desktop`, `review-desktop`, `review-phone-desk`: the folded-note design's typing and review screens (`verification/folded-note/`).
- `home-desktop`, `review-phone`: the first design, before the redesign (`verification/screenshots/`).

The private repo also has Figma frame renders in `verification/figma/` and an editable Figma file, if a design board is wanted later.
