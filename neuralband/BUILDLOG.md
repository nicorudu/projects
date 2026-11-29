# Build log — NeuralBand

Newest first.

## 2026-11-29 — Sculpted cradle and wrist-fit revision

- v0.2 turned the orange concept into a printable cradle with swept grip wings. CAD clearance checks passed, and the model sliced with supports off.
- v0.3 kept the sculpted top and added a shallow 2 mm underside curve. PrusaSlicer generated support beneath the curve with build-plate-only supports. Physical wrist fit is pending. [All cradle revisions and print settings](hardware/print/README.md)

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
