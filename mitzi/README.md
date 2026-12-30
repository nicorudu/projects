# Mitzi

**Mitzi, the tutor that gets you speaking.** She's an AI language tutor who lives in your glasses and your phone. She labels the things around you, turns them into flashcards of your own life, and talks with you until you actually speak. First language: Japanese. First learner: me, starting from zero.

![Design drawing of a label walk on the glasses: the lens shows one word at a time, like koppu with cup under it, next to Mitzi's small yellow tag face and a button to hear it](media/web/lens-walk.webp)

"Every object in my house is teaching me Japanese" is the line I want to be able to say. It isn't true yet. Mitzi is going to be an iPhone app for Meta Ray-Ban Display glasses. So far she's a design: every screen and rule is decided on paper, and none of it is coded. I don't own the glasses yet.

What I do have is a first test of her, run as a prompt in an existing AI voice app in November. In my first ten-minute session, starting from zero and from one object, the car, I was saying full sentences: "my car is blue," "her car is blue too," "lots of cars." The next day all four review words came back, three of them with a hint or a one-sound slip. The same two sessions showed the weak link: she was reading a transcript of my voice, so she couldn't hear my pronunciation, and she corrected and praised sounds that text can't show. That gave the design its first rule: she only judges a sound she heard.

## Why I'm building this

My wife's grandmother speaks Japanese, and her English is limited. I'm learning Japanese from zero so I can talk with her in her own language, and I'm building the tutor that teaches me. The project is named after her.

There's a bigger reason too. I grew up with Spanish and English, and I believe learning each other's languages brings cultures closer. Many people start a language app and never reach the point of speaking. Mitzi is my attempt to close that gap: a tutor that gets you speaking, in your own home, about your own life.

**What changed in December.** My first plan was to build the glasses too. On December 9 I parked that and chose Meta Ray-Ban Display. Everything that makes her Mitzi is software, so it carries over to any pair of glasses, and this way she's on real ones sooner.

## Status

Planning: design done, no app code yet; the iPhone app comes next, then Meta Ray-Ban Display glasses.

| Area | State |
|---|---|
| Design | Done. I signed off every part on December 19, before any code |
| Product brief | Signed off 2026-12-11 |
| Her look | Locked 2026-12-11: a tilted yellow label tag with twelve faces |
| Practice test | Two sessions in an existing AI voice app (2026-11-24 and 2026-11-25). Next, a different voice app, with a test of whether she hears sound there |
| Models | Starting with OpenAI's, because that's one account to set up. Each job still goes to the model that does best on its own test |
| Code | Not started, on purpose. Planned to start December 24 |
| Glasses | Not bought yet. Planned for January 14, after ten tests on the iPhone say the plan can work |
| My own glasses | Parked, not cancelled |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The design documents, research, her prompts and the test notes are private, and the app code will be too. This folder holds the write-up.

## What she looks like

These are design drawings. Nothing here is a screenshot of a working app.

**On your phone.** Pocket mode is the same Mitzi without the glasses: her face fills the screen while you talk, and the camera can label things too.

![Design drawings of the phone app: talking with Mitzi in Pocket mode with her face filling the screen, pointing the camera at an object to label it, and the evening review of due cards](media/web/phone-screens.webp)

**Her faces.** She started out as a price tag in a souvenir shop, got bored of naming prices and decided to name everything else. She has twelve faces, and each one has a job: listening while you talk, happy when you get a word, soft when you're stuck.

![Mitzi's twelve faces, all on the same tilted yellow label tag with a hole at one corner: curious, focused, happy, idle, listening, shy, sleepy, soft, talking, teasing, thinking and winking](media/web/mitzi-faces.webp)

## How she works

This is the planned design. Nothing below is built yet.

**The rule that shapes everything: the learning never waits for the build.** I have a real deadline: a 10-minute, mostly-Japanese conversation by 2027-05-24, starting from zero. So I practice with whatever exists that day, and the build only makes the practice better over time. That's why Mitzi was tested as a prompt in someone else's voice app before a line of code, why she has to work on the phone before I buy any glasses, and why no step of the plan is allowed to block practice.

### The glasses sense and show, the phone thinks

```mermaid
flowchart LR
    subgraph sense["The glasses sense"]
        CAM["Camera<br/>only when you start it"]
        MIC["Mics"]
    end
    subgraph phone["The iPhone app thinks and remembers"]
        PIN[("Sticker map<br/>things you've pinned")]
        EAR["Pronunciation coach<br/>judges sound, never text"]
        CORE[("Learning core<br/>deck · FSRS · ladder")]
        MITZI["Mitzi<br/>character · memory<br/>friend · drill · quiet"]
    end
    subgraph show["The glasses show"]
        LENS["Right lens<br/>one word or one question"]
        SPK["Speakers"]
    end
    POCKET["Pocket mode, no glasses<br/>the phone's own camera,<br/>mic, speaker and screen"]
    AD{{"Model adapters"}}
    subgraph models["Swappable models"]
        M1["Vision"]
        M2["Listening"]
        M3["Conversation"]
        M4["Voice"]
        M5["Pronunciation"]
    end
    CAM --> PIN --> CORE
    MIC --> EAR --> CORE
    MIC --> MITZI
    CORE -- "due words" --> MITZI
    MITZI --> LENS
    MITZI --> SPK
    POCKET -.-> phone
    phone <--> AD <--> models
```

- **The glasses only sense and show.** Camera, mics, speakers and one small display in the right lens. The phone holds everything: what you know, what's due and what you've pinned. If the glasses disconnect, overheat or run low, the session carries on from your pocket.
- **Not a wrapper.** Vision, listening, conversation, voice and pronunciation each sit behind an adapter. OpenAI, Anthropic, Google and open models will compete for each job on tests, and any of them can be swapped later. What's being built is the rest: the sticker map, the deck, the ladder, her character and memory, and the measurements.
- **Looking is something you start.** The camera comes on when you ask "What's this?" and goes off again about a minute later. Or you start a label walk, look around while she names things, and stop when you've had enough. The rest of the time it's off.
- **One glance at a time.** Meta's lens dims after 20 seconds without activity and sleeps at 25. So each moment on the lens is one word or one question, and the sound leads.
- **Confirm once, pin it.** The first time she names a thing, you say whether she's right. After that your cup is always your cup, and the phone recognizes it without asking a cloud model.

### The label ladder

```mermaid
flowchart LR
    M["Meet it<br/>koppu · cup<br/>with sound"] -- "the next day" --> S["Say it<br/>no label, she asks:<br/>Kore, nani?"]
    S --> U["Use it<br/>a short sentence:<br/>Kōhī o nomu"]
    U -. "miss" .-> S
    S -. "miss" .-> R["An easier step<br/>the label, no English:<br/>koppu"]
    R --> S
```

- **You speak from the second day.** You meet a word with its English and its sound. The next day the label is gone, and she asks "What's this?" (*Kore, nani?*). If you miss, the word gets an easier step until it comes back: the label, without the English. A word moves up after two correct answers on different days, and down one step after a miss.
- **I changed this after a simulation.** In the first version, a word you never missed wasn't asked for out loud until day 14, or in a sentence until day 223. My deadline is day 147.
- **The top step is a sentence.** Labels teach nouns, and conversation needs verbs. That's the biggest risk in the whole idea. The last step is the answer to it: *kōhī o nomu*, I drink coffee.
- **Speaking only.** There's no kana or kanji to study. Labels use romaji, Japanese in Latin letters, and every one comes with its sound.
- **Why labels.** In [a 2017 lab study](https://arxiv.org/abs/1711.11243) with 52 people, words learned from labels on real objects beat flashcards by 7% the same day and 21% four days later. That's their result. Mine comes in phase 4.

### The practice loop

```mermaid
flowchart LR
    SEE["See<br/>look at a thing,<br/>get its word"] --> KEEP["Keep<br/>your own photo<br/>becomes a card"]
    KEEP --> ASK["Recall<br/>when it's due,<br/>she asks out loud"]
    ASK --> Q{"Got it?"}
    Q -- "yes" --> USE["Use<br/>she works it into<br/>a conversation"]
    USE --> ASK
    Q -- "not yet" --> SLOW["She says it slowly,<br/>you say it back"]
    SLOW --> PIECES["Smaller pieces<br/>if it's still off"]
    PIECES -- "got it: a cheer" --> USE
    PIECES -. "after about 3 tries" .-> PARK["Parked for now,<br/>back later"]
    PARK --> ASK
```

- **Your world is the deck.** Every card is a photo of *your* thing, scheduled with FSRS, the open-source scheduler that modern Anki uses.
- **She helps you get it right.** She never says "wrong," and she never just moves past a miss. She says it slowly, you say it back, and she breaks it into smaller pieces if it's still off.
- **She only judges what she heard.** Pronunciation feedback comes from the audio itself, never from a transcript. If she couldn't hear a sound, she says so and asks again.
- **A friend more than a teacher.** She's goofy, warm and a little teasing, and she starts from what you're doing. Casual, everyday Japanese comes first, with the polite version of the day's best sentence at the end.
- **No limit to learning.** You pick how long a normal day is: ten minutes for most people, twenty for me. She offers the new words that fit. For me that's about eight a day to start, and at least two of them aren't things. It's a pace, never a wall. You can always ask for more, add your own words or keep going.
- **Three modes.** Friend for talking, Drill for quick questions, and Quiet for public places, where labels stay silent until you ask to hear one.

### The roadmap

Day 1 was December 10. There are six phases, and each ends with a check. The dates are targets, and they moved on December 19: the phone app turned out to be 62 jobs, and the first plan had room for about half of them.

| Phase | Target dates | Ends when |
|---|---|---|
| 1. Design | Dec 10 – Dec 19 | Done: I've signed off every part of the design |
| 2. Build on the phone | Dec 24 – Feb 22 | She works in Pocket mode and on Meta's simulated glasses. My first evening with her in the app: January 8 |
| 3. On the glasses | Jan 22 – Feb 14 | The tests pass on real glasses: a label shows while the camera runs, the label comes fast enough, she can hear me well enough, and the battery and heat hold up |
| 4. I use her every day | Feb 15 – Mar 14 | Words learned with her aren't behind words learned with plain Anki, and I still want to use her |
| 5. Ready for other people | Mar 15 – Apr 11 | Someone who isn't me can install her, set her up and learn alone |
| 6. A small group | Apr 12 – May 9 | 5 to 10 people learn with her every week |

Phases 2 and 3 overlap on purpose. The glasses get tested the week they arrive, while they can still go back. From May 10 nothing gets built: the last two weeks belong to the conversation itself, on May 24. That date doesn't move.

**The check that matters most is in phase 4.** On each of 28 learning days, eight new words get split by chance, four to Mitzi and four to plain Anki. That makes 112 pairs, and I'm tested on them four days later and again after two weeks. My first version of this test had 35 pairs, too few to tell a winner from luck. The first answer is due around March 14. If she loses, I'll write that down here too.

**Later, maybe:** reading signs and menus for you, a second language, topic packs for work or hobbies, and my own glasses.

## Limits

- **Nothing is built yet.** No app and no glasses. Everything in "How she works" is a plan, and real glasses will change some of it.
- **The only test so far is small.** Two sessions, one learner, in someone else's voice app. That's promising, not proof.
- **She couldn't hear me in that test.** Her pronunciation feedback came from a transcript, so it can't be trusted, and words that differ only in length looked the same to her. Since then I've tried a timing check that runs on the phone. With computer voices it caught about 6 in 10 sounds that were too short, and it hasn't heard a person yet. Until it passes on my voice, she won't judge length at all.
- **Her Japanese isn't checked by a native speaker yet.** I found no errors on review, but I'm a beginner.
- **Recognition is the known hard problem.** A wrong label teaches a wrong word. Confirming a thing once and pinning it is the planned answer, untested.
- **She depends on Meta's rules.** Some features I'd like, such as clearer audio from the glasses while the camera runs, are still in beta, and apps that use beta features can't be released. The core is designed to work without them. Mitzi is an independent project. Meta doesn't make, sponsor or endorse her.
- **Some things leave the phone.** Your deck, photos and progress are stored on it. To answer you, she has to send the models what they need: your voice while it's your turn, a photo of a new thing to name, and the text behind her reply, such as your due words and what she remembers about your goal. A photo with a person's face in it won't be kept or sent.
- **Scope for version 1.** Japanese only, one learner, speaking only, iPhone only. No script study, no reading signs for you, no Android, no public release.
- **No camera captures, audio, transcripts or keys** in any repo, ever. Photos of my home and practice recordings stay local.
- **Family privacy.** This folder tells the story in the words above and no more. No names, ages, places, photos or recordings of family members.
- **Public use.** The camera runs only when you start it, the glasses have their own camera light, Quiet mode keeps her silent, and images of other people aren't saved.

## Built with

So far: written plans, an existing AI voice app for the practice test, and Figma for her look. Planned: Swift and SwiftUI on the iPhone, the Meta Wearables Device Access Toolkit, FSRS scheduling, and swappable models for vision, listening, conversation, voice and pronunciation.

## Layout

```
mitzi/
├── README.md       this page
├── HANDOFF.md      where it stands and what's next
├── BUILDLOG.md     progress by build step, newest first
├── showcase.json   short summary for the portfolio site (nicorueda.com)
├── media/web/      design drawings
└── .gitignore      keeps captures, audio, transcripts and keys out
```
