# Handoff — NeuralBand

Updated 2026-12-02. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** A camera-free wrist controller for the Mac: a XIAO nRF52840 Sense in a printed cradle and a native Swift app that turns wrist motion into pointer movement.
- **Status.** Building. Guided joystick calibration tested on the Mac. FPV simulator is the next target.
- **What works.** The wristband completed three gyro-rate puck drops and moved the real Mac pointer. Held-tilt joystick and guided correction were then tested live. Nico completed all 12 guided holds and preferred how the guided profile felt. Pointer traces were mixed across freehand passes. All 17 Swift tests passed.
- **Two repositories.**
  - Private `nicorudu/neuralband`: the working home, with the app, firmware, CAD, parts list and planning notes.
  - Public `nicorudu/projects`, folder `neuralband/`: this write-up and pictures of real output. No source.

## 2. Next milestones

1. **Film the comparisons.** Show gyro rate versus held tilt, then manual versus guided joystick steering. Use short horizontal sweeps, a small target, and a deliberate diagonal. Repeat after refitting the band.
2. **Close out the desktop checks.** Record resting drift and verify focus loss and unplug behavior during desktop control. The Mac cursor remains the fast test bench.
3. **Try FPV gates in simulation.** Use the bracelet for steering and goggles for the first-person view. Compare against a conventional controller and verify that switching back to it works reliably before exploring a controlled real-drone trial.

[Read the calibration model and the first A/B results](BUILDLOG.md#2026-12-02--guided-joystick-calibration).

## 3. Rules

1. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, the README and the top-level README the same.
2. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
3. **No source, firmware, CAD or muscle-signal recordings in this folder.** Pictures go in `media/web/` as small WebP files.
