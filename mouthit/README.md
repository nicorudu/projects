# MouthIt

MouthIt is a lip-reading input app for people who need to type without speaking out loud. You mouth words silently at a webcam, and it turns that into text. It runs in the browser. Recognition stays on the device: the microphone is never requested, and live video is not uploaded for decoding. You get a raw transcript, a cleaned version you can copy, and a confidence meter so weak readings are easier to spot.

![Dictation desk with camera off: English and Español toggles, Mouth Mode, empty Raw and Cleaned panels, and sample vocabulary mappings.](media/web/dictation-desktop.webp)

*Dictation desk with the camera off. Empty stage, language toggle, Mouth Mode, and Raw vs Cleaned panels.*

I ran the stock English model on my own held-out clips. I mouthed "visual speech recognition is noisy", and it read "visual speed track condition is crazyy". Across five held-out clips the raw word error rate was 36%. Two came back perfect ("one two three four five", "can you review the document"). The misses from that export became 19 correction pairs and 14 vocabulary lines that the app installs in one click, so the next time it reads "visual speed track condition is crazyy", it writes what I meant.

## Why I built this

I wanted a way to type without speaking out loud: writing in a quiet public place, or at a computer while someone nearby is asleep. Voice dictation doesn't work there. Mouthing the words at a webcam does, if something can read them.

## Status

Building: silent lip dictation in the browser, with a personal training studio

| Area | State |
|---|---|
| Dictation | Webcam only, no microphone. Hold Mouth Mode, mouth a short phrase, get Raw and Cleaned text with a confidence meter and a copy button |
| English | Live in the browser: Auto-AVSR LRS3 int8 CTC model in ONNX Runtime Web, downloaded once (about 203 MB) and cached |
| Spanish | Capture, vocabulary, corrections and built-in training phrases work. Live decode waits on a public in-browser ONNX |
| Training studio | Prompted recording of 88×88 mouth crops only, not full-face video. Vocabulary, clip review, delete and export, and a held-out evaluation view once clips exist |
| Personal memory | Vocabulary and Save correction build a personal lexicon. Corrections from an export install with one click |
| Cleanup | Needs a signed-in user and is rate-limited. Uses an LLM when a key is set, an offline polish otherwise |
| Fine-tune | A time-limited Colab runner that saves corrections first. Full visual fine-tuning is an offline script, not an in-app button |
| Access | A private test build is in use behind sign-in. It is not linked here |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The code is in a private repository. This folder holds the write-up and real output.

## What it looks like

**Dictate.** The desk at the top of this page is where it happens. Start the camera, load the model, then hold Mouth Mode for about two to four seconds while you mouth a short phrase. The Raw panel shows what the lip-reading model saw, the Cleaned panel shows the polished version you copy, and the meter shows how sure it was. Short phrases, good lighting and the confidence meter help day-to-day use. If the cleaned text is wrong, fix it and press Save correction, and it goes into your personal memory.

**Train.** The studio prompts you with phrases, built-in ones plus your own vocabulary terms, and records only the mouth. About one clip in five is held out for evaluation, and the eval view compares raw against adapted error rates on those clips. Vocabulary, export and "Install export corrections" sit in the side panel.

![Training studio with camera off: English prompts, vocabulary box, zero clips, and export controls.](media/web/train-desktop.webp)

*Personal training studio. Prompted recording stores mouth crops only; vocabulary and clip export sit in the side panel.*

## How it works

```mermaid
flowchart LR
    subgraph tab["Browser tab, on the device"]
        CAM["Webcam<br/>no microphone"]
        FT["MediaPipe<br/>face landmarks"]
        MC["88×88 grayscale<br/>mouth crops @ 25 fps"]
        VSR["Auto-AVSR int8 CTC<br/>ONNX Runtime Web"]
        LEX["Lexicon bias<br/>your words + corrections"]
        UI["Raw · Cleaned · confidence"]
    end
    subgraph server["App server, signed in"]
        CL["/api/cleanup<br/>LLM or offline polish"]
        DB[("Postgres / PGlite<br/>vocabulary · corrections<br/>clips · eval runs")]
    end
    COLAB["Colab runner<br/>time-limited"]
    CAM --> FT --> MC --> VSR --> LEX --> UI
    UI <--> CL
    CL --> DB
    MC -. "Train: mouth crops only" .-> DB
    DB -. "export" .-> COLAB
    COLAB -. "corrections" .-> DB
```

**The rule that shapes everything: only the mouth leaves the camera code, and recognition never leaves the tab.** A lip reader has to watch your face, which is exactly the thing you shouldn't have to hand over. So the face tracker finds the lips, and from then on everything works on an 88×88 grayscale crop of the mouth. Live dictation decodes those crops inside the browser tab. The training studio stores those same crops, not video, and each clip can be deleted. The microphone is never requested. The one thing that does go out is text: when LLM cleanup is on, the transcript and your vocabulary go to the provider.

I built it in six steps, each sitting on the one before it.

### Step 1: from webcam to mouth crops

```mermaid
flowchart LR
    CAM["Webcam<br/>video only"] --> FT["faceTracker.ts<br/>MediaPipe Face Landmarker"]
    FT --> MC["mouthCropper.ts<br/>align to Auto-AVSR mean face"]
    MC --> CROP["88×88 grayscale<br/>resampled to 25 fps"]
    CROP --> HOLD["MouthItApp.tsx<br/>Mouth Mode hold or toggle"]
```

- **No microphone, ever.** The camera is opened for video only.
- **Same crop the model was trained on.** Four landmarks (both eyes, the nose base and the lips) are fitted to Auto-AVSR's reference face, so the crop matches what the model expects.
- **Fixed size, fixed rate.** Every frame becomes 88×88 grayscale, resampled to 25 frames a second.
- **Hold to talk.** Mouth Mode captures while held. Too few frames and it asks you to hold for about two to four seconds.

### Step 2: reading the lips

```mermaid
flowchart LR
    CROP["Mouth crops<br/>1 × T × 88 × 88"] --> OS["onnxSession.ts<br/>ONNX Runtime Web · WASM"]
    HF["Hugging Face<br/>int8 ONNX, ~203 MB"] -. "first run only" .-> CACHE[("Cache API")]
    CACHE --> OS
    OS --> CTC["ctcDecoder.ts<br/>greedy CTC"]
    CTC --> RAW["Raw text<br/>+ confidence"]
```

- **Downloaded once.** The first run pulls the Auto-AVSR LRS3 int8 model from Hugging Face. After that it loads from the browser cache.
- **Plain WASM.** Inference runs on the WASM backend, which is what fixed the early empty transcripts along with matching the MediaPipe WASM version, freer frame capture and a longer Mouth Mode hold before decode.
- **Greedy decode.** The CTC decoder picks the best token per frame. There's no language model, so it's noisier than the paper's best result.
- **An honest meter.** Confidence is the average peak probability on the tokens it emitted.

### Step 3: cleaning up the text

```mermaid
flowchart LR
    RAW["Raw text"] --> LB["lexiconBias.ts<br/>remembered phrases,<br/>near-miss words"]
    LB --> API["/api/cleanup<br/>signed in · 24 KB · ~40 a minute"]
    MEM["personalMemory.ts<br/>vocabulary + corrections"] --> API
    API --> LLM["LLM cleanup<br/>when a key is set"]
    API --> HEUR["cleanup.ts<br/>offline polish"]
    LLM --> CLEAN["Cleaned text<br/>copy · Save correction"]
    HEUR --> CLEAN
```

- **Lexicon bias first.** Remembered raw-to-corrected phrases are swapped in, then words one or two letters away from your preferred vocabulary are snapped to it. This changes the text, not the lip reading.
- **Cleanup knows your words.** The server merges your vocabulary and recent corrections into the cleanup request.
- **Locked down.** Cleanup needs a signed-in user, caps the body at about 24 KB and rate-limits each user to about 40 requests a minute.
- **Works without a key.** With no LLM key, or if the call fails, an offline polish drops filler words, applies your glossary, capitalizes the first word and adds a final period.

### Step 4: the training studio

```mermaid
flowchart LR
    TS["TrainStudio.tsx<br/>prompt queue"] --> PH["phrases.ts<br/>built-in + your vocabulary"]
    TS --> CODEC["clipCodec.ts<br/>packed mouth crops"]
    CODEC --> CLIPS["/api/clips<br/>~1 in 5 held out"]
    CLIPS --> DB[("clips · vocabulary<br/>corrections · eval_runs")]
    DB --> EV["/api/eval + wer.ts<br/>raw vs adapted WER"]
    DB --> EX["Export JSON<br/>or one-time pickup link"]
```

- **Mouth crops only.** Each clip is the packed 88×88 frames plus the prompt text, stored under your sign-in. Review, re-record or delete any clip.
- **Held out on purpose.** About 20% of clips are tagged for evaluation instead of training.
- **Before and after.** The eval view decodes the held-out clips and reports word error rate raw against adapted (lexicon plus cleanup), with the words you stumble on most.
- **Export.** A JSON download, or a one-time pickup link that expires after two hours.

### Step 5: personal fine-tune, bounded

```mermaid
flowchart LR
    EX["Export JSON"] --> RUN["run_personal_finetune.py<br/>Colab · CPU · 12 min cap"]
    RUN --> COR["personal_corrections.json<br/>written first"]
    RUN -. "optional baseline" .-> BASE["Decode ≤ 5 eval clips<br/>raw WER"]
    COR --> IMP["/api/memory/import<br/>Install export corrections"]
    EX --> FTP["finetune_personal.py<br/>Auto-AVSR manifest"]
```

- **No fake train button.** A 200 MB model can't be retrained in a browser tab. The app improves through memory and lexicon bias. Real visual gains go through an export and an offline script.
- **Bounded on purpose.** An overnight Colab run once hung: a model download had no time limit, and a dialog blocked it. The runner now has time limits on every step, writes corrections within about a minute and disconnects the runtime when it's done.
- **One click back.** Corrections from an export install into the app with one click, no Colab needed.
- **The real fine-tune waits for data.** `finetune_personal.py` turns an export into an Auto-AVSR manifest. It's worth it at 30 to 50 good clips. Tiny sets mostly overfit.

### Step 6: English and Spanish

```mermaid
flowchart LR
    TOG["LanguageToggle.tsx<br/>English · Español"] --> LANG["lang.ts"]
    LANG --> MIG["003_lang.sql<br/>lang on every table"]
    LANG --> MOD["models.ts<br/>English live · Spanish pending"]
    LANG --> PH["phrases.ts<br/>Spanish prompt bank"]
```

- **Everything is scoped.** Clips, vocabulary, corrections, memory, evaluation and cleanup each belong to one language.
- **Spanish training works now.** Spanish built-in phrases shipped, so clips and a lexicon can build up before a model exists.
- **Decode stays off honestly.** Open Spanish lip-reading models exist, but none as a public in-browser ONNX, so live Spanish decode is off until one can be wired.

## How well it works

I measured one thing on my own data so far: the stock English model, before any personal memory, on my held-out clips.

| Measure | Result |
|---|---|
| Raw word error rate, stock int8 model, my held-out clips | 36% on 5 clips |
| Held-out clips read perfectly | 2 of 5 |
| Corrections produced from that baseline export | 19 phrase pairs, 14 vocabulary lines |
| Published WER, the same int8 CTC model on LRS3 crops | about 28.5% |
| Published WER, upstream pipeline on face video | about 25% |
| Published WER, full Auto-AVSR with beam search and a language model | 19.1% |

The last three are published numbers for the model, not my measurements. The adapted number (after lexicon and cleanup) is measured in the studio's eval view and hasn't been recorded yet.

## Limits

- **English only, live.** Spanish capture and lexicon work; Spanish decode waits on a public in-browser model.
- **Noisy by nature.** Greedy decode with no language model is noisier than the published numbers. Short phrases and good lighting matter.
- **Memory fixes text, not lips.** Lexicon bias and corrections clean up words it has seen you mean. They don't teach the model your mouth. That needs the offline fine-tune and more clips than I had when I built the Colab runner (about 22).
- **Cleanup can send text out.** With LLM cleanup on, the transcript plus your vocabulary and corrections go to OpenAI. Video and crops never do.
- **Your data, your database.** Training clips are mouth crops plus prompt text in the app's database, keyed to your sign-in, and deletable per clip or through export and delete. The preview stage can't write production personal data.
- **No typing into other apps yet.** You copy the cleaned text to the clipboard. A browser extension is an idea, not built.
- **Not public.** The test build is private and behind sign-in.

## Built with

TypeScript · Next.js · React · MediaPipe Face Landmarker · ONNX Runtime Web (WASM) · Auto-AVSR (ICASSP 2023), its LRS3 model as a public int8 CTC ONNX on Hugging Face · Postgres and PGlite · OpenAI (optional cleanup) · Tailwind CSS · Vitest · Python and NumPy · Google Colab.

## Layout

```
mouthit/
├── README.md       this page
├── HANDOFF.md      where it stands and what's next
├── BUILDLOG.md     progress by build step, newest first
├── showcase.json   short summary for the portfolio site (nicorueda.com)
└── media/web/      face-free UI screenshots
```
