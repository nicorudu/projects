# XIAO motion bench firmware

Use a **Seeed XIAO nRF52840 Sense** and a data-capable USB-C cable. The current sketch emits newline-delimited `NB2,sequence,micros,gx,gy,gz,ax,ay,az` packets over USB CDC at 115200 baud and about 100 Hz. Counters are unsigned 32-bit values. Gyro rates are in degrees per second. Accelerometer fields are signed 16-bit counts at ±2 g, scaled by 0.000061 g per count by the Mac app. The new app also accepts the [Episode 1 NB1 stream](https://github.com/nicorudu/projects/tree/neuralband-episode-1/neuralband/firmware) in Gyro rate mode. [IMU register reference](https://www.st.com/resource/en/datasheet/lsm6ds3tr-c.pdf)

## Toolchain

Install [Arduino CLI](https://docs.arduino.cc/arduino-cli/installation/). Run the commands below from the `neuralband/` project folder. The Seeed board package includes the USB uploader.

```sh
seeed_index=https://files.seeedstudio.com/arduino/package_seeeduino_boards_index.json
arduino-cli core update-index --additional-urls "$seeed_index"
arduino-cli core install Seeeduino:mbed@2.9.3 --additional-urls "$seeed_index"
```

## Build from source

```sh
arduino-cli lib install 'Seeed Arduino LSM6DS3@2.0.7'
arduino-cli compile --fqbn Seeeduino:mbed:xiaonRF52840Sense \
  --build-path firmware/.build/NeuralBandIMU-NB2 firmware/bench/NeuralBandIMU
```

## Flash the board

Keep the generated `NeuralBandIMU.ino.zip` in `firmware/.build/NeuralBandIMU-NB2/`. You can reuse it on later uploads while the sketch and board configuration are unchanged. Close any serial monitor and stop the Mac app’s USB session before uploading.

Connect the board and run `arduino-cli board list`. Replace the example port below with the board’s `/dev/cu.usbmodem…` address.

```sh
arduino-cli upload --fqbn Seeeduino:mbed:xiaonRF52840Sense \
  --port /dev/cu.usbmodem1234 --input-dir firmware/.build/NeuralBandIMU-NB2 \
  firmware/bench/NeuralBandIMU
```

The port can change after upload. Refresh the USB board list in the Mac app. If the upload fails to find the board, check the cable and double-press Reset to enter the bootloader. Use the port that then appears in the list. [Seeed upload troubleshooting](https://wiki.seeedstudio.com/noport_upload_fails/#for-xiao-nrf52840-sense)

Continue with the [first live cursor test](../software/companion-app/README.md#first-live-cursor-test).

The [firmware dependency notes](THIRD_PARTY.md) identify the pinned upstream packages and source materials.
