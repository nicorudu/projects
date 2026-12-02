# Build log — RuedaTV

Newest first. Each entry covers what changed and why.

---

## 2026-11-18 — A setup guide anyone can follow
- Wrote the setup guide: install from this fork with Claude Code, then add a shared calendar, sketches from a phone, reminders and your own intro, one at a time.
- Took every personal detail out of the code. Private links and the sketch token are sent straight to the TV, and a privacy check runs before every commit and on every push.

## 2026-11-12 — Reminders, weather and sketch shortcuts
- A shared reminders card in the top middle of the home screen, fed by an iPhone Shortcut.
- The weather location is picked on the TV instead of being stored in the code.
- The sketch page can say who a drawing is from, send a heart in one tap, and copy its own link.

## 2026-11-08 to 2026-11-09 — The web home screen and the intro
- A home screen drawn as a web page inside the launcher, scaled to the TV's screen: a big sketch square, the week across the middle, and frosted glass.
- A RuedaTV intro when the TV wakes up. It waits for the TV's power-on report over HDMI-CEC and for the TV's input card to clear, so it plays at the right moment.
