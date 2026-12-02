# Build log — Wispr Faux

Newest first. Each entry covers what changed and why.

---

## 2026-11-12 — Lists, emails, longer corrections and other languages
- Cleanup now lays out dictated lists as numbered lines and emails as greeting, message and sign-off.
- Longer corrections work: "make that 60k, no sorry, 55,000", a sentence taken back with "scratch that", and "don't say X, say Y".
- Language detection lets one dictation be English and the next Spanish or French. The bench checks that cleanup doesn't translate.
- On the 25-case cleanup bench, Qwen3 1.7B passed 22 at about 0.55 s per stumble. Qwen3 4B passed 21 and was twice as slow, so 1.7B stays the default.

## 2026-11-12 — A Windows version
- A C#/.NET version with the same features: hold Ctrl, whisper.cpp with Whisper large-v3 turbo, stumble cleanup on the PC or in the cloud, clipboard-safe paste, a tray icon, and opening at sign-in.
- The microphone stays ready between dictations so first words aren't cut off.

## 2026-11-11 — Renamed from Dictate to Wispr Faux
- New name and bundle ID. The first install after the rename moves the old models, history and settings over.

## 2026-11-11 — Ready for daily use
- Installs to /Applications and opens at login. If it crashes, it's back within seconds.
- Stumble cleanup on the Mac or with a cloud model, checked by a guard before anything is pasted.
- The menu says when the speech model is still loading, and a dictation made meanwhile waits for it.

## 2026-11-11 — Dictation end to end (steps 1–6)
- Step 1: the Mac app scaffold.
- Step 2: permissions setup and the hotkey, with Control as the default.
- Step 3: clipboard-safe paste that restores whatever was on the clipboard.
- Step 4: 16 kHz mono recording while the key is held, with a playback test.
- Step 5: on-device transcription with WhisperKit.
- Step 6: pasting into the focused app, with password-field protection, spacing, silence handling and a history of recent transcripts.
