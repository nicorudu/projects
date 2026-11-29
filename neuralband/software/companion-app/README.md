# NeuralBand Mac test app

Download [NeuralBand for Apple silicon](https://github.com/nicorudu/projects/releases/download/neuralband-v0.1.0/NeuralBand-macOS-arm64.zip), unzip it, and open `NeuralBand.app` on macOS 13 or later. The prerelease uses an ad hoc signature. If macOS blocks the downloaded build, you can build from source locally. [Apple’s guide to opening downloaded apps](https://support.apple.com/en-us/102445)

Choose **Simulation** and click **Start simulation**. After calibration, use the arrow keys to steer. Move the pointer onto the puck, hold **Space** to grab it, steer into the ring, and release **Space**. Use **Esc** to pause or resume and **Reset task** for another run. Input is handled inside the test window.

## First live cursor test

1. Flash the board using the [firmware guide](../../firmware/README.md). In the app, choose **USB board**, refresh the port list, select the board, and click **Connect**.
2. Leave the board still until calibration completes. Look for a stream near 100 Hz and watch for visible cursor drift over 10 seconds at rest.
3. Support your forearm and make small horizontal and vertical turns. Adjust the axes, inversion, sensitivity, and dead zone. Record the board orientation and settings so you can repeat the setup.
4. Hold **Space** to grab the puck and complete three drag-and-drops by steering with the board. Unplug during another grab to confirm the puck releases.

## Build and test from source

Run these commands from this folder on macOS 13 or later with Xcode or the Command Line Tools installed.

```sh
swift test
./build-app.sh
open .build/NeuralBand.app
```
