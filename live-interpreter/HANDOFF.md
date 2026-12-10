# Handoff — Live Interpreter

Updated 2026-12-09. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** Real-time translated phone calls to any phone. A matched voice, a web room and in-person mode come after the first release.
- **Status.** Planning: plan restarted as a production build, phone calls first.
- **Done.** Research, use cases, the decision log and plan version 2.0 (2026-12-09), which replaces the November plan. Release 1.0 is English ↔ Spanish, for one user, built to production standard on cloud APIs.
- **Two repositories.**
  - Private `nicorudu/live-interpreter`: the working home, with the plan, research and, from Phase 0, the code.
  - Public `nicorudu/projects`, folder `live-interpreter/`: this write-up. No source.

## 2. Next milestones

1. **Phase 0:** the foundation: design doc, tests on every push, audio conversion and an automated end-to-end test with a fake engine.
2. **Phase 1:** the first translated phone call, English ↔ Spanish, with the delay measured.
3. Hardening, the web console and a quality suite, which together make release 1.0.

## 3. Rules

1. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, the README and the top-level README the same.
2. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
3. **No audio, transcripts, call logs or keys** in any repository, ever.
