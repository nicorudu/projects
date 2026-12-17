# Sco Ducks: Live

A first-person college life game set in an imagined, compressed Eugene, Oregon. You play Nick Wheels through twelve terms, from freshman fall to graduation, and then keep going in free roam. The organizations, people and athletes are fictional.

![Driving a shared Gold Coupe on 13th Avenue with Moss Fox in the passenger seat](media/web/online-driver.webp)

**[Watch the 90-second launch trailer](media/web/launch-trailer.mp4)** (no sound)

## What it is

It is a campaign and a town. The campaign follows four years of classes, friends, a fraternity house, a film festival, games at Autzen Stadium and Matthew Knight Arena, and graduation. The town stays open afterward: you can drive, walk into buildings, watch Game Day replays and hang out with the people you met.

## Status

The offline game is finished at v1.0.0. An online beta with invite-only rooms is open. The repository is private, and this folder holds the write-up and pictures of real output.

| Area | State |
|---|---|
| Campaign | Twelve terms, freshman fall through senior spring and graduation. The freshman year has 128 routes and 48 quests from a supplied story package |
| Free roam | Living Eugene with traffic, pedestrians and events. 665 street doors open into furnished interiors |
| Activities | 13 activities and a garage, six hangouts and a party, and weather with a photo mode |
| Athletics | Game Day replays at five venues, with original animation and fictional athletes |
| Online | Invite rooms for up to eight people, shared vehicles with seat counts, a rally and gestures. No accounts, chat, voice or public room list |
| Tests | 869 unit checks, 33 browser suites in five browser profiles, and 13 authored save versions |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

## What it looks like

**Ride together.** A shared car has seats, and a friend can ride along.

![Riding as a passenger in a shared Gold Coupe, looking through the windshield at the next ring on 13th Avenue](media/web/online-passenger.webp)

**Game Day.** A replay at Autzen Stadium.

![Cheering on a long touchdown run at Autzen Stadium](media/web/athletics-autzen.webp)

**Walk into buildings.** A screening room on the third floor of Hamilton Hall.

![Inside Hamilton Hall's third-floor screening room, with the projector pointed at the Autzen footbridge](media/web/rooms-hamilton.webp)

**Graduate.** The walk to the stage at Villard Hall.

![The walk to the stage at Villard Hall](media/web/senior-commencement.webp)

## How it works

```mermaid
flowchart LR
    G["Game in the browser<br/>Three.js, WebGL 2"] --> S["Save service<br/>13 authored save versions"]
    G --> C["Campaign<br/>twelve terms of routes and quests"]
    G --> F["Free roam<br/>town, interiors, activities, Game Day"]
    G <-- "invite room" --> W["Cloudflare Worker<br/>one room per object"]
```

**The rule that shapes everything: the game records what happened.** A quest is complete or a grade is earned only when the game says so, never from dialogue alone.

I built it in eleven steps, each one on the one before.

### Steps 1 to 3: the foundation, freshman and sophomore years

The opening, the save service and the academic bank came first. Freshman year followed, then sophomore year with its own separate writing files.

### Steps 4 and 5: junior and senior years

Junior year added the film festival, the buzzer and the anchor leg. Senior year ends in graduation.

### Steps 6 to 8: the town, play and sport

Living Eugene and furnished interiors made the town worth walking. Open-world activities, social life and Ducks Athletics came next, with weather and a photo mode.

### Step 9: release

The offline v1.0.0 was finished and checked.

### Steps 10 and 11: online

A Cloudflare Worker keeps one live room per invite code and drops it when the last player leaves. Shared vehicles came last.

## Limits

- Eugene is imagined and compressed, and every organization, person and athlete is fictional.
- Online rooms hold up to eight people and need an invite code.
- The online beta has no accounts, chat or voice.

## Built with

JavaScript, Three.js, Vite, WebGL 2, Cloudflare Workers, Playwright and Node.js.

## What is in this folder

```
sco-ducks-live/
  README.md        this page
  BUILDLOG.md      the build, one entry per step, newest first
  HANDOFF.md       where it stands and what comes next
  showcase.json    what nicorueda.com reads
  media/web/       pictures of real output
```
