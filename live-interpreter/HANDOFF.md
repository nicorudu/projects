# Handoff — Live Interpreter

Updated 2026-12-02. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** Real-time translated phone calls and conversations in a natural, matched voice, on a regular phone call, in a shared web room, or face to face.
- **Status.** Planning: formal plan written, build starts next.
- **Done.** Research, use cases, the v0 spec, the decision log and plan version 1.1. v0 is English ↔ Spanish.
- **Two repositories.**
  - Private `nicorudu/live-interpreter`: the working home, with the plan, spec, research and, from M0, the code.
  - Public `nicorudu/projects`, folder `live-interpreter/`: this write-up. No source.

## 2. Next milestones

1. **M0:** the scaffold, adapter interfaces and an automated end-to-end test with fake engines.
2. **M1:** a one-way Spanish → English pipe on the Mac, free path first, with latency measured at every stage.
3. Matched voices, then the web room, the phone bridge and in-person mode, which together make v0.

## 3. Rules

1. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, the README and the top-level README the same.
2. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
3. **No audio, transcripts, call logs or keys** in any repository, ever.
