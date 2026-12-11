# Live Interpreter

Call anyone, in their language, in real time. You speak your language; the other person hears you in theirs, on a regular phone call to any phone. They install nothing.

Working name.

The first piece that talks to the real translation engine works. On GitHub, a test speaks a synthesised Spanish sentence, "Buenos días. La reunión con la maestra es el martes a las cuatro de la tarde.", into OpenAI at speaking speed. Both times it ran, the English came back right: "Good morning, the meeting with the teacher is on Tuesday at 4 p.m." The first translated speech arrived 2.6 seconds after the speaker began. No real phone call has been made yet; that comes next.

## Why I'm building this

I'm from Colombia. Growing up, my parents often couldn't communicate with my teachers, coaches and community leaders, the people who had important information for our family. My wife is a teacher, and she sees the same problem from the other side: students arrive from all over the world, and when she can't communicate well with them and their families, they do less well than they could.

Both sides want the conversation to happen. This project is my attempt to make it possible in real time, with nothing for the other person to install.

## Status

Planning: plan restarted as a production build, phone calls first.

| Area | State |
|---|---|
| Plan | Version 2.0 (2026-12-09): restarted as a real service built to production standard. Phone calls first, English ↔ Spanish, one user to start. Version 2.1 (2026-12-10) moved choosing a host to after the first real calls |
| Design | Technical design, version 1 (2026-12-10). It was the first deliverable of the build |
| Research | Engines, phone-call access, voices and costs, re-checked 2026-12-09. First live measurements of the translation engine 2026-12-10 |
| Code | Phase 0 (the foundation) done. Phase 1 under way: the phone-audio connection and the OpenAI connection are built and tested. Next: placing the two calls through Twilio, then the first real translated call |
| Tests | 116 automated tests, plus a live check against the real OpenAI API on every push |
| Accounts | OpenAI API for translation (key added to GitHub's secrets 2026-12-10). Twilio for phone calls, when the real call is ready. A host is chosen in Phase 2; Fly.io configs are prepared |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The plan, spec, research and code are in a private repository. This folder holds the write-up.

## How it works

```mermaid
flowchart LR
    YOU["Your phone<br/>you speak English"]
    THEM["Their phone<br/>they speak Spanish"]
    subgraph twilio["Twilio"]
        LA["Call leg A"]
        LB["Call leg B"]
    end
    subgraph server["Server · Node + TypeScript"]
        BR["Call bridge<br/>two one-way pipes"]
        TL[("Timing log<br/>times only, no audio")]
    end
    subgraph openai["OpenAI gpt-realtime-translate"]
        S1["Session<br/>English to Spanish"]
        S2["Session<br/>Spanish to English"]
    end
    CON["Web console<br/>start calls, live captions"]
    YOU <--> LA
    THEM <--> LB
    LA <--> BR
    LB <--> BR
    BR <--> S1
    BR <--> S2
    BR --> TL
    CON -. "planned" .-> BR
```

**The rule that shapes everything: the two calls are never connected to each other.** Phones don't let apps reach the audio of a carrier call, so the server sits in the middle. It calls you, then calls them, through Twilio, and passes only translated speech between the two calls. They just answer their phone. Your audio reaches the other person only through a translation session, so they can never hear untranslated speech by accident. It also makes the system testable: a test plays two different tones into the two legs at once and checks that each person hears only the other, never themselves.

I'm building it in phases, each one sitting on the one before it. Steps 1 to 3 are built and tested. Steps 4 to 7 are what comes next, and will be corrected as they're built.

### Step 1: the foundation (built)

```mermaid
flowchart LR
    IN["Speaker's leg<br/>8 kHz μ-law, 20 ms frames"] --> DEC["mulaw.ts<br/>decode"]
    DEC --> UP["resample.ts<br/>8 to 24 kHz"]
    UP --> ENG["engine/fake.ts<br/>stands in for OpenAI"]
    ENG --> DOWN["resample.ts<br/>24 to 8 kHz"]
    DOWN --> ENC["mulaw.ts<br/>encode + 20 ms frames"]
    ENC --> OUT["Listener's leg"]
    BR["bridge/bridge.ts"] -. "runs both directions" .-> ENG
    BR --> TL[("timing/timeline.ts")]
```

- **Audio conversion, written from scratch.** Phone audio is 8 kHz μ-law; the translation engine wants 24 kHz PCM16. A small streaming filter converts both ways, so converting in pieces gives exactly the same samples as converting all at once. It avoids a native audio library in the container.
- **A fake engine first.** The whole call runs end to end with a fake translation engine, so the pipeline was tested before any account or key existed.
- **A call ends cleanly for five reasons:** either person hangs up, the time limit (10 minutes by default), an engine failure, or a stop request. Each is tested.
- **Production habits from the start.** Configuration is checked at startup, keys come from the host or the system keychain and never a file, logs remove keys, phone numbers and spoken text, and GitHub Actions runs lint, type check, tests, build and a container health check on every push.

### Step 2: the phone connection (built)

```mermaid
flowchart LR
    TW["Twilio Media Stream<br/>one per phone leg"] --> WS["/twilio/media<br/>http/app.ts"]
    WS --> LEG["phone/twilio/leg.ts<br/>checks format and token"]
    LEG --> CO["calls/coordinator.ts<br/>pairs the two legs"]
    CO --> BR["bridge/bridge.ts"]
    SI["testing/twilio-standin.ts"] -. "tests act as Twilio" .-> WS
```

- **One-time tokens.** A call gets two random tokens when it's created, one per leg. A token works once and dies with its call, so nobody else can connect audio to a call.
- **The coordinator pairs the legs** and starts the bridge when both are present. If one person leaves first, or the second never arrives within 2 minutes, the waiting person is hung up.
- **Tested against a stand-in for Twilio**, built from Twilio's message reference. A test runs a whole call over real connections between two stand-ins: each hears the other's tone, and when one hangs up the other's call ends.
- **Bad input is refused:** no token, a made-up token, a token used twice, a wrong audio format, an oversized message, or a connection that never introduces itself.

### Step 3: the translation engine (built)

```mermaid
flowchart LR
    BR["bridge/bridge.ts"] --> OA["engine/openai.ts<br/>one session per direction"]
    OA <--> API["OpenAI<br/>gpt-realtime-translate"]
    API --> AUD["Translated audio"]
    API --> TXT["Translated text<br/>for captions"]
    ST["testing/openai-standin.ts"] -. "offline tests" .-> OA
    LIVE["openai.live.test.ts<br/>on every push"] -. "real API" .-> API
```

- **Live translation is OpenAI `gpt-realtime-translate`, one session per direction.** It translates while the person is still talking and returns text alongside the audio.
- **Tested three ways:** against a local stand-in that covers a bad key, an error mid-call, a dropped connection and a close that is never confirmed; through the bridge as a whole call; and against the real API on GitHub, with a Spanish sentence synthesised at run time so no audio is kept in the repository.
- **The key is fetched when a call starts,** so a missing or rotated key fails one call with a clear error instead of stopping the server.
- **What the live API showed:** the output is a continuous stream at about real-time speed, silence included, so the server will have to watch the phone's playback queue and trim silence before real calls.

### Step 4: placing the calls (next)

```mermaid
flowchart LR
    START["Protected start-call page"] --> SRV["Server"]
    SRV --> CALLA["Twilio calls you"]
    SRV --> CALLB["Twilio calls them"]
    CALLB --> DIS["Spoken notice<br/>in their language"]
    CALLA --> STR["Media Stream<br/>to the server"]
    DIS --> STR
```

- **The server will ask Twilio to call both phones.** When each person answers, Twilio fetches instructions from the server and opens an audio stream back to it.
- **Every call will start with a spoken notice,** in the listener's language, that an AI is interpreting.
- **Every request from Twilio will be checked** against its signature, on top of the per-leg token.
- **Then the first real call:** my Twilio number, a tunnel from my Mac, and a Spanish speaker on the other end, with the delay measured per phrase.

### Step 5: hardening (planned)

```mermaid
flowchart LR
    SIGN["Sign-in<br/>my account only"] --> SRV["Server"]
    CAPS["Spend caps<br/>and an off switch"] --> SRV
    SRV --> NOTE["Spoken notice<br/>when something fails"]
    SRV --> ALERT["Alerts<br/>and a runbook"]
    SRV --> COPIES["A test copy<br/>and a live copy"]
```

- **Built like a real service:** sign-in, a daily and a monthly spend cap, an off switch, spoken notices when something fails, structured logs, alerts, backups and a runbook.
- **A test copy and a live copy** on a small cloud host, chosen here.
- **Done when a checklist of forced failures passes:** the translation connection cut mid-call, a cap reached mid-call, a bad request to every endpoint.

### Step 6: the console (planned)

```mermaid
flowchart LR
    CON["console/<br/>Vite + TypeScript"] --> START["Start a call"]
    CON --> CAP["Live captions<br/>both languages"]
    CON --> HIST[("Call history<br/>time, length, languages,<br/>cost, delay")]
```

- **A private web console** starts calls, shows live captions and keeps a history of calls with their cost and delay. No audio is stored.
- **Contacts with their language,** interruption handling, and calls back to the service's number that reach me, translated.
- **Tested with Playwright** driving a real browser.

### Step 7: the quality suite (planned)

```mermaid
flowchart LR
    PH["Recorded test phrases<br/>dates, times, amounts,<br/>names, school terms"] --> RUN["Run through<br/>the pipeline"]
    RUN --> DEL["Delay report"]
    RUN --> SC["Claude scores each<br/>translation"]
    SC --> BASE[("Baseline for<br/>every later change")]
```

- **One command runs a fixed set of recorded phrases** and produces a scored report.
- **Claude only scores text.** I couldn't find a public Anthropic speech API, so Claude isn't in the live voice path.
- **This finishes release 1.0.** After it: a matched voice (same sex, similar age, light accent), a web room by link or QR code, in-person mode, more languages, and other users.

## How well it works

These come from the build so far. No real phone call has been made yet, so there is no measured delay on a phone line.

| Measure | Result |
|---|---|
| Automated tests | 116 passing |
| Live check against OpenAI (a synthesised 5.9-second Spanish sentence, two runs) | Translated correctly both times, including the day and the time |
| First translated speech, live check | 2.6 s after the speaker began (one run measured). The target is under 2 s before the phone network adds its own delay |
| Translation session ready | About 1.0–1.2 s after connecting |
| Audio conversion filter | Flat to within 0.3 dB across the phone band (300–3000 Hz tested), more than 55 dB down on images and aliases, about 2.5 ms of delay per conversion |
| End-to-end test with the fake engine | Delay in the timing log 320 ms: the fake engine's 300 ms plus one 20 ms frame. No audio lost; each person hears only the other |
| Cost of each live check | Well under one cent |

## Limits

- **No real call yet.** Everything above was tested with stand-ins for Twilio and with synthesised speech. Synthesised speech over a clean connection is easier than a real voice on a phone line, and two runs are not a distribution.
- **English ↔ Spanish only, to start.** It's the largest language gap in US schools. More languages follow, each only after a native speaker approves it. OpenAI's engine speaks only 13 output languages, so some languages, Arabic and Filipino among them, will need a second engine.
- **Not a professional interpreter.** It's not for legal, medical or formal school proceedings, and it's not a school-approved tool.
- **Wrong numbers are the biggest risk.** A wrong date, time or amount could do real harm in a school conversation. That's why captions are always on and the quality suite targets numbers and dates.
- **Not finished yet:** if the translation engine fails mid-call, the call ends with no spoken notice; there's no interruption handling; and captions show the translation but not yet the speaker's own words.
- **Consent.** US rules treat AI voices on calls as artificial voices that need the called person's consent. Every call will start with a spoken notice, and it only calls people who expect the call. Not legal advice.
- **Privacy.** No audio is stored. Call records hold time, length, languages, cost and delay. Caption text is shown live and not kept. No one's voice is cloned. Test recordings are my own voice, stay out of the repository, and are never real calls.
- **One user.** The first release is for me only. Opening it to others is a later decision.

## Built with

TypeScript · Node.js 22 · Fastify · ws · Zod · pino · Vitest · ESLint · Docker · GitHub Actions · OpenAI `gpt-realtime-translate` · Twilio Media Streams. Planned: Vite, Playwright, SQLite, Sentry, Claude (translation scoring), and a small cloud host (Fly.io configs prepared).

## Layout

```
live-interpreter/
├── README.md       this page
├── HANDOFF.md      where it stands and what's next
├── BUILDLOG.md     progress, one entry per build step, newest first
├── showcase.json   short summary for the portfolio site (nicorueda.com)
└── .gitignore      keeps keys, audio, transcripts and call logs out
```
