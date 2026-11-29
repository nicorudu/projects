# Bill of materials

[BOM.csv](BOM.csv) tracks the physical parts by stage. `B` IDs are for the bench build and `M` IDs are for the muscle-input prototype. Prices are USD list prices. Blank amounts await a quote or confirmation.

## Stage 1 bench

- `B1` is the XIAO nRF52840 **Sense**, SKU `102010469`. Its onboard gyroscope supplies the motion data. The board was received, flashed, and tested in the v0.3 cradle. [Seeed Studio listing](https://www.seeedstudio.com/Seeed-XIAO-BLE-Sense-nRF52840-p-5253.html)
- `B2` is a known data-capable USB cable with a USB-C plug at the board. The cable powers the board and carries the serial stream during the bench test. [Seeed getting-started guide](https://wiki.seeedstudio.com/XIAO_BLE/)

## Stage 2 proposed parts

- `M1` and `M2` are a MyoWare 2 Muscle Sensor and one pack of snap-on gel electrodes. Start by measuring one forearm muscle. [Muscle sensor](https://www.sparkfun.com/myoware-2-muscle-sensor.html) · [Electrodes](https://www.sparkfun.com/disposable-surface-emg-ecg-ekg-electrode-24mm-10-pack.html)
- Select `M3`–`M5` once the power and mounting layout is set. Use battery power and wireless data while the electrodes touch skin. Take the assembly off before connecting USB, charging, programming, or using bench equipment. [MyoWare quick-start guide](https://myoware.com/wp-content/uploads/2022/03/MyoWare_v2_QuickStartGuide.pdf)
