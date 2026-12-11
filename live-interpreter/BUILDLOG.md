# Build log — Live Interpreter

Newest first, one entry per build step.

## Step 6 · The OpenAI connection, tested live

*2026-12-10.* I added my OpenAI key to GitHub's secrets, and the server can now translate through OpenAI. It opens one live session per direction of a call, streams audio in, and gets translated audio and text back.

It works against the real API. On GitHub, a job synthesises a Spanish sentence, streams it to OpenAI at speaking speed, and checks the English that comes back. It passed on the first run and again on the second. Both translations were correct: "Good morning, the meeting with the teacher is on Tuesday at 4 p.m." The first translated speech arrived 2.6 seconds after the speaker began, close to the 2-second target before a phone network adds its own delay. The translated audio comes back as a continuous stream at about real-time speed, silence included. A local stand-in for OpenAI also covers a bad key, an error mid-call, a dropped connection and a close that is never confirmed. 116 tests pass, plus the live check, and each live check costs well under one cent.

Two things to deal with before real calls. Because the output is continuous, the phone's playback queue could slowly fall behind, so the server needs to watch the queue and trim silence. And the speaker's own words don't come back as text yet, only the translation; captions of the original need a setting that still has to be found.

## Step 5 · The phone connection

*2026-12-10.* Phase 0 was merged, and the server can now take phone audio from Twilio. Twilio connects once per phone leg; the server checks the connection, turns its messages into audio, and plays audio back in Twilio's format.

Each leg needs a one-time token. A call gets two random tokens when it's created, one per leg. A token works once and dies with its call, so nobody else can connect audio to a call. A coordinator pairs the two legs and starts the bridge when both are present. If one person leaves first, or the second never arrives within 2 minutes, the waiting person is hung up.

It's tested against a stand-in for Twilio, built from Twilio's current message reference. A test runs a whole call over real connections between two stand-ins: each hears the other's tone, and when one hangs up the other's call ends. Bad input is refused: no token, a made-up token, a token used twice, a wrong audio format, an oversized message, or a connection that never introduces itself. 104 tests passed at this step. Not built yet then: placing the actual calls through Twilio, the OpenAI connection, and the start-call page.

## Step 4 · The foundation

*2026-12-10.* Plan 2.0 was merged and I said go on Phase 0. First code: a strict TypeScript server project with lint, 64 tests and a build, all run by GitHub Actions on every push. The technical design doc, the build's first deliverable, was written alongside it.

The audio path works end to end with a fake engine. Phone audio (8 kHz μ-law) is decoded, raised to 24 kHz for the translation engine, brought back to 8 kHz and cut into 20 ms frames for the other phone. The resampling filter is flat to within 0.3 dB across the phone band and more than 55 dB down on unwanted images and aliases, and each conversion adds about 2.5 ms. Converting in chunks gives exactly the same samples as converting all at once.

The call bridge never connects the two people directly. In the end-to-end test two people "talk" at once with different tones. Each hears only the other, no audio is lost, and the delay read from the timing log (320 ms) matches the fake engine's 300 ms delay plus one 20 ms frame. A call ends cleanly for five reasons: either person hangs up, the time limit, an engine failure, or a stop request. Each is tested.

Production habits from the start: configuration is checked at startup, keys come from the host or the system keychain and never a file, and logs remove keys, phone numbers and spoken text. Test audio is synthetic tones, not recordings, so no audio is kept in the repository and a tone can be measured exactly. The first CI run passed, including building the container image and calling its health check. Not yet run: the Fly.io deploy and saving keys to a real keychain.

Later the same day, plan 2.1. Earlier projects were tested in a sandbox with Playwright and no hosting account, so the Fly.io deploy was dropped from Phase 0, which is now done. The console will be tested with Playwright in the cloud sandbox, the phone leg against a stand-in for Twilio, and the OpenAI adapter on GitHub. A public address is only needed for the real call, and the first ones will use a tunnel from my Mac.

## Step 3 · Plan restarted as a production build

*2026-12-09.* I restarted the plan to build this professionally as a real service, using paid cloud APIs.

Phone calls come first. The first release is a translated call to any phone, English ↔ Spanish, with me as the only user, and up to $50 a month to run. Cloud APIs only: OpenAI `gpt-realtime-translate` does the live translation, with its built-in voice. The free path on open models and a Mac mini is parked, not deleted; a real service can't depend on a computer at home. Production standard means sign-in, spend caps and an off switch, spoken notices when something fails, tests on every push, alerts, backups and a runbook. Fly.io was picked as the host that day, with a test copy and a live copy. Matched voice, the web room and more languages come after the first release, and release 1.0 is Phases 0–4: foundation, first translated call, hardening, console, quality suite.

The plan expected the translation sessions to return captions for both languages. Re-checked the facts the same day: OpenAI's translation model and price are unchanged, ElevenLabs' live translation is still enterprise-only, and OpenAI's text-to-speech models are reported to retire on 2027-01-06. Next: the foundation, then the first translated call.

## Step 2 · A formal plan, then Spanish first

*2026-11-19, audit and formal plan.* The kickoff was merged (PR #8 is on `main`). I went through every doc and re-checked the facts a week later. What changed:

- ElevenLabs released Eleven v4 Turbo (90+ languages, about 100 ms). It replaced Flash v2.5 as the paid voice.
- Qwen3-ASR can't stream on a Mac, so the free path would translate phrase by phrase after each short pause. The paid path still translates while you talk.
- Google's Gemini 3.5 Live Translate (70+ languages) was missing from the research. It became a candidate paid engine.
- OmniVoice (600+ languages, runs on Apple Silicon) might replace two free voice models with one. It joined the M2 comparison.
- Twilio's trial is tighter than assumed: 30 days, verified numbers only, 10 minutes a call. Start it only at M6.
- ElevenLabs voice slots: 30 on the $22 Creator plan, which the first 12 voices need.

A new first milestone, M0: the scaffold and an automated test with fake engines, with no hardware or accounts needed. The formal plan was written: what v0 means, scope, who does what, milestones with exit tests, six decision gates, schedule (18–26 sessions), budget (about $20 free-path only, about $110 with both paths, $150 cap proposed) and risks.

*2026-11-19, plan version 1.1.* I answered the plan's open questions. v0 became English ↔ Spanish only, because Spanish is the largest language gap in US schools; the other seven languages (M5) were to come right after v0. The phone call comes first: the build order became M0–M4, M6 (phone bridge), M7, M8, then M5. The Mac mini has 16 GB, so the free path would start with the smallest model of each kind (an estimated 12–15 GB in total), with a hybrid fallback: hear and translate on the Mac, speak with ElevenLabs. Pace and budget: 3–4 sessions a week put v0 at an estimated 4–7 weeks, and the $150 cap was approved.

## Step 1 · The idea, the research and the first spec

*2026-11-12, project started.* The idea: speak your language on a call or face to face, and the other person hears you live in theirs, in a realistic voice of the same sex and age with a light accent. Why: my parents struggled to talk with my teachers and coaches growing up; my wife, a teacher, sees the same gap with students and families from around the world.

The research:

- Phones don't let apps get carrier-call audio, so calls go through a Twilio bridge on our server.
- ElevenLabs Realtime Translation is the ideal engine but enterprise-only for now.
- OpenAI's `gpt-realtime-translate` (May 2026) is self-serve at $0.034/min but outputs only 13 languages and has no voice choice, so the first plan paired its translated text with ElevenLabs voices.
- Open-source path for later: Kyutai Hibiki-Zero (translation with voice transfer) and Qwen3-TTS (voice design).

The spec was written: three modes, architecture, voice matching, latency budget, costs, 7 milestones and a test plan. Decisions were logged. Next was M1, a one-way Spanish → English pipe on the Mac.

*2026-11-12, free path and Oracle hosting added.* A free, fully open-source path: Qwen3-ASR (hears 30 languages) → Qwen3.5 small model (translates) → Qwen3-TTS (speaks 10 languages, designs and clones voices). All Apache 2.0, running on the Mac mini with MLX, behind the same adapters as the paid path, so every call could use either. Oracle Cloud's Always Free Arm VM (now 2 OCPU / 12 GB, no GPU) would be the free public server for Twilio and web rooms. It's too small to run the models live, so they would stay on the Mac mini behind a Tailscale tunnel. M1 would start with the free path, since it needs no accounts, then add the OpenAI path and compare speed side by side. Only phone-bridge minutes (Twilio) would still cost money on the free path.

*2026-11-12, launch languages chosen.* Spanish, Arabic, Chinese (Mandarin), Vietnamese, Portuguese, Russian, Hindi and Filipino (Tagalog). I picked Spanish, Hindi, Vietnamese and Filipino; Arabic, Chinese, Portuguese and Russian are among the most common home languages of US English learners (NCES, fall 2021). The free path hears and translates all 8. Its voice (Qwen3-TTS) speaks only Spanish, Chinese, Portuguese and Russian, so Arabic, Vietnamese, Hindi and Filipino would try open voices first (Chatterbox Multilingual, OmniVoice) and fall back to ElevenLabs. A new milestone M5 (launch languages) went after the web room; phone bridge, in-person and polish moved to M6–M8. Next wave: Haitian Creole, Hmong, Urdu, Swahili, Somali. Haitian Creole and Hmong need engines we haven't found yet.
