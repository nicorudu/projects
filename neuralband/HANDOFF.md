# Handoff — NeuralBand

Updated 2026-12-03. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** A camera-free wrist controller for the Mac: a XIAO nRF52840 Sense in a printed cradle and a native Swift app that turns wrist motion into pointer movement.
- **Status.** Building. Mac pinch preview ready for MyoWare integration.
- **What works.** The wristband completed three gyro-rate puck drops and moved the real Mac pointer. Held-tilt joystick and guided correction were then tested live. Nico completed all 12 guided holds and preferred how the guided profile felt. Pointer traces were mixed across freehand passes. The five-gate FPV course now runs on the Mac with both bracelet profiles available. The keyboard cleared gate one in the live app, and the Dec 3 filmed run finished in 10.5 seconds with zero misses. The Mac-side pinch preview passed synthetic signal tests.
- **Two repositories.**
  - Private `nicorudu/neuralband`: the working home, with the app, firmware, CAD, parts list and planning notes.
  - Public `nicorudu/projects`, folder `neuralband/`: this write-up and pictures of real output. No source.

## 2. Next milestones

1. **Try everyday workspace tasks.** Open a file, drag a window, and scroll across apps with wrist steering and keyboard shortcuts. Confirm that disconnect ends control and releases a held button.
2. **Bring up MyoWare.** Compare comfortable pinches against wrist steering, typing, and reaching using a battery-powered wireless connection. Keep the keyboard available for click and drag.
3. **Keep both bracelet profiles in the FPV trainer.** Nico found them equally easy. Latest runs were 10.9 seconds with zero misses in each, and Guided had a 10.3-second best.
4. **Return to goggles after workspace practice.** Repeatable simulator runs and conventional takeover come before exploring a real-drone trial.

[Workspace build log](BUILDLOG.md#2026-12-02--workspace-control-preview) · [Guided calibration write-up](BUILDLOG.md#2026-12-02--guided-joystick-calibration)

## 3. Rules

1. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, the README and the top-level README the same.
2. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
3. **No source, firmware, CAD or muscle-signal recordings in this folder.** Pictures go in `media/web/` as small WebP files.
