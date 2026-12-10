# Build log — MouthIt

## December 10, 2026

- Added an English / Español language toggle. Clips, vocabulary, corrections, memory, eval, and cleanup are scoped per language. Spanish built-in training phrases shipped; live Spanish decode stays off until an ONNX model is wired.
- The personal fine-tune runner in Colab now has time limits and saves vocabulary corrections first. Corrections from an export install in the app with one click.
- Shipped the personal training studio: prompted mouth-crop recording, vocabulary, clip review/delete/export, a held-out evaluation view, and Save correction on the dictation desk. Text cleanup now needs a signed-in user and is rate-limited.
- Fixed empty live transcripts: MediaPipe WASM version alignment, freer frame capture, WASM ONNX path, and a longer Mouth Mode hold before decode.
- First browser silent lip-dictation build: webcam (no mic), MediaPipe lips, 88×88 mouth crops, Auto-AVSR LRS3 int8 CTC in ONNX Runtime Web, Raw vs Cleaned panels, optional LLM cleanup when a key is bound.

![Dictation desk with camera off and language toggle](media/web/dictation-desktop.webp)

## December 9, 2026

- Found why an overnight Colab run hung (a model download with no time limit and a dialog that blocked it) and replaced it with a time-limited runner that saves corrections early.

![Training studio empty state](media/web/train-desktop.webp)
