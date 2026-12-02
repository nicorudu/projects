# Build log — NeuralBand

Newest first.

## 2026-12-02 — Joystick mode and Episode 1 comparison

- Added a separate joystick mode. It uses gyro and accelerometer readings to estimate tilt from a calibrated neutral pose. Hold a tilt for continuous movement, tilt farther for speed, and return inside the neutral dead zone to stop.
- Preserved the original Gyro rate behavior and profile. The app saves joystick speed, dead zone, axes, and inversions separately. The Episode 1 source snapshot remains available, and the new app supports its older NB1 stream in Gyro rate mode.
- Built the NB2 firmware for the XIAO Sense and the v0.2.0 Mac app. Ten Swift tests passed, including held tilt, return to neutral, axis direction, and recalibration after a stream gap. First live NB2 and desktop joystick checks are pending. [Episode 2 test checklist](HANDOFF.md#next-session)

## 2026-11-29 — Live wrist steering and first desktop pointer test

- Flashed the XIAO Sense and tested it over USB at about 100 Hz. It was fitted into the printed v0.3 cradle with double-sided tape. Tightening the mount and adjusting axes and inversion made the four directions usable.
- Completed three consecutive wrist-steered puck drops with Space for grab and release. The app verified and reset after each drop. The reference profile is X horizontal, Y vertical, both inverted, 1.5°/s dead zone, and displayed sensitivity/boosts of 11, 21% up, and 35% down. Verified that these settings reload after reopening.
- Used the saved profile to move the system pointer in the first 20-second macOS test. Nico could steer it, but the wide display exposed a reach limit with the current gyro-rate mapping. The next prototype will keep moving while a tilt is held and stop at neutral. The current test emits pointer movement only. [Mac app guide](software/companion-app/README.md)
- Five Swift tests passed. A physical disconnect during a puck grab and a measured resting-drift check remain open.

## 2026-11-29 — Sculpted cradle and wrist-fit revision

- v0.2 turned the orange concept into a printable cradle with swept grip wings. CAD clearance checks passed, and the model sliced with supports off.
- v0.3 kept the sculpted top and added a shallow 2 mm underside curve. PrusaSlicer generated support beneath the curve with build-plate-only supports. The printed v0.3 was later used for the first wrist and desktop tests. [All cradle revisions and print settings](hardware/print/README.md)

## 2026-11-29 — Bench cradle and prototype gallery

- Designed the cradle for the bare XIAO Sense and checked clearance against Seeed’s CAD. PrusaSlicer completed a support-free slice. The first printed fit and USB-C cable check are pending. [CAD and print guide](hardware/print/README.md)
- Archived six concept renders and a preview of the actual 3MF. [Render gallery](hardware/renders/2026-11-29-concepts/)

## 2026-11-29 — Project packaged for the first bench session

- Packaged the project with a parts list and build instructions. Rebuilt the Stage 1 firmware for the XIAO nRF52840 Sense with Seeed's mbed core 2.9.3 and LSM6DS3 library 2.0.7. [Parts list](hardware/bom/) · [Firmware sketch](firmware/bench/NeuralBandIMU/NeuralBandIMU.ino)
- The board is on order. Flashing, reading live gyro data, and testing wrist steering are pending.

## 2026-11-27 — First macOS cursor test and firmware

- Built the macOS window for a relative 2D pointer and drag task. The keyboard simulator exercises calibration and drag behavior using the same pointer logic as USB input.
- Implemented USB CDC streaming of three gyroscope axes with sequence numbers and device timestamps. The firmware compiled. A simulated bench test exercised frame formatting, timer and sequence rollover, and reconnect behavior.
- Tested packet parsing, pointer motion, and drag state in Swift. The live test will check resting drift, wrist-axis mapping, three successful drags, and release on disconnect.
