# Handoff: Maya

Updated 2026-12-16. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** A voice receptionist for appointment-based businesses, part of ctrlshft AI. It answers calls, books visits, asks before it texts and leaves the front desk a task.
- **Status.** Pilot built and tested on practice calls. No phone line is connected, and there is no public demo.
- **What works.** The workspace, guided practice, the seven restricted tools with the text-consent rule, live voice in the browser, and the phone path with signed webhooks, keypad consent, transfers and a text outbox. 66 automated tests pass.
- **Two repositories.**
  - Private `nicorudu/maya-voice-agent`: the code, docs and sample data.
  - Public `nicorudu/projects`, folder `maya-voice-agent/`: this write-up and pictures of real output. No source.

## 2. Next

- Connect a phone number and run real calls.
- Test native Windows and macOS startup, a physical microphone and speaker, and a production deployment.

## 3. Rules

1. **The model never acts on its own.** It can call seven tools, and the tools enforce the rules.
2. **A text needs a recorded yes.**
3. **No secrets here.** This folder holds write-ups and pictures only.
4. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
5. **Private first, then this folder.** Keep the status line in `showcase.json`, this page and the top-level README the same.

## 4. About the pictures

The five desktop and five phone pictures come from the project's own start page. The location shown is an independent demonstration with no affiliation to the real business, and every contact, call and text is fictional test data.
