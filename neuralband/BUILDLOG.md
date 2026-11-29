# Build log — NeuralBand

Newest first.

## 2026-11-29 — Project packaged for the first bench session

- Packaged the project with a parts list and build instructions. Rebuilt the Stage 1 firmware for the XIAO nRF52840 Sense with Seeed's mbed core 2.9.3 and LSM6DS3 library 2.0.7. [Parts list](hardware/bom/) · [Firmware sketch](firmware/bench/NeuralBandIMU/NeuralBandIMU.ino)
- The board is on order. Flashing, reading live gyro data, and testing wrist steering are pending.

## 2026-11-27 — First macOS cursor test and firmware

- Built the macOS window for a relative 2D pointer and drag task. The keyboard simulator exercises calibration and drag behavior using the same pointer logic as USB input.
- Implemented USB CDC streaming of three gyroscope axes with sequence numbers and device timestamps. The firmware compiled. A simulated bench test exercised frame formatting, timer and sequence rollover, and reconnect behavior.
- Tested packet parsing, pointer motion, and drag state in Swift. The live test will check resting drift, wrist-axis mapping, three successful drags, and release on disconnect.
