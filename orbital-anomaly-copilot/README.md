# Orbital Anomaly Copilot

Ask plain-English questions about what satellites in geostationary orbit have been doing, and see the answer on a 3D globe. It's built entirely on public orbit data. Code computes every number, and the AI only picks the question to run and puts the result into words.

![The globe: about 550 geostationary satellites in a ring around Earth, foreign-owned ones in red, US and allied ones in blue, rings on the ones that did something unusual in the last 30 days, the flagged events on the left and the copilot on the right](media/web/globe-overview.webp)

In May 2025 two Chinese satellites, Shijian-25 and Shijian-21, were about 12,700 km apart in geostationary orbit. By June 13 they were a few kilometers apart. From July 3 the public catalog puts them at zero and keeps them there for months. I rebuilt that approach from the public orbits that had been published at each moment, with no hindsight, and the replay matches what commercial tracking firms reported.

![Replay of July 3, 2025: Shijian-25 and Shijian-21 shown as one point, 0.8 km apart, with the distance chart falling from 10,000 km in May to under 1 km](media/web/replay-july3.webp)

## Watch the walkthrough

[![I Built a Satellite Tracker With Claude. It Flagged a Russian One Parking Next to a French One](https://i.ytimg.com/vi/k17ulF26o-M/hqdefault.jpg)](https://www.youtube.com/watch?v=k17ulF26o-M)

**[I Built a Satellite Tracker With Claude. It Flagged a Russian One Parking Next to a French One](https://www.youtube.com/watch?v=k17ulF26o-M)** (YouTube). The whole build, step by step, and what the copilot flagged on the live data.

## Why I built this

The idea came from the Space Force Association's Spacepower Hackathon in Orlando. I wanted to go and couldn't, so I built the project I would have built there.

Say a foreign satellite quietly shifts its orbit to park next to an American one. Today that often gets noticed by someone working through orbit data by hand. I wanted to know whether one person with public data could build something that does that digging, flags what's unusual, and answers questions in plain English, without ever letting an AI invent a number.

## Status

Built end to end on public data: all six build steps done, with a walkthrough video.

| Area | State |
|---|---|
| Data | About 550 active geosynchronous satellites, refreshed every 4 hours from CelesTrak, with two years of history from Space-Track (about 765,000 orbits) |
| Detection | Burns found per satellite against its own noise. Glitchy public orbits are filtered out (about 20,900 so far). Each burn is scored against that satellite's previous 180 days |
| Accuracy | Tested on MIT's labeled SPLID dataset: 9 in 10 relocations caught within a day on 500 unseen satellites |
| Copilot | Claude answers questions using six fixed, read-only queries. It never does arithmetic, and every answer shows the queries it ran |
| Globe | CesiumJS globe with click-through profiles, tracks, nearest neighbours and a flagged-events list |
| Replay | Any past window for up to six satellites, using only orbits published at the time |
| Hosted copy | A shareable snapshot of the app whose copilot runs on each viewer's own Claude account. Private for now |
| Video | [The walkthrough](https://www.youtube.com/watch?v=k17ulF26o-M) on YouTube |
| Tests | 44 automated tests |

**Follow along:** [Build log](BUILDLOG.md) · [Handoff](HANDOFF.md)

The code is in a private repository. This folder holds the write-up and real output.

## What it looks like

**Ask a question.** The copilot answers from the data and shows exactly how. Here it was asked which Chinese satellites came within 50 km of a US satellite in the last 90 days. It ran two `search_events` queries, named the satellites, and explained why confidence is low in that crowded slot.

![The copilot's answer with caveats about a crowded slot near 134°E, and the two search_events queries it ran listed under "How this was answered"](media/web/copilot-answer.webp)

**Click a satellite.** Its profile shows where it is, what it's doing, what it did over the last 30 days, and every flagged event with the reasons.

![LUCH-5X (Olymp-K 2), a Russian satellite: holding position at 10.01°E after moving 50.24° west (about 36,975 km) in 30 days, with its flagged event and reasons](media/web/satellite-detail.webp)

**Replay the past.** On June 13, 2025, the first close pass:

![Replay of June 13, 2025: the two Shijian satellites 6.7 km apart, with the distance chart and replay controls](media/web/replay-june13.webp)

## How it works

```mermaid
flowchart LR
    subgraph outside["Public data"]
        CT["CelesTrak<br/>newest orbits + owners"]
        ST["Space-Track<br/>2 years of history"]
    end
    subgraph pipeline["Pipeline, every 4 hours"]
        DB[("DuckDB<br/>one local file")]
        DET["Detect burns<br/>filter glitches"]
        SC["Score vs. each satellite's<br/>own past 180 days"]
        EV[("Events")]
    end
    subgraph app["App"]
        API["FastAPI server<br/>read-only"]
        Q["6 fixed queries<br/>all the math"]
        AI["Claude<br/>picks a query, writes the answer"]
        G["3D globe + chat + replay"]
    end
    CT --> DB
    ST --> DB
    DB --> DET --> SC --> EV --> Q
    DB --> Q
    G <--> API
    API --> Q
    API <--> AI
    AI -. "calls" .-> Q
```

**The rule that shapes everything: the AI never does the math.** In an early version I let the model subtract two longitudes itself, and it reported a satellite moving fifty degrees east when it had gone west. Since then the model can only choose one of six queries and fill in its blanks: which orbit element, how big a change, what time window. Code runs the query and returns every number, direction and distance. The answer panel shows the exact queries, and every question, answer and raw result is logged so it can be checked.

I built it in five layers, each sitting on the one before it.

### Step 1: getting the data in

```mermaid
flowchart LR
    SATCAT["CelesTrak SATCAT<br/>owners, orbit types"] --> WL["watchlist.py · Mondays<br/>548 GEO satellites<br/>123 watch · 310 protect"] --> SATS[("satellites")]
    GP["CelesTrak GP<br/>newest orbits"] --> OR["orbits.py · every 4 h"] --> OE[("orbit_elements<br/>every orbit, never deleted")]
    HIS["Space-Track gp_history<br/>2 years"] --> HP["history.py<br/>~765,000 orbits"] --> OE
    OE --> CLEAN[("orbits_clean view<br/>one orbit per satellite per second")]
    BK["backup.py"] --> REL["GitHub Release<br/>off-laptop backup"]
```

- **Two sources, on purpose.** CelesTrak gives the newest orbit of everything with no login. Space-Track gives history, which the detectors need to learn what's normal for each satellite.
- **Watch and protect.** "Watch" is China, Russia and Iran by catalog owner. "Protect" is the US, its allies and the large Western commercial operators.
- **DuckDB in one file.** There's no server to run, and it's fast at exactly this kind of history query.
- **Nothing is ever deleted.** The two sources overlap, so instead of deleting duplicates, a view picks one orbit per satellite per second, and everything after it reads that view.

### Step 2: finding the unusual

```mermaid
flowchart LR
    CLEAN[("orbits_clean")] --> D["derive.py<br/>longitude, drift °/day, altitude<br/>(SGP4 + Earth rotation)"]
    D --> M["maneuvers.py<br/>burn = jump over 8× own noise<br/>glitch filter + physics check"]
    M --> S["scoring.py<br/>vs. previous 180 days<br/>+ 7-day closest approach"]
    S --> E["events.py<br/>burns under 7 days apart = one event"]
    E --> EV[("events<br/>~630 in 2 years")]
    SPLID["MIT SPLID<br/>labeled maneuvers"] --> V["validate_splid.py"]
    S -. "same detector" .-> V
```

- **Per-satellite thresholds.** A fixed threshold doesn't work, because some satellites are noisy and some sit dead still. A burn is a jump more than eight times bigger than that satellite's own normal wobble.
- **Public data has glitches.** One satellite looked like it fired twice in a row; it hadn't. Another looked like it started drifting and never moved. A filter for orbits that jump and snap back, plus a physics check (a claimed drift has to actually happen in the orbits after it), throws out about 20,900 bad orbits.
- **Scored against its own past only.** The score goes up if a satellite starts drifting, parks somewhere new, makes a much bigger burn than usual, or ends up near a protected satellite. Proximity is measured as the real 3D distance, projected seven days ahead. Only the 180 days before a burn count, so nothing from the future leaks in.
- **Honest confidence.** If the slot is crowded, confidence goes down, because public data sometimes mixes up satellites parked next to each other.

### Step 3: asking questions

```mermaid
flowchart LR
    U["Question in plain English"] --> SRV["server.py<br/>FastAPI, read-only DB"]
    SRV --> CP["copilot.py<br/>rules: numbers only from tools,<br/>no arithmetic, no guessing intent"]
    CP <--> C["Claude"]
    CP --> Q["queries.py · 6 fixed queries<br/>element_changes · search_events<br/>satellite_profile · closest_now<br/>separation_history · data_status"]
    Q --> LOG[("audit log<br/>question, answer, raw results")]
```

The original question this project started from, *"Which GEO objects changed inclination by more than 0.2° in the last 72 hours?"*, maps to one query with three blanks filled in. The copilot is told to state how fresh the data is, to flag uncertainty, and never to call a satellite hostile or guess what it's for.

### Step 4: the globe

```mermaid
flowchart LR
    PAGE["index.html + app.js<br/>CesiumJS globe"] -- "fetches data,<br/>sends questions" --> SRV["server.py"]
    ION["Cesium ion<br/>Earth imagery"] --> PAGE
```

About 550 dots, colored by role, with rings for recent unusual events. Click one for its profile, its 24-hour track and its nearest neighbour. Text from the data is always put on the page as plain text, never HTML, so a strange satellite name can't inject code. Event distances are labeled as *predicted* passes, because my first version made them read like today's distance.

### Step 5: replay, without hindsight

```mermaid
flowchart LR
    R["replay.js<br/>presets, play, slider,<br/>distance chart"] --> EP["GET /replay"] --> QR["queries.replay<br/>newest orbit published<br/>at or before each step"]
    SH["separation_history<br/>(copilot query)"] --> QR
```

The hard part was keeping it honest. Every step of a replay uses only orbits that had been published by that moment, so you see what an analyst could have known at the time, not what we know now.

### Step 6: a shareable copy

```mermaid
flowchart LR
    EX["export_snapshot.py<br/>same queries, run once"] --> SNAP[("snapshot.json<br/>no keys or passwords")]
    SNAP --> SA["snapshot-api.js<br/>answers the page's API calls"]
    SNAP --> CL["copilot-live.js<br/>the same six queries in the browser"]
    CL <--> VC["Claude on the viewer's<br/>own account"]
```

The live app runs on my laptop. The hosted copy is the same page reading a frozen snapshot of the server's answers. Its copilot runs on each viewer's own Claude account, so no API key ever goes into the page.

## Design boards

The architecture board shows the build one step per band. The plan board was the starting point: how it works, the timeline and the key choices.

| Architecture as built | Build plan |
|---|---|
| ![The whole architecture board at a distance: five bands, one per build step, from data sources down to the replay](media/web/board-architecture.webp) | ![The whole build plan board at a distance: how it works, the build steps and the key choices](media/web/board-plan.webp) |

## How well it works

I tested the detector against SPLID, a dataset from MIT of geostationary satellites with every maneuver labeled by hand. I tuned only on the 1,900 training satellites, then scored once on 500 test satellites it had never seen.

| Measure (test set, 500 satellites) | Result |
|---|---|
| Relocations caught within ±1 day (recall) | 0.89 |
| Flagged relocations that were real (precision) | 0.77 |
| F1 | 0.82 |
| Quiet satellites falsely flagged | 5 of 382 |
| Telling the kind of change apart (typed labels, F1) | 0.65 |
| Silent station-keeping stops caught | 0 of 64 (nothing to see without a burn) |

The training set scored F1 0.94. North-south maneuvers weren't scored.

## Limits

- **No intent.** It shows what a satellite did, never why. "Unusual" means unusual for that satellite's own recent history.
- **No proof of contact.** Public orbits are accurate to a few km at this altitude, so under about 10 km means "together", not a measured gap. The Shijian replay fits a docking, and the copilot won't claim more.
- **Public data lags.** Each orbit is hours old when it's published, and after a maneuver a satellite can go days without a new one. Telescopes saw the two Shijian satellites apart on November 29, 2025. The public catalog showed it only on December 17–24.
- **Coverage.** Geosynchronous payloads only: no low Earth orbit, no debris. "Watch" depends on the catalog's owner field.
- **Not operational.** It's a demo of an analyst tool built on unclassified public data.

## Built with

Python · DuckDB · sgp4 · pandas · FastAPI · CesiumJS · Claude (tool use) · pytest. Data from CelesTrak and Space-Track.org; accuracy measured on MIT ARCLab's SPLID dataset.

## Layout

```
orbital-anomaly-copilot/
├── README.md       this page
├── HANDOFF.md      where it stands and what's next
├── BUILDLOG.md     dated progress entries, newest first
├── showcase.json   short summary for the portfolio site (nicorueda.com)
└── media/web/      screenshots and board overviews
```
