# Mitzi

Glasses with a language tutor inside. They label the things around you in the language you're learning, turn each one into a flashcard that schedules itself, and give you a friend to talk to who can see what you see. First language: Japanese. First learner: me, starting from zero.

**Mitzi** is the name of the glasses and the project. **Suki** is the conversation partner inside them.

There are no glasses yet, and no app. The first real test was Suki herself, run in an existing AI voice app. In my first ten-minute session, starting from zero and from one object, the car, I was saying full sentences: "my car is blue," "her car is blue too," "lots of cars." The next day all four review words came back, three of them with a hint or a one-sound slip. The same two sessions showed the weak link: Suki reads a transcript of my voice, so she can't hear my pronunciation, and she corrected and praised sounds that text can't show.

## Why I'm building this

My wife's grandmother speaks Japanese, and her English is limited. I'm learning Japanese from zero so I can talk with her in her own language, and I'm building the glasses that teach me. The project is named after her.

There's a bigger reason too. I grew up with Spanish and English, and I believe learning each other's languages brings cultures closer. Many people start a language app and never reach the point of speaking. Mitzi is my attempt to close that gap: a tutor that gets you speaking, in your own home, about your own life.

## Status

Planning: Phase 0 write-up done; a week of talking with Suki, then the phone prototype.

| Area | State |
|---|---|
| Idea | Chosen 2026-11-24 after a wide brainstorm of AR glasses uses |
| Prior work | Checked 2026-11-24 |
| Plan | Five phases written, each with a gate |
| Phase 0 | Brief, success measures, risk list, label ladder and Suki's profile written; two test sessions with Suki done |
| Suki test | Two sessions in an existing AI voice app (2026-11-24 and 2026-11-25). Her prompt is on version 1.1 |
| Models | Not chosen yet. Picked at the start of Phase 1 by measured results, cloud against self-hosted |
| Code | Not started. Phase 1 is a phone prototype that proves the learning works before any hardware |
| Hardware | Not started. Own design; research runs alongside Phase 1 |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The plan, research, Suki's prompts and test notes are in a private repository for now (there is no code yet). This folder holds the write-up.

## How it works

This is the planned design. Nothing below is built yet except the Phase 0 write-up and the Suki test.

```mermaid
flowchart LR
    subgraph glasses["Glasses: see, hear, speak, show"]
        CAM["Camera"]
        MIC["Mic"]
        SPK["Speaker"]
        DISP["Display<br/>romaji label"]
    end
    subgraph phone["Phone: does the AI"]
        AD["Model adapters<br/>vision · listening<br/>conversation · voice"]
        PIN[("Sticker map<br/>pinned labels")]
        DECK[("Deck<br/>FSRS scheduling")]
        LAD["Label ladder<br/>help fades per word"]
        SUKI["Suki<br/>memory · modes · topic packs"]
        LOG[("Logs<br/>recall, minutes spoken")]
    end
    CLOUD["Cloud models"]
    HOME["Self-hosted open model<br/>to test on a home computer"]
    CAM --> AD
    MIC --> AD
    AD --> PIN --> DECK --> LAD --> DISP
    DECK --> SUKI
    SUKI <--> AD
    AD --> SPK
    AD <--> CLOUD
    AD -. "if it meets the same bar" .-> HOME
    LAD --> LOG
    SUKI --> LOG
```

**The rule that shapes everything: the learning never waits for the build.** I have a real deadline: a 10-minute, mostly-Japanese conversation by 2027-05-24, starting from zero. Glasses take far longer to build than that. So Japanese practice happens every day from day one with whatever tools exist that day, and the build only makes the practice better over time. That's why Suki was tested in an existing AI voice app before a line of code, why the learning loop is proven on a phone before any hardware, and why no step of the plan is allowed to block daily practice.

It will be built in five phases. Each has a gate that must pass before the next one starts.

### Step 1: define and de-risk (Phase 0, done)

What it proves: we know what we're building, how success is measured and what could sink it.

```mermaid
flowchart LR
    BR["brainstorm.md<br/>every idea considered"] --> RE["research.md<br/>prior work, with sources"]
    RE --> PL["plan.md<br/>five phases and gates"]
    PL --> P0["phase0.md<br/>brief, measures, 10 risks,<br/>label ladder, Suki"]
    P0 --> PR["Suki prompt<br/>v0 → v1 → v1.1, private"]
    PR --> APP["Existing AI voice app<br/>10-minute sessions"]
    APP --> SL[("suki-log.md<br/>findings only,<br/>no transcripts")]
    SL -. "changes the prompt" .-> PR
```

- **What already exists.** Research prototypes have shown that labels on real objects beat flashcards for remembering words, and a few have run on headsets. One lab study found 21% better recall after 4 days. I found no product you can buy, and nothing that combines fading labels, a self-building review deck and a conversation partner who uses your due words, aimed at speaking.
- **Success measures set before any testing.** Conversation milestones by month, plus product measures: recall against plain Anki, minutes spoken, wrong labels, label delay, days used. Ten assumptions that could sink it each got a cheap test. The biggest: object labels teach nouns, and conversation needs verbs.
- **Speaking first.** Reading and writing are optional. The label ladder has four rungs: English and romaji → romaji only → say it → use it. Kana and kanji are optional switches, off by default. Romaji read with Spanish vowels lands close to the real sound, and every label comes with audio.
- **Suki.** A goofy, warm friend from Okinawa who speaks casual, everyday Japanese. She sees what you see, steers the chat toward the words you're due to review, and mixes in English when you're stuck. She corrects by repeating your sentence the right way, as a friend would. In **Obaachan mode** she plays a grandmother so you can rehearse real family conversations, including the warmer, more polite speech used with elders. Her other modes are Friend (the default), Drill and Quiet, with Work and Read later.

### Step 2: the learning loop on a phone (Phase 1, next)

What it will prove: the method teaches better than plain flashcards, before any hardware.

```mermaid
flowchart LR
    CAM["iPhone camera"] --> V["Vision adapter<br/>names the object"]
    V --> PIN[("Sticker map<br/>confirm once, pin")]
    PIN --> LBL["Label at the word's rung<br/>romaji + sound"]
    PIN --> DECK[("Deck · FSRS<br/>photo of your object")]
    DECK --> RC["Recall<br/>due word in view,<br/>answer out loud"]
    DECK --> SK["Suki<br/>due words in conversation"]
    RC --> LOG[("Logs")]
    SK --> LOG
```

The phone stands in for the glasses: its camera sees, earbuds speak. The app will go in `app/`, after a spec written from what the Suki sessions taught.

```
See       look at an object             ─► its word appears, with sound
Keep      the object becomes a card     ─► a scheduler decides when it comes back
Recall    a word is due and you look    ─► the glasses ask, you answer out loud
Use       Suki asks about your day      ─► your due words, in real sentences
Rehearse  "Obaachan mode"               ─► practise the conversations that matter
```

- **Labels that fade, and your world is the deck.** A new word starts as English plus the Japanese sound. As you learn it, the help drops away until there is no label and the glasses just ask "What's this?" Every object becomes a flashcard with a photo of *your* object, scheduled with FSRS, the open-source scheduler that modern Anki uses. Confirming an object once pins its label, so labels stay consistent.
- **Not a wrapper.** Every AI model (vision, listening, conversation, voice) will sit behind an adapter and can be swapped between cloud and self-hosted. The eyes, the deck, the ladder, Suki's memory, the modes and the measurements are what's being built.
- **Two tests pick the models.** A model test runs the same 50 photos and one 5-minute chat through a cloud model and a self-hosted one on a 16 GB Mac mini. A listening test checks that Mitzi hears beginner Japanese exactly as spoken, mixed with English. Pronunciation feedback will come from the audio itself, never from a transcript.
- **The gate.** A self-experiment splits a word list in half: one half through labels and Suki, the other through plain Anki, tested at 4 days and 2 weeks. The glasses only get built if the label-and-Suki words win and I still want to use it after 2 weeks.

### Step 3: hardware research (Phase 2, alongside Phase 1)

What it will prove: a display, camera and audio that pass bench tests, and an architecture chosen.

```mermaid
flowchart LR
    REF["Reference glasses<br/>open-source kit, 43 g"] --> ARCH["Split brain<br/>glasses see, hear, speak, show<br/>phone does the AI"]
    OPT["Optics study<br/>beam splitter, birdbath,<br/>prism, waveguide"] --> ARCH
    ARCH --> BT["Bench tests<br/>display · camera ·<br/>audio · wireless"]
    BT --> HW[("hardware/<br/>parts lists, 3D models")]
```

- **Split brain.** The glasses only see, hear, speak and show. The phone does the AI. That keeps them light, cheap and cool. A self-hosted open model on a home computer is a goal to test.
- **Audio and visual, both.** A display is required. An audio-only rig is allowed as an interim prototype, never as the final design. If a home-built display falls short, I'll buy a module.
- **Bench tests.** A short romaji label readable at a glance indoors and in daylight, camera frames good enough for recognition, Suki clear to me and quiet to people nearby, and the delay from camera frame to label.
- **Own design.** An open-source glasses kit was reviewed as a reference for weight, battery and layout, and set aside.

### Step 4: build the glasses (Phase 3)

What it will prove: the glasses go from ugly rig to printed frame to something I wear every day.

```mermaid
flowchart LR
    P1["Ugly rig<br/>parts on a headband, wired"] --> P2["Printed frame<br/>3D-printed, wireless"]
    P2 --> P3["Daily wearable<br/>2-week trial"]
    APP["Phase 1 app"] --> P1
    FW["firmware/<br/>code on the glasses"] --> P2
```

- **Ugly rig → printed frame → daily wearable.** First it works on a head, then it's wireless in a printed frame, then it's comfortable enough for two weeks at home and in public.
- **Same measurements.** The Phase 1 measurements are repeated on the glasses.
- **The gate.** Worn most days for 2 weeks, and the learning results hold up.

### Step 5: validate, share, expand (Phase 4)

What it will prove: it works for other learners, can be shared openly, and extends to a second language and topic packs.

```mermaid
flowchart LR
    G["Glasses that work for me"] --> ST["Small study<br/>3–5 other beginners"]
    G --> OS["Open-source release<br/>code, 3D files, parts list"]
    G --> RM["Read mode<br/>signs, menus, packages"]
    G --> TP["Topic packs<br/>and a second language"]
```

- **Other learners.** The same split-word design with 3–5 beginners, written up like a science fair paper.
- **Read mode.** Look at a sign, a menu or a package and the glasses show how to say it and what it means, the same way they label an object. Reading becomes the glasses' job.
- **Topic packs.** Word sets for what you care about: family, food, lifting, your job. The first pack is "Talking with Grandma." Later, the glasses can switch packs by where you are. Suki stays one person across packs.
- **A second language,** to prove the method isn't only for Japanese.

## Limits

- **Nothing is built yet.** No app, no glasses, no models chosen. Everything in "How it works" past Step 1 is a plan.
- **The only test so far is small.** Two sessions with Suki, one learner, in someone else's voice app. That's promising, not proof.
- **Suki can't hear me yet.** In the test she reads a transcript, so her pronunciation feedback can't be trusted, and words that differ only in length look the same to her. Fixing that is a Phase 1 requirement.
- **Her Japanese isn't checked by a native speaker yet.** I found no errors on review, but I'm a beginner.
- **Recognition is the known hard problem.** A wrong label teaches a wrong word. Pinning a label after one confirmation is the planned answer, untested.
- **Scope for v1.** Japanese only, one learner, speaking only. No script study, no prescription lenses, no AI running on the glasses themselves.
- **No camera captures, audio, transcripts or keys** in any repo, ever. Photos of my home and practice recordings stay local.
- **Family privacy.** This folder tells the story in the words above and no more. No names, ages, places, photos or recordings of family members.
- **Public use.** A visible light whenever the camera is on, a quiet mode, and no saving of images of other people.

## Built with

So far: written plans and an existing AI voice app for the Suki tests. Planned: an iPhone prototype, FSRS scheduling, swappable cloud and self-hosted models for vision, listening, conversation and voice, and a 3D-printed frame of my own design.

## Layout

```
mitzi/
├── README.md       this page
├── HANDOFF.md      where it stands and what's next
├── BUILDLOG.md     progress by build step, newest first
├── showcase.json   short summary for the portfolio site (nicorueda.com)
└── .gitignore      keeps captures, audio, transcripts and keys out
```
