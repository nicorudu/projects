# 2026-11-29 — rev 3b, style study for print set v0.2

**Looks only. Not printable, and not approved yet.** Made by [`hardware/cad/rev3b-fixed-tilt/style_study_v02.py`](../../cad/rev3b-fixed-tilt/style_study_v02.py).

Nico on print set v0.1: fine as a first version, but he likes the lines and the tight, crisp curves of the wedge picture he sent. This redraws the v0.1 dock that way, as solid bodies, so the look can be agreed before any of it is engineered for printing. Same footprint, same 55° face, same part positions.

| File | What it shows |
|---|---|
| `01-style-front.png` | Front, with the controller (the controller is still the concept model, not restyled) |
| `02-style-side-back.png` | From the back corner: the crease, and the panel behind it angling in toward the desk |
| `03-style-side.png` | Straight side view |

What changed against v0.1:

- A diagonal crease on each side. It starts at the top back corner; the panel behind it angles in, so the back is 18 mm narrower per side at desk level and the cut reaches 40 mm along the side.
- A 2 mm bevel around the face and across the top back edge.
- The bottom edge cut back by 2 mm, so the body seems to float.
- One 1.5 mm radius on every edge (v0.1: 3 mm rounded front corners, every other edge square or chamfered).
- A dark glass panel with rounded corners in place of the plain window.
- A shadow line where the screen part meets the base.

If this look is chosen, these need engineering before it can print:

- The angled panels cut off v0.1's two rear screw bosses (x ±57, y 106). They have to move inward.
- At the height of the USB-C slot the back is only about 47 mm wide per side, and the dock board's right edge is at x = 48.8. The board has to move at least 6 mm further left, or the cut has to be shallower.
- The wedge prints face-down and the base deck-down; the new angled walls need the overhang check in both.
