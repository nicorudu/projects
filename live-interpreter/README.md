# Live Interpreter

Call anyone, in their language, in real time. You speak your language; the other person hears you in theirs, on a regular phone call to any phone. They install nothing.

Working name.

## Why I'm building this

I'm from Colombia. Growing up, my parents often couldn't communicate with my teachers, coaches and community leaders, the people who had important information for our family. My wife is a teacher, and she sees the same problem from the other side: students arrive from all over the world, and when she can't communicate well with them and their families, they do less well than they could.

Both sides want the conversation to happen. This project is my attempt to make it possible in real time, with nothing for the other person to install.

## Status: plan restarted, build starts next

| Area | State |
|---|---|
| Plan | Version 2.0 (2026-12-09): restarted as a real service built to production standard. Phone calls first, English ↔ Spanish, one user to start |
| Design | The technical design doc is the first deliverable of the build |
| Research | Engines, phone-call access, voices and costs, re-checked 2026-12-09 |
| Code | Not started. Next: the foundation (repo, tests, audio conversion), then the first translated phone call |
| Accounts | OpenAI API for translation, Twilio for phone calls, Fly.io for hosting |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The plan, spec, research and code are in a private repository for now. This folder holds the write-up.

## How it will work

```
You speak English ─► your call ─► server ─► live translation ─► their call ─► they hear Spanish
They speak Spanish ─► their call ─► server ─► live translation ─► your call ─► you hear English
```

- **The server sits in the middle of the call.** Phones don't let apps reach the audio of a carrier call, so the server calls you, then calls them (Twilio), and passes only translated speech between the two calls. They just answer their phone.
- **Live translation** is OpenAI `gpt-realtime-translate`, one session per direction. It translates while the person is still talking and returns captions for both languages.
- **A private web console** starts calls, shows live captions and keeps a history of calls with their cost and delay. No audio is stored.
- **Built like a real service:** sign-in, spend caps, spoken notices when something fails, tests on every push, a test copy and a live copy, alerts and a runbook.
- **Languages:** English ↔ Spanish first, the largest language gap in US schools. More languages follow, each only after a native speaker approves it.
- **Later:** a matched voice (same sex, similar age, light accent), a web room by link or QR code, in-person mode, and other users.
