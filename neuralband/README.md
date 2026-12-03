# NeuralBand

A camera-free wrist controller for the Mac. The first build steers the Mac pointer as you turn your wrist. The second adds joystick-style steering so the pointer keeps moving while you hold a tilt.

![NeuralBand cursor test after a successful simulated drag](media/web/cursor-test.webp)

## Why I'm building this

I started with a camera-free wrist controller for the Mac. Now I want to use the same band to fly a drone in first person. The desktop pointer gives me a way to tune steering and test how predictably it stops. The first five-gate simulator course now runs on the Mac. I’m putting everyday workspace control first and keeping the simulator for practice.

## Status

**Building. Mac pinch preview ready for MyoWare integration.**

| Area | State |
|---|---|
| Hardware | A Seeed XIAO nRF52840 Sense in a printed curved cradle (v0.3), streaming gyro and accelerometer data over USB at about 100 Hz |
| Gyro rate mode | Tested live: three wrist-steered puck drops, and the band moved the real Mac pointer. Crossing a wide display took more wrist rotation than was comfortable. |
| Joystick mode | Holding a tilt keeps the pointer moving. Returning to neutral stops it. Both the original and guided joystick profiles were tried live on the Mac. |
| Mac app | Native Swift app with saved speed tuning, a guided calibration toggle, and keyboard shortcuts for repeat tests. All 24 Swift tests passed. |
| FPV simulator | Five gates with assisted first-person flight. The latest Original and Guided runs each took 10.9 seconds with zero misses. |
| Workspace | Wrist steering stays active across Mac apps in the Workspace preview. Keyboard shortcuts handle click, drag, and scroll. |
| Muscle input | Mac pinch calibration and click/drag passed synthetic tests. Live testing needs the MyoWare sensor and battery-powered wireless link. |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The code, firmware, CAD and planning notes are in a private repository for now. This folder holds the write-up and pictures of real output.

## How it works

```
wrist turn or tilt ─► XIAO Sense (gyro + accelerometer) ─► USB, about 100 Hz ─► Mac app ─► system pointer
                                                                                 (later: forearm sEMG ─► click and drag)
```

- **Gyro rate.** The pointer moves while the wrist turns. Small, slow turns give fine control.
- **Joystick.** The app estimates tilt relative to a calibrated neutral. Hold a tilt to keep moving at a steady speed; return to neutral to stop.
- **Guided correction.** Twelve wrist holds teach the app how much a straight tilt tends to drift across the intended direction. The guided toggle lets me compare that correction with my original settings. [Calibration write-up](BUILDLOG.md#2026-12-02--guided-joystick-calibration)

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
