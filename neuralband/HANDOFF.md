# Handoff — NeuralBand

Updated 2026-12-02. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** A camera-free wrist controller for the Mac: a XIAO nRF52840 Sense in a printed cradle and a native Swift app that turns wrist motion into pointer movement.
- **Status.** Building. Gyro rate and joystick modes available. First live joystick trial next.
- **What works.** In gyro rate mode the band completed three puck drops and moved the real Mac pointer. Joystick mode passed simulated sensor tests. All ten Swift tests pass.
- **Two repositories.**
  - Private `nicorudu/neuralband`: the working home, with the app, firmware, CAD, parts list and planning notes.
  - Public `nicorudu/projects`, folder `neuralband/`: this write-up and pictures of real output. No source.

## 2. Next milestones

1. Flash the joystick firmware and run the first live joystick trial on the widest screen, side by side with gyro rate.
2. Confirm that Escape, focus loss and unplugging end desktop control, and record a resting-drift check.
3. Test click and drag with a keyboard key, then add the first forearm muscle sensor.
4. Later: steer a simulated FPV drone through gates with the band.

## 3. Rules

1. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, the README and the top-level README the same.
2. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
3. **No source, firmware, CAD or muscle-signal recordings in this folder.** Pictures go in `media/web/` as small WebP files.
