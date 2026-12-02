# NeuralBand Mac test app

Download [NeuralBand v0.2.0 for Apple silicon](https://github.com/nicorudu/projects/releases/tag/neuralband-v0.2.0), unzip it, and open `NeuralBand.app` on macOS 13 or later. The prerelease includes both steering modes and uses an ad hoc signature. The [v0.1.0 bench prerelease](https://github.com/nicorudu/projects/releases/tag/neuralband-v0.1.0) remains available. If macOS blocks the downloaded build, you can build from source locally. [Apple’s guide to opening downloaded apps](https://support.apple.com/en-us/102445)

Choose **Simulation** and click **Start simulation**. After calibration, use the arrow keys to steer. Move the pointer onto the puck, hold **Space** to grab it, steer into the ring, and release **Space**. Use **Esc** to pause or resume and **Reset task** for another run. Input is handled inside the test window.

## First live cursor test

1. Flash the board using the [firmware guide](../../firmware/README.md). In the app, choose **USB board**, refresh the port list, select the board, and click **Connect**.
2. Leave the board still until calibration completes. Look for a stream near 100 Hz and watch for visible cursor drift over 10 seconds at rest.
3. Support your forearm and make small horizontal and vertical turns. Adjust the axes, inversion, sensitivity, and dead zone. Record the board orientation and settings so you can repeat the setup.
4. Hold **Space** to grab the puck and complete three drag-and-drops by steering with the board. Unplug during another grab to confirm the puck releases.

## Test the real Mac pointer

1. In v0.2.0, choose **USB board**, connect, and hold the board still until calibration finishes.
2. Choose **Test Mac cursor**. If macOS asks, enable **NeuralBand** in **System Settings → Privacy & Security → Accessibility**, then return and choose **Test Mac cursor** again.
3. Move your wrist to steer the system pointer. The trial ends after 20 seconds, when you press **Esc**, when the app loses focus, or when the stream disconnects. The first trial tests pointer movement. Use the mouse or trackpad for clicks.

The app saves the last input mode and motion settings on this Mac. The first live profile used horizontal X and vertical Y, both inverted, with a 1.5°/s dead zone, 11 displayed sensitivity, 21% displayed upward boost, and 35% displayed downward boost. Reconnect and calibrate after opening the app.

## Try joystick steering

1. Flash the [NB2 firmware](../../firmware/README.md#flash-the-board) for accelerometer data. Connect in **USB board** mode and select **Joystick** under **Motion**.
2. Support your forearm with the board roughly flat in a comfortable resting pose. Click **Calibrate neutral** and keep still for about a second. A small tilt moves slowly, a larger tilt goes faster, and a held tilt keeps moving. Returning inside **Neutral dead zone** stops the pointer.
3. Use the puck test first, then choose **Test Mac cursor**. Adjust **Top speed** for screen reach and **Neutral dead zone** for stopping at rest. Calibration may need repeating after changing the fit or resting pose.
4. Select **Gyro rate** to compare with the Episode 1 behavior and saved profile. The two modes save their settings separately. Joystick steering only responds to tilt relative to gravity. Rotating around gravity, such as turning a flat board like a compass, does not produce sustained motion.

## Build and test from source

Run these commands from this folder on macOS 13 or later with Xcode or the Command Line Tools installed.

```sh
swift test
./build-app.sh
open .build/NeuralBand.app
```
