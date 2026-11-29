# 2026-11-29 — rev 3b, style study for print set v0.2

**Looks only, not printable.** Nico likes the look ("that's nice", 2026-11-29). Made by [`hardware/cad/rev3b-fixed-tilt/style_study_v02.py`](../../cad/rev3b-fixed-tilt/style_study_v02.py).

Nico on print set v0.1: fine as a first version, but he likes the lines and the tight, crisp curves of the wedge picture he sent. This redraws the v0.1 dock that way, as solid bodies, so the look can be agreed before any of it is engineered for printing. Same width, same 55° face, same part positions.

| File | What it shows |
|---|---|
| `01-style-front.png` | Front, with the controller (the controller is still the concept model, not restyled) |
| `02-style-side-back.png` | From the back corner: the leaning back, the crease and the angled corner panels |
| `03-style-side.png` | Side view, before and after the longer back, at the same scale |
| `stability.txt` | How hard a tap tips or slides the dock, for v0.1 and for longer backs (from `stability.py`) |
| `first-pass/` | The first three pictures, with the back straight up. Set `HEEL = 0.0` in the script to remake them |

What changed against v0.1:

- A diagonal crease on each side. It starts at the top back corner; the panel behind it angles in, so the back is 18 mm narrower per side at desk level.
- A 2 mm bevel around the face and across the top back edge.
- The bottom edge cut back by 2 mm, so the body seems to float.
- One 1.5 mm radius on every edge (v0.1: 3 mm rounded front corners, every other edge square or chamfered).
- A dark glass panel with rounded corners in place of the plain window.
- A shadow line where the screen part meets the base.
- **The back leans.** Its top edge stays where it was; its foot is 20 mm further back. The dock is 92 mm deep on the desk (v0.1: 72 mm).

## Why the longer back

Nico's point after the first pictures: the back should be thicker or longer so the dock stands firm when the controller is off. [`stability.py`](../../cad/rev3b-fixed-tilt/stability.py) agrees.

- A finger pushes square onto the 55° screen, so the push points back and down. High on the screen it tries to roll the dock over its rear edge, and only the dock's weight (about 190 g, estimated) resists.
- **v0.1 rolls over at about 1 N on the top of the screen** (about 100 g of finger pressure, a firm tap). In the middle it takes 2.4 N.
- **With the foot 20 mm longer it takes about 2.5 N** at the top of the screen and 9 N in the middle. With feet a few millimetres in from the edge, expect a little over 2 N.
- A 100 g weight low in the front of the base would raise that to about 4.7 N. Not decided; leave a pocket for it.
- **Sliding:** on bare plastic the dock slides back at about 0.9 N. On rubber feet it takes 4 N or more. So the rubber feet (S9) are needed, not optional.
- The bought parts' weights in the calculation are estimates. Weigh them at M7a and rerun.

## To engineer before this can print

- The angled corner panels cut off v0.1's two rear screw bosses (x ±57, y 106). They move.
- The longer foot adds floor behind the old back wall. The dock board and its USB-C slot can move back into it, which also clears the corner panels.
- The back now leans 14° and is no longer a flat removable panel on a square wedge. How the back comes off, and where the speaker sits, need a new answer.
- The wedge prints face-down and the base deck-down; the leaning and angled walls need the overhang check in both.
- Rubber feet are 2.2 mm tall. Put them in recesses, and give the controller the same, so the dock contacts and magnets still line up.
- A pocket for a weight in the front of the base.
