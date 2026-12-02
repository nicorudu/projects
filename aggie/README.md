# Aggie

Type what you want to show someone in a web app. Aggie does the task once in a test copy of the app, checks that it worked, and writes the how-to guide from that one run, with real screenshots.

[Visit the Aggie landing page](https://aggie.nicorueda-cf.workers.dev/) · [Watch all five videos in the Aggie case study](https://aggie.nicorueda-cf.workers.dev/case-study/)

![Aggie Studio shows six recorded steps and confirms that Maple Street Bakery changed from Central to West after reopening the client](media/web/studio-guide.webp)

The demo starts with one request, “Show a new rep how to assign Maple Street Bakery to West Territory.” Aggie opened Fieldbook, changed the assignment, and reopened the bakery’s record. It captured fourteen screenshots during the run and chose seven illustrations for the six-step guide, including the final result.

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

## Design boards

The Studio board maps the workspace, run review, evidence viewer and editor. The identity board shows the design process for Aggie across one canvas.

| Studio board overview | Identity board overview |
|---|---|
| ![Entire Studio design board at a distance, with the workspace and guide review above the evidence and editing flows](media/web/design-studio-overview.webp) | ![Entire visual identity board at a distance, showing how the work is arranged across the canvas](media/web/design-identity-overview.webp) |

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
- **Choosing the steps.** Studio uses local rules to interpret supported requests and choose actions from the visible controls. The command-line tool can also use a Claude model. Both use the same browser runner to carry out the steps and check what happened.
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
- Trial a supported task on an independently built, unfamiliar application in an authorized sandbox. Keep the workflow instructions hidden and check the saved result independently.

## Layout

```
aggie/
├── README.md       this page
├── HANDOFF.md      where it stands and what's next
├── BUILDLOG.md     dated progress entries, newest first
├── showcase.json   short summary for the portfolio site (nicorueda.com)
└── media/web/      recordings, captions, posters and screenshots
```
