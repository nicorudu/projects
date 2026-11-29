# XIAO gyroscope bench firmware

Use a **Seeed XIAO nRF52840 Sense** and a data-capable USB-C cable. The sketch reads the onboard gyroscope and emits newline-delimited `NB1,sequence,micros,gx,gy,gz` packets over USB CDC at 115200 baud. It reports about 100 samples per second. The two counters are unsigned 32-bit values and gyroscope rates are in degrees per second.

## Toolchain

Install [Arduino CLI](https://docs.arduino.cc/arduino-cli/installation/). Run the commands below from the `neuralband/` project folder. The Seeed board package includes the uploader needed for the prebuilt firmware.

```sh
seeed_index=https://files.seeedstudio.com/arduino/package_seeeduino_boards_index.json
arduino-cli core update-index --additional-urls "$seeed_index"
arduino-cli core install Seeeduino:mbed@2.9.3 --additional-urls "$seeed_index"
```

## Flash the prebuilt firmware

Download [NeuralBandIMU.ino.zip](https://github.com/nicorudu/projects/releases/download/neuralband-v0.1.0/NeuralBandIMU.ino.zip) and place it in `firmware/.build/NeuralBandIMU/`. Leave it zipped with the original filename. Close any serial monitor and stop the Mac app’s USB session before uploading.

Connect the board and run `arduino-cli board list`. Replace the example port below with the board’s `/dev/cu.usbmodem…` address.

```sh
arduino-cli upload --fqbn Seeeduino:mbed:xiaonRF52840Sense \
  --port /dev/cu.usbmodem1234 --input-dir firmware/.build/NeuralBandIMU \
  firmware/bench/NeuralBandIMU
```

The port can change after upload. Refresh the USB board list in the Mac app. If the upload fails to find the board, check the cable and double-press Reset to enter the bootloader. Use the port that then appears in the list. [Seeed upload troubleshooting](https://wiki.seeedstudio.com/noport_upload_fails/#for-xiao-nrf52840-sense)

## Build from source

```sh
arduino-cli lib install 'Seeed Arduino LSM6DS3@2.0.7'
arduino-cli compile --fqbn Seeeduino:mbed:xiaonRF52840Sense \
  --build-path firmware/.build/NeuralBandIMU firmware/bench/NeuralBandIMU
```

Use the same upload command for the resulting package. Continue with the [first live cursor test](../software/companion-app/README.md#first-live-cursor-test).

The [firmware dependency notes](THIRD_PARTY.md) identify the pinned upstream packages and source materials.
