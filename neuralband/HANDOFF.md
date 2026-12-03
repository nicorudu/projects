# Handoff — NeuralBand

Updated 2026-12-02. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** A camera-free wrist controller for the Mac: a XIAO nRF52840 Sense in a printed cradle and a native Swift app that turns wrist motion into pointer movement.
- **Status.** Building. Five-gate FPV simulator running on the Mac. Bracelet comparison next.
- **What works.** The wristband completed three gyro-rate puck drops and moved the real Mac pointer. Held-tilt joystick and guided correction were then tested live. Nico completed all 12 guided holds and preferred how the guided profile felt. Pointer traces were mixed across freehand passes. The five-gate FPV course now runs on the Mac with both bracelet profiles available. The keyboard cleared gate one in the live app, and all 20 Swift tests passed.
- **Two repositories.**
  - Private `nicorudu/neuralband`: the working home, with the app, firmware, CAD, parts list and planning notes.
  - Public `nicorudu/projects`, folder `neuralband/`: this write-up and pictures of real output. No source.

## 2. Next milestones

1. **Try the Original profile on the same course.** Guided cleared all five gates twice with zero misses, at 15.1 and 13.8 seconds. Compare time, misses, and ease of lining up.
2. **Film the comparison.** Record the first-person view, then show how the existing Mac pointer test helped tune the wrist controls.
3. **Work toward goggles.** Try an FPV headset and conventional controller takeover after the simulator runs are repeatable. A controlled real-drone trial comes later.

[FPV build log](BUILDLOG.md#2026-12-02--first-fpv-gate-course) · [Guided calibration write-up](BUILDLOG.md#2026-12-02--guided-joystick-calibration)

## 3. Rules

1. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, the README and the top-level README the same.
2. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
3. **No source, firmware, CAD or muscle-signal recordings in this folder.** Pictures go in `media/web/` as small WebP files.
