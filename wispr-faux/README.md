# Wispr Faux

Push-to-talk dictation for the Mac: hold a key, speak, release, and the text appears in whatever app you're typing in. Speech is transcribed on the Mac with Whisper, and a small local model cleans up stumbles before pasting. There's also a Windows version.

One sentence from my cleanup bench: *"Let's allocate 45 thousand dollars to Q3 marketing, actually wait, make that 60k, no sorry, 55,000 dollars total."* The answer should be $55,000 for Q3 marketing. Qwen3 1.7B, the small model that runs on my Mac, passes it. The bigger Qwen3 4B wrote *"Let's allocate 45 thousand dollars to Q3 marketing, actually wait, make that 55,000 dollars total."*, which half-applies the correction and changes the meaning. That, plus being twice as fast, is why the small one is the default.

## Why I built this

I dictate a lot of prompts and messages, and I wanted dictation that is fast, private and mine to tune: no account, no audio leaving the computer, and cleanup that fixes "Tuesday, no wait, Wednesday" without rewording what I said.

## Status

In daily use: steps 1–6 of the plan done; a week of real use to find what needs fixing.

| Area | State |
|---|---|
| Hotkey | Hold Control to talk; Control + Space for hands-free; Esc cancels. Fn, Right Option or Right Command can be used instead. |
| Transcription | Whisper large-v3 turbo on the Neural Engine. Release to pasted text in 1.2–1.7 s for 12–27 s dictations. English by default, with automatic detection for Spanish and French. |
| Cleanup | Fillers, repeated words and self-corrections removed by Qwen3 1.7B on the Mac (22 of 25 bench cases passed, about 0.55 s). Dictated lists and emails are laid out. An optional cloud model is available. |
| Pasting | Clipboard backed up and restored; never pastes into password fields; copies instead when no text field is focused. |
| Daily use | Installed in /Applications, opens at login and relaunches after a crash |
| Windows | A C#/.NET version with the same features, using whisper.cpp |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The code is in a private repository. This folder holds the write-up and real recorded results.

## How it works

```mermaid
flowchart LR
    KB["Keyboard<br/>hold Control"]
    subgraph mac["Wispr Faux, one process on the Mac"]
        HK["HotkeyKit<br/>event tap"]
        DC["DictationController<br/>state machine"]
        AU["AudioKit<br/>16 kHz mono, only while held"]
        TR["TranscriptionKit<br/>Whisper large-v3 turbo<br/>on the Neural Engine"]
        CL["CleanupKit<br/>only if there's a stumble"]
        LLM["Qwen3 1.7B on MLX<br/>or an optional cloud model"]
        GD["Guard<br/>may only remove words"]
        CX["ContextKit<br/>what kind of field is focused"]
        IN["InsertionKit<br/>clipboard-safe paste"]
        HS[("HistoryKit<br/>last 100 transcripts")]
    end
    APP["The focused app"]
    KB --> HK --> DC --> AU --> TR --> CL
    CL <--> LLM
    CL --> GD --> IN --> APP
    CX --> IN
    GD --> HS
```

**The rule that shapes everything: whatever goes wrong, what I said still gets pasted.** A dictation tool that eats a paragraph, or "helpfully" answers it, is worse than none. So every layer falls back to the plain transcript. Cleanup may only remove words. A model reply that brings in new words, gets longer, drops almost everything, errors or takes too long (3 s on the Mac, 4 s for a cloud model) is thrown away, and the dictation is pasted as spoken. That catches a model answering a dictated question, following a dictated instruction or rewording. The bench showed why that matters: told to "write a haiku", every model I tried wrote one, and the guard rejected all of them.

I built it in eight steps, each sitting on the one before it.

### Step 1: the hotkey

```mermaid
flowchart LR
    KB["Keyboard"] --> TAP["EventTapMonitor<br/>own thread, tiny callback"]
    TAP --> SM["ShortcutMatcher<br/>hold, hands-free, Esc"]
    SM --> DC["DictationController"]
    SET["SetupView<br/>Microphone · Accessibility<br/>Input Monitoring"] -. "permissions" .-> TAP
```

- **An active event tap.** It can swallow the keys it uses, and it re-enables itself if macOS disables it for being slow. A Debug menu item stalls it on purpose to check that.
- **Control by default.** Control + Space locks hands-free, Esc cancels. Control with another key or a click (⌃C, Ctrl-click) is treated as a normal shortcut: the dictation is cancelled and the key passes through.
- **Other keys.** Fn, Right Option or Right Command, or one side of Control. Fn is swallowed so macOS doesn't act on it too.
- **Setup window.** Each permission row updates live as switches are flipped in System Settings.

### Step 2: pasting without losing the clipboard

```mermaid
flowchart LR
    T["Text to paste"] --> SNAP["PasteboardSnapshot<br/>back up every item and type"]
    SNAP --> PB["Clipboard<br/>marked transient"]
    PB --> KP["KeyPoster<br/>⌘V for the current layout"]
    KP --> APP["Focused app"]
    APP --> RS["Restore after 500 ms<br/>unless something new was copied"]
```

- **Everything comes back.** All items and types are backed up, PDF, RTFD and sound included, so the clipboard ends up identical.
- **Clipboard managers don't record it.** The text is marked `org.nspasteboard.TransientType`.
- **Any keyboard layout.** ⌘V uses whichever key types V in the current layout (Dvorak, AZERTY), falling back to keycode 9.
- **500 ms, then restore.** Restoring too early makes the app paste the old clipboard. A second paste inside that window keeps the original backup.

### Step 3: recording

```mermaid
flowchart LR
    MIC["Microphone"] --> MR["MicrophoneRecorder<br/>AVAudioEngine tap, own queue"]
    MR --> RS["MonoResampler<br/>16 kHz mono Float32"]
    RS --> LS["LevelStats<br/>loudest 30 ms"]
    LS --> GATE{"Gate<br/>under 250 ms or<br/>below −45 dBFS?"}
    GATE -- "yes" --> SKIP["Skipped"]
    GATE -- "no" --> TR["To Whisper"]
```

- **Mic on only while the key is held.** No always-on microphone. A new audio engine is built for each recording.
- **No clipped last word.** On release the mic stays on until the buffer covering the key-up arrives, at most 300 ms.
- **Multi-channel interfaces work.** Channels are averaged to mono first, because `AVAudioConverter`'s own downmix outputs silence for some layouts.
- **No crash on a missing mic.** AVAudioEngine reports some device problems as Objective-C exceptions, so setup runs inside a small `@try/@catch` shim. A recording is capped at 5 minutes.

### Step 4: transcription on the Neural Engine

```mermaid
flowchart LR
    PCM["16 kHz audio"] --> WK["WhisperKitTranscriber<br/>WhisperKit 1.1.1"]
    MS[("ModelStore<br/>large-v3 turbo, 646 MB")] --> WK
    WK --> TXT["Text"]
    BENCH["wisprfaux-bench<br/>compares models on audio files"] -. "same transcriber" .-> WK
```

- **On the Mac only.** Downloading the model is the only network use; loading and transcribing work from the files.
- **Turbo over small.en.** Both scored 1.1% errors on synthetic test speech. Turbo punctuates better, loads in seconds once compiled, and stays under a second for a typical dictation.
- **Measured, not guessed.** `wisprfaux-bench` transcribes any audio file and reports the word error rate when a reference `.txt` sits next to it.
- **Language.** English by default; Detect automatically lets each dictation be English, Spanish or French.

### Step 5: dictation end to end

```mermaid
flowchart LR
    DC["DictationController"] --> PILL["StatusPill<br/>Listening · Transcribing"]
    DC --> PP["PostProcessKit<br/>spacing, silence junk"]
    PP --> FF["FocusedFieldReader<br/>text field? password?"]
    FF -- "text field" --> PASTE["Paste"]
    FF -- "password or no field" --> COPY["Copy + tell me"]
    DC --> HS[("history.json<br/>last 100, no audio")]
```

- **A pill that never takes focus.** It shows *Listening* with a level meter, then *Transcribing*. If it took focus, ⌘V would land in Wispr Faux itself.
- **Never into a password field.** The text is copied instead and the pill says so. With no text field focused, or after switching apps, it's copied and the pill says *press ⌘V to paste*.
- **Spacing.** If the character before the cursor isn't a space, a space goes first. Only that one character is read.
- **Silence.** Whisper's "[BLANK_AUDIO]"-style output and its invented "Thank you." on near-silence are dropped. Quiet recordings show *Didn't hear anything*.

### Step 6: stumble cleanup, and ready for daily use

```mermaid
flowchart LR
    T["Transcript"] --> CUE{"DisfluencyCues<br/>um · I mean · no wait<br/>scratch that · doubled word"}
    CUE -- "none" --> P["Paste as spoken"]
    CUE -- "found" --> LE["LocalEngine<br/>Qwen3 1.7B on MLX"]
    CUE -- "found, cloud on" --> CE["CloudEngine<br/>GLM-4.7-Flash or DeepSeek"]
    LE --> G["CleanupGuard"]
    CE --> G
    G -- "only removed words" --> P2["Paste cleaned"]
    G -- "added, reworded, slow" --> P
```

- **Only what's needed goes to the model.** Everything without a stumble is pasted as Whisper wrote it, with no extra delay.
- **Local by default.** Qwen3 1.7B (0.98 GB) runs on the Mac's GPU through MLX. The cloud option sends only the text of dictations that need cleanup, never audio, and its key lives in the macOS keychain.
- **History keeps the original.** Any dictation cleanup changed is stored with its original wording.
- **Daily use.** `install.sh` puts a Release build in /Applications. A launch agent opens it at login and relaunches it after a crash; a deliberate Quit is respected. The menu says when the speech model is still loading, and a dictation made meanwhile waits for it. It was renamed from Dictate here, and the first launch moves the old models, history and settings over.

### Step 7: a Windows version

```mermaid
flowchart LR
    HOOK["InputHook<br/>low-level keyboard hook"] --> DCW["DictationController.cs"]
    DCW --> AR["AudioRecorder<br/>NAudio, mic kept ready"]
    AR --> WN["TranscriptionService<br/>whisper.cpp via Whisper.net"]
    WN --> CORE["WisprFaux.Core<br/>same cues, prompt and guard"]
    CORE --> LC["LocalCleanupEngine<br/>Qwen3 1.7B, llama.cpp"]
    CORE --> TI["TextInserter<br/>Ctrl+V, clipboard restored"]
```

- **Same features.** Hold Ctrl, Whisper large-v3 turbo through whisper.cpp (on the graphics card through Vulkan when there is one), stumble cleanup on the PC or in the cloud, clipboard-safe paste, a tray icon, and opening at sign-in.
- **The core is a port.** `WisprFaux.Core` carries the Mac's cleanup cues, prompt, guard and shortcut matching, with xUnit tests that run on any OS.
- **First words aren't cut off.** Opening a mic on Windows can take a second or more, so the microphone stays ready between dictations and holds the last 0.4 s in memory.

### Step 8: lists, emails, longer corrections and other languages

```mermaid
flowchart LR
    T["Transcript"] --> FC["FormattingCues<br/>first… second… · Hey… thanks"]
    FC --> PR["CleanupPrompt<br/>extra rules only when needed"]
    PR --> M["Qwen3 1.7B"]
    M --> EL["EmailLayout<br/>breaks lines the model won't"]
    EL --> G["CleanupGuard<br/>line breaks and numbers<br/>aren't words"]
```

- **Lists and emails.** A dictated list comes out as an intro line and numbered lines; an email as greeting, message and sign-off. Qwen3 1.7B punctuates an email but won't break its lines, so a small rule does that, only for a greeting with a name, two or more sentences and a sign-off.
- **Longer corrections.** "make that 60k, no sorry, 55,000", a sentence taken back with "scratch that", and "don't say X, say Y".
- **Short prompts.** The extra rules and examples go only with transcripts that need them, so an ordinary stumble is cleaned as fast as before.
- **Spanish and French.** Cleaned without being translated; the bench checks it, and the guard would reject a translation anyway.

## How well it works

All on my M4 Mac mini (16 GB). Speed of the whole loop, recorded with an M-Track 2X2 into Notes and the Claude app, and of transcription alone:

| Measure | Result |
|---|---|
| Release to pasted text, 12–27 s dictations | 1.2–1.7 s |
| Key up to text, 6–10 s of speech | 0.9 s |
| 5 s of speech to text (turbo / small.en) | 0.6–0.8 s / 0.26–0.30 s |
| 15 s of speech to text (turbo / small.en) | 1.08 s / 0.69 s |
| Errors on synthetic test speech (turbo / small.en) | 1.1% / 1.1% |
| Load at launch (turbo) | 2–7 s; about 2 min the first time |
| Language detection | about 0.02 s extra |
| Back after a crash (`kill -9`) | 1 s; models ready in 1.6 s |

The cleanup bench, `wisprfaux-bench cleanup`, has 25 cases: 10 stumbles, 3 longer corrections, a list and an email to lay out, 8 traps (a question, a dictated instruction, a prompt injection, a "sorry" and an "actually" that aren't corrections, a long clean paragraph, a "First of all…" and a quick "Hey… thanks" that must stay on one line), and a Spanish and a French stumble. A case passes when the pasted text is within 15% word error of the expected text and has the same layout.

| Model, on the Mac | Passed | Typical stumble | List or email | Download |
|---|---|---|---|---|
| **Qwen3 1.7B** | **22/25** | **0.55 s** | 1.0 s | 0.98 GB |
| Qwen3 4B Instruct 2507 | 21/25 | 1.2 s | 2.3 s | 2.28 GB |

On the 23 cases before Spanish and French were added, the list, email and correction work took Qwen3 1.7B from 17/23 to 20/23. On the first 16 cases, LFM2.5 1.2B passed 10/16 at 0.40 s (and once flipped a meaning); Qwen3 4B and Qwen3 1.7B both passed 14/16.

## Limits

- **Long dictations wait.** The whole recording is transcribed after release. Transcribing while I speak would cut that, and isn't built yet.
- **Qwen3 1.7B misses 3 of 25.** It returned "Okay so um basically…" unchanged. It merged a "scratch that" into the question it took back ("Can we meet Thursday at 10:30 AM instead."). And it wrote the haiku it was asked for, which the guard rejected, so that dictation was pasted as spoken, "Uh" included.
- **Cleanup cues are English.** A Spanish "este" or French "euh" on its own doesn't trigger cleanup, and the model tends to leave such fillers in.
- **One language per 30 s.** A dictation that switches language midway is transcribed as its main language, and the rest may come out translated.
- **Capital letters mid-sentence.** Dictating into the middle of a sentence keeps Whisper's capital first letter.
- **Paste-last and copy-last** are menu items for now, not shortcuts.
- **Slow first load.** The first launch after an install compiles the model for the Neural Engine (about 2 minutes). macOS can drop that cache after an update, when the disk runs low (it did at 3 GB free), or when another program loads the same model.
- **The Mac mic starts a little late.** Building a new audio engine per recording costs about 110–180 ms on my USB mic, which can clip a first syllable.
- **Electron apps.** Where Accessibility can't tell what's focused (Slack, VS Code), it pastes anyway; a stray ⌘V does no harm.
- **The cloud option isn't private.** Both cloud providers are in China, and free tiers may use requests for training. It's off unless I turn it on, and only text is sent.
- **Windows differences.** It can't type into apps running as administrator (it copies instead), isn't relaunched after a crash, and Windows shows the mic as in use while it's kept ready (that can be turned off).
- **A personal tool.** Apple Silicon, macOS 14 or later, and unsandboxed, because the event tap, Accessibility reads and synthetic ⌘V all need that. Not for the App Store.
- **Privacy, by design.** No accounts and no network calls beyond downloading the models and the optional cloud cleanup. Release builds store no audio. History keeps the last 100 transcripts on the Mac, readable only by my user. Logs record timings, never the words.

## Built with

Swift 6 · SwiftUI · AppKit · AVAudioEngine · WhisperKit (Core ML) · Whisper large-v3 turbo · MLX (mlx-swift-lm) · Qwen3 1.7B · XcodeGen. Windows: C#/.NET 8 · WinForms · whisper.cpp (Whisper.net) · llama.cpp (LLamaSharp) · NAudio · xUnit. Optional cloud cleanup: GLM-4.7-Flash (Z.ai) or DeepSeek.

## Layout

```
wispr-faux/
├── README.md       this page
├── HANDOFF.md      where it stands and what's next
├── BUILDLOG.md     build steps, newest first
├── showcase.json   short summary for the portfolio site (nicorueda.com)
└── .gitignore      keeps secrets and run output out
```
