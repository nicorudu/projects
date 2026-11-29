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

Print files (`.3mf`) are generated from `hardware/cad/`; rerunning the CAD script makes them again. The files as sent to Nico are kept in [`files/`](files/), one folder per print set, so what was printed can always be found.

---

## Print set v0.2: the dock that stays put (2026-11-29) — print this one

The look Nico chose (creases down the sides, bevelled face, tight edges), and built so the dock does not rock back when the screen is tapped with the controller off. It replaces v0.1. Part sizes still come from listings, not calipers, so expect a few misfits.

- Script: [`hardware/cad/rev3b-fixed-tilt/print_tilt_v02.py`](../cad/rev3b-fixed-tilt/print_tilt_v02.py). Run `xvfb-run -a python3 print_tilt_v02.py`; the files land in `out/print-v0.2/`.
- Pictures and the check report: [`hardware/renders/2026-11-29-rev3b-print-v0.2/`](../renders/2026-11-29-rev3b-print-v0.2/).
- Size on the desk: 124 × 97 mm (v0.1: 124 × 72), 77.7 mm tall.

![Print set v0.2](../renders/2026-11-29-rev3b-print-v0.2/01-v02-front.png)

### The two plates

| Plate | File | Parts | Filament | Time (rough guess, not sliced) |
|---|---|---|---|---|
| 1 | `agent-controller-dock-v0.2-plate1-base-and-screen.3mf` | Base ring (deck down), screen part (face down) | about 65 g | 6–8 h |
| 2 | `agent-controller-dock-v0.2-plate2-bottom-back-tabs.3mf` | Bottom plate (coin pockets up), back panel, 4 display tabs | about 47 g | 4–5 h |

Creality Print's own time and weight are the ones to trust. The controller's shell is not in this set (plate 3, later).

![Plate 1](../renders/2026-11-29-rev3b-print-v0.2/05-v02-plate1.png)

### What keeps it from rocking back

| What | Detail |
|---|---|
| Leaning back | The back's foot is 25 mm behind its top edge, so the rear feet sit further back |
| Coins | **48 US nickels** (5-cent coins), six stacks of 8, in the pockets on the bottom plate. The front three stacks (24 coins) are the minimum; fill all six |
| Rubber feet | 4 × 3M Bumpon SJ5302 (part S9) in the recesses under the bottom plate |
| Layout | The dock board sits at the back; the coins sit low under the front strip |

How hard a push on the screen it takes to lift the front (from the script; the bought parts' weights are estimates). A light tap is about 50 g of finger pressure, a firm tap 100 to 200 g.

| Coins | Dock weighs | Push at the top of the picture | Push at the very top edge |
|---|---|---|---|
| 48 | about 450 g | about 650 g | about 570 g |
| 24 | about 330 g | about 490 g | about 420 g |
| none | about 210 g | about 240 g | about 210 g |
| v0.1 | about 190 g | about 110 g | about 90 g |

Without the rubber feet the dock slides on a bare desk at about 200 g of push, so it needs them.

### Screws

All from the M2 kit (S2).

| Where | Screw | Count | Goes into |
|---|---|---|---|
| Screen part to base, from inside the base | M2 × 6 | 4 | Plastic (1.8 mm holes in the screen part's blocks) |
| Display tabs | M2 × 6 | 4 | Plastic (posts inside the face) |
| Back panel, from behind | M2 × 8 | 4 | Plastic (blocks inside the screen part) |
| Bottom plate, from below | M2 × 6 | 4 | M2 heat-set inserts in the base's four bosses (3.1 mm holes) |

### Assembly order

1. Press the four heat-set inserts into the base ring's bosses with the soldering iron: two under the front strip, two at the back wall.
2. Push the two docking magnets into the pockets inside the base's front wall. Check their poles against the controller's magnets before gluing.
3. Screw the screen part onto the base ring: four M2 × 6 from inside the base, up through the ledges (two near the front, two on the angled corner walls).
4. Lay the display in through the back opening, glass against the inside of the face. Slide it until the picture area is centred in the window, then turn the four tabs over the edge of its board and tighten them. The two upper tab screws sit close to the corner walls: use the short arm of a 1.5 mm L-shaped hex key.
5. Dock board: USB-C sockets into the slot in the back wall. Its front end rests against the stop on the bottom plate.
6. Speaker into the ring on the back panel. Screw the panel on with four M2 × 8.
7. Stack 8 nickels in each pocket of the bottom plate and put a strip of cloth tape (S11) over each stack so they can't rattle.
8. Bottom plate on: four M2 × 6. Press the four rubber feet into the recesses.

With its feet on, the dock sits 1.2 mm higher than a controller without feet. The controller's shell will get the same feet.

### What to check on the first print

| Check | If it's off |
|---|---|
| Does the display's board fit between the screen part's side walls, and is its picture area centred in the window? | Tell Claude how far off, and in which direction |
| Do the dock board's two USB-C sockets sit inside the slot, and does a USB-C plug go in through the leaning wall? | Measure the board and the socket spacing; say if the plug's body hits the wall |
| Does the 40 mm speaker drop into the ring on the back panel? | Measure the speaker |
| Do the M2 screws bite in the 1.8 mm holes, and do the inserts press into the 3.1 mm holes? | Say which were loose or too tight |
| Does the screen part sit flat on the base, with an even groove at the seam? | A photo is enough |
| Do 8 nickels drop into each pocket, and do the rubber feet fit their recesses? | Say which are tight or loose |
| Is 55° comfortable at the standing desk? | Say steeper or flatter |
| With the display, the coins and the feet in and the controller off, tap the top of the screen. Does the dock rock back or slide? | It should not at any normal tap. If it does, say where you pressed |

### Per-part log

| Date | Part | Revision | Orientation / supports | Result | Fix for next print |
|---|---|---|---|---|---|
| | Base ring | v0.2 | Deck down, no supports | | |
| | Screen part | v0.2 | Face down, no supports | | |
| | Bottom plate | v0.2 | Flat | | |
| | Back panel | v0.2 | Outside face down | | |
| | Display tabs × 4 | v0.2 | Flat | | |

---

## Print set v0.1 (2026-11-29, replaced by v0.2 the same morning)

Kept for reference. It has a straight back and no weights, and rocks back at a firm tap on the top of the screen. The screen is fixed at 55° and the controller still detaches.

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

---

## Not printed: the folding-lid set

`hardware/cad/rev3-pivot/print_v01.py` builds a printable base and lid for the folding version (hinge with a built-in 105° stop). It was finished on 2026-11-29, minutes before Nico chose the fixed tilt. It stays as a worked-out option and supplies the shared helpers for the fixed-tilt script.
