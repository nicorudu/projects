# NeuralBand Mac test app

Download [NeuralBand for Apple silicon](https://github.com/nicorudu/projects/releases/download/neuralband-v0.1.0/NeuralBand-macOS-arm64.zip), unzip it, and open `NeuralBand.app` on macOS 13 or later. This prerelease contains the original puck test and uses an ad hoc signature. Build from source below for the current desktop cursor test and saved settings. If macOS blocks the downloaded build, you can build from source locally. [Apple’s guide to opening downloaded apps](https://support.apple.com/en-us/102445)

Choose **Simulation** and click **Start simulation**. After calibration, use the arrow keys to steer. Move the pointer onto the puck, hold **Space** to grab it, steer into the ring, and release **Space**. Use **Esc** to pause or resume and **Reset task** for another run. Input is handled inside the test window.

## First live cursor test

1. Flash the board using the [firmware guide](../../firmware/README.md). In the app, choose **USB board**, refresh the port list, select the board, and click **Connect**.
2. Leave the board still until calibration completes. Look for a stream near 100 Hz and watch for visible cursor drift over 10 seconds at rest.
3. Support your forearm and make small horizontal and vertical turns. Adjust the axes, inversion, sensitivity, and dead zone. Record the board orientation and settings so you can repeat the setup.
4. Hold **Space** to grab the puck and complete three drag-and-drops by steering with the board. Unplug during another grab to confirm the puck releases.

## Test the real Mac pointer

1. In the current source build, choose **USB board**, connect, and hold the board still until calibration finishes.
2. Choose **Test Mac cursor**. If macOS asks, enable **NeuralBand** in **System Settings → Privacy & Security → Accessibility**, then return and choose **Test Mac cursor** again.
3. Move your wrist to steer the system pointer. The trial ends after 20 seconds, when you press **Esc**, when the app loses focus, or when the stream disconnects. The first trial tests pointer movement. Use the mouse or trackpad for clicks.

The app saves the last input mode and motion settings on this Mac. The first live profile used horizontal X and vertical Y, both inverted, with a 1.5°/s dead zone, 11 displayed sensitivity, 21% displayed upward boost, and 35% displayed downward boost. Reconnect and calibrate after opening the app.

## Build and test from source

Run these commands from this folder on macOS 13 or later with Xcode or the Command Line Tools installed.

```sh
swift test
./build-app.sh
open .build/NeuralBand.app
```
