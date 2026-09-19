# Architecture

This is the tour: how a published timetable becomes a train moving on a map, and why the code is
cut into the three pieces it is. It assumes you know a little JavaScript and nothing else about the
project.

If you want "what was decided, and what lost", that lives in the repository under `docs/decisions/`.
The first record,
[0001. MapLibre v6, and importing network.json directly](https://github.com/tomatogoesrotten/kl_transit/blob/main/docs/decisions/0001-maplibre-v6-and-direct-json-import.md),
covers the map library version, how the data file reaches the browser, and why there is no
hand-written 3D buildings layer.

## The pipeline, end to end

```
data.gov.my                 GTFS zip, eight text files
        |
        |  scripts/build_network_json.py     (Python, run by hand today)
        v
data/network.json           8 lines with their paths, 187 stations, stop times, headways
        |
        |  import (Vite inlines it into the bundle: no fetch, no loading state)
        v
prepare(network)            once at startup: path vertices in metres, running distances,
        |                   headway windows expanded into departure seconds
        v
activeTrains(prepared, nowSec, svcToday, svcYesterday)
        |                   which trains are running now, and how far along each one is
        v
pointAt(line, alongMetres, reversed)
        |                   metres along the track -> { lon, lat, bearingDeg }
        v
deck.gl layers over MapLibre          <-- planned, Milestones 3 and 4
```

Everything except the last step exists and is tested today. The last step does not:
`src/map/MapView.tsx` currently creates the MapLibre map and nothing else, and deck.gl is not yet a
dependency of the project.

### 1. The Python step, run by hand

`scripts/build_network_json.py` reads the eight GTFS text files and writes one compact JSON file.
It is a separate, occasional step rather than part of the app, because the feed changes far less
often than the code does, and because the work it does is awkward in a browser:

- It keeps one track shape per line. The feed's direction-1 shape is the exact reverse of its
  direction-0 shape, so storing both would double the file for nothing.
- It simplifies each shape with Douglas-Peucker at a 2 m tolerance. That takes the Kelana Jaya line
  from 682 vertices to 394, and the whole file to about 80 KB.
- It works out **metres along the track** for every station, by projecting the station's coordinate
  onto its line's path. This feed has no `shape_dist_traveled`, and without that number there is
  nowhere to put a station or a train.
- It tidies the ALL-CAPS station names into something readable, and splits the sponsor suffix off
  the short name.

Run it with `python scripts/build_network_json.py data/gtfs data/network.json`. Milestone 7 will put
it on a daily GitHub Actions schedule. `data/network.json` is generated output, and is never edited
by hand.

### 2. The data file reaching the browser

`data/network.json` is imported as an ES module, so Vite inlines it into the bundle and TypeScript
checks it against the interfaces in `src/sim/types.ts`. A malformed data file breaks `npm run build`
rather than someone's browser. `src/network.test.ts` checks the shape at runtime as well. There is
no `fetch`, no loading spinner, no error path, and no second copy in `public/` to drift out of date.

### 3. `prepare()`, once at startup

`prepare()` turns the file into the form the simulation wants to work in. Two things happen.

Each line's path, stored as `[lon, lat]` pairs, becomes flat metre coordinates (`xs` east, `zs`
south) with a running distance along the line (`cum`). Doing this once means every later position
lookup is a binary search and a little arithmetic, rather than a walk down the whole path.

Each direction's headway windows — "a train every 180 seconds from 06:00 to 09:00" — are expanded
into an explicit, sorted list of departure seconds, one list per day type. The Ampang line's weekday
direction 0 becomes 249 departures; on a Saturday, 209.

`prepare()` returns a new object rather than adding fields to the one it is given, because
`data/network.json` is a module import and every caller shares the same object.

### 4. `activeTrains()`, once per frame

Given the prepared network and the number of seconds since Kuala Lumpur midnight, `activeTrains()`
returns every train that should be running: which line and direction it belongs to, how many metres
along the track it is, whether it is standing at a platform, which stop it is at or heading for, and
how many seconds until that happens. At the weekday morning peak that is 196 trains. At 03:00 it is
none, because nothing is scheduled.

### 5. `pointAt()`, once per train per frame

`pointAt()` takes "4,312 metres along the Kelana Jaya line, running backwards" and returns
`{ lon, lat, bearingDeg }`: a place on the map, and a compass heading to point a train model along.

[[Simulation]] explains all three of these in detail, with the code.

### 6. Drawing, planned

Milestone 3 adds deck.gl over MapLibre through `MapboxOverlay` in interleaved mode, so layers sit
among the 3D buildings instead of floating above them, and draws the lines and the stations.
Milestone 4 adds the animation loop and the trains. Neither exists yet.

## Why the code is split into three folders

```
src/sim/   pure TypeScript. Timetable in, train positions out.
src/map/   MapLibre and deck.gl. Owns the animation loop and the layers.
src/ui/    React components: clock, time controls, line list, cards.   (not written yet)
```

### `src/sim` is pure, and time is always an argument

Nothing in `src/sim` touches the DOM or the map, and nothing in it calls `Date.now()`. If a function
needs to know what time it is, the caller passes the time in.

That single rule is what makes the simulation testable. "Where are the trains at 08:00 on a
weekday?" becomes an ordinary function call with ordinary arguments, so the answer can be compared
against a recorded file without mocking a clock, freezing time, or only passing when the test
happens to run in the morning. `src/sim/golden.test.ts` does exactly that comparison, and
`src/sim/purity.test.ts` guards the rule itself.

It also keeps the awkward parts in one place. Kuala Lumpur is UTC+8 all year, and the app must show
KL time whether the viewer is in Petaling Jaya or in Peru. If `src/sim` read the browser's clock,
that rule would be scattered through the codebase; instead it is computed once, explicitly, in
`src/sim/clock.ts`.

### `src/map` owns the frame loop, and React stays out of it

Trains move every frame, sixty times a second. React's job is to re-render when state changes, and
calling `setState` sixty times a second would make React re-render sixty times a second for no
benefit — the quickest way to turn a smooth animation into a stuttering one.

So the animation loop lives in `src/map` and pushes new data straight into deck.gl with
`overlay.setProps`. React state is kept for the things a person changes: which train is selected,
how fast the clock is running, which lines are visible. Those change a few times a minute, which is
what React is good at.

This is also the first thing to check if trains ever stutter: is something calling `setState` inside
the frame loop?

### Conventions that hold everywhere

- Coordinates are `[lon, lat]`, in that order, because that is what GeoJSON, MapLibre and deck.gl
  all use.
- Distances are metres, times are seconds, angles are degrees.
- A bearing is a compass bearing: 0 is north, 90 is east, increasing clockwise, always in the range
  0 to 360.
- Any change to `src/sim` comes with a test.

## What is deliberately not here

There is no server, no database and no API of our own. Version 1 is a static site: some JavaScript,
some CSS and one JSON file, served from anywhere. That holds for as long as the only data source is
a timetable that changes at most once a day. Live buses, in a later version, will need a small proxy
to fetch and decode the GTFS-Realtime protobuf, and that is the point at which this stops being
purely static — which is a good reason to finish and deploy version 1 first.
