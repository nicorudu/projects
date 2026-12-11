# Build log — Mitzi

Newest first, one entry per build step.

No pictures yet: so far the work is plans and two test sessions, and recordings and transcripts never go in a repo.

## Step 6 · Second session with Suki

*2026-11-25.* Prompt v1 worked: review first, a short list of new items, an Okinawan hello, and a polite "Grandma version" at the end. Recall after one day: all four review words came back, three of them with help or a one-sound slip. It was also my first grammar by contrast: one verb in two forms, "write" and "don't write," and I chose between them in my own sentences.

The weak link is hearing. The transcript turns my Japanese into English-looking fragments, and Suki still confirmed three words whose only difference is length, which text can't show. Prompt v1.1 fixes what a prompt can: for length-only differences she says the word slowly and moves on without judging, she gives the casual and the polite word when they differ, and new sentences stay at four words.

## Step 5 · Speaking only: kana dropped, Read mode added

*2026-11-24.* My call: these are glasses for learning to speak, so I won't study kana (the Japanese sound characters). Kana is for reading; the goal is a conversation. The label ladder is now four rungs: English and romaji → romaji only → say it → use it. Kana and kanji are optional switches, off by default. Romaji is enough here because, read with Spanish vowels, it lands close to the real sound, and every label comes with audio. A new test checks this: 20 words read from romaji labels alone, scored from the audio.

Read mode comes later: look at a sign, a menu or a package and the glasses show how to say it and what it means, the same way they label an object. Reading becomes the glasses' job. The Phase 0 gate is now a week with Suki and a planned first hello. Also that day: the kickoff PR (#13) was merged, and the Suki v1 update was pasted into the Suki chat for session 2.

## Step 4 · First session with Suki

*2026-11-24.* Ten minutes, total beginner, full sentences. Starting from one object (the car), I said "my car is blue," "her car is blue too" and "lots of cars." Objects led to sentences on day one, which is early evidence against the biggest risk. It was too much, too fast: 13 new items, and the last, longest sentence didn't stick.

The big finding: Suki reads a transcript, so she can't hear pronunciation. She corrected and praised sounds that text can't show. New requirement: pronunciation feedback comes from the audio itself. Prompt v1 followed: review first, at most 5 new items, honesty about what she can't hear, and a polite "Grandma version" at the end.

## Step 3 · Rules for the models and the hardware

*2026-11-24.* **Not a wrapper.** Every model (vision, listening, conversation, voice) sits behind an adapter, so cloud and self-hosted models can be swapped. What's ours: the eyes and the sticker map, the self-building deck, the label ladder, Suki's memory and due-word steering, the modes, the topic packs, the measurements and the glasses. A listening test joined Phase 1: Mitzi must hear beginner Japanese as spoken and handle mixed Japanese and English. Candidates: a copy of the Wispr Faux engine with cleanup off, Qwen3-ASR, and newer compressed full-size models. Wispr Faux itself is not changed. I also wrote a brainstorm log: every idea considered and why this one won.

**Checked the "Kimi K3 in 8 GB" claim.** Real, and far too slow for us. kimi-k3-in-c runs the full 2.8-trillion-parameter model in 8.24 GB of RAM by streaming 1.56 TB of weights from disk, at about 33 seconds per token. A short reply from Suki would take many minutes, so it's ruled out as a self-hosted brain for live conversation. It's a text model, so it also leaves the listening-test list. I kept the idea behind it: small open models that fit in 16 GB go into the Phase 1 model test, starting with Kimi-Linear 48B through a streaming engine.

**Two more rules.** Outcome first: every model and part is chosen by measured results. Phase 1 starts on the best cloud models; a self-hosted model takes over a job only when it meets the same bar. Audio and visual, both: the glasses have a display and audio, and audio-only is allowed only as an interim prototype. The Suki test that week runs in an existing AI voice app with the Suki prompt, a no-build test of whether a beginner can learn from her. I started my Phase 0 week: daily sessions with Suki, hiragana, a day-zero video. (Hiragana came off the list two steps later, when the project went speaking only.)

## Step 2 · Phase 0 written

*2026-11-24.* Brief and goal: a 10-minute, mostly-Japanese conversation by 2027-05-24, starting from zero. Speaking and understanding first; kanji optional. Success measures were set before any testing: conversation milestones by month, plus product measures (recall vs. plain Anki, minutes spoken, wrong labels, label delay, days used). Ten assumptions that could sink it, each with a cheap test. The biggest: object labels teach nouns, and conversation needs verbs. The answer: a top rung on the ladder where each word is used in a phrase, and Suki at the centre of the product. The first label ladder was English and romaji → kana → kana only → say it → use it.

Suki: 26, from Okinawa, a goofy friend who speaks casual everyday Japanese, mixes in English when the learner is stuck and corrects by repeating the sentence the right way. Modes: Friend, Obaachan, Drill, Quiet; Work later. Topic packs are word sets by interest or industry: "Talking with Grandma" first, lifting second, industry packs in Phase 4. Suki stays one person across packs. The rule: daily practice never waits for the build, and the Suki prompt works today in any AI voice app. Next: a week with Suki, then the Phase 1 spec for the phone prototype.

## Step 1 · Project started

*2026-11-24.* The idea: glasses that label the things around you in the language you're learning, build a flashcard deck from your own objects, and give you a conversation partner who sees what you see. Why: my wife's grandmother speaks Japanese and her English is limited. I'm learning from zero to talk with her in her own language. The project is named after her.

How it was chosen: a wide brainstorm of AR glasses uses (medical, passing on skills, everyday life, global needs). Language immersion won because it's personal, buildable and passes the test for glasses: your eyes and hands stay on the world. Research: lab studies show AR labels beat flashcards (21% better recall after 4 days in one study); a few prototypes exist; no consumer product found; nothing found combines fading labels, a self-building deck and a conversation partner. The plan: five phases with gates, and the learning loop is proven on a phone before any hardware is built. Hardware: own design. An open-source glasses kit was reviewed as a reference and set aside.
