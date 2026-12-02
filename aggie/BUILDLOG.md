# Build log — Aggie

Newest first. Each entry covers what changed and why.

---

## 2026-12-01 — The test answers are locked
- **Why.** While I was building, the answer keys could still change. That makes it too easy to move the target to fit the result. Nine of the ten keys are now frozen and will not change to suit the runner.
- **One key got stricter first.** For "add a client", the request gives only a name and a territory. The grader now fails a run that fills in a contact or an email nobody asked for.
- **The first user is named.** A sales-operations lead who brings new reps on board: the lead types the request and the new rep reads the guide. This is my working choice. I have not interviewed one yet.
- **Saved to GitHub.** A private repository holds the code. This folder is the public write-up.

## 2026-11-27 — 41 runs, all correct
- **The trial.** Each of the seven "assign a territory" cases and the "add a client" case, five times each, plus one run with a sign-in that expires. A Claude model chose every step. All 41 passed the grader, and every repeat of a case gave the same answer.
- **What it cost.** About $1.60 in model use for all 41. A run took between 3 and 17 seconds.
- **What it does not show.** This is one fictional app, one model, one day. The expired sign-in run finished before the sign-in ran out, so a real model has not been through that path yet. Only the rule-based test has.

## 2026-11-27 — A sign-in that runs out halfway
- If the test app signs Aggie out in the middle of a run, it signs in again and treats its last step as possibly lost.
- The answer then comes from what the record showed at the start and what it shows at the end, so a change is not made twice and not reported as "already there".
- Such a run is confirmed but gets no guide, because its steps include a restart.

## 2026-11-27 — Adding a record, and proving it is new
- **The second kind of task.** "Show how to add a new client called Northstar Training in the East territory."
- **Created has to be shown.** The record must first appear right after the step that sent the form with its name, and no other record with that name may have been seen. A record that was already there, or one found by searching, comes back as not confirmed.
- **Known limit.** This works for pages that send an ordinary form. An app that saves another way cannot be confirmed yet.

## 2026-11-27 — Guides say where to start
- Two things a reader would trip on in the first guides: they did not say which page to begin on, and they described the test app by its address.
- Aggie now records every page it lands on and what brought it there. The guide opens with the starting page and the link that leads back to it.

## 2026-11-27 — The first runs with a real model
- All seven "assign a territory" cases passed, one run each: three confirmed changes with guides, and the right answer for already done, same name twice, read-only and the save that saves nothing.

## 2026-11-25 — First guide from one real run
- **A test app.** A small fictional CRM with clients, territories, sign-in and a read-only account. It can be reset to a named starting state at any time.
- **A grader that Aggie cannot see.** It reads the saved data directly and compares it with an answer key.
- **The runner.** It drives a real browser, saves a screenshot from each side of every step, and decides the result itself by opening the record again.
- **Two ways to choose the steps.** A simple rule-based one that costs nothing and only understands "assign X to Y", and one that asks a Claude model.
- **The guide.** Written from the run: what you need first, the steps, the result, and how it was checked.
