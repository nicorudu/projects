# Live Interpreter

Talk to anyone, in any language, in real time. You speak your language; the other person hears you in theirs, in a natural voice that sounds like the same kind of person (same sex, similar age, a light version of your accent). It works on a regular phone call to any phone, in a shared web room, or face to face.

Working name.

## Why I'm building this

I'm from Colombia. Growing up, my parents often couldn't communicate with my teachers, coaches and community leaders, the people who had important information for our family. My wife is a teacher, and she sees the same problem from the other side: students arrive from all over the world, and when she can't communicate well with them and their families, they do less well than they could.

Both sides want the conversation to happen. This project is my attempt to make it possible in real time, with a voice that feels human, and with nothing for the other person to install.

## Status: planning

| Area | State |
|---|---|
| Plan | Version 1.1: v0 is English ↔ Spanish, with milestones, decision gates, a schedule and a budget |
| Spec | v0 written |
| Research | Engines, phone-call access, voices and costs, re-checked 2026-11-19 |
| Code | Not started. Next: M0, the scaffold and automated tests; then M1, a one-way Spanish → English pipe on the Mac with latency measured |
| Accounts | None for the free path. OpenAI API and ElevenLabs for the paid path, Twilio for phone calls, Oracle Cloud for hosting |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The plan, spec, research and code are in a private repository for now. This folder holds the write-up.

## How it will work

```
You speak Spanish ─► server ─► live translation ─► matched voice (English) ─► they hear English
They speak English ─► server ─► live translation ─► matched voice (Spanish) ─► you hear Spanish
```

- **Phone bridge:** phones don't let apps tap into carrier calls, so the server sits in the middle. It calls you, then calls them (Twilio), and only passes translated speech between the two calls. They just answer their phone.
- **Web room:** share a link or QR code; each person talks through a browser. Good for in-person meetings with two devices.
- **In person:** one phone, you in earbuds, them on the speaker.
- **Two engines, same app:**
  - **Free path:** open Qwen models on a Mac mini. Qwen3-ASR hears, Qwen3.5 translates, Qwen3-TTS speaks. It translates phrase by phrase, after each short pause. A free Oracle Cloud VM is the public server.
  - **Paid path:** OpenAI `gpt-realtime-translate` with ElevenLabs voices. It translates while the person is still talking.
  - Both sit behind adapters, so ElevenLabs Realtime Translation, Gemini Live Translate, Qwen LiveTranslate or Hibiki-Zero can be swapped in later.
- **Voice:** a small model guesses the speaker's sex and age in the first seconds; the app picks a pre-designed voice of the same kind, with a light accent from the speaker's language.
- **Languages:** v0 is English ↔ Spanish, the largest language gap in US schools. Next: Arabic, Chinese, Vietnamese, Portuguese, Russian, Hindi and Filipino. After that: Haitian Creole, Hmong, Urdu, Swahili and Somali.
