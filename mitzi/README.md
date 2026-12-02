# Mitzi

Glasses with a language tutor inside. They label the things around you in the language you're learning, turn each one into a flashcard that schedules itself, and give you a friend to talk to who can see what you see. First language: Japanese. First learner: me, starting from zero.

**Mitzi** is the name of the glasses and the project. **Suki** is the conversation partner inside them.

## Why I'm building this

My wife's grandmother speaks Japanese, and her English is limited. I'm learning Japanese from zero so I can talk with her in her own language, and I'm building the glasses that teach me. The project is named after her.

There's a bigger reason too. I grew up with Spanish and English, and I believe learning each other's languages brings cultures closer. Many people start a language app and never reach the point of speaking. Mitzi is my attempt to close that gap: a tutor that gets you speaking, in your own home, about your own life.

## Status: planning (Phase 0)

| Area | State |
|---|---|
| Idea | Chosen 2026-11-24 after a wide brainstorm of AR glasses uses |
| Prior work | Checked 2026-11-24 |
| Plan | Five phases written |
| Phase 0 | Brief, success measures, risk list, label ladder and Suki's profile written; two test sessions with Suki done |
| Code | Not started. Phase 1 is a phone prototype that proves the learning works before any hardware |
| Hardware | Not started. Own design; research runs alongside Phase 1 |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The plan, research, Suki's prompts and test notes are in a private repository for now. This folder holds the write-up.

## How it will work

```
See       look at an object             ─► its word appears, with sound
Keep      the object becomes a card     ─► a scheduler decides when it comes back
Recall    a word is due and you look    ─► the glasses ask, you answer out loud
Use       Suki asks about your day      ─► your due words, in real sentences
Rehearse  "Obaachan mode"               ─► practise the conversations that matter
```

- **Speaking first.** Reading and writing are optional. The top of the learning path is saying the word and using it in a sentence.
- **Labels that fade.** A new word starts as English plus the Japanese sound. As you learn it, the help drops away until there is no label and the glasses just ask "What's this?"
- **Your world is the deck.** Every object becomes a flashcard with a photo of *your* object. Scheduling uses FSRS, the open-source scheduler that modern Anki uses.
- **Suki.** A goofy, warm friend from Okinawa who speaks casual, everyday Japanese. She sees what you see, steers the chat toward the words you're due to review, and mixes in English when you're stuck. She corrects by repeating your sentence the right way, as a friend would.
- **Obaachan mode.** Suki plays a grandmother so you can rehearse real family conversations, including the warmer, more polite speech used with elders.
- **Topic packs.** Word sets for what you care about: family, food, lifting, your job. Later, the glasses can switch packs by where you are.
- **Split brain.** The glasses only see, hear, speak and show. The phone does the AI. A self-hosted open model on a home computer is a goal to test.
- **Not a wrapper.** Every AI model sits behind an adapter and can be swapped. The eyes, the deck, the ladder, Suki's memory, the modes and the measurements are what's being built.

## What already exists

Research prototypes have shown that labels on real objects beat flashcards for remembering words, and a few have run on headsets. I found no product you can buy, and nothing that combines fading labels, a self-building review deck and a conversation partner who uses your due words, aimed at speaking.

## Phases

| # | Phase | What it proves |
|---|---|---|
| 0 | Define and de-risk | We know what we're building, how success is measured and what could sink it |
| 1 | Learning loop on a phone | The method teaches better than plain flashcards, before any hardware |
| 2 | Hardware research (alongside 1) | A display, camera and audio that pass bench tests; architecture chosen |
| 3 | Build the glasses | Ugly rig → printed frame → daily wearable |
| 4 | Validate, share, expand | Other learners, open-source release, a second language, topic packs |

Each phase has a gate that must pass before the next starts.

## Ground rules
- **No camera captures, audio, transcripts or keys** in any repo, ever. Photos of my home and practice recordings stay local.
- **Family privacy.** This folder tells the story in the words above and no more. No names, ages, places, photos or recordings of family members.
- **Public use.** A visible light whenever the camera is on, a quiet mode, and no saving of images of other people.
