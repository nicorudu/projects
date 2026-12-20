# Handoff — Orbital Anomaly Copilot

Updated 2026-12-11. Read this first, then the [README](README.md).

## 1. Where it stands

- **What it is.** A plain-English copilot for geostationary satellites on public orbit data: code detects and scores unusual moves, Claude answers questions through six fixed queries, and a 3D globe shows the result. A replay rebuilds any past window without hindsight.
- **Status.** Built end to end on public data: all six build steps done. The walkthrough video is out: [I Built a Satellite Tracker With Claude. It Flagged a Russian One Parking Next to a French One](https://www.youtube.com/watch?v=k17ulF26o-M).
- **What works.** Data pipeline every 4 hours (CelesTrak + Space-Track history), per-satellite burn detection and scoring, accuracy measured on MIT's SPLID test set (recall 0.89, precision 0.77), the copilot, the globe, replay, and a hosted copy whose copilot runs on each viewer's own Claude account. 44 automated tests pass.
- **Two repositories.**
  - Private `nicorudu/orbital-anomaly-copilot`: the code, plans and data pipeline.
  - Public `nicorudu/projects`, folder `orbital-anomaly-copilot/`: this write-up and pictures of real output. No source and no data.

## 2. Next

- **Data terms.** Read the Space-Track user agreement before sharing the hosted copy or anything derived from their data.
- **Later.** Use the replay-tested state machine in live scoring to cut repeated flags; push alerts for highly unusual events.

## 3. Rules

1. **The AI never does the math.** Claude picks a query and writes the answer; every number comes from code.
2. **No intent.** The tool describes what satellites did, never why, and never calls one hostile.
3. **No secrets or raw data here.** Keys stay in the private repo's `.env`; this folder holds write-ups and screenshots only.
4. **Public repo: branch and pull request, never straight to `main`.** Its `main` feeds the website.
5. **Private first, then this folder.** Keep the status line in `showcase.json`, this page and the top-level README the same.

## 4. Refreshing the pictures

The five app screenshots come from the hosted copy (snapshot of public data as of 2026-12-11 00:19 UTC), with the claude.ai header cropped off. The two `board-*` images are the architecture and plan whiteboards at reduced resolution; the README redraws each step's architecture as Mermaid diagrams so the detail stays sharp.
