# NeuralBand

A camera-free wrist controller for the Mac. The first build steers the Mac pointer as you turn your wrist. The second adds joystick-style steering so the pointer keeps moving while you hold a tilt.

![NeuralBand cursor test after a successful simulated drag](media/web/cursor-test.webp)

## Why I'm building this

I want to point, grab and drag on a computer with my forearm resting, without a mouse pad or a camera watching my hands. A motion sensor on the wrist steers the pointer. Later, muscle sensors on the forearm will press and release the button, so a light pinch becomes a click and holding it while moving becomes a drag.

## Status

**Building. Gyro rate and joystick modes available. First live joystick trial next.**

| Area | State |
|---|---|
| Hardware | A Seeed XIAO nRF52840 Sense in a printed curved cradle (v0.3), streaming gyroscope data over USB at about 100 Hz |
| Gyro rate mode | Tested live: three wrist-steered puck drops, and the band moved the real Mac pointer. Crossing a wide display took more wrist rotation than was comfortable. |
| Joystick mode | Holding a tilt keeps the pointer moving; returning to neutral stops it. Passed simulated sensor tests; first physical trial next. |
| Mac app | Native Swift app with both modes, per-mode settings and a cursor test. All ten Swift tests pass. |
| Muscle input | Planned: one forearm sEMG channel to press and release, then more channels if one is not enough |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The code, firmware, CAD and planning notes are in a private repository for now. This folder holds the write-up and pictures of real output.

## How it works

```
wrist turn or tilt ─► XIAO Sense (gyro + accelerometer) ─► USB, about 100 Hz ─► Mac app ─► system pointer
                                                                                 (later: forearm sEMG ─► click and drag)
```

- **Gyro rate.** The pointer moves while the wrist turns. Small, slow turns give fine control.
- **Joystick.** The app estimates tilt relative to a calibrated neutral. Hold a tilt to keep moving at a steady speed; return to neutral to stop.
- **Safety first.** Escape, losing window focus or unplugging the band ends desktop control.

## Where it's going

These are AI-generated design studies of where the band could go, from the USB bench cradle to finished wearables. They are concepts to aim the build, not photos of hardware.

| USB bench cradle | Muscle-sensing prototype |
|---|---|
| ![Concept render of the XIAO Sense in a bench cradle on a USB cable](media/web/concept-01-usb-bench-concept.webp) | ![Concept render of a teal prototype band with muscle sensors](media/web/concept-02-teal-emg-prototype.webp) |

| Woven band | Titanium concept |
|---|---|
| ![Concept render of a finished woven nylon band](media/web/concept-03-woven-nylon-band.webp) | ![Concept render of a titanium band on a desk](media/web/concept-04-titanium-desk-concept.webp) |

![CAD preview of the printable bench cradle](media/web/concept-07-bench-cradle-cad.webp)

## Next experiment: FPV drone steering

After the Mac joystick tests, I want to fly a simulated drone through gates with the band and first-person goggles: tilt and hold to steer, return to neutral to center. A real-drone trial can follow once simulator steering is repeatable and switching back to a standard controller is immediate.
