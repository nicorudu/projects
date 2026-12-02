# Aggie

Type what you want to show someone in a web app. Aggie does the task once in a test copy of the app, checks that it worked, and writes the how-to guide from that one run, with real screenshots.

![A guide written by Aggie: the request, what you need before you start, and step 1 with a real screenshot of the test CRM](media/web/guide-01-steps.webp)

The request for that guide was one sentence: "Show a new rep how to assign Acme Training to West Territory."

## Why I'm building this

How-to guides for software are written by hand. Someone clicks through the product, takes screenshots, writes the steps, and does it all again when a button moves. Tools that write the guide for you usually record a person clicking, or describe steps nobody has checked.

I want the guide to come from a run that really happened, and to say so only when the result was confirmed. If Aggie cannot confirm the result, it should say that instead of handing over a guide.

## Status: building

| Area | State |
|---|---|
| Runner | Drives a real browser through the visible pages of a test app, one step at a time |
| Tasks | Two kinds so far: change a field on a record, and add a new record |
| Checking | After saving, it opens the record again and reads the value from the page |
| Guide | A written guide with numbered screenshots, plus a receipt for every run |
| Tested on | One fictional CRM I built as a test app. Not tried on a real product yet |
| Interface | Command line only. A screen for requests and results comes later |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The code is in a private repository for now. This folder holds the write-up and real output.

## How it works

```
your request ─► Aggie signs in to the test app ─► a Claude model picks one step at a time
                                                        │
                    guide with real screenshots ◄─ Aggie reopens the record and reads the result
```

- **It only gets what a person would get:** an address, a test account and the request. It never sees the app's code or database.
- **The model proposes, Aggie decides.** A Claude model looks at each page and suggests the next step. Aggie refuses a step that does not fit the page, and it does not take the model's word for the result.
- **Five possible answers.** Done and confirmed; it was already that way; I need to know which one you mean; I am not allowed to; I could not confirm it. Only the first one gets a guide.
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

On 2026-11-27 I ran each case five times with a Claude model choosing the steps: 41 runs, all 41 correct. That is one fictional app, one model and one day. It shows the method works here. It does not show how reliable it will be on a real product.

## What's next

1. Three people who have never seen the test app follow a guide, to find out whether it is good enough to work from.
2. A first real application, in a sandbox with test data.
3. A screen for typing a request and reading the result.

## Layout

```
aggie/
├── README.md       this page
├── HANDOFF.md      where it stands and what's next
├── BUILDLOG.md     dated progress entries, newest first
├── showcase.json   short summary for the portfolio site (nicorudu.com)
└── media/web/      pictures of real output
```
