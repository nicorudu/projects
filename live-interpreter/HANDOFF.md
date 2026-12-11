# Handoff — Live Interpreter

Updated 2026-12-11. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** Real-time translated phone calls to any phone. A server places two calls through Twilio and passes only translated speech between them, using OpenAI `gpt-realtime-translate`, one session per direction. A matched voice, a web room and in-person mode come after the first release.
- **Status.** Planning: plan restarted as a production build, phone calls first.
- **Done.** Research, use cases, the decision log and plan version 2.0 (2026-12-09), which replaces the November plan, updated to 2.1 on 2026-12-10. Release 1.0 is English ↔ Spanish, for one user, built to production standard on cloud APIs. The technical design, version 1 (2026-12-10).
- **What works.** Phase 0, the foundation: audio conversion, the call bridge, a fake engine, the timing log, configuration, secrets and a health check, run by GitHub Actions on every push. From Phase 1: the Twilio audio connection with one-time tokens per leg, the coordinator that pairs the two legs, and the OpenAI translation engine. 116 tests pass, and a live check translates a Spanish sentence through the real API on every push (first translated speech 2.6 s after the speaker began). No real phone call has been made yet.
- **Two repositories.**
  - Private `nicorudu/live-interpreter`: the working home, with the plan, research, design and code.
  - Public `nicorudu/projects`, folder `live-interpreter/`: this write-up. No source.

## 2. Next

1. **Finish Phase 1, the first translated phone call,** English ↔ Spanish, with the delay measured. In order: track the phone's playback queue and trim silence, with delay logged per phrase; place the two calls through Twilio, with the spoken disclosure; a protected start-call page, tested with Playwright; find the session setting that returns the speaker's own words.
2. **The first real call:** a Twilio account and number, a tunnel from the Mac, and a Spanish speaker.
3. **Hardening, the web console and a quality suite,** which together make release 1.0.
4. **Pictures.** A recorded demo call after Phase 1 is the first thing worth showing here. Add it to `media/web/`, set `hero` in `showcase.json`, and update the status line in all three places at once.

## 3. Rules

1. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, this page and the top-level README the same.
2. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
3. **No audio, transcripts, call logs or keys** in any repository, ever.
4. **No secrets or raw data here.** Keys stay in the OS keychain, the host's secret store or GitHub secrets; never in a repository or in chat. No phone numbers or account IDs in this folder.
5. **No voice cloning.**

## 4. Refreshing the pictures

There are no pictures yet. The private repository has no screenshots, boards or recordings to show, and nothing with a screen exists until the console is built. The README draws the architecture and each build step as Mermaid diagrams instead, from the private repository's design doc. When a demo call is recorded, check it holds no real phone numbers, names or other people's voices without their agreement before it goes in `media/web/`.
