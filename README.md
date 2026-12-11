# Nico Rueda · Projects

I build AI software and hardware: tools I use every day, and devices that put AI on the desk, the wrist and the face. Each folder here is the public story of one build, with its status, a build log and pictures of real output.

**[nicorueda.com](https://nicorueda.com)** · **[The Lab](https://nicorueda.com/lab)**

## Featured

<table>
<tr>
<td width="33%" valign="top">
<a href="./orbital-anomaly-copilot"><img src="orbital-anomaly-copilot/media/web/globe-overview.webp" alt="About 550 geostationary satellites in a ring around Earth on a 3D globe, with flagged events and the copilot panel"></a>
<br><b><a href="./orbital-anomaly-copilot">Orbital Anomaly Copilot</a></b>
<br>Ask plain-English questions about satellites in geostationary orbit and see the answer on a 3D globe. Code computes every number; the AI only words the answer.
</td>
<td width="33%" valign="top">
<a href="./aggie"><img src="aggie/media/web/studio-guide.webp" alt="Aggie Studio showing six recorded steps and a verified result"></a>
<br><b><a href="./aggie">Aggie</a></b>
<br>Type a task. Aggie does it once in a test copy of a web app and writes the how-to guide, with real screenshots and a check that it worked. <a href="https://aggie.nicorueda.com/case-study/">Case study</a>
</td>
<td width="33%" valign="top">
<a href="./agent-controller"><img src="agent-controller/media/web/rev3b-print-v02-01-front.webp" alt="The agent controller dock with its tilted screen and the detachable controller in front"></a>
<br><b><a href="./agent-controller">AI Agent Controller</a></b>
<br>A desk dock and detachable controller for AI coding agents: glance at every session, approve, and talk to them without switching windows.
</td>
</tr>
</table>

## Hardware

| Project | Status | Description |
|---|---|---|
| [agent-controller](./agent-controller) | Building: the dock's display runs on the bench, showing live Claude Code, Codex, Cursor, ChatGPT, Claude and Grok sessions and a shared to-do list; shell ready to print | Desk dock + detachable controller for Claude Code and other AI agents (hardware + firmware + Python) |
| [neuralband](./neuralband) | Building. Mac pinch preview ready for MyoWare integration. | Camera-free wrist controller for pointing, grabbing, and dragging (XIAO firmware + Swift) |
| [mitzi](./mitzi) | Planning: Phase 0 write-up done; a week of talking with Suki, then the phone prototype | Glasses with a language tutor inside: they label your world, build your flashcards, and give you a conversation partner who sees what you see (first language: Japanese) |

## Software

| Project | Status | Description |
|---|---|---|
| [orbital-anomaly-copilot](./orbital-anomaly-copilot) | Built end to end on public data; demo video next | Ask plain-English questions about satellites in geostationary orbit and see the answer on a 3D globe; code computes every number, the AI only picks the query and words the answer (Python + CesiumJS + Claude API) |
| [aggie](./aggie) | Building a local guide studio with five verified fictional app demos | Type a task; it does it once in a test copy of a web app and writes the how-to guide with real screenshots and a check that it worked (TypeScript + Claude API). [Watch the case study](https://aggie.nicorueda.com/case-study/) |
| [per-my-last-nerve](./per-my-last-nerve) | Live demo for fictional classroom notes, with an optional account page  | Teachers say what they actually mean about a rough day; it rewrites that into a professional, parent-facing email, on the device (TypeScript + WebGPU). [Try the demo](https://permylastnerve.nicorueda.com/) |
| [pimi](./pimi) | Building: runs my real pipeline end to end; topic research, scripting and finishing a reel tested through the app | A studio sidekick for my short videos: a desktop app in front of Claude Code that finds topics, writes the scripts, edits the reels and gets the post ready (Node.js + Preact) |
| [mouthit](./mouthit) | Building: silent lip dictation in the browser, with a personal training studio | Mouth words silently at a webcam and it types them; recognition stays in the browser (TypeScript + ONNX) |
| [wispr-faux](./wispr-faux) | In daily use: steps 1–6 of the plan done; a week of real use to find what needs fixing | Push-to-talk dictation for the Mac (and Windows), transcribed and cleaned up on the computer (Swift + C#) |
| [relay](./relay) | Mac source beta (0.3.0 beta 1), tested with Codex CLI and Claude Code on Apple silicon | Menu-bar app that warns when Codex or Claude Code nears its usage limit and hands the work to the other agent (Swift + Python) |
| [ruedatv](./ruedatv) | In use every day on our TV | Our living room TV's own home screen: family calendar, weather, sketches from a phone, built on Free My TV (Java + JavaScript) |
| [live-interpreter](./live-interpreter) | Planning: plan restarted as a production build, phone calls first | Real-time translated phone calls to any phone (TypeScript) |

## How this repo works

Each project folder is a public overview: a README with the story, status and pictures of real output, a build log, a short handoff, `showcase.json` and `media/web/` images. The code, CAD, firmware and planning notes for each project live in its own private repository. Work lands there first, then the overview here is updated.

Each status line above matches the project's `showcase.json`, the file nicorueda.com reads. When a project's status changes, update both.
