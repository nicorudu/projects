# Handoff — Mitzi

Updated 2026-12-19. Read this first, then the [README](README.md).

## 1. Where it stands

- **What she is.** An AI language tutor, planned as an iPhone app for Meta Ray-Ban Display glasses, with Pocket mode on the phone alone. She labels the things around you, keeps them as flashcards of your own life, and talks with you until you speak. First language: Japanese.
- **Status.** Planning: design done, no app code yet; the iPhone app comes next, then Meta Ray-Ban Display glasses.
- **What exists.** The whole design, signed off on December 19: what she teaches and how, her look and twelve faces, every screen for the phone and the lens, her sounds, the system behind her, the tests and the dates. Also three word packs and two throwaway prototypes. Before that: the brainstorm, a check of prior work, and two practice sessions with her in an AI voice app (2026-11-24 and 2026-11-25).
- **What changed since the first plan.** Building my own glasses is parked; she's an app for Meta's. Mitzi is now the one name for the app, the brand and the character. The whole design comes before any code.
- **Two repositories.**
  - Private `nicorudu/mitzi`: the working home, with the plan, research, her prompts, session notes and, once the build starts, the app code.
  - Public `nicorudu/projects`, folder `mitzi/`: this write-up. No source.

## 2. Next

1. Set up the build: the accounts, the repository and an empty app. Planned to start December 24. The first milestone is one label from my own app on Meta's simulated glasses.
2. Practice sessions in a voice app that may hear sound, with a trap test: say a word too short on purpose and see if she catches it.
3. A native-speaker spot-check of her Japanese, in one short session with a paid tutor.
4. Run ten tests on the iPhone that say whether the glasses plan can work, then order the glasses. Planned for January 14.
5. Film the first video of the series, about designing an AI tutor before writing a line of code.

## 3. Rules

1. **Family privacy.** The story is told in the README's "Why I'm building this" and nowhere in more detail. No family member's name, age, origin, home, history, photo or recording, here or on the website. Every file and picture gets checked for this before a pull request.
2. **One name.** Mitzi is the app, the brand and the character, and she's "she," never "it."
3. **Design before code.** That rule held: the design was signed off before a line of app code. From here on, a change starts in the design.
4. **Say what's true today.** Drawings are labeled as drawings, plans are called plans, and every number comes with where it's from.
5. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, this page, the README and the top-level README the same.
6. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
7. **No camera captures, audio, transcripts or keys** in any repository, ever.
8. **No secrets or raw data here.** Mitzi's prompts, session notes and plans stay in the private repo; this folder describes them and doesn't publish them.

## 4. Refreshing the pictures

All three pictures in `media/web/` are design drawings from December 2026:

- `lens-walk.webp`: what the lens shows during a label walk.
- `phone-screens.webp`: the main phone screens.
- `mitzi-faces.webp`: her twelve faces, from the approved artwork. Never redraw or recolor her.

Replace the first two with real screenshots when the app runs, first from the phone and Meta's simulated glasses, later from the real lens. Leave out anything showing the camera's view of the home, family members, other people, or a chat with personal details in it. When a picture changes, update its alt text in the README, the build log and `showcase.json`.
