# NeuralBand

A camera-free wrist controller for the Mac. The first build steers the Mac pointer as you turn your wrist. The second adds joystick-style steering so the pointer keeps moving while you hold a tilt.

![NeuralBand cursor test after a successful simulated drag](media/web/cursor-test.webp)

## Status

**Building. Gyro rate and joystick modes available. First live joystick trial next.** The first wrist session completed three puck drops and moved the system pointer. The joystick mode has passed simulated sensor tests and is ready for its first physical trial. [Build log](BUILDLOG.md)

## Try the bench build

The [v0.2.0 joystick prerelease](https://github.com/nicorudu/projects/releases/tag/neuralband-v0.2.0) includes both steering modes. The [Episode 1 desktop source snapshot](https://github.com/nicorudu/projects/tree/neuralband-episode-1/neuralband) and [v0.1.0 bench prerelease](https://github.com/nicorudu/projects/releases/tag/neuralband-v0.1.0) preserve the earlier builds.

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
