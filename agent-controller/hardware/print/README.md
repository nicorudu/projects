# Printing

Printer: Creality Ender 3 Pro (220 × 220 mm bed), sliced in Creality Print. Material: PETG.

**Settings for every part**

| Setting | Value |
|---|---|
| Layer height | 0.2 mm |
| Walls | 4 |
| Infill | 20 % gyroid |
| Supports | Off. Every part is designed to print without them. |
| Orientation | As the 3MF file places it. Don't rotate the parts. |

Print files (`.3mf`) are generated from `hardware/cad/` and are not committed. Rerun the CAD script to make them again.

---

## Print set v0.1: the fixed-tilt dock (2026-11-29)

The first printable version. The screen is fixed at 55° and the controller still detaches. Part sizes come from listings, not calipers, so expect a few misfits; finding them is what this print is for.

- Script: [`hardware/cad/rev3b-fixed-tilt/print_tilt_v01.py`](../cad/rev3b-fixed-tilt/print_tilt_v01.py). Run `xvfb-run -a python3 print_tilt_v01.py`; the files land in `out/print-v0.1/`.
- Pictures and the check report: [`hardware/renders/2026-11-29-rev3b-print-v0.1/`](../renders/2026-11-29-rev3b-print-v0.1/).

![The fixed-tilt dock](../renders/2026-11-29-rev3b-print-v0.1/01-tilt-front.png)

### The two plates

| Plate | File | Parts | Filament | Time (estimate) |
|---|---|---|---|---|
| 1 | `agent-controller-tilt-v0.1-plate1-base-and-wedge.3mf` | Base ring (deck down), screen wedge (face down) | about 53 g | 5–6 h |
| 2 | `agent-controller-tilt-v0.1-plate2-bottom-back-tabs.3mf` | Bottom plate, back panel, 4 display tabs | about 39 g | 3–4 h |

The controller's shell is not in this set. It needs the pivot and the key plates worked out first and will be plate 3.

![The two plates](../renders/2026-11-29-rev3b-print-v0.1/05-plates.png)

### Screws

All from the M2 kit (S2).

| Where | Screw | Count | Goes into |
|---|---|---|---|
| Wedge to base, from inside the base | M2 × 6 | 4 | Plastic (1.8 mm holes in the wedge's blocks) |
| Display tabs | M2 × 6 | 4 | Plastic (posts inside the face) |
| Back panel, from behind | M2 × 8 | 4 | Plastic (blocks in the wedge) |
| Bottom plate, from below | M2 × 6 | 5 | M2 heat-set inserts in the base's five bosses (3.1 mm holes) |

### Assembly order

1. Press the five heat-set inserts into the base's bosses with the soldering iron.
2. Push the two docking magnets into the pockets inside the base's front wall. Check their poles against the controller's magnets before gluing.
3. Screw the wedge onto the base: four M2 × 6 from inside the base, up through the side ledges. Do this before the amplifier goes in; it sits under the rear-left screw.
4. Lay the display in the wedge, glass against the inside of the face. Slide it until the picture area is centred in the window, then turn the four tabs over the edge of its board and tighten them.
5. Dock board: front end into the pocket in the base's front wall, USB-C sockets into the slot at the back.
6. Speaker into the ring on the back panel. Screw the panel on with four M2 × 8.
7. Bottom plate last: five M2 × 6.

### What to check on the first print

| Check | If it's off |
|---|---|
| Does the display's board fit between the wedge's side walls, and is its picture area centred in the window? | Tell Claude how far off, and in which direction |
| Do the dock board's two USB-C sockets sit inside the slot, and is the board short enough for the base? | Measure the board and the socket spacing |
| Does the 40 mm speaker drop into the ring on the back panel? | Measure the speaker |
| Do the M2 screws bite in the 1.8 mm holes, and do the inserts press into the 3.1 mm holes? | Say which were loose or too tight |
| Does the wedge sit flat on the base with no gap at the foot of the screen? | A photo is enough |
| Is 55° comfortable at the standing desk? | Say steeper or flatter |
| With the display in and the controller off, tap the top of the screen. Does the dock rock back or slide? | Expected on v0.1: yes, at a firm tap. v0.2 gets a longer back and rubber feet. Say how bad it is |

### Per-part log

| Date | Part | Revision | Orientation / supports | Result | Fix for next print |
|---|---|---|---|---|---|
| | Base ring | v0.1 | Deck down, no supports | | |
| | Screen wedge | v0.1 | Face down, no supports | | |
| | Bottom plate | v0.1 | Flat | | |
| | Back panel | v0.1 | Outside face down | | |
| | Display tabs × 4 | v0.1 | Flat | | |

---

## Not printed: the folding-lid set

`hardware/cad/rev3-pivot/print_v01.py` builds a printable base and lid for the folding version (hinge with a built-in 105° stop). It was finished on 2026-11-29, minutes before Nico chose the fixed tilt. It stays as a worked-out option and supplies the shared helpers for the fixed-tilt script.
