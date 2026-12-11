# Build log — Wispr Faux

Newest first, one entry per build step.

## Step 8 · Lists, emails, longer corrections and other languages

2026-11-12. Cleanup now lays out dictated lists as numbered lines and emails as greeting, message and sign-off. Longer corrections work too: "make that 60k, no sorry, 55,000", a sentence taken back with "scratch that", and "don't say X, say Y".

Language detection lets one dictation be English and the next Spanish or French. The bench checks that cleanup doesn't translate. On the 25-case cleanup bench, Qwen3 1.7B passed 22 at about 0.55 s per stumble. Qwen3 4B passed 21 and was twice as slow, so 1.7B stays the default.

## Step 7 · A Windows version

2026-11-12. A C#/.NET version with the same features: hold Ctrl, whisper.cpp with Whisper large-v3 turbo, stumble cleanup on the PC or in the cloud, clipboard-safe paste, a tray icon, and opening at sign-in. The microphone stays ready between dictations so first words aren't cut off.

## Step 6 · Stumble cleanup, ready for daily use, and a new name

2026-11-11. Stumble cleanup on the Mac or with a cloud model, checked by a guard before anything is pasted. It installs to /Applications and opens at login. If it crashes, it's back within seconds. The menu says when the speech model is still loading, and a dictation made meanwhile waits for it.

The same day it was renamed from Dictate to Wispr Faux, with a new name and bundle ID. The first install after the rename moves the old models, history and settings over.

## Step 5 · Dictation end to end

2026-11-11. Plan step 6: pasting into the focused app, with password-field protection, spacing, silence handling and a history of recent transcripts. With this, steps 1–6 of the plan were done in one day: hold Control, speak, release, and the text is pasted where the cursor is.

## Step 4 · Transcription on the Mac

2026-11-11. Plan step 5: on-device transcription with WhisperKit. I compared Whisper small.en with large-v3 turbo on the M4 Mac mini. Both made 1.1% errors on synthetic test speech; turbo punctuated better, took 0.6–0.8 s for 5 s of speech, and loaded in 2–7 s once compiled, against 17 s on every launch for small.en. Turbo became the default.

## Step 3 · Recording

2026-11-11. Plan step 4: 16 kHz mono recording while the key is held, with a playback test. The mic is on only while the key is held. Taps under 250 ms and very quiet recordings are skipped, because Whisper invents text for silence.

## Step 2 · Pasting without losing the clipboard

2026-11-11. Plan step 3: clipboard-safe paste that restores whatever was on the clipboard. Every item and type is backed up, ⌘V is sent for the current keyboard layout, and the clipboard comes back 500 ms later unless something new was copied in the meantime.

## Step 1 · The app and the hotkey

2026-11-11. Plan step 1: the Mac app scaffold, written up first as a build plan. Plan step 2: permissions setup and the hotkey, with Control as the default. The hotkey is an active event tap that swallows the keys it uses and re-enables itself if macOS turns it off for being slow.
