# Aggie

Type what you want to show someone in a web app. Aggie does the task once in a test copy of the app, checks that it worked, and writes the how-to guide from that one run, with real screenshots.

[Visit the Aggie landing page](https://aggie.nicorueda.com/) · [Watch all five videos in the Aggie case study](https://aggie.nicorueda.com/case-study/)

![Aggie Studio shows six recorded steps and confirms that Maple Street Bakery changed from Central to West after reopening the client](media/web/studio-guide.webp)

The demo starts with one request, “Show a new rep how to assign Maple Street Bakery to West Territory.” Aggie opened Fieldbook, changed the assignment, and reopened the bakery’s record. It captured fourteen screenshots during the run and chose seven illustrations for the six-step guide, including the final result.

![The run evidence page in Aggie Studio: a verified run, the territory before and after, and the fourteen screenshots captured during the run](media/web/studio-evidence.webp)

## Watch the walkthroughs

[Play the five narrated demos in the portfolio](https://nicorueda.com/lab). Each film starts with a request in Aggie Studio. The Dispatch, Folio, Harbor, and Verdant films show Aggie making and saving the change in the app, then return to Studio for the verified result and guide.

| Recording | Task | Captions |
|---|---|---|
| [Fieldbook](media/web/fieldbook-walkthrough.mp4) | Move Maple Street Bakery from Central to West and export its guide. | [English captions](media/web/fieldbook-captions.vtt) |
| [Dispatch](media/web/dispatch-walkthrough.mp4) | Reschedule the Harbor Pump inspection for Thursday afternoon. | [English captions](media/web/dispatch-captions.vtt) |
| [Folio](media/web/folio-walkthrough.mp4) | Create *The Night Orchard* in the Culture section. | [English captions](media/web/folio-captions.vtt) |
| [Harbor](media/web/harbor-walkthrough.mp4) | Raise the priority of *Damaged sample delivery* to Urgent. | [English captions](media/web/harbor-captions.vtt) |
| [Verdant](media/web/verdant-walkthrough.mp4) | Set the reorder point for the Marlowe watering can to 24. | [English captions](media/web/verdant-captions.vtt) |

### Walkthrough evidence

Open a gallery to inspect the screenshots from the same run as the film.

<details>
<summary>Dispatch evidence</summary>

- [Open the inspection](media/web/dispatch-walkthrough-step-01.png)
- [Open the appointment editor](media/web/dispatch-walkthrough-step-02.png)
- [Set Thursday afternoon](media/web/dispatch-walkthrough-step-03.png)
- [Save the appointment](media/web/dispatch-walkthrough-step-04.png)
- [Inspect the reopened result](media/web/dispatch-walkthrough-result.png)

</details>

<details>
<summary>Folio evidence</summary>

- [Open the new-story form](media/web/folio-walkthrough-step-01.png)
- [Enter the title](media/web/folio-walkthrough-step-02.png)
- [Select Culture](media/web/folio-walkthrough-step-03.png)
- [Create the story](media/web/folio-walkthrough-step-04.png)
- [Inspect the reopened result](media/web/folio-walkthrough-result.png)

</details>

<details>
<summary>Harbor evidence</summary>

- [Open the ticket](media/web/harbor-walkthrough-step-01.png)
- [Open the priority editor](media/web/harbor-walkthrough-step-02.png)
- [Set Urgent](media/web/harbor-walkthrough-step-03.png)
- [Save the priority](media/web/harbor-walkthrough-step-04.png)
- [Inspect the reopened result](media/web/harbor-walkthrough-result.png)

</details>

<details>
<summary>Verdant evidence</summary>

- [Open the item](media/web/verdant-walkthrough-step-01.png)
- [Open the reorder editor](media/web/verdant-walkthrough-step-02.png)
- [Enter 24](media/web/verdant-walkthrough-step-03.png)
- [Save the reorder point](media/web/verdant-walkthrough-step-04.png)
- [Inspect the reopened result](media/web/verdant-walkthrough-result.png)

</details>

## Why I'm building this

How-to guides for software are written by hand. Someone clicks through the product, takes screenshots, writes the steps, and does it all again when a button moves. Tools that write the guide for you usually record a person clicking, or describe steps nobody has checked.

I want the guide to come from a run that really happened, and to say so only when the result was confirmed. If Aggie cannot confirm the result, it should say that instead of handing over a guide.

## Status

Building a local guide studio with five verified fictional app demos.

| Area | State |
|---|---|
| Runner | Drives a real browser through the visible pages of a test app, one step at a time |
| Tasks | Local Studio can assign a Fieldbook client to a territory or create one from an everyday request. “Show me how to add a client” prompts for the name and territory. Studio reopens the saved record before generating the guide. |
| Checking | After saving, it opens the record again and reads the value from the page |
| Guide | A written guide with numbered screenshots, plus a receipt for every run |
| Tested on | Five purpose-built fictional apps. Testing with an independently built, unfamiliar application is still ahead. |
| Interface | In the local Studio, create a project, connect a test account, enter the request, and inspect the result and screenshots. |
| Editing and export | Edit a guide’s title, instructions or step order. Export illustrated HTML or text-only Markdown. Edited copies carry a draft label and preserve the verified source. |
| Tests | 63 automated tests pass on the latest integrated build |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The code is in a private repository for now. This folder holds the write-up and real output.

## What it looks like

These views come from the same run of my local Studio with the fictional Fieldbook CRM.

**Start from the workspace.** It keeps the request box, the connected test CRM, the latest guide and the list of runs together.

![The Aggie Studio workspace: a box to type what you want to show, the connected test CRM, the latest guide and the list of runs](media/web/studio-workspace.webp)

**Ask a question.** In App knowledge I can ask how to repeat the assignment, inspect the saved steps, and open the run that supports the answer.

![App knowledge in Aggie Studio: a question answered with the steps of a saved guide and a link to the run it came from](media/web/studio-knowledge.webp)

**Edit the guide.** Each step sits next to the screenshot it came from, with buttons to move a step up or down.

![Editing a saved guide in Aggie Studio: each step with its source screenshot, and buttons to move a step up or down](media/web/studio-editor.webp)

**Read it on a phone.** The verified result appears near the top of the guide, with its screenshots available to open at full size.

![Aggie Studio on a phone-sized screen showing the reopened Maple Street Bakery record and its confirmed territory](media/web/studio-mobile.webp)

## How it works

```mermaid
flowchart LR
    subgraph studio["Aggie Studio, on my machine"]
        REQ["Request in plain words"]
        SRV["studio/server.ts<br/>projects, jobs, exports"]
        LIB[("Run library<br/>runs + guide revisions")]
    end
    subgraph engine["Aggie engine"]
        PL["Planner<br/>local rules or Claude"]
        RUN["runner.ts<br/>acts, then reopens the record"]
        BR["browser.ts<br/>headless Chrome"]
        GD["guide.ts<br/>receipt, guide, project"]
    end
    subgraph sandbox["Test app, fictional data"]
        APP["Fieldbook CRM<br/>+ four demo apps"]
        DB[("App database")]
        GR["Grader<br/>answer keys Aggie never sees"]
    end
    REQ --> SRV --> RUN
    PL <--> RUN
    RUN --> BR --> APP --> DB
    RUN --> GD --> LIB
    SRV <--> LIB
    DB -. "read directly" .-> GR
```

**The rule that shapes everything: never call something checked when it was not.** A web app can say "Client saved." and save nothing. One of my test states does exactly that. So the planner only proposes actions, and its report is never the result. The runner decides the result itself: after saving, it opens the record again and reads the field from the page. A run gets a guide only if that check confirms the change. Every other run gets a receipt that says what happened and no guide.

It only gets what a person would get: an address, a test account and the request. It never sees the app's code, its database or the answer keys.

Here it is in the order I built it, each step sitting on the ones before it.

### Step 1: a test app and a grader Aggie can't see

```mermaid
flowchart LR
    SC["scenarios.ts<br/>named starting states"] --> RS["reset.ts"] --> DB[("Fieldbook SQLite")]
    SRV["fixtures/crm/server.ts<br/>clients, territories, sign-in"] <--> DB
    KEYS[("answer-keys.json<br/>10 cases")] --> CHK["evaluation/check.ts"]
    DB -. "fresh read" .-> CHK
    CHK --> V["pass or fail"]
```

- **A small fictional CRM.** Clients, territories, search, create and edit forms, a sales-rep account that can edit and a read-only account that cannot.
- **Awkward starting states on demand.** Two clients with the same name, a record that's already assigned, a save that saves nothing, a sign-in that expires after 15 seconds, and a relabeled UI.
- **A separate grader.** It reads the saved data straight from the database and compares it with an answer key. A run passes only if the saved data is right, nothing extra was changed, and Aggie reported the right answer.

### Step 2: the runner and its browser

```mermaid
flowchart LR
    G["Goal + test account"] --> RUN["runner.ts<br/>25 actions, 2 sign-ins,<br/>2 minutes max"]
    RUN --> BR["browser.ts<br/>throwaway Chrome profile,<br/>DevTools protocol"]
    BR --> OBS["What the page shows<br/>links, buttons, fields"]
    OBS --> PL["assign-rules.ts<br/>proposes one action"]
    PL --> RUN
    RUN --> REC[("record.ts<br/>run.json + a screenshot<br/>each side of every step")]
```

- **Visible controls only.** The planner reads the names of links, buttons and fields, and knows nothing about any app's addresses or ids.
- **Five possible answers.** Done and confirmed; it was already that way; I need to know which one you mean; I am not allowed to; I could not confirm it.
- **No credentials in the record.** Sign-in is never captured and the password is never written.

### Step 3: a guide written from the run

```mermaid
flowchart LR
    REC[("run.json + screenshots")] --> GD["guide.ts"]
    GD --> RCPT["receipt.md<br/>every run"]
    GD --> ELIG{"Change confirmed<br/>and no restart?"}
    ELIG -- "yes" --> PRJ[("guide/project.json<br/>steps as editable data")]
    PRJ --> MD["guide.md + images"]
```

- **Nothing invented.** Each instruction comes from an action the runner performed, and each stated fact from something it read on screen.
- **Where to start.** The runner records every page it lands on and what brought it there, so the guide opens with the starting page and the link that leads back to it.
- **Editable without a new run.** The guide is built as data first, each step tied to the screenshot behind it, then rendered.

### Step 4: a Claude model as planner

```mermaid
flowchart LR
    OBS["What a person would see<br/>no sign-in page, no password"] --> M["planners/model.ts<br/>Claude via Anthropic SDK"]
    M --> P["One proposed action<br/>or a claimed result"]
    P --> RUN["runner.ts"]
    RUN --> CHK{"Fits the page?<br/>Right record, right value?"}
```

- **The model only proposes.** The runner refuses a proposal that doesn't fit the page, and accepts a reported change only if the reopened page is that exact record and shows the expected value.
- **Created has to be shown.** A new record must first appear right after the step that sent the form with its name, and no other record with that name may have been seen.
- **A sign-in that runs out.** Aggie signs in again and treats its last step as possibly lost. The answer comes from what the record showed at the start and at the end, so a change is not made twice.

### Step 5: Studio

```mermaid
flowchart LR
    UI["studio/public/app.js<br/>workspace, guide, evidence, editor"] <--> SRV["studio/server.ts<br/>local only"]
    SRV --> RUN["runner.ts"]
    SRV <--> LIB["studio/library.ts"]
    LIB --> REV[("Revisions<br/>source run stays untouched")]
    LIB --> EXP["Export<br/>HTML with images · Markdown"]
    LIB --> AK["App knowledge<br/>search saved guides"]
```

- **One local operator.** Projects, a test account kept in memory, and a run monitor.
- **Edits never touch the source.** A revision refers back to the run and its steps. An edited copy carries a draft label.
- **Answers from saved guides.** A question matches recorded goals, guide titles, checked record names and page titles. No model call, no action in the app, and a clear no when nothing matches.

### Step 6: four more apps and five films

```mermaid
flowchart LR
    APPS["fixtures/showcase<br/>Dispatch · Folio · Harbor · Verdant"] --> WR["planners/workflow-rules.ts<br/>named edits and creates"]
    WR --> RUN["runner.ts"]
    RUN --> GRADE["Each app grades<br/>its own saved state"]
    RUN --> CAM["scripts/showcase<br/>record.mjs · record-studio.mjs"]
    CAM --> RND["render.py<br/>narration, music, captions"]
    RND --> FILM["Five captioned films"]
```

- **New kinds of task.** Reschedule an appointment, create a story, raise a ticket's priority, set a number.
- **Graded outside Aggie.** Each app compares its complete starting and final records, including unrelated ones.
- **Films from real runs.** Each film and its gallery come from the same independently checked run.

### Step 7: asking in your own words

```mermaid
flowchart LR
    T["“Show me how to add a client”"] --> CR["planners/client-request.ts<br/>user words only"]
    CR --> Q{"Name and<br/>territory given?"}
    Q -- "no" --> CL["studio/clarifications.ts<br/>asks a follow-up"]
    CL --> CR
    Q -- "yes" --> RUN["Normal checked run"]
```

- **Only the requester's words count.** The sandbox and captured pages never fill in a missing value for something that will write a record.
- **It asks before it opens a browser.** A partial request waits for the missing name or territory.
- **Optional wording help.** A model can suggest the client and territory from the sentence, and I review the suggestion before any run starts.

## Design boards

The Studio board maps the workspace, run review, evidence viewer and editor. The identity board shows the design process for Aggie across one canvas.

| Studio board overview | Identity board overview |
|---|---|
| ![Entire Studio design board at a distance, with the workspace and guide review above the evidence and editing flows](media/web/design-studio-overview.webp) | ![Entire visual identity board at a distance, showing how the work is arranged across the canvas](media/web/design-identity-overview.webp) |

## How well it works

The test app can be reset to a named starting state, including the awkward ones listed under Limits. A separate grader reads the app's saved data directly and compares it with an answer key that Aggie never sees.

| Measure | Result |
|---|---|
| Model trial, November 27 (8 cases × 5, plus one short-session run) | 41 of 41 passed the grader |
| Repeats of the same case | Same answer every time |
| Model cost for those 41 runs | About $1.62, estimated from token counts at list prices |
| Time per run | 3 to 17 seconds |
| First model runs, one per assignment case | 7 of 7 passed |
| Automated tests, December 1 | 51 of 51 |
| Automated tests, December 2 | 52 of 52, in 26.3 seconds |
| Automated tests, integrated build with five apps | 63 of 63, zero skipped |
| Studio views and dialogs checked for accessibility (desktop and phone) | 11 of 11 passed the automated A/AA audit |
| Demo apps with an independently checked change | 5 of 5 |
| Northstar Training creation | 1 new client, 4-step guide, all 10 original clients unchanged |
| New readers following a guide unaided | Not run yet |

The model trial is one fictional app, one model, one day. The short-session run finished before the sign-in ran out, so a real model has not been through that path yet. Only the rule-based test has. The automated tests use the rule-based planner, so they are engineering checks, not scored trials.

## Limits

These are the cases I test most, because a wrong guide is worse than no guide.

| Situation | What Aggie does |
|---|---|
| Two clients have exactly the same name | Asks which one, and changes nothing |
| The app says "saved" and saves nothing | Reports that it could not confirm the change. No guide |
| The account is read-only | Says why it is blocked. No guide |
| The record is already the way you asked | Says so, and does not invent steps |
| Asked to add a record that already exists | Does not claim it created it |

The end of each guide says how the result was checked:

![The end of a guide: the record reopened after saving, and a section that says how the result was checked](media/web/guide-02-checked.webp)

- **Test data only.** It works in a sandbox with fictional records, never in a live product.
- **Fictional apps I built.** All five apps were built for these demos. Testing with an independently built, unfamiliar application in an authorized sandbox, with the workflow instructions kept hidden and the saved result checked independently, is still ahead.
- **No reader test yet.** Three new readers still need to follow the exported guide on a fresh copy of the fictional CRM, to see whether each assigns the correct client without coaching.
- **Ordinary forms only.** Creating a record works for pages that send an ordinary form. An app that saves another way cannot be confirmed yet.
- **A restart means no guide.** A run that had to sign in again after the steps began can be confirmed, but gets no guide.
- **Supported tasks only.** Studio uses local rules to interpret supported requests and choose actions from the visible controls. The command-line tool can also use a Claude model, and each model run costs money. Both use the same browser runner to carry out the steps and check what happened.
- **One person, one machine.** Studio runs locally for one operator. Hosted team access is not built.

## Built with

TypeScript · Node.js (built-in HTTP server, SQLite and test runner) · headless Chrome over the DevTools protocol · Claude via the Anthropic SDK · axe-core and Playwright for browser checks · Kokoro text-to-speech and ffmpeg for the films · Figma for design · Cloudflare Workers for the landing page.

## Layout

```
aggie/
├── README.md       this page
├── HANDOFF.md      where it stands and what's next
├── BUILDLOG.md     progress entries, one per build step, newest first
├── showcase.json   short summary for the portfolio site (nicorueda.com)
└── media/web/      recordings, captions, posters and screenshots
```
