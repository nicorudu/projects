# Handoff — AFib ECG Explorer

Updated 2026-12-20. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** A 1D ResNet that scores how much a 10-second, 12-lead ECG looks like atrial fibrillation (AFib), tested against simple beat-timing rules, at two outside hospitals, on deliberately damaged ECGs, and with saliency maps plus a P-wave erasure test. Two side questions: can the 30 minutes before an episode give it away, and does a normal-rhythm ECG carry hints of AFib seen on another day? A research demo on public PhysioNet data, not a medical device.
- **Status.** Built and tested end to end on public data, with a walkthrough video; a hosted demo is next. The 12-lead model is trained, evaluated on PTB-XL's test fold, compared with the baselines, tested at Georgia (USA) and Chapman-Shaoxing (China), explained, and stress-tested: its ranking survives moderate damage, but a threshold set on clean ECGs does not. The minutes-ahead experiment is done (not significant). The hidden-risk experiment is done: a weak signal (AUROC 0.609 for the detector's score alone in the age- and sex-matched pre-AF comparison, close to chance per patient). The demo app is ready to deploy.
- **Also done.** The lead-I ("smartwatch-style") model (AFib AUROC 0.989 on the test fold, against 0.990 with 12 leads; 0.927 in Georgia and 0.981 in Chapman-Shaoxing) and the five-group diagnostic model (macro AUROC 0.930, PTB-XL test fold only).
- **Video.** [The walkthrough](https://www.youtube.com/watch?v=BconWtgTQOY) is on YouTube.
- **Two repositories.**
  - Private `nicorudu/afib`: the code, trained models, every results folder with its report, the data download scripts, the app and its tests, and the study guide.
  - Public `nicorudu/projects`, folder `afib-ecg-explorer/`: this write-up and pictures of real output. No code, no data, no model weights.

## 2. Next

- **Put the lead-I model through the rest:** stage 07's paired comparison, calibration and saliency (`scripts/evaluate_and_explain.py` covers the 12-lead model only so far) and the stress test.
- **Train on damaged copies** of the ECGs (noise, wander, missing leads) and choose thresholds on noisy validation ECGs, as the stress test suggests.
- **Deploy the demo** to a free Hugging Face Space (`scripts/build_space.sh`, steps in the private repo's `app/README.md`) and put its link in the README's "Try it" line.
- **Independent number check.** Every number in the write-up against `results/` (the private repo's `docs/NUMBERS_LEDGER.md` lists each one with its source).
- **Decide:** the code licence (MIT proposed).
- **Later.** Train on several hospitals at once, add atrial flutter and other fast atrial rhythms, recalibrate per site.

## 3. Rules

1. **Research demo, never a medical device.** No diagnostic claims anywhere; the limits stay next to the results.
2. **Every number comes from a results file.** No number is typed from memory or rounded into a better story.
3. **No data or weights here.** PhysioNet asks users to download the datasets themselves; this folder holds write-ups and images only.
4. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
5. **Private first, then this folder.** Keep the status line in `showcase.json`, this page and the top-level README the same.

## 4. Refreshing the pictures

The images in `media/web/` are WebP copies, resized for the web, of figures from the private repo's `results/` folders and of the top of the app screenshot `app/screenshots/desktop.png`, made with a short Pillow script. Re-export them after any re-run that changes a figure.
