# Glossary

Terms the rest of this wiki uses without stopping to explain. In rough order of how early you meet
them.

## The data

**GTFS** — General Transit Feed Specification. The standard format for publishing a public transport
timetable: a zip of plain text CSV files with fixed names, such as `routes.txt`, `stops.txt` and
`stop_times.txt`. GTFS Static is the timetable; GTFS-Realtime is a separate live feed of actual
vehicle positions. This project uses GTFS Static, because Rapid Rail publishes no GTFS-Realtime feed
for its rail lines.

**Headway** — the gap between one train and the next on the same line and direction. A three-minute
headway means a train every three minutes. In GTFS it lives in `frequencies.txt` as
`headway_secs`, attached to a time window. See [[Data Feed]] for why this feed is built entirely on
headways.

**Dwell** — the time a train spends standing at a platform with its doors open, between arriving and
departing. In GTFS it is the difference between a stop's `arrival_time` and its `departure_time`.
The Ampang line dwells a uniform 18 seconds at every stop.

**Service day** — a transit day rather than a calendar day. It starts in the early morning and runs
past midnight, so times can legitimately read `24:30:00` or later. A train at 00:30 belongs to the
previous service day.

**Day type** — which timetable applies. This feed uses three: `MonFri`, `Sat` and `Sun`. There is no
`calendar_dates.txt`, so public holidays get whichever day type their weekday implies.

**Direction 0 / direction 1** — GTFS's way of labelling the two directions of a route. The numbers
have no inherent meaning; they are just "one way" and "the other way", and which is which is the
publisher's choice. Here, direction 1 is the exact reverse of direction 0.

**Shape** — the line a vehicle follows on the ground, as an ordered list of coordinates in
`shapes.txt`. Distinct from the list of stops: the shape is where the rails go, the stops are where
the train halts.

**Template trip** — not a GTFS term, but the right description for this feed. Instead of listing
every trip of the day, `stop_times.txt` holds one representative trip per line, direction and day
type, and `frequencies.txt` says how often it repeats. Forty-eight template trips stand in for a few
thousand real ones.

**Interchange** — a station where two or more lines meet. In this feed there is no grouping: each
line has its own stop id for the same place, so KL Sentral is `KJ15` and `MR1`, and Titiwangsa is
four separate stops.

## The network

**LRT** — Light Rail Transit. Here, the Ampang, Sri Petaling, Kelana Jaya and Shah Alam lines:
mostly elevated metro, with underground sections through the city centre.

**MRT** — Mass Rapid Transit. The Kajang and Putrajaya lines. Heavier and newer than the LRT, with
long underground sections through the city centre.

**Monorail** — the KL Monorail, a single elevated line of 11 stations through the city centre,
running on a concrete beam rather than rails.

**BRT** — Bus Rapid Transit. BRT Sunway is a 5 km elevated busway with seven stops. It is buses, not
trains, but it runs on its own dedicated guideway to a fixed timetable, so the feed publishes it
alongside the rail lines and this app draws it the same way.

## The drawing

**MapLibre GL JS** — the open-source map library that renders the base map: streets, labels,
buildings, and the tilt, rotate and zoom controls. A fork of Mapbox GL JS from before Mapbox changed
its licence. This project uses v6.

**deck.gl** — a WebGL layer library for drawing large amounts of data over a map. It handles the
lines, the station markers and the trains, works directly in longitude and latitude, and has click
and hover picking built in. Used through `MapboxOverlay` in interleaved mode, so its layers sort
correctly against MapLibre's 3D buildings rather than floating over them. Not yet installed:
Milestone 3.

**Equirectangular projection** — the simplest way to flatten a piece of the globe: treat longitude
and latitude as if they were straight x and y axes, and scale each by how many metres a degree is
worth at your chosen latitude. It distorts badly over a continent and almost not at all over a city.
This project uses one centred on `3.12 N, 101.62 E`, so that distances along a track can be added up
as plain Euclidean distances in metres.

**Compass bearing** — a direction as an angle: 0 is north, 90 east, 180 south, 270 west, increasing
clockwise. Not the same as the mathematical convention, where angles start at east and increase
anticlockwise. Every bearing in this project is a compass bearing in the range 0 to 360.

## The practice

**Golden file** — a recorded set of expected outputs, kept in the repository and compared against on
every test run. `reference/sim-golden.json` holds the prototype's train positions for seven moments
in time, and the ported TypeScript has to reproduce them exactly. Its value is in catching changes
nobody meant to make; its limitation is that it is pinned to one snapshot of the feed, so refreshing
the timetable will legitimately break it. See [[Simulation]].

**ADR** — Architecture Decision Record. A short numbered document recording one decision, the real
alternatives, and what following it costs. They live in `docs/decisions/` in the repository rather
than here, because they are pinned to the state of the code when they were written and are never
rewritten — a decision that is later reversed gets a new record, not an edit.

**OpenSpec** — the workflow this project uses for planning. Before code is written, a change gets a
proposal, a spec, a design note and a task list under `openspec/changes/`, which is something to
argue with before an afternoon is spent building the wrong thing. Work in flight lives there; once
it ships it is archived.
