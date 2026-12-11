# Handoff — NeuralBand

Updated 2026-12-11. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** A camera-free wrist controller for the Mac: a XIAO nRF52840 Sense in a printed cradle and a native Swift app that turns wrist motion into pointer movement, with a puck trainer, a five-gate FPV simulator and Workspace control across Mac apps.
- **Status.** Building. Mac pinch preview ready for MyoWare integration.
- **What works.** The wristband completed three gyro-rate puck drops and moved the real Mac pointer. Held-tilt joystick and guided correction were then tested live. I completed all 12 guided holds and preferred how the guided profile felt. Pointer traces were mixed across freehand passes. The five-gate FPV course now runs on the Mac with both bracelet profiles available. The keyboard cleared gate one in the live app, and the Dec 3 filmed run finished in 10.5 seconds with zero misses. Workspace control steers across apps, with keyboard shortcuts for click, drag and scroll. The Mac-side pinch preview passed synthetic signal tests. 24 Swift tests pass.
- **Two repositories.**
  - Private `nicorudu/neuralband`: the working home, with the app, firmware, CAD, parts list and planning notes.
  - Public `nicorudu/projects`, folder `neuralband/`: this write-up and pictures of real output. No source.

## 2. Next

1. **Try everyday workspace tasks.** Open a file, drag a window, and scroll across apps with wrist steering and keyboard shortcuts. Confirm that disconnect ends control and releases a held button.
2. **Bring up MyoWare.** Compare comfortable pinches against wrist steering, typing, and reaching using a battery-powered wireless connection. Keep the keyboard available for click and drag. The first integrated targets are 27 of 30 intentional clicks, 9 of 10 clean click-and-drags, and zero accidental clicks in ten minutes of ordinary hand movement, repeated after refitting. These are targets, not results.
3. **Keep both bracelet profiles in the FPV trainer.** I found them equally easy. Latest runs were 10.9 seconds with zero misses in each, and Guided had a 10.3-second best.
4. **Return to goggles after workspace practice.** After the Mac joystick tests, I want to fly a simulated drone through gates with the band and first-person goggles: tilt and hold to steer, return to neutral to center. A real-drone trial can follow once simulator steering is repeatable and switching back to a standard controller is immediate.
5. **Publish the filmed FPV run.** The Dec 3 recording is saved privately. When it's public, add a "Watch the walkthrough" section to the README and link it in `showcase.json`.
6. **Where the band could go.** These are AI-generated design studies of where the band could go, from the USB bench cradle to finished wearables. They are concepts to aim the build, not photos of hardware.

| USB bench cradle | Muscle-sensing prototype |
|---|---|
| ![AI-generated concept: an orange cradle holds the XIAO, tethered to the Mac cursor test](media/web/concept-01-usb-bench-concept.webp) | ![AI-generated concept: a translucent teal pod and strap with three gel electrode leads on the forearm](media/web/concept-02-teal-emg-prototype.webp) |

| Woven band | Titanium concept |
|---|---|
| ![AI-generated concept: a graphite band on a woven strap, with dry contacts facing the wrist](media/web/concept-03-woven-nylon-band.webp) | ![AI-generated concept: a titanium band in a pinch-to-drag gesture at a desk](media/web/concept-04-titanium-desk-concept.webp) |

[Workspace build step](BUILDLOG.md#step-7--workspace-control) · [Guided calibration write-up](BUILDLOG.md#step-5--guided-calibration)

## 3. Rules

1. **Private first, then this folder.** Update the write-up here after the work lands in the private repository. Keep the status line in `showcase.json`, this page, the README and the top-level README the same.
2. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
3. **No secrets or raw data here.** No source, firmware, CAD or muscle-signal recordings in this folder. Personal calibration coefficients and pointer traces stay local too. Pictures go in `media/web/` as small WebP files.
4. **Renders are labeled as renders.** The concept images are AI-generated and must never be captioned as hardware photos.
5. **Electrodes on skin means battery and wireless only.** Remove them before connecting USB, charging, flashing or attaching bench equipment.
6. **Stopping always lets go.** Any new input must release a held button on stop or disconnect before it can press anything.

## 4. Refreshing the pictures

- `cursor-test.webp` is a screenshot of the Mac app's cursor test after a completed simulated drag (Nov 27 build).
- `cradle-evolution.webp` is the private repo's cradle revision sheet, rendered from the three released 3MF meshes, resized to 1600 px wide.
- `concept-07-bench-cradle-cad.webp` is a preview generated from the actual v0.1 3MF mesh.
- `concept-01` to `concept-06` are AI-generated concept renders from the private repo's render gallery (Nov 29), not hardware.
- Still missing: photos of the band on a wrist, and screenshots of the FPV simulator, guided calibration and Workspace tabs. Add them here when taken, and use them in the README's "What it looks like".
