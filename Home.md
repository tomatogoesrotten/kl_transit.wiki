# KL Rail, by the timetable

KL Rail shows the Klang Valley rail network — LRT, MRT, monorail and BRT Sunway — drawn on a 3D map
of Kuala Lumpur, with trains moving along it. It is a browser app, built with Vite, React,
TypeScript and MapLibre GL JS, and it reads one generated data file rather than talking to a server.

This wiki is the long-lived explanation: how the thing works, and what the data underneath it is
really like. The plan lives in `GUIDE.md`, the rules in `CLAUDE.md`, and decisions that had real
alternatives in `docs/decisions/`.

## The honesty rule

The trains you see are **calculated from a published timetable, not tracked**. Rapid Rail publishes
no vehicle-position feed for its rail lines, so there is nothing live to show. Every train on the
map is this app's answer to a question of arithmetic: according to the timetable, where should a
train that left Ampang at 08:07 be right now?

So a train on screen may not exist, and a train that exists may not be on screen. Delays,
cancellations, short-turns and engineering works are all invisible. The interface has to say this
plainly wherever someone might mistake it for tracking, and the project rule is never to invent,
smooth over or quietly correct the feed. If the data is wrong or missing, show that it is wrong or
missing.

Buses and KTM do have live GPS feeds. They are deliberately left out of version 1.

## Where the project has got to

- **Milestone 1 is done.** A Vite + React + TypeScript app puts a full-window MapLibre map of Kuala
  Lumpur on screen, tilted, with the 3D buildings that OpenFreeMap's "liberty" style already ships.
  `data/network.json` is imported straight into the app as a module.
- **Milestone 2 is done.** The simulation is ported from the prototype into typed, pure TypeScript
  under `src/sim/`, and is under test against a recorded golden file.
- **Milestones 3 to 7 have not been started.** Nothing is drawn on the map yet: no lines, no
  stations, no trains, no clock, no time controls, no deployed site. deck.gl is not installed yet.

## Pages

- [[Architecture]] — the tour, from the raw feed to a train on screen, and why the code is split
  the way it is.
- [[Data Feed]] — what Prasarana's `rapid-rail-kl` GTFS feed is actually like, quirk by quirk. The
  most useful page here, because it stays true no matter what the code does.
- [[Simulation]] — the maths, explained: `progress`, `activeTrains`, `pointAt`, the Kuala Lumpur
  clock trick, and what the golden file pins.
- [[Glossary]] — short definitions for the terms the rest of the wiki uses without stopping.

## Credits and standing

This is an unofficial project with no affiliation to Prasarana, Rapid Rail or Rapid KL, and it uses
none of their logos or branding.

- Timetable and network data: the GTFS Static feed published by Prasarana through Malaysia's open
  data API, `https://api.data.gov.my/gtfs-static/prasarana?category=rapid-rail-kl`. Only the
  official API is used.
- Map tiles: [OpenFreeMap](https://openfreemap.org), built from [OpenStreetMap](https://www.openstreetmap.org/copyright) data.
