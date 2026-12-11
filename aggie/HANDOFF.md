# Handoff — Aggie

Updated 2026-12-11. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** A tool that takes a plain-language request, carries out the task once in a test copy of a web app, checks the result, and writes a how-to guide from that run.
- **Status.** Building a local guide studio with five verified fictional app demos.
- **What works.** In Fieldbook, local Studio can create a client or assign one to a territory, show the verification evidence, and export an edited guide. If a create request leaves out the name or territory, the requester can supply it in a follow-up. Four additional purpose-built sandboxes exercise appointment scheduling, story creation, ticket priority and a numeric reorder point with independently checked results. The command-line model planner can also create a Fieldbook client. The automated suite grew from 51 passing checks on December 1 to 52 on December 2, and to 63 once the four new apps were in. In the separate November 27 trial, all 40 repeated model runs and one additional short-session run passed the grader used that day. The landing page and its case study are live at aggie.nicorueda.com.
- **Pending validation.** A person new to the fictional CRM still needs to follow a guide independently. A held-out trial on an independently built, unfamiliar application is also pending.
- **Two repositories.**
  - Private `nicorudu/aggie`: the working home, with the code and the planning notes.
  - Public `nicorudu/projects`, folder `aggie/`: this write-up and pictures of real output. No source.

## 2. Next

- **Reader test.** Have three people who are new to the fictional CRM follow the exported guide independently on a fresh copy. Check each saved assignment.
- **Unfamiliar application.** Choose an independently built, authorized sandbox with fictional records, hold out its workflow instructions and independently verify a supported task’s saved result.

## 3. Rules

1. **Never call something checked when it was not.** A run that cannot be confirmed gets a receipt and no guide.
2. **Aggie gets an address, a test account and a request.** It never reads the app's code, its database or the answer keys.
3. **Test data only.** No live product, no real customer records.
4. **Frozen answer keys stay frozen.** They do not change to fit the runner.
5. **A run with a real model costs money.** Each one needs Nico's go-ahead.
6. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
7. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, this page and the top-level README the same.
8. **No secrets or raw data here.** Keys and test accounts stay in the private repo's `.env`; this folder holds the write-up, films and screenshots only.

## 4. Refreshing the pictures

The `guide-*` images document the November 27 illustrated export. The six `studio-*` WebPs other than `studio-client-question` show the branded Studio during the same verified Maple Street Bakery run (Central to West). Refresh them together from a verified synthetic portfolio session. `studio-client-question.webp` is the shipped follow-up question screen, from the private repo's `docs/images/`, made by the Studio browser tests on synthetic records. `first-studio-guide.webp` is the first working Studio from the December 1 snapshot, kept in the private repo's design history.

The five entries in `showcase.json` pair each verified recording with its poster, English captions and video checksum. The singular `walkthrough` entry repeats Fieldbook for older consumers. The `*-walkthrough-step-*` and `*-walkthrough-result` PNGs are the evidence galleries from the same runs as the films.

The two `design-*-overview.webp` images show the complete Studio and identity canvases at reduced resolution. Keep editable sources and working artwork in the private project archive. Use captured application and guide screenshots to show the workflow in detail; the README redraws each build step as a Mermaid diagram.
