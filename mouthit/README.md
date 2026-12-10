# Mouthit

Mouthit is a lip-reading input app for people who need to type without speaking out loud. You mouth words silently at a webcam, and it turns that into text. Typical uses are writing in a quiet public place, or at a computer while someone nearby is asleep.

It runs in the browser. Recognition stays on the device: the microphone is never requested, and live video is not uploaded for decoding. You get a raw transcript, a cleaned version you can copy, and a confidence meter so weak readings are easier to spot.

A personal training studio records prompted **mouth crops only** (88×88), not full-face video. Vocabulary and corrections build a personal lexicon. English has a live in-browser model. Spanish capture and lexicon work; Spanish live decode waits on a public in-browser ONNX.

![Dictation desk with camera off: English and Español toggles, Mouth Mode, empty Raw and Cleaned panels, and sample vocabulary mappings.](media/web/dictation-desktop.webp)

*Dictation desk with the camera off. Empty stage, language toggle, Mouth Mode, and Raw vs Cleaned panels.*

## Status

Building: silent lip dictation in the browser, with a personal training studio

Short phrases, good lighting, and the confidence meter help day-to-day use. The training studio can export clips, install lexicon corrections from an export, and run a held-out evaluation view once clips exist. A private test build is in use behind sign-in; it is not linked here.

![Training studio with camera off: English prompts, vocabulary box, zero clips, and export controls.](media/web/train-desktop.webp)

*Personal training studio. Prompted recording stores mouth crops only; vocabulary and clip export sit in the side panel.*

## Next

- Wire a Spanish in-browser ONNX when a redistributable pair is available.
- Grow the personal clip set and use the held-out evaluation view after lexicon work and any offline fine-tune.
- Optional: browser extension that inserts cleaned text into the focused field (clipboard copy works today).

[Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)
