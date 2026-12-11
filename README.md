# projects

Hardware and software builds by Nicolas Rueda. Portfolio: [nicorueda.com/lab](https://nicorueda.com/lab)

## Projects

| Project | Type | Status | Description |
|---|---|---|---|
| [agent-controller](./agent-controller) | Hardware | Building: the dock's display runs on the bench, showing live Claude Code, Codex, Cursor, ChatGPT, Claude and Grok sessions and a shared to-do list; shell ready to print | Desk dock + detachable controller for Claude Code and other AI agents (hardware + firmware + Python) |
| [mitzi](./mitzi) | Hardware | Planning: idea, research and Phase 0 done; phone prototype next | Glasses with a language tutor inside: they label your world, build your flashcards, and give you a conversation partner who sees what you see (first language: Japanese) |
| [neuralband](./neuralband) | Hardware | Building. Mac pinch preview ready for MyoWare integration. | Camera-free wrist controller for pointing, grabbing, and dragging (XIAO firmware + Swift) |
| [orbital-anomaly-copilot](./orbital-anomaly-copilot) | Software | Built end to end on public data; demo video next | Ask plain-English questions about satellites in geostationary orbit and see the answer on a 3D globe; code computes every number, the AI only picks the query and words the answer (Python + CesiumJS + Claude API) |
| [live-interpreter](./live-interpreter) | Software | Planning: plan restarted as a production build, phone calls first | Real-time translated phone calls to any phone (TypeScript) |
| [pimi](./pimi) | Software | Building: runs my real pipeline end to end; topic research, scripting and finishing a reel tested through the app | A studio sidekick for my short videos: a desktop app in front of Claude Code that finds topics, writes the scripts, edits the reels and gets the post ready (Node.js + Preact) |
| [aggie](./aggie) | Software | Building a local guide studio with five verified fictional app demos | Type a task; it does it once in a test copy of a web app and writes the how-to guide with real screenshots and a check that it worked (TypeScript + Claude API). [Watch the case study](https://aggie.nicorueda.com/case-study/) |
| [per-my-last-nerve](./per-my-last-nerve) | Software | Live demo for fictional classroom notes, with an optional account page  | Teachers say what they actually mean about a rough day; it rewrites that into a professional, parent-facing email, on the device (TypeScript + WebGPU). [Try the demo](https://permylastnerve.nicorueda.com/) |
| [wispr-faux](./wispr-faux) | Software | In daily use: steps 1–6 of the plan done; a week of real use to find what needs fixing | Push-to-talk dictation for the Mac (and Windows), transcribed and cleaned up on the computer (Swift + C#) |
| [mouthit](./mouthit) | Software | Building: silent lip dictation in the browser, with a personal training studio | Mouth words silently at a webcam and it types them; recognition stays in the browser (TypeScript + ONNX) |
| [relay](./relay) | Software | Mac source beta (0.3.0 beta 1), tested with Codex CLI and Claude Code on Apple silicon | Menu-bar app that warns when Codex or Claude Code nears its usage limit and hands the work to the other agent (Swift + Python) |
| [ruedatv](./ruedatv) | Software | In use every day on our TV | Our living room TV's own home screen: family calendar, weather, sketches from a phone, built on Free My TV (Java + JavaScript) |

Each status line matches the project's `showcase.json`, the file nicorueda.com reads. When a project's status changes, update both.

Each project folder is a public overview: a README with the story, status and pictures of real output, a build log, a short handoff, `showcase.json` and `media/web/` images. The code, CAD, firmware and planning notes for each project live in its own private repository. Work lands there first, then the overview here is updated.
