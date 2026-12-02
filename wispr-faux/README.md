# Wispr Faux

Push-to-talk dictation for the Mac: hold a key, speak, release, and the text appears in whatever app you're typing in. Speech is transcribed on the Mac with Whisper, and a small local model cleans up stumbles before pasting. There's also a Windows version.

## Why I built this

I dictate a lot of prompts and messages, and I wanted dictation that is fast, private and mine to tune: no account, no audio leaving the computer, and cleanup that fixes "Tuesday, no wait, Wednesday" without rewording what I said.

## Status

In daily use: steps 1–6 of the plan done; a week of real use to find what needs fixing.

| Area | State |
|---|---|
| Hotkey | Hold Control to talk; Control + Space for hands-free; Esc cancels. Fn, Right Option or Right Command can be used instead. |
| Transcription | Whisper large-v3 turbo on the Neural Engine. Release to pasted text in 1.2–1.7 s for 12–27 s dictations. English by default, with automatic detection for Spanish and French. |
| Cleanup | Fillers, repeated words and self-corrections removed by Qwen3 1.7B on the Mac (22 of 25 bench cases passed, about 0.55 s). Dictated lists and emails are laid out. An optional cloud model is available. |
| Pasting | Clipboard backed up and restored; never pastes into password fields; copies instead when no text field is focused. |
| Daily use | Installed in /Applications, opens at login and relaunches after a crash |
| Windows | A C#/.NET version with the same features, using whisper.cpp |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The code is in a private repository for now. This folder holds the write-up.

## How it works

```
hold Control ─► record 16 kHz mono ─► release ─► Whisper on the Neural Engine ─► stumble cleanup (only if needed) ─► paste into the focused app
```

- **Only what's needed goes to the model.** A transcript is cleaned only when it shows a stumble ("um", "I mean", "no wait", "scratch that", a doubled word) or reads as a list or an email. Everything else is pasted as Whisper wrote it, with no extra delay.
- **A guard checks every cleanup.** Cleanup may only remove words. A reply that adds words, rewords, answers a dictated question or takes too long is rejected, and the dictation is pasted as spoken.
- **Private by default.** No accounts and no network calls beyond downloading the models. Release builds store no audio; history keeps the last 100 transcripts on the Mac.
