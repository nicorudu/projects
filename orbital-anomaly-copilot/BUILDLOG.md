# Build log — Orbital Anomaly Copilot

Newest first, one entry per build step.

## Step 7 · The walkthrough video

The walkthrough is out on YouTube: [I Built a Satellite Tracker With Claude. It Flagged a Russian One Parking Next to a French One](https://www.youtube.com/watch?v=k17ulF26o-M). It goes through the build step by step and shows the copilot working on the live data.

## Step 6 · A shareable copy with a live copilot

The app now has a hosted copy: the same globe, events, profiles and replay, reading a snapshot of the server's answers instead of my laptop. Typed questions run on the viewer's own Claude account through the page, so no API key goes into it. The six queries run as plain code over the snapshot, so Claude still only picks the query and words the answer. On the real data, "inclination changed by more than 0.2° in the last 72 hours" returned one satellite, TDRS 7, down 0.233°. It stays private until I've checked the Space-Track terms on redistributing their data.

The first try showed a blank globe. The page's sandbox blocks files from other sites, and the 3D library loads its helpers that way. Shipping the library inside the page fixed it.

## Step 5 · Replaying the Shijian docking without hindsight

Replay rebuilds any past window for up to six satellites, using only the orbits that had been published at each step. For Shijian-25 and Shijian-21 it shows about 12,700 km on May 1, 2025, a few km on June 12–13, and 0 km from July 3. Tracking firms reported a close pass on June 13 and the two "visually merged" in optical data July 2–6. One surprise: telescopes saw them apart on November 29, 2025, but the public catalog only showed it on December 17–24. The copilot gained a sixth query, `separation_history`. 44 tests pass.

![Replay of July 3, 2025, with the distance chart](media/web/replay-july3.webp)

## Step 4 · The globe

A CesiumJS globe served by the same FastAPI app: about 550 satellites colored by role, rings for recent unusual events, click-through profiles with a 24-hour track and nearest neighbour, a flagged-events list, and the chat panel. The copilot's answers light up the satellites they mention. I changed the event wording to "predicted to pass 3 km from" after noticing it read like today's distance (LUCH-5X was about 43 km away at the time).

![The globe with flagged events and the copilot](media/web/globe-overview.webp)

## Step 3 · Questions answered

The copilot works: Claude picks one of five fixed queries and fills in the blanks, and code computes everything. The first version taught me why that rule matters. It subtracted two longitudes itself and said LUCH-5X moved fifty degrees east. It went west. Now every derived number, direction and distance comes from the query results, and every question is logged with its raw results.

## Step 2 · Anomalies flagged, and measured

Burns are detected per satellite against its own noise, glitchy public orbits are filtered out, and each burn is scored against the satellite's previous 180 days. On MIT's SPLID test set (500 satellites it had never seen), it caught 89% of relocations within a day, and 77% of what it flagged was real. It can't see a satellite that quietly stops holding position: 0 of 64.

Notable from the real data: LUCH-5X (Olymp-K 2) moved about 50° west and parked next to EUTELSAT 10B, and two Chinese APSTAR satellites repositioned near USA 283 in a crowded slot.

## Step 1 · Data flowing

548 active geosynchronous satellites tagged watch or protect by catalog owner, newest orbits from CelesTrak every 4 hours, and two years of history from Space-Track, about 765,000 orbits, all in one DuckDB file. Nothing is ever deleted; a view picks one orbit per satellite per second.
