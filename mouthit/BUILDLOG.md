# Build log — Mouthit

## December 10, 2026

- Added an English / Español language toggle. Clips, vocabulary, corrections, memory, eval, and cleanup are scoped per language. Spanish built-in training phrases shipped; live Spanish decode stays off until an ONNX model is wired.
- Bound the Colab personal-finetune runner (time caps, lexicon-first path) and added one-click install of export corrections into personal memory, so a measured lexicon can load without leaving a Colab cell running overnight.
- Hosted a no-upload Colab runner from the app and served it through a public raw URL for notebook use.
- Added a one-time agent pickup link for large clip exports (gzip JSON, short-lived token).
- Shipped the personal training studio: prompted mouth-crop recording, vocabulary, clip review/delete/export, held-out eval, and Save correction on the dictation desk. Hardened `/api/cleanup` with identity checks, body caps, and a per-user rate limit.
- Fixed empty live transcripts: MediaPipe WASM version alignment, freer frame capture, WASM ONNX path, and a longer Mouth Mode hold before decode.
- First browser silent lip-dictation build: webcam (no mic), MediaPipe lips, 88×88 mouth crops, Auto-AVSR LRS3 int8 CTC in ONNX Runtime Web, Raw vs Cleaned panels, optional LLM cleanup when a key is bound.

![Dictation desk with camera off and language toggle](media/web/dictation-desktop.webp)

## December 9, 2026

- Measured stock Auto-AVSR LRS3 int8 CTC on a single-speaker export: 27 prompted clips, 22/5 train/eval split, **36.0% raw WER** on the 5 held-out clips. Small personal set; not a public benchmark.
- Audited an overnight Colab hang: unbounded model download / session init and a blocking download dialog. Replaced the path with a lexicon-first, time-capped runner that writes corrections early.

![Training studio empty state](media/web/train-desktop.webp)
