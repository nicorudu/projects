# Aggie

Type what you want to show someone in a web app. Aggie does the task once in a test copy of the app, checks that it worked, and writes the how-to guide from that one run, with real screenshots.

![Aggie Studio shows six recorded steps and confirms that Maple Street Bakery changed from Central to West after reopening the client](media/web/studio-guide.webp)

The demo starts with one request, “Show a new rep how to assign Maple Street Bakery to West Territory.” Aggie opened Fieldbook, changed the assignment, and reopened the bakery’s record. It captured fourteen screenshots during the run and chose seven illustrations for the six-step guide, including the final result.

[Watch the 27-second Studio walkthrough](media/web/studio-walkthrough.mp4) to see the request, the reopened record and the illustrated guide export. The recording is silent.

## Why I'm building this

How-to guides for software are written by hand. Someone clicks through the product, takes screenshots, writes the steps, and does it all again when a button moves. Tools that write the guide for you usually record a person clicking, or describe steps nobody has checked.

I want the guide to come from a run that really happened, and to say so only when the result was confirmed. If Aggie cannot confirm the result, it should say that instead of handing over a guide.

## Status

Building a local Studio for verified territory-assignment guides on a fictional CRM.

| Area | State |
|---|---|
| Runner | Drives a real browser through the visible pages of a test app, one step at a time |
| Tasks | Studio assigns a client to a territory. The command-line model planner also supports creating a client on the test CRM. |
| Checking | After saving, it opens the record again and reads the value from the page |
| Guide | A written guide with numbered screenshots, plus a receipt for every run |
| Tested on | One fictional CRM I built as a test app. Not tried on a real product yet |
| Interface | In the local Studio, create a project, connect a test account, enter the request, and inspect the result and screenshots. |
| Editing and export | Edit a guide’s title, instructions or step order. Export illustrated HTML or text-only Markdown. Edited copies carry a draft label and preserve the verified source. |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The code is in a private repository for now. This folder holds the write-up and real output.

## Aggie Studio

These six views come from the same run of my local Studio with the fictional Fieldbook CRM. In App knowledge I can ask how to repeat the assignment, inspect the saved steps, and open the run that supports the answer.

| Workspace | Run evidence |
|---|---|
| ![The Aggie Studio workspace: a box to type what you want to show, the connected test CRM, the latest guide and the list of runs](media/web/studio-workspace.webp) | ![The run evidence page in Aggie Studio: a verified run, the territory before and after, and the fourteen screenshots captured during the run](media/web/studio-evidence.webp) |

| Ask a question | Edit a guide |
|---|---|
| ![App knowledge in Aggie Studio: a question answered with the steps of a saved guide and a link to the run it came from](media/web/studio-knowledge.webp) | ![Editing a saved guide in Aggie Studio: each step with its source screenshot, and buttons to move a step up or down](media/web/studio-editor.webp) |

On a phone the verified result appears near the top of the guide, with its screenshots available to open at full size.

![Aggie Studio on a phone-sized screen showing the reopened Maple Street Bakery record and its confirmed territory](media/web/studio-mobile.webp)

## Designing the identity and the guide

The logo began with studies of a face made from two curls. I kept the curls wide, narrowed the face, and paired the violet Spiral with a black Outfit wordmark. The header places the symbol to the left of the name. When the name stands alone, a miniature Spiral takes the place of the dot on the i.

| Developing the Spiral | Approved configurations |
|---|---|
| ![Original Aggie design study comparing versions of the Spiral](media/web/design-spiral-study.webp) | ![Approved Aggie symbol, horizontal lockup and standalone wordmark](media/web/design-brand-configurations.webp) |

I designed the guide around the check a reader might need to make: which record changed, and what did it show when it was reopened? The design puts the recorded steps beside the result and links each one to a captured frame.

| Project workspace design | Guide review design |
|---|---|
| ![Studio workspace design with the assignment composer and latest guide](media/web/design-project-workspace.webp) | ![Studio guide-review design pairing the numbered steps with the reopened client record](media/web/design-guide-review.webp) |

## Earlier guide exports

This example comes from the November 27 Fieldbook run. It shows how the illustrated guide read before the current Studio design.

![A guide written by Aggie: the request, what you need before you start, and step 1 with a real screenshot of the test CRM](media/web/guide-01-steps.webp)

## How it works

```
your request ─► Aggie signs in to the test app ─► the planner chooses each step
                                                        │
                    guide with real screenshots ◄─ Aggie reopens the record and reads the result
```

- **It only gets what a person would get:** an address, a test account and the request. It never sees the app's code or database.
- **Choosing the steps.** Studio uses a rule-based planner for territory assignments. The command-line tool can also use a Claude model. Both use the same browser runner to carry out the steps and check what happened.
- **Five possible answers.** Done and confirmed; it was already that way; I need to know which one you mean; I am not allowed to; I could not confirm it. A confirmed change produces a guide when the run finishes without having to sign in again after the steps have begun.
- **Test data only.** It works in a sandbox with fictional records, never in a live product.

## What it refuses to do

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

## How I test it

The test app can be reset to a named starting state, including the awkward ones in the table above. A separate grader reads the app's saved data directly and compares it with an answer key that Aggie never sees. A run passes only if the saved data is right, nothing extra was changed, and Aggie reported the right one of the five answers.

On November 27 I ran eight cases five times each with a Claude model, then ran one short-session case separately. All 41 passed that day’s grader on the fictional CRM. The short-session run finished before the session expired.

On December 1 all 51 automated checks passed. The Studio browser test used its rule-based planner to make a territory assignment, inspect the screenshots, edit and reopen the guide, and download both formats. On December 2 the suite passed 52 of 52 tests in 26.3 seconds, and the production build passed.

## Next validation milestones

- Have three new readers follow the exported guide on a fresh copy of the fictional CRM. Check whether each reader assigns the correct client without coaching.
- Try a supported task on a second application in an authorized sandbox with fictional records. Check the saved result independently.

## Layout

```
aggie/
├── README.md       this page
├── HANDOFF.md      where it stands and what's next
├── BUILDLOG.md     dated progress entries, newest first
├── showcase.json   short summary for the portfolio site (nicorueda.com)
└── media/web/      pictures of real output
```
