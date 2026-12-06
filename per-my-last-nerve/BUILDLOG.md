# Build log — Per My Last Nerve

## December 6, 2026

- Rewrote the three fictional examples in a fed-up teacher's voice ("Get your kid together. If I hear 'objection' one more time, I'm going to need a law degree and a drink…"). The family emails they become are unchanged.
- The desk, page title and search description now say what it's for: say what you actually mean, and get a professional email for the family.
- Released to the live site and checked there: the new examples, the sign-in page, cache headers and no off-site requests. 27 unit checks and 17 Chrome journeys passed.

## December 5, 2026 (evening)

- Opened an optional Account page with email sign-in and registration through Clerk, on the live site. The writing desk still works for guests and loads nothing from the sign-in service. Leaving the desk with a recap open offers to clear it, and signing in or out in another tab clears open desks. The production build, 27 unit checks and 17 Chrome journeys passed.
- Checked the live release in Chrome: the guest example, editing, clearing and reloading made no off-site requests, and both sign-in forms opened at desktop and phone widths.
- On the public site, a clean browser downloaded the model and drafted a fictional incident in 197 seconds. With the model cached, a second recap in different words took 70 seconds; its facts, the family request and the optional meeting survived a firmer tone.
- The writer now keeps the facts, the family's requested action and the teacher's offer as separate parts, so a family conversation and an optional meeting can appear together. A short factual account keeps the teacher's own wording, and an update that only shares praise adds no requests.
- A firmer or warmer tone now changes only the request and the invitation. The subject, the facts and the teacher's edits stay word for word. Two fictional incidents passed in 55 and 52 seconds with the model cached.
- Redesigned the writing desk around a folded paper plane: equal Speak and Type actions, and three fictional examples that switch between the teacher's recap and the family email.

![The writing desk with its three fictional examples](media/web/desk-desktop.webp)

## December 5, 2026

- Published the [fictional demo](https://permylastnerve.nicorueda.com/). The writing desk opens to guests and lets them try a prepared example before downloading a model.
- Built three fictional examples, a typed drafting workflow and an editable email review screen.
- Tested real local generation on an Apple M4 Mac. A positive update retained the observed action, count and praise. Reported conduct and ambiguous observations still need work.
- Added checks for lost uncertainty, changed action words and names carried over from examples. The production build, seven unit tests and eleven browser tests passed.
