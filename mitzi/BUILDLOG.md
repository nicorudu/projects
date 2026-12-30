# Build log — Mitzi

Newest first, one entry per build step.

The pictures are design drawings, because nothing is built yet. Recordings, camera captures and transcripts never go in a repo. On 2026-12-18 the older entries were edited to use her one name, Mitzi, and to match who she is now.

## Step 10 · The design phase, done in parallel

*2026-12-18 and 19.* I split what was left of the design into separate jobs and had AI agents work on them at the same time, all from one shared brief: the words she teaches, her screens and sounds, the system behind her, the tests, and this page. What came out is specs, data, test kits, simulations, drawings and two throwaway prototypes. On the evening of December 19 I signed it off. There's still no app code.

Meta released version 1.2.0 of its glasses toolkit on December 17. Reading the docs changed three things on paper:

- **One glance at a time.** The lens dims after 20 seconds without activity and sleeps at 25. Every moment on the lens is now one word or one question, and the sound leads.
- **"I don't know" is a button now.** The plan used the Back gesture for it. On the real glasses, Back closes the app's screen. So it's a button that says "Help me," or you just say it out loud.
- **The core uses only finished features.** Meta now reviews apps for release, but not apps that use its beta features. So the core has to work without any of those, and they become extras.

What came out of it, and what it changed:

- **Every screen is drawn.** 80 for the phone and 42 for the lens, from first launch to what she says when the glasses get too warm.
- **447 Japanese words and phrases,** in four packs. AI reviewers who hadn't written them read every line, and it was worth it: one sample exchange went "Do I look good?" "Look in the mirror!", which is an insult. A paid native tutor checks a sample next.
- **The word ladder was too slow.** I simulated a learner who never misses. A word wasn't asked for in a full sentence until day 223, and the date I'm aiming for is day 147. Now she asks you to say a word out loud the day after you meet it.
- **Three AI models tried out for her part** in 36 test conversations, scored by an AI reader that didn't know which was which. The automatic checks said all was well. The reader caught one model teaching Japanese while the learner described a gas leak. Her rules now say it plainly: if something is really wrong, the lesson stops.
- **Text can't hear length.** A small speech recognizer told apart none of 24 short-and-long word pairs, like *biru* (building) and *bīru* (beer). So she never judges length from a transcript.
- **Playing it found what drawing it hid.** One prototype is a walk around a drawn home with a pretend lens. It turned up five mistakes. The best one: "What's this?" stayed on the lens after you turned away, so "this" was suddenly the fridge.
- **New dates.** The phone app is 62 jobs, and the first plan had room for about half. Daily wear moves to February 15 and the small group to April 12. The conversation stays on May 24.

![Design drawing of a label walk on the glasses: the lens shows one word at a time, like koppu with cup under it, next to Mitzi's small yellow tag face and a button to hear it](media/web/lens-walk.webp)

![Design drawings of the phone app: talking with Mitzi in Pocket mode with her face filling the screen, pointing the camera at an object to label it, and the evening review of due cards](media/web/phone-screens.webp)

## Step 9 · Her look, and how she helps you get it right

*2026-12-11.* **Her look is locked.** Mitzi is a yellow label tag, tilted, with a hole and a string, pill-shaped eyes and a small smile. I got there through 31 variations and kept every face: twelve of them, from curious and focused to sleepy and shy, each with a job. Her story changed to match. She isn't a person any more. She's the label itself: a price tag from a souvenir shop who got bored of naming prices and decided to name everything else.

![Mitzi's twelve faces, all on the same tilted yellow label tag with a hole at one corner: curious, focused, happy, idle, listening, shy, sleepy, soft, talking, teasing, thinking and winking](media/web/mitzi-faces.webp)

**She helps you get it right.** In the November prompts she repeated my sentence the right way and moved on. I don't want her to move past a miss. Now she says it slowly, you say it back, she breaks it into smaller pieces if it's still off, and she cheers when you get it and uses the word again. After about three tries she parks it and brings it back later. She still never says "wrong."

**No limit to learning.** The rule had been at most five new words a day. That's a wall, so it's gone. Five is the pace she offers, and you can always ask for more, add your own words or keep going past ten minutes. Two more rules from the same day: a word moves up the ladder after two correct answers on different days, and down one rung after a miss.

The product brief is signed off, with the line I'm building toward: "Every object in my house is teaching me Japanese."

## Step 8 · Design before code, and a tutor that fits in a pocket

*2026-12-10.* Day 1 of a new roadmap: six phases and 133 days, from design to a small group learning with her in April 2027. The first phase has a rule of its own: **no app code until the whole design is written down and signed off.** That covers the product, her character, the screens, the system, the models and the tests.

**Pocket mode.** You can pick up the phone and practice with Mitzi without the glasses. She has the same memory and the same due words, with her face on the screen. That makes her useful before I own the glasses, and to anyone who never will.

**One Mitzi.** Mitzi is the app, the brand and the character, and she looks the same everywhere. The role-play mode from the first plan is gone, because she's meant for any learner, and polite speech becomes a topic pack instead.

Practice also moves to a different voice app. The first one only handed her a transcript. To find out whether the new one hears sound, I'll say a few words too short on purpose and see if she catches them.

## Step 7 · Meta's glasses instead of my own

*2026-12-09.* The biggest change so far. Mitzi is now an iPhone app for Meta Ray-Ban Display glasses, and building my own glasses is parked. Parked means kept for later: the research on optics, weight and batteries stays.

Why: everything that makes her Mitzi is software. The labels, the sticker map, the deck, the ladder, her character and the tests all carry over to any pair of glasses. Building the hardware first would push a working tutor much further away. Meta's toolkit also fits the plan I already had: the glasses see, hear, speak and show, and the phone does the thinking.

What I give up is control. Meta decides what an app can do on its glasses, and some features I'd like are still in beta.

There will be one app from day one. It runs on Meta's simulated glasses first and on the real ones later, so nothing gets written twice. I don't own the glasses yet, and I'll buy them when she needs them, in January.

## Step 6 · Second session with Mitzi

*2026-11-25.* Prompt v1 worked: review first, a short list of new items, her own hello, and a polite "Grandma version" at the end. Recall after one day: all four review words came back, three of them with help or a one-sound slip. It was also my first grammar by contrast: one verb in two forms, "write" and "don't write," and I chose between them in my own sentences.

The weak link is hearing. The transcript turns my Japanese into English-looking fragments, and Mitzi still confirmed three words whose only difference is length, which text can't show. Prompt v1.1 fixes what a prompt can: for length-only differences she says the word slowly and moves on without judging, she gives the casual and the polite word when they differ, and new sentences stay at four words.

## Step 5 · Speaking only: kana dropped, Read mode added

*2026-11-24.* My call: these are glasses for learning to speak, so I won't study kana (the Japanese sound characters). Kana is for reading; the goal is a conversation. The label ladder is now four rungs: English and romaji → romaji only → say it → use it. Kana and kanji are optional switches, off by default. Romaji is enough here because, read with Spanish vowels, it lands close to the real sound, and every label comes with audio. A new test checks this: 20 words read from romaji labels alone, scored from the audio.

Read mode comes later: look at a sign, a menu or a package and the glasses show how to say it and what it means, the same way they label an object. Reading becomes the glasses' job. The Phase 0 gate is now a week with Mitzi and a planned first hello. Also that day: the kickoff PR (#13) was merged, and the Mitzi v1 update was pasted into the Mitzi chat for session 2.

## Step 4 · First session with Mitzi

*2026-11-24.* Ten minutes, total beginner, full sentences. Starting from one object (the car), I said "my car is blue," "her car is blue too" and "lots of cars." Objects led to sentences on day one, which is early evidence against the biggest risk. It was too much, too fast: 13 new items, and the last, longest sentence didn't stick.

The big finding: Mitzi reads a transcript, so she can't hear pronunciation. She corrected and praised sounds that text can't show. New requirement: pronunciation feedback comes from the audio itself. Prompt v1 followed: review first, at most 5 new items, honesty about what she can't hear, and a polite "Grandma version" at the end.

## Step 3 · Rules for the models and the hardware

*2026-11-24.* **Not a wrapper.** Every model (vision, listening, conversation, voice) sits behind an adapter, so cloud and self-hosted models can be swapped. What's ours: the eyes and the sticker map, the self-building deck, the label ladder, Mitzi's memory and due-word steering, the modes, the topic packs, the measurements and the glasses. A listening test joined Phase 1: Mitzi must hear beginner Japanese as spoken and handle mixed Japanese and English. Candidates: a copy of the Wispr Faux engine with cleanup off, Qwen3-ASR, and newer compressed full-size models. Wispr Faux itself is not changed. I also wrote a brainstorm log: every idea considered and why this one won.

**Checked the "Kimi K3 in 8 GB" claim.** Real, and far too slow for us. kimi-k3-in-c runs the full 2.8-trillion-parameter model in 8.24 GB of RAM by streaming 1.56 TB of weights from disk, at about 33 seconds per token. A short reply from Mitzi would take many minutes, so it's ruled out as a self-hosted brain for live conversation. It's a text model, so it also leaves the listening-test list. I kept the idea behind it: small open models that fit in 16 GB go into the Phase 1 model test, starting with Kimi-Linear 48B through a streaming engine.

**Two more rules.** Outcome first: every model and part is chosen by measured results. Phase 1 starts on the best cloud models; a self-hosted model takes over a job only when it meets the same bar. Audio and visual, both: the glasses have a display and audio, and audio-only is allowed only as an interim prototype. The Mitzi test that week runs in an existing AI voice app with the Mitzi prompt, a no-build test of whether a beginner can learn from her. I started my Phase 0 week: daily sessions with Mitzi, hiragana, a day-zero video. (Hiragana came off the list two steps later, when the project went speaking only.)

## Step 2 · Phase 0 written

*2026-11-24.* Brief and goal: a 10-minute, mostly-Japanese conversation by 2027-05-24, starting from zero. Speaking and understanding first; kanji optional. Success measures were set before any testing: conversation milestones by month, plus product measures (recall vs. plain Anki, minutes spoken, wrong labels, label delay, days used). Ten assumptions that could sink it, each with a cheap test. The biggest: object labels teach nouns, and conversation needs verbs. The answer: a top rung on the ladder where each word is used in a phrase, and Mitzi at the centre of the product. The first label ladder was English and romaji → kana → kana only → say it → use it.

Mitzi, as first written: a person in her twenties, a goofy friend who speaks casual everyday Japanese, mixes in English when the learner is stuck and corrects by repeating the sentence the right way. Modes: Friend, Obaachan, Drill, Quiet; Work later. Topic packs are word sets by interest or industry: "Talking with Grandma" first, lifting second, industry packs in Phase 4. Mitzi stays one character across packs. The rule: daily practice never waits for the build, and the Mitzi prompt works today in any AI voice app. Next: a week with Mitzi, then the Phase 1 spec for the phone prototype.

## Step 1 · Project started

*2026-11-24.* The idea: glasses that label the things around you in the language you're learning, build a flashcard deck from your own objects, and give you a conversation partner who sees what you see. Why: my wife's grandmother speaks Japanese and her English is limited. I'm learning from zero to talk with her in her own language. The project is named after her.

How it was chosen: a wide brainstorm of AR glasses uses (medical, passing on skills, everyday life, global needs). Language immersion won because it's personal, buildable and passes the test for glasses: your eyes and hands stay on the world. Research: lab studies show AR labels beat flashcards (21% better recall after 4 days in one study); a few prototypes exist; no consumer product found; nothing found combines fading labels, a self-building deck and a conversation partner. The plan: five phases with gates, and the learning loop is proven on a phone before any hardware is built. Hardware: own design. An open-source glasses kit was reviewed as a reference and set aside.
