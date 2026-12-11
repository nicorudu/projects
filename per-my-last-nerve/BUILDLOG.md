# Build log — Per My Last Nerve

Newest first, one entry per build step.

## Step 7 · The examples talk like a fed-up teacher

I rewrote the three fictional examples in a fed-up teacher's voice ("Get your kid together. If I hear 'objection' one more time, I'm going to need a law degree and a drink…"). The family emails they become are unchanged. The desk, the page title and the search description now say what it's for: say what you actually mean, and get a professional email for the family.

It went to the live site on December 6, 2026, and I checked it there: the new examples, the sign-in page, the cache headers and no off-site requests. 27 unit checks and 17 Chrome journeys passed.

![The writing desk with the Objection! example's teacher recap](media/web/desk-desktop.webp)

## Step 6 · An optional account page, checked on the live site

The live site now has an optional Account page with email sign-in and registration through Clerk. The writing desk still works for guests and loads nothing from the sign-in service. Leaving the desk with a recap open offers to clear it, and signing in or out in another tab clears open desks. Accounts don't save drafts. The production build, 27 unit checks and 17 Chrome journeys passed.

I checked the live release in Chrome: the guest example, editing, clearing and reloading made no off-site requests, and both sign-in forms opened at desktop and phone widths. On the public site, a clean browser downloaded the model and drafted a fictional incident in 197 seconds. With the model cached, a second recap in different words took 70 seconds; its facts, the family request and the optional meeting survived a firmer tone. Neither run sent the note anywhere.

## Step 5 · Family requests and meetings survive the rewrite

The writer now keeps the facts, the family's requested action and the teacher's offer as separate parts, so a family conversation and an optional meeting can appear in the same email. A plain prompt change alone still lost requests. A short factual account keeps the teacher's own wording, and an update that only shares praise adds no requests.

An earlier Firm suggestion had weakened a claim that every lesson was interrupted. Now a firmer or warmer tone changes only the request and the invitation, and the subject, the facts and the teacher's edits stay word for word. On the Mac, with the model cached, two fictional incidents kept the direction, the impact, the fact that no one was hurt, the family conversation and the choice to meet (55 and 52 seconds).

![Your email: the editable subject and body of the fictional math example, Warm, Neutral and Firm tones, Copy email and Finish & clear](media/web/review-desktop.webp)

## Step 4 · A new writing desk

I redesigned the writing desk around a folded paper plane: equal Speak and Type actions, and three fictional examples that switch between the teacher's recap and the family email. Typing, the follow-up question and the review now share one writing column. The production build, 7 unit checks and 15 Chrome journeys passed, and a fresh positive note drafted in 51 seconds with the model cached.

![Type your recap: a What happened? box, three tones, and a note that the writer runs on the device](media/web/composer-desktop.webp)

![The phone view of the editable fictional math email](media/web/review-phone-desk.webp)

## Step 3 · The fictional demo goes live

I published the [fictional demo](https://permylastnerve.nicorueda.com/) on December 5, 2026. The writing desk opens to guests and lets them try a prepared example before downloading a model, or type a fictional recap on a compatible WebGPU browser and edit the resulting family email.

The first hosting pass showed an analytics request that the host added to the page automatically. The HTML now asks the host not to change it, and a fresh check saw only same-origin requests on the full example path.

## Step 2 · First on-device draft

I built three fictional examples, a typed drafting workflow and an editable email review screen, then tested real local generation in desktop Chrome on an Apple M4 Mac. A positive update kept the observed action, the count and the praise: with the model cached, it took 56 seconds to turn a new note about Bryn returning two paintbrushes after art club into a family email, and a repeat kept those details when the teacher chose a firmer tone.

Reported conduct and ambiguous notes still need work. One draft dropped the teacher's statement that they hadn't witnessed a shove and didn't know whether anyone was hurt. I added checks for lost uncertainty, changed action words and names carried over from the examples; later runs rejected an unusable result and kept the original notes available for editing. The production build, seven unit tests and eleven browser tests passed.

![The first desktop workspace: Speak and Type beside an empty email preview](media/web/home-desktop.webp)

![The first phone view: the editable fictional math email with Copy email and Finish & clear](media/web/review-phone.webp)

## Step 1 · A plan and a test set

The project started as a spec and a test pack, with no app yet: a product blueprint, a build brief with four milestones, the writing rules and 30 fictional evaluation cases. Each case says what a draft must keep and what it must avoid. The cases are held out: they never go into the prompt or the app, so they can test the writer fairly later.
