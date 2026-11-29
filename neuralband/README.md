# NeuralBand

A camera-free wrist controller for the Mac. The first build uses a gyroscope to steer the Mac pointer. The next iteration will try joystick-style wrist steering before adding muscle sensing for grab, hold, and release.

![NeuralBand cursor test after a successful simulated drag](media/web/cursor-test.webp)

## Status

**Building. First live wrist and Mac pointer tests complete. Joystick-style steering is next.** The taped XIAO Sense in the printed v0.3 cradle streamed at about 100 Hz. The live session completed three puck drops and moved the system pointer. [Build log](BUILDLOG.md)

## Try the bench build

The [v0.1.0 bench prerelease](https://github.com/nicorudu/projects/releases/tag/neuralband-v0.1.0) has the original puck test. Build the [current app from source](software/companion-app/README.md#build-and-test-from-source) for the desktop pointer trial and saved motion settings.

- The [Mac app guide](software/companion-app/README.md) covers keyboard simulation, building from source, and the first cursor test.
- The [firmware guide](firmware/README.md) covers the Sense board, building and flashing with the pinned Arduino toolchain, and reusing a local build.
- The [parts list](hardware/bom/BOM.csv) records the first-stage hardware and the parts we’re evaluating for muscle input.

## Hardware previews and print files

- [Prototype render gallery](hardware/renders/2026-11-29-concepts/) includes all six concept views and the printable cradle preview.
- [XIAO Sense bench cradle](hardware/print/README.md) includes the downloadable 3MF, slicer settings, and editable CAD source.

## Project files

| Path | What it contains |
| --- | --- |
| [HANDOFF.md](HANDOFF.md) | Current state and the next hardware session |
| [BUILDLOG.md](BUILDLOG.md) | Dated milestones and what each test proved |
| [docs/](docs/) | Project plan and design decisions |
| [hardware/bom/](hardware/bom/) | Parts and purchasing status |
| [firmware/bench/](firmware/bench/) | XIAO gyroscope test sketch |
| [software/companion-app/](software/companion-app/) | Native Swift app and tests |
| [showcase.json](showcase.json) | Project summary for the portfolio index |

Keep source, reproducible build instructions, and test results in the project. Use GitHub Releases for Mac app builds and printable hardware files and keep the current firmware build in the local build folder for repeat flashing. Keep any personal muscle-signal recordings local.
