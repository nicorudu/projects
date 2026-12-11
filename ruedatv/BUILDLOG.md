# Build log — RuedaTV

Newest first, one entry per build step.

## Step 4 · Its own private repository

2 December 2026. RuedaTV now lives in its own private repository, `nicorudu/ruedatv`, with the full history. The old fork, `nicorudu/free-my-tv`, left the Free My TV fork network and is private too, archived as a snapshot. Upstream fixes from Free My TV can still be pulled in. This folder stays the public write-up.

## Step 3 · A setup guide anyone can follow

18 November 2026. I wrote the setup guide: install from this fork with Claude Code, then add a shared calendar, sketches from a phone, reminders and your own intro, one at a time.

I also took every personal detail out of the code. Private links and the sketch token are sent straight to the TV, and a privacy check runs before every commit and on every push.

## Step 2 · Reminders, weather and sketch shortcuts

12 November 2026. A shared reminders card in the top middle of the home screen, fed by an iPhone Shortcut. The weather location is picked on the TV instead of being stored in the code. The sketch page can say who a drawing is from, send a heart in one tap, and copy its own link.

## Step 1 · The web home screen and the intro

8 to 9 November 2026. A home screen drawn as a web page inside the launcher, scaled to the TV's screen: a big sketch square, the week across the middle, and frosted glass.

A RuedaTV intro plays when the TV wakes up. It waits for the TV's power-on report over HDMI-CEC and for the TV's input card to clear, so it plays at the right moment.
