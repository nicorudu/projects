# Build log — NeuralBand

Newest first, one entry per build step.

## Step 8 · Pinch to click, in preview

*December 3, 2026.* The Mac app now has a calibrator for a forearm muscle signal. Pinch to press, keep pinching while steering to drag, and relax to release. In Workspace I record my hand at rest, then a comfortable held pinch, and the app sets separate press and release thresholds from the two. Pinch is opt-in, and the keyboard shortcuts and both joystick profiles stay available.

The detector passed synthetic signal tests, including press and release, steady holds, noise and interrupted input. An interrupted or saturated signal disarms pinch and releases a pinch-owned hold. All 24 Swift tests passed. The keyboard shortcuts still work with the current bracelet, which still sends motion only. There are no skin-electrode results yet. The next step is adding one MyoWare channel over a battery-powered wireless connection.

## Step 7 · Workspace control

*December 2, 2026.* I'm putting everyday Mac control first while keeping the simulator for practice. The new Workspace tab lets tilt steering stay active across apps. Keyboard shortcuts handle clicking, double-clicking, dragging, right-clicking, and scrolling. I verified clicks and right-clicks in a separate Mac window, the scroll-mode shortcut, and that stopping releases a held button. All 20 Swift tests passed.

The next trial is using the bracelet to open a file, drag a window, and scroll through an everyday app.

The same day I moved the code, firmware, CAD and planning notes into their own private repository and archived every Mac build, so each earlier version can still be compared. This folder became the public write-up.

## Step 6 · The FPV gate course

*December 2–3, 2026.* The Mac app now has a first-person simulator with five gates. The bracelet handles pitch and roll, and the keyboard handles altitude and yaw. Gates count in order, and a missed gate can be retried from behind. I can fly the same course with my original joystick settings or the guided correction and compare time and misses. The first version uses assisted flight and the Mac display.

The keyboard cleared the first gate in the live app, and Escape paused the run. The bracelet connected and calibrated at about 100 Hz, and both steering profiles were available. All 20 automated tests passed. With the Guided bracelet profile, I then cleared all five gates with zero misses in 15.1, 13.8, and 10.3 seconds.

Then I flew several rounds with both bracelet profiles and found them equally easy on the first course. The latest runs on Original and Guided both showed 10.9 seconds with zero misses. The best Guided run stayed at 10.3 seconds. The course left little room for error, and the result is specific to these five gates.

On December 3 I calibrated the bracelet and recorded a full Guided run, from the simulator start screen to the finish. The scoreboard showed **10.5 seconds, all five gates, and zero misses**. The recording is saved for a future episode.

## Step 5 · Guided calibration

*December 2, 2026.* The live joystick test showed that held tilt could move the Mac pointer across a wide display. I tuned the four directions separately, added mirrored corrections for the wrist's natural outward dip and inward rise, and lowered the overall speed from 1,735 to 1,382 pt/s. **⌘R** now restarts the 20-second desktop test.

The guided calibration prompts for three comfortable holds in each of four directions, with a neutral pause between holds. The app splits each hold into tilt along the requested axis and tilt across it. Medians estimate the usual amount of drift and how much the examples vary. During use, the model trims a small secondary component when a sweep resembles a straight movement. It keeps the primary speed and fades near deliberate diagonals. A toggle lets me return to the original correction with the same settings.

I completed all 12 holds and compared both profiles on the real Mac pointer. One guided leftward pass moved roughly 1,317 screen points with 26 points of net upward drift. Other passes were mixed, and some original-profile passes were already nearly flat. Guided felt better to me, so I kept it enabled. That is a first-session preference from a freehand test. The next comparison will use repeated short sweeps and small targets before taking the bracelet into an FPV gate course.

All 17 Swift tests passed.

## Step 4 · Joystick mode

*December 2, 2026.* I added a separate joystick mode. It uses gyro and accelerometer readings to estimate tilt from a calibrated neutral pose. Hold a tilt for continuous movement, tilt farther for speed, and return inside the neutral dead zone to stop.

I kept the original Gyro rate behavior and profile. The app saves joystick speed, dead zone, axes, and inversions separately. The Episode 1 source snapshot remains available, and the new app supports its older NB1 stream in Gyro rate mode. I built the NB2 firmware for the XIAO Sense, which adds the accelerometer, and the v0.2.0 Mac app. Ten Swift tests passed, including held tilt, return to neutral, axis direction, and recalibration after a stream gap.

After flashing NB2 and seeing about 100 Hz with accelerometer data, I added a saved wearing-wrist setting from the first fit: the joystick boosts leftward speed for the right wrist and rightward speed for the left wrist.

## Step 3 · Live wrist steering and the first desktop pointer test

*November 29, 2026.* I flashed the XIAO Sense and tested it over USB at about 100 Hz. It was fitted into the printed v0.3 cradle with double-sided tape. Tightening the mount and adjusting axes and inversion made the four directions usable.

I completed three consecutive wrist-steered puck drops with Space for grab and release. The app verified and reset after each drop. The reference profile is X horizontal, Y vertical, both inverted, 1.5°/s dead zone, and displayed sensitivity/boosts of 11, 21% up, and 35% down. I verified that these settings reload after reopening.

Then I used the saved profile to move the system pointer in the first 20-second macOS test. I could steer it, but the wide display exposed a reach limit with the gyro-rate mapping: crossing it took more wrist rotation than was comfortable. The next prototype would keep moving while a tilt is held and stop at neutral. That test emitted pointer movement only.

Five Swift tests passed. A physical disconnect during a puck grab and a measured resting-drift check remain open.

## Step 2 · Bench build, cradle and concept renders

*November 29, 2026.* I packaged the project with a parts list and build instructions, and rebuilt the Stage 1 firmware for the XIAO nRF52840 Sense with Seeed's mbed core 2.9.3 and LSM6DS3 library 2.0.7. The Mac test app passed four automated tests. The board was on order at that point, so flashing, reading live gyro data and testing wrist steering were still pending.

I designed a bench cradle for the bare XIAO Sense and checked clearance against Seeed's CAD. It leaves room for the USB-C cable and an optional strap, and PrusaSlicer completed a support-free slice. The first printed fit and USB-C cable check were pending then.

v0.2 turned the orange concept into a printable cradle with swept grip wings. CAD clearance checks passed, and the model sliced with supports off. v0.3 kept the sculpted top and added a shallow 2 mm underside curve. PrusaSlicer generated support beneath the curve with build-plate-only supports. The printed v0.3 was later used for the first wrist and desktop tests.

![The three cradle revisions rendered from their 3MF meshes at the same scale, with the v0.3 underside and a section showing the 2 mm relief](media/web/cradle-evolution.webp)

![CAD preview of the v0.1 bench cradle generated from the actual 3MF mesh](media/web/concept-07-bench-cradle-cad.webp)

I also archived six concept renders and a preview of the actual 3MF. The six are AI-generated design studies of where the band is going: the USB bench cradle, the teal muscle-sensing prototype, and finished woven and titanium wearables, with exploded views of both. They are concepts to aim the build, not photos of hardware.

| AI-generated concept: exploded titanium band | AI-generated concept: exploded teal prototype |
|---|---|
| ![AI-generated concept: titanium band exploded, with board, battery, flex circuit and dry muscle-sensing contacts](media/web/concept-05-titanium-exploded.webp) | ![AI-generated concept: the teal prototype exploded, with the XIAO Sense, MyoWare 2 and Cable Shield](media/web/concept-06-teal-emg-exploded.webp) |

The other four are in the [handoff](HANDOFF.md#2-next).

## Step 1 · A Mac cursor trainer and the first firmware

*November 27, 2026.* I built the macOS window for a relative 2D pointer and drag task. The keyboard simulator exercises calibration and drag behavior using the same pointer logic as USB input. A simulated drag was completed in the packaged app.

I implemented USB CDC streaming of three gyroscope axes with sequence numbers and device timestamps. The firmware compiled. A simulated bench test exercised frame formatting, timer and sequence rollover, and reconnect behavior. Packet parsing, pointer motion, and drag state were tested in Swift. The live test would check resting drift, wrist-axis mapping, three successful drags, and release on disconnect.

![The cursor test window after a completed simulated drag](media/web/cursor-test.webp)
