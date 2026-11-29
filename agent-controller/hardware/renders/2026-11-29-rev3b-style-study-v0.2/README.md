# 2026-11-29 — rev 3b, style study for print set v0.2

**Looks only.** Nico likes the look ("that's nice", 2026-11-29); print set v0.2 is the printable version. Made by [`hardware/cad/rev3b-fixed-tilt/style_study_v02.py`](../../cad/rev3b-fixed-tilt/style_study_v02.py).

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
- **The back leans.** Its top edge stays where it was; its foot is 25 mm further back. The dock is 97 mm deep on the desk (v0.1: 72 mm).

## The reference picture

Not in the repo (its source is unknown). It is described in `HANDOFF.md` §1. In short: a one-piece brushed-silver wedge with a black glass face, crisp small-radius edges, a crease down each side, and a body that flares outward toward the desk. This study took the crease, the bevels and the tight radius; its corner panels angle in where the picture's sides flare out.

## What became of it

Print set v0.2 is this look made printable: [`../2026-11-29-rev3b-print-v0.2/`](../2026-11-29-rev3b-print-v0.2/).

- Nico after the first pictures: the back should be thicker or longer so the dock stands firm with the controller off; then: do whatever it takes to keep the look and stop it tipping.
- [`stability.py`](../../cad/rev3b-fixed-tilt/stability.py) (a quick estimate on the v0.1 model, table in `stability.txt`): v0.1 rolls over backwards at about 1 N on the top of the screen. A longer foot alone needs 40 to 50 mm to reach 4 to 5 N, which changes the shape too much.
- So v0.2 uses a 25 mm foot, coin weights low in the front, the dock board at the back, and rubber feet. Its own numbers are in the v0.2 folder's `checks.txt`.
- The pictures here now show the 25 mm foot. `first-pass/` has the straight back.
