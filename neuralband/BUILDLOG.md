# Build log — NeuralBand

Newest first.

## 2026-12-03 — Mac pinch-to-click preview

The Mac app now has a calibrator for a forearm muscle signal. Pinch to press, keep pinching while steering to drag, and relax to release. The detector passed synthetic signal tests, and the keyboard shortcuts still work with the current bracelet. The next step is adding one MyoWare channel over a battery-powered wireless connection.

## 2026-12-03 — Filmed FPV practice

I calibrated the bracelet and recorded a full Guided run, from the simulator start screen to the finish. The scoreboard showed **10.5 seconds, all five gates, and zero misses**. The recording is saved for a future episode.

## 2026-12-02 — Workspace control preview

I flew several rounds with both bracelet profiles and found them equally easy on the first course. The latest runs on Original and Guided both showed 10.9 seconds with zero misses. The best Guided run stayed at 10.3 seconds. The course left little room for error, and the result is specific to these five gates.

I’m putting everyday Mac control first while keeping the simulator for practice. The new Workspace tab lets tilt steering stay active across apps. Keyboard shortcuts handle clicking, dragging, right-clicking, and scrolling. I verified clicks in a separate Mac window and that stopping releases a held button. The next trial is using the bracelet to open a file, drag a window, and scroll through an everyday app.

## 2026-12-02 — First FPV gate course

The Mac app now has a first-person simulator with five gates. The bracelet handles pitch and roll, and the keyboard handles altitude and yaw. I can fly the same course with my original joystick settings or the guided correction and compare time and misses. The first version uses assisted flight and the Mac display.

The keyboard cleared the first gate in the live app, and Escape paused the run. The bracelet connected and calibrated at about 100 Hz, and both steering profiles were available. All 20 automated tests passed. With the Guided bracelet profile, I then cleared all five gates with zero misses in 15.1, 13.8, and 10.3 seconds. The subsequent Original/Guided comparison is recorded above. [Handoff](HANDOFF.md#2-next-milestones)

## 2026-12-02 — Guided joystick calibration

The live joystick test showed that held tilt could move the Mac pointer across a wide display. I tuned the four directions separately, added mirrored corrections for the wrist's natural outward dip and inward rise, and lowered the overall speed from 1,735 to 1,382 pt/s. **⌘R** now restarts the 20-second desktop test.

The guided calibration prompts for three comfortable holds in each of four directions, with a neutral pause between holds. The app splits each hold into tilt along the requested axis and tilt across it. Medians estimate the usual amount of drift and how much the examples vary. During use, the model trims a small secondary component when a sweep resembles a straight movement. It keeps the primary speed and fades near deliberate diagonals. A toggle lets me return to the original correction with the same settings.

I completed all 12 holds and compared both profiles on the real Mac pointer. One guided leftward pass moved roughly 1,317 screen points with 26 points of net upward drift. Other passes were mixed, and some original-profile passes were already nearly flat. Guided felt better to me, so I kept it enabled. That is a first-session preference from a freehand test. The next comparison will use repeated short sweeps and small targets before taking the bracelet into an FPV gate course.

All 17 Swift tests passed. [What's next](HANDOFF.md#2-next-milestones)

## 2026-12-02 — Joystick mode and Episode 1 comparison

- Added a separate joystick mode. It uses gyro and accelerometer readings to estimate tilt from a calibrated neutral pose. Hold a tilt for continuous movement, tilt farther for speed, and return inside the neutral dead zone to stop.
- Preserved the original Gyro rate behavior and profile. The app saves joystick speed, dead zone, axes, and inversions separately. The Episode 1 source snapshot remains available, and the new app supports its older NB1 stream in Gyro rate mode.
- Built the NB2 firmware for the XIAO Sense and the v0.2.0 Mac app. Ten Swift tests passed, including held tilt, return to neutral, axis direction, and recalibration after a stream gap. The live NB2 and desktop joystick checks are recorded above. [Episode 2 test checklist](HANDOFF.md#2-next-milestones)

## 2026-11-29 — Live wrist steering and first desktop pointer test

- Flashed the XIAO Sense and tested it over USB at about 100 Hz. It was fitted into the printed v0.3 cradle with double-sided tape. Tightening the mount and adjusting axes and inversion made the four directions usable.
- Completed three consecutive wrist-steered puck drops with Space for grab and release. The app verified and reset after each drop. The reference profile is X horizontal, Y vertical, both inverted, 1.5°/s dead zone, and displayed sensitivity/boosts of 11, 21% up, and 35% down. Verified that these settings reload after reopening.
- Used the saved profile to move the system pointer in the first 20-second macOS test. Nico could steer it, but the wide display exposed a reach limit with the current gyro-rate mapping. The next prototype will keep moving while a tilt is held and stop at neutral. The current test emits pointer movement only.
- Five Swift tests passed. A physical disconnect during a puck grab and a measured resting-drift check remain open.

## 2026-11-29 — Sculpted cradle and wrist-fit revision

- v0.2 turned the orange concept into a printable cradle with swept grip wings. CAD clearance checks passed, and the model sliced with supports off.
- v0.3 kept the sculpted top and added a shallow 2 mm underside curve. PrusaSlicer generated support beneath the curve with build-plate-only supports. The printed v0.3 was later used for the first wrist and desktop tests.

## 2026-11-29 — Bench cradle and prototype gallery

- Designed the cradle for the bare XIAO Sense and checked clearance against Seeed’s CAD. PrusaSlicer completed a support-free slice. The first printed fit and USB-C cable check are pending.
- Archived six concept renders and a preview of the actual 3MF.

## 2026-11-29 — Project packaged for the first bench session

- Packaged the project with a parts list and build instructions. Rebuilt the Stage 1 firmware for the XIAO nRF52840 Sense with Seeed's mbed core 2.9.3 and LSM6DS3 library 2.0.7.
- The board is on order. Flashing, reading live gyro data, and testing wrist steering are pending.

## 2026-11-27 — First macOS cursor test and firmware

- Built the macOS window for a relative 2D pointer and drag task. The keyboard simulator exercises calibration and drag behavior using the same pointer logic as USB input.
- Implemented USB CDC streaming of three gyroscope axes with sequence numbers and device timestamps. The firmware compiled. A simulated bench test exercised frame formatting, timer and sequence rollover, and reconnect behavior.
- Tested packet parsing, pointer motion, and drag state in Swift. The live test will check resting drift, wrist-axis mapping, three successful drags, and release on disconnect.
