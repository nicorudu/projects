# XIAO Sense cradle revisions

These cradles hold a bare Seeed XIAO nRF52840 Sense with the headers unsoldered. Each leaves the USB-C port, LEDs, and reset button accessible.

## Design evolution

![Side-by-side renders of the bench, sculpted, and wrist-fit cradles, with a v0.3 underside view and a cross-section showing 2 mm of relief](../renders/2026-11-29-cradle-revisions/cradle-evolution.webp)

Rendered from the three released 3MF meshes. The top row uses the same scale and viewing angle.

## Downloads and print settings

| Revision | 3MF | Design | Supports |
| --- | --- | --- | --- |
| v0.3 wrist fit | [Download](https://github.com/nicorudu/projects/releases/download/neuralband-hardware-v0.3.0/neuralband-xiao-sense-wrist-cradle-v0.3.3mf) | The v0.2 top and board seat with a 2 mm curve across the underside. Set the two flat rails on the bed. | Build plate only |
| v0.2 sculpted | [Download](https://github.com/nicorudu/projects/releases/download/neuralband-hardware-v0.3.0/neuralband-xiao-sense-sculpted-cradle-v0.2.3mf) | Raised, curved grip wings and outboard strap slots, inspired by the [orange concept](../renders/2026-11-29-concepts/01-usb-bench-concept.webp). | Off |
| v0.1 bench | [Download](https://github.com/nicorudu/projects/releases/download/neuralband-hardware-v0.1.0/neuralband-xiao-sense-bench-cradle-v0.1.3mf) | The original flat-bottom bench cradle. | Off |

Import the 3MF as a model, center it on the plate, and print pocket up using your printer’s PLA preset. Use a **0.4 mm nozzle, 0.2 mm layers, four walls, and 25% infill**. Apply the support setting for the revision above.

PrusaSlicer 2.9.7 generated 75 layers for v0.3, including support and interface layers beneath the curve. CAD checks confirmed that the v0.2 top and mounting geometry were preserved. The first v0.3 print held the taped XIAO through three successful wrist-steered puck drops and a Mac pointer test. [Build log](../../BUILDLOG.md)

## Fit the board

1. Remove the v0.3 supports and try the empty cradle against your wrist.
2. Drop the bare XIAO into the seat with the port facing the open end. Check that your USB-C plug seats and that Reset is reachable.
3. Secure the PCB edges with two small pieces of low-tack tape. Thread an optional strap up to 20 mm wide through the slots.

## Editable CAD

| Revision | Source |
| --- | --- |
| v0.3 | [Wrist-fit cradle](../cad/rev2-wrist-fit/wrist_cradle.py) |
| v0.2 | [Sculpted cradle](../cad/rev1-sculpted/bench_cradle.py) |
| v0.1 | [Bench cradle](../cad/rev0-bench/cradle.py) |

Run the matching source with Python 3.12 and `cadquery==2.7.0`, `trimesh==5.2.2`, `lxml==6.2.0`, and `networkx==3.7`. Each script writes a geometry-only 3MF to the local `.build` directory.
