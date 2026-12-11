# Build log — MouthIt

Newest first, one entry per build step.

## Step 5 · English and Spanish

Added an English / Español language toggle. Clips, vocabulary, corrections, memory, eval, and cleanup are scoped per language, and every table in the database now carries a language. Spanish built-in training phrases shipped, so Spanish clips and a Spanish lexicon can build up now. Live Spanish decode stays off until an ONNX model is wired: open Spanish lip-reading models exist, but none as a public in-browser ONNX yet.

![Dictation desk with camera off and language toggle](media/web/dictation-desktop.webp)

## Step 4 · A bounded personal fine-tune

On December 9 I found why an overnight Colab run hung: a model download with no time limit and a dialog that blocked it. I replaced it with a time-limited runner that saves corrections early. It now has a hard time budget, writes the vocabulary corrections first (within about a minute), and disconnects the runtime when it's done. It does not fine-tune the visual model: with about 22 clips, that isn't realistic in a short free-Colab run.

An optional baseline mode decodes up to five held-out clips with the stock model. On my baseline export the stock model had a raw word error rate of 36% on five held-out clips, two of them perfect, and the export's mistakes became 19 correction pairs and 14 vocabulary lines. Corrections from an export now install in the app with one click, no Colab needed. For real visual gains there's an offline script that turns an export into an Auto-AVSR training manifest, worth running at 30 to 50 good clips.

## Step 3 · The personal training studio

Shipped the personal training studio: prompted mouth-crop recording, vocabulary, clip review/delete/export, a held-out evaluation view, and Save correction on the dictation desk. Clips are 88×88 mouth crops only, not full-face video, and about one in five is held out for evaluation. The eval view reports word error rate raw against adapted (lexicon plus cleanup). Text cleanup now needs a signed-in user and is rate-limited.

![Training studio empty state](media/web/train-desktop.webp)

## Step 2 · Fixing empty transcripts

Live transcripts were coming back empty. Fixed them with four changes: MediaPipe WASM version alignment, freer frame capture, the WASM ONNX path, and a longer Mouth Mode hold before decode.

## Step 1 · Silent dictation in the browser

First browser silent lip-dictation build: webcam (no mic), MediaPipe lips, 88×88 mouth crops, Auto-AVSR LRS3 int8 CTC in ONNX Runtime Web, Raw vs Cleaned panels, optional LLM cleanup when a key is bound. The model downloads once and is cached, and live video is not uploaded for recognition.
