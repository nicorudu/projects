# XIAO Sense bench cradle

[Download the v0.1 3MF](https://github.com/nicorudu/projects/releases/download/neuralband-hardware-v0.1.0/neuralband-xiao-sense-bench-cradle-v0.1.3mf). This open cradle holds the Seeed XIAO nRF52840 Sense with unsoldered headers and leaves the USB-C port, LEDs, and reset button accessible. The 46 × 40 × 8.4 mm cradle has a 19 mm open USB throat, a rear finger notch, and two slots for an optional strap up to 20 mm wide.

## Print and fit

1. Import the 3MF as a model. Center it on the plate with the broad flat face down and the pocket facing up. Start with PLA or PETG, a 0.4 mm nozzle, 0.2 mm layers, four walls, 25% infill, and supports off. Use the normal filament preset for your printer.
2. Drop the bare board into the pocket with the USB-C connector facing the open end. It should sit on the shallow rim without force. Check that your cable seats fully and that you can reach the reset button.
3. Secure both PCB edges to the cradle with small pieces of low-tack tape before moving it. Keep the button and components accessible. The optional strap goes through the two long side slots.

The USB bench cradle was checked against the [Seeed mechanical model](https://wiki.seeedstudio.com/XIAO_BLE/#seeed-studio-xiao-nrf52840-sense). The exported mesh sliced in PrusaSlicer 2.9.7 with those geometry settings and supports off. Physical fit and printer tolerances will be checked with the actual board. The muscle-sensing build will get its own housing once the MyoWare stack, battery, and cable are selected.

## Rebuild the model

Run the [CadQuery model](../cad/rev0-bench/cradle.py) with Python 3.12 and the packages `cadquery==2.7.0`, `trimesh==5.2.2`, `lxml==6.2.0`, and `networkx==3.7`. It exports the mesh to this folder's local `.build` directory.
