# Nico Rueda · Projects

I build AI software and hardware: tools I use every day, and projects that put AI on the desk, the wrist and the face. Each folder here is the public story of one build, with its status, a build log and pictures of real output.

**[nicorueda.com](https://nicorueda.com)** · **[The Lab](https://nicorueda.com/lab)**

## Featured

<table>
<tr>
<td width="33%" valign="top">
<a href="./pimi"><img src="pimi/media/web/pimi-cover.webp" alt="Pimi's cover: the logo and Reels in your style, next to the recording screen and the mascot"></a>
<br><b><a href="./pimi">Pimi</a></b>
<br>Reels in your style, from topic to final cut: it finds topics, writes the script, runs a teleprompter and edits every take in the look you pick. <a href="https://pimivideo.com">Join the waitlist</a>
</td>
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
</tr>
</table>

## Hardware

| Project | Status | Description |
|---|---|---|
| [agent-controller](./agent-controller) | Building: voice, Codex approvals and the controller's firmware are written and tested on a computer, and a full reprint of the dock is designed; the bench and the printer are next | Desk dock + detachable controller for Claude Code and other AI agents (hardware + firmware + Python) |
| [neuralband](./neuralband) | Building. Mac pinch preview ready for MyoWare integration. | Camera-free wrist controller for pointing, grabbing, and dragging (XIAO firmware + Swift) |

## Software

| Project | Status | Description |
|---|---|---|
| [pimi](./pimi) | Building: desktop demo out; waitlist open at pimivideo.com | Reels in your style, from topic to final cut: finds topics in your niche, writes the script, records you with a teleprompter and edits every take in the look you pick (Claude API, TypeScript, HTML, CSS, JavaScript, SQL, Python, Modal, Vercel, Clerk, Neon, Inngest, Cloudflare). [Join the waitlist](https://pimivideo.com) |
| [orbital-anomaly-copilot](./orbital-anomaly-copilot) | Built end to end on public data: all six build steps done, with a walkthrough video | Ask plain-English questions about satellites in geostationary orbit and see the answer on a 3D globe; code computes every number, the AI only picks the query and words the answer (Python + CesiumJS + Claude API) |
| [afib-ecg-explorer](./afib-ecg-explorer) | Built and tested end to end on public data, with a walkthrough video; a hosted demo is next | A neural network that scores how much a 10-second ECG looks like atrial fibrillation, tested against simple rules, at two hospitals it never saw, on damaged ECGs, and with a direct check of what it looks at; a research demo, not a medical device (Python, PyTorch, scikit-learn, Gradio) |
| [sco-ducks-live](./sco-ducks-live) | Offline v1.0.0 finished; online beta with invite rooms open | A first-person college life game set in an imagined Eugene, Oregon: twelve terms from freshman fall to graduation, plus free roam and invite-only online rooms (JavaScript, Three.js, Cloudflare Workers) |
| [maya-voice-agent](./maya-voice-agent) | In use with ctrlshft AI clients. | An AI voice receptionist for appointment-based businesses: answers calls, books visits, asks before it texts and leaves the front desk a task (Python, FastAPI, OpenAI Realtime API, Twilio) |
| [learn-language-models](./learn-language-models) | Building: the course site is up at learn.nicorueda.com with three courses, 17 chapters and 124 lesson sections, a free guest preview and email sign-in to save progress | Three hands-on courses that teach how a language model works: build and train a tiny one in the browser, learn how a tokenizer joins letters into pieces, and run controlled training experiments (JavaScript, Python, Clerk) |
| [aggie](./aggie) | Building a local guide studio with five verified fictional app demos | Type a task; it does it once in a test copy of a web app and writes the how-to guide with real screenshots and a check that it worked (TypeScript + Claude API). [Watch the case study](https://aggie.nicorueda.com/case-study/) |
| [per-my-last-nerve](./per-my-last-nerve) | Live demo for fictional classroom notes, with an optional account page  | Teachers say what they actually mean about a rough day; it rewrites that into a professional, parent-facing email, on the device (TypeScript + WebGPU). [Try the demo](https://permylastnerve.nicorueda.com/) |
| [mouthit](./mouthit) | Building: silent lip dictation in the browser, with a personal training studio | Mouth words silently at a webcam and it types them; recognition stays in the browser (TypeScript + ONNX) |
| [wispr-faux](./wispr-faux) | In daily use: steps 1–6 of the plan done; a week of real use to find what needs fixing | Push-to-talk dictation for the Mac (and Windows), transcribed and cleaned up on the computer (Swift + C#) |
| [relay](./relay) | Mac source beta (0.3.0 beta 1), tested with Codex CLI and Claude Code on Apple silicon | Menu-bar app that warns when Codex or Claude Code nears its usage limit and hands the work to the other agent (Swift + Python) |
| [live-interpreter](./live-interpreter) | Building: foundation done, first translated call next | Real-time translated phone calls to any phone (TypeScript) |
| [mitzi](./mitzi) | Planning: design done, no app code yet; the iPhone app comes next, then Meta Ray-Ban Display glasses | An AI language tutor who lives in your glasses and your phone: she labels the things around you, turns them into flashcards of your own life, and talks with you until you actually speak (iPhone app for Meta Ray-Ban Display glasses; first language: Japanese) |

## How this repo works

Each project folder is a public overview: a README with the story, status and pictures of real output, a build log, a short handoff, `showcase.json` and `media/web/` images. The code, CAD, firmware and planning notes for each project live in its own private repository. Work lands there first, then the overview here is updated.

Each status line above matches the project's `showcase.json`, the file nicorueda.com reads. When a project's status changes, update both.
