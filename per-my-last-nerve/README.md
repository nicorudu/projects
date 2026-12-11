# Per My Last Nerve

Per My Last Nerve is for teachers who are fed up with a rough day and hate having to turn what they feel into a parent-friendly email. They say what they actually mean, in their own words, and it rewrites that into a professional email for the family: the facts, what happened, and what the teacher needs from home, with the venting left out. The writer runs in the browser, on the teacher's own device, and the teacher edits and sends the email themselves.

[Try the demo with fictional details](https://permylastnerve.nicorueda.com/)

![The writing desk: "What happened?" over a folded paper plane, equal Speak and Type actions, and three fictional examples with the teacher's recap shown](media/web/desk-desktop.webp)

What the teacher types:

> Get your kid together. Mason's shitty behavior is wrecking my classroom. Today he yelled over everyone during reading, knocked Ava's work off her desk, and told me "make me" when I asked him to sit. Twenty-six other kids are trying to learn in here. I'm done.

What the family should get instead:

> **Subject:** Mason's behavior in class today
>
> Hi, I wanted to let you know about a difficult day for Mason in class. During reading, he spoke over other students several times, knocked a classmate's work off her desk, and refused when I asked him to take his seat. It's getting in the way of his learning and his classmates'. Could you talk with him tonight about following directions in class? I'm glad to set up a time to talk if that would help.

*Made up for this page, to show the idea: the venting goes in, the facts and the ask come out.*

The demo opens with three fictional examples of its own, like a student who kept shouting "objection" during math until the teacher said they'd need a law degree. Here is the family email that one becomes, ready to edit:

![The fictional "objection" example as a family email: subject "Taking turns during math", an editable body, Warm, Neutral and Firm tones, Copy email and Finish & clear](media/web/review-desktop.webp)

## Why I'm building this

Teachers who are fed up after a rough day still have to turn what they feel into a parent-friendly email. I wanted a place where a teacher can say it bluntly, the way it comes out, and get back an email that keeps every fact and drops the frustration. It carries the idea behind Wispr Faux, my dictation app, into a standalone website: the software should work out what you meant, not just copy what you said.

Free AI email writers for teachers already exist. What I'm testing is whether saying it bluntly and then reviewing the rewrite beats typing a prompt. Because the notes are about real children, I'm building it so the notes never leave the device, and the public demo uses invented situations only. Using it with real student information would be a separate decision, made with a participating school.

## Status

Live demo for fictional classroom notes, with an optional account page

| Area | State |
|---|---|
| Demo | Live at permylastnerve.nicorueda.com. Three fictional examples open instantly, with no download, sign-in or microphone |
| Writer | Qwen2.5-1.5B-Instruct (4-bit) running in the browser through WebLLM and WebGPU. About 880 MB of public model files on first use, then cached |
| Fact keeping | Positive updates and incidents with a family request and a meeting offer hold up in the recorded runs. Reported incidents and vague notes still fail or error |
| Tone | Warm, Neutral and Firm. For a standard closing, a tone change rewrites only the request and the invitation; the subject, facts and teacher edits stay word for word |
| Privacy | Notes live in memory and a single-use worker. Only a guest-count cookie and the public model files are stored. Cached runs made zero off-site requests |
| Guest trial | Three original drafts per browser profile, a soft limit. Examples, edits and tone changes are free. The purchase offer is switched off |
| Account | Optional email sign-in through Clerk on a separate page. It saves no drafts |
| Voice | Speak is a visible preview. Voice capture isn't built yet |
| Devices | Tested in Chrome on an Apple M4 Mac. iPhone Safari and a school Chromebook are untested |
| Tests | 27 unit checks and 17 Chrome journeys pass |
| Held-out set | 30 fictional evaluation cases written, kept out of the app, not yet run |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The code is in a private repository. This folder holds the write-up and screenshots from fictional sessions.

## What it looks like

**Pick an example and flip it.** Each fictional example switches between what the teacher actually typed and the family email it becomes. In "A little kindness" the teacher is barely holding on, and the email keeps only the praise.

![The writing desk with the fictional "A little kindness" example: the teacher's recap about a student who invited a new classmate to look at a picture book during library time](media/web/desk-kindness-desktop.webp)

**When the note is too vague, it asks one question.** "The end of music class was a whole damn thing" isn't enough to write about, so this example shows the question that has to be answered first.

![The fictional "What actually happened?" example: a vague recap about music class, with a "Next question" tab instead of a family email](media/web/desk-unclear-desktop.webp)

**Type your own.** A "What happened?" box, three tones, and a note that the writer runs on the device after a one-time download of about 880 MB.

![Type your recap: a "What happened?" box with a 6,000-character limit, Warm, Neutral and Firm tones, and a note that the writer runs on this device](media/web/composer-desktop.webp)

**Review it, then copy or clear.** The teacher can edit the wording, compare a suggested tone change, and choose whether to accept it. Finish & clear clears the workspace. A copy the teacher has already placed on the clipboard stays under their control.

![The phone view shows the editable fictional math email, the tone choices, and its Copy email and Finish & clear buttons](media/web/review-phone-desk.webp)

*Phone-sized Chrome view of the scripted "objection" example.*

## How it works

```mermaid
flowchart LR
    subgraph device["The teacher's browser"]
        T["Teacher's recap<br/>typed, fictional"]
        DESK["Writing desk<br/>React app"]
        EX["3 scripted examples<br/>no download"]
        LM["localModel.ts<br/>capability check"]
        W["modelWorker.ts<br/>single-use worker"]
        CHK["Fact checks<br/>draftParts · sourceClosing"]
        R["Editable email<br/>Copy · Finish & clear"]
        C[("Cache Storage<br/>public model files only")]
    end
    HF["Hugging Face<br/>Qwen2.5-1.5B, pinned"]
    CF["Cloudflare Worker<br/>static files"]
    ACC["Account page<br/>Clerk sign-in"]
    CF --> DESK
    T --> DESK
    DESK --> EX --> R
    DESK --> LM --> W --> CHK --> R
    HF -. "first use, ~880 MB" .-> C
    C --> W
    ACC -. "clears open desks" .-> DESK
```

**The rule that shapes everything: the rewrite can change the tone, never the facts.** Who saw it, who only heard about it, how many times, whether anyone was hurt, what the teacher wants from home: all of it has to survive. The early runs showed why. One draft invented a name and a group that came from the prompt's own examples. Another reported a shove but dropped the teacher's statement that they hadn't seen it and didn't know whether anyone was hurt. A tone change turned "shoved" into "pushed", and a Firm rewrite weakened a claim about every lesson being interrupted. Each of those led to a fix: the model now fills separate fields instead of writing freely, code checks for the specific losses I'd seen, and a tone change only touches the closing it can safely rewrite. The teacher still reviews every word before copying.

I built it in six steps, each sitting on the one before it.

### Step 1: a plan and a test set

```mermaid
flowchart LR
    BP["Product blueprint<br/>experience, privacy, research"] --> BUILD["BUILD.md<br/>4 milestones + acceptance"]
    BP --> WR["WRITER.md<br/>writing rules + 3 examples"]
    BP --> EV[("evals/cases.json<br/>30 held-out cases")]
    WR --> SRC["src/writer.ts<br/>the prompt"]
    EV -. "never imported" .-> SRC
    TEST["writer.test.ts"] -. "checks case text is absent<br/>from source and bundle" .-> SRC
```

- **Spec before code.** The project started as a blueprint, a build brief with four milestones, writing rules and a test pack. No app existed yet, and the price and model were hypotheses.
- **Writing rules.** Keep counts, timing, quoted meaning, severity, attribution and uncertainty. Drop the venting. Never turn a report into a witnessed event, guess a motive, invent praise or promise a consequence.
- **Held-out cases stay held out.** 30 fictional cases with what each draft must keep and must avoid. They are never in the prompt or the app, and a unit test checks that none of their text ends up in the source or the built files.

### Step 2: drafting on the device

```mermaid
flowchart LR
    TY["Type"] --> LM["localModel.ts<br/>WebGPU + shader-f16,<br/>workers, cache, locks"]
    LM --> W["modelWorker.ts<br/>one worker per request"]
    W --> WL["WebLLM 0.2.89"]
    WL --> Q["Qwen2.5-1.5B-Instruct<br/>4-bit, pinned revision"]
    Q --> J["JSON matching a schema"]
    J --> V["writer.ts<br/>shape + name + cue checks"]
    V --> RV["Review screen"]
```

- **No server.** The model runs in the browser through WebLLM. The first use downloads about 880 MB of public files from pinned revisions; later sessions reuse the cache.
- **Single-use worker.** Each request gets a fresh worker that is terminated after success, error or cancel, so the raw notes don't linger. Resumable generation is switched off.
- **Structured output.** The first cold attempt errored until I gave the model an explicit JSON schema. Results are validated, and a bad result is a recoverable error, not a broken page.
- **Unsupported is fine.** Without WebGPU and the other features it needs, the desk says so and the scripted examples still work.

### Step 3: the desk, the trial and clearing

```mermaid
flowchart LR
    APP["App.tsx<br/>desk, composer, review"] --> EXS["examples.ts<br/>3 scripted cases,<br/>3 tones each"]
    APP --> TR["trial.ts<br/>pmln_guest_drafts cookie"]
    TR --> LK["Web Locks<br/>one draft at a time"]
    TR --> BC["BroadcastChannel<br/>count changed"]
    APP --> CLR["Finish & clear<br/>idle warning at 9 min,<br/>expiry at 10"]
```

- **Examples first.** Objection, a positive update and a vague note that needs one question. They need no model, no sign-in and no microphone.
- **A soft trial.** A first-party cookie stores only a number. A guest gets three successful original drafts; examples, clarification, failures, edits and tone changes don't count. Clearing cookies resets it, on purpose.
- **Clearing is real.** The raw notes are cleared once a draft is shown. Finish & clear, idle expiry and leaving the page throw away pending results so they can't refill a cleared screen.

### Step 4: publishing it

```mermaid
flowchart LR
    B["npm run build<br/>Vite"] --> D["dist/"]
    D --> CW["Cloudflare Worker<br/>custom domain only"]
    H["public/_headers<br/>no-transform"] --> CW
    CW --> SITE["permylastnerve.nicorueda.com"]
    HD["tests/hosted-desk.mjs"] -. "Chrome checks<br/>off-site requests" .-> SITE
```

- **Static files.** The Worker serves the built app. Drafting still happens in the browser.
- **One surprise.** The first hosting pass showed an analytics request the host injected automatically. The HTML now carries `no-transform`, and a fresh check saw only same-origin requests on the full example path.
- **Fixtures stay private.** The evaluation cases return 404 on the live site.

### Step 5: keeping requests and offers apart

```mermaid
flowchart LR
    N["Teacher's recap"] --> SC["sourceClosing.ts<br/>clear request + optional meeting"]
    N --> OA["observedAccount.ts<br/>short neutral facts kept verbatim"]
    N --> M["Model fills 6 fields<br/>subject · incident · impact ·<br/>outcome · request · offer"]
    SC --> DP["draftParts.ts<br/>assembles the email"]
    OA --> DP
    M --> DP
    DP --> E["Editable email"]
    E --> TN["Tone change<br/>only the closing"]
```

- **Six fields, not one blob.** A plain prompt change still lost family requests. Splitting the email into parts lets a family conversation and an optional meeting appear together.
- **Keep the teacher's words when it's safe.** A short, recognizable factual account keeps the teacher's wording with light copyediting. Anything unfamiliar goes to the model.
- **Praise asks for nothing.** An update that only shares praise adds no family task.
- **Tone touches the closing only.** For the standard closing, Warm and Firm swap in a reviewed sentence pair. The subject, the facts and the teacher's edits stay word for word.

### Step 6: an optional account

```mermaid
flowchart LR
    DESK["Writing desk<br/>no Clerk scripts"] -- "leaving with a recap?<br/>offer to clear" --> ACC["account/index.html<br/>account.tsx"]
    ACC --> CL["Clerk<br/>email + password,<br/>code verification"]
    ACC -. "sign-in state changed" .-> DESK
```

- **Separate on purpose.** The desk loads nothing from the sign-in service and works for guests.
- **Identity only.** Accounts don't save drafts or restore the guest count. Notifications between tabs carry no content and no identity.
- **Account changes clear desks.** Signing in or out in another tab clears any open recap.

## How well it works

Every number below comes from the private repo's verification record. Every run used invented material and started from the app's real Type button. The local runs were on an Apple M4 Mac with 16 GB of RAM in Chrome; the two public-site runs were against the live site. "Cached" means the model files were already downloaded.

| Run (fictional input) | Result |
|---|---|
| Unit checks · Chrome journeys | 27 pass · 17 pass |
| Positive update, unseen: Bryn returned two paintbrushes after art club (cached) | Draft in 56.3 s. Kept the two paintbrushes, the supply bin, art club and the praise; invented nothing |
| Same note again, then Firm | 63.4 s to the same draft; 38.2 s to a Firm suggestion with the same subject and facts and no added consequence |
| Positive update after the redesign (cached) | 51.1 s. Kept the same details; zero external requests |
| Two incidents with a family request and a meeting offer (cached) | 55.3 s and 52.3 s. Kept the direction, the impact, that no one was hurt, the family conversation and the choice to meet |
| Praise-only update (cached) | 41.6 s. Added no family requests |
| Public site, clean browser | 197.1 s including the model download; a Firm edit one second later; facts, request and meeting kept |
| Public site, different wording (cached) | 70.4 s. Facts, request and meeting survived a Firm edit; zero external requests |
| Reported incident: a shove reported by two classmates (cached) | Fail. 53.3 s; dropped "not witnessed" and "injury unknown". After fixes: a recoverable error instead of a draft |
| Vague note that needs one question (cached) | A recoverable error instead of a usable question |
| 30 held-out cases | Not run yet |

The two incident probes were written alongside the change they test, so they're regression checks, not proof that it generalizes. A failed draft never used up a guest draft.

## Limits

- **Fictional only.** It isn't approved for real student information. Don't enter it. Using it at a school would need the district's review first.
- **Not a fact checker.** The code checks catch specific losses I've seen, not every kind of mistake. Reported incidents and vague notes aren't reliable yet. Review every subject and body before copying.
- **Narrow device coverage.** It needs a secure page, WebGPU with `shader-f16`, workers, Cache Storage and Web Locks. Desktop Chrome is the first target. Other browsers get the examples only.
- **Slow.** About 880 MB on first use, and roughly a minute per draft even with the model cached.
- **No voice yet.** Speak is a preview. It never asks for the microphone.
- **Copies are yours.** Finish & clear can't take back what's on the clipboard or already pasted into an email.
- **Privacy, as tested.** A distinctive fictional phrase never showed up in network requests, cookies, local or session storage, URLs or the cache. These were scoped browser checks, not a full privacy audit or proof of memory erasure.
- **Soft trial.** Clearing cookies resets it, and people sharing a browser profile share the three drafts. Purchases and email sending are switched off; the teacher sends through their usual channel.
- **English only, one family at a time.**
- **The model is a prototype pick.** Its redistribution terms still need confirming before any release. The app downloads it from its public source and doesn't redistribute it.

## Built with

TypeScript · React · Vite · WebLLM · Qwen2.5-1.5B-Instruct (4-bit MLC build) · WebGPU · Web Workers · Clerk · Cloudflare Workers · Playwright · Figma.

## Layout

```
per-my-last-nerve/
├── README.md       this page
├── HANDOFF.md      where it stands and what's next
├── BUILDLOG.md     build steps, newest first
├── showcase.json   short summary for the portfolio site (nicorueda.com)
└── media/web/      screenshots from fictional sessions
```
