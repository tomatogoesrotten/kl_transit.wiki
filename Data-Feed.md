# Data Feed

Everything KL Rail knows comes from one file: the GTFS Static zip that Prasarana publishes through
Malaysia's open data API, at
`https://api.data.gov.my/gtfs-static/prasarana?category=rapid-rail-kl`.

GTFS is a well-specified format, and this feed follows it. But every real feed has habits of its
own, and those habits are what break naive code. This page is the list. It was written by reading
the snapshot in `data/gtfs/` rather than by trusting any document, and each claim below says whether
it was checked against the files.

The snapshot this page describes contains eight files — `agency.txt`, `calendar.txt`,
`frequencies.txt`, `routes.txt`, `shapes.txt`, `stop_times.txt`, `stops.txt`, `trips.txt` — covering
8 lines, 187 stops and 48 trips.

## The big one: this is a headway feed, not a schedule

Most GTFS feeds list every trip a vehicle makes. This one does not. It lists **one template trip per
line, per direction, per day type**, and then says how often that template repeats.

- `trips.txt` holds exactly 48 trips: 8 lines × 2 directions × 3 day types, with no duplicates.
  *Checked.*
- `stop_times.txt` holds stop times for all 48 and no more. *Checked.*
- `frequencies.txt` says, for each of those 48 trips, "between this time and that time, a train
  every N seconds". For example `AGL_MonFri_0` has four windows: every 180 s from 06:00 to 09:00,
  every 300 s to 17:00, every 180 s to 19:00, every 300 s to 23:25. *Checked.*

Headways in the snapshot run from 180 s to 840 s. `frequencies.txt` has no `exact_times` column, so
the GTFS default applies and the times are frequency-based rather than an exact schedule.

**Consequence for the code.** There is no list of trains to read. You have to make one, by walking
each headway window and generating a departure every N seconds. `prepare()` in `src/sim/prepare.ts`
does this once at startup. A window is treated as end-exclusive: a window `[06:00, 09:00, 180]`
produces a train at 08:57 but not at 09:00, because the next window starts there and produces its
own.

### The three day-type templates are identical

The `MonFri`, `Sat` and `Sun` stop-time templates are **byte-for-byte the same** for all 16 line and
direction pairs — same stops, same arrival times, same departure times. Only the headways differ,
and those differ for all 16 pairs. *Both checked.*

So a Saturday train takes exactly as long to run the Ampang line as a weekday train; there are
simply fewer of them. On the Ampang line, weekdays have four headway windows with peaks at 3
minutes, while Saturday and Sunday are a flat 5 minutes from 06:00 to 23:25.

`calendar.txt` defines eight service ids, but `trips.txt` uses only three: `MonFri`, `Sat`, `Sun`.
The other five (`SatSun`, `MonThu`, `Fri`, `weekday`, `weekend`) are unreferenced. *Checked.*

## Service days run past midnight

18 of the headway windows end at `24:00:00`, which in GTFS means midnight at the end of the service
day, not the start of it. *Checked.*

The longest template trip is `KJL_MonFri_1`, the Kelana Jaya line in direction 1, at 5,906 seconds —
a little over 98 minutes. *Checked.* A train that leaves at 23:59 is therefore still running at
about 01:37 the next morning.

**Consequence for the code.** A train on screen at 00:30 on Sunday is almost certainly running on
*Saturday's* timetable. Looking up only today's departures would show an empty network in the small
hours. `activeTrains()` makes two passes, one over today's departure list and one over yesterday's
shifted forward by 86,400 seconds, and `klNow()` returns both day types for this reason.

The golden test case named "Sunday 00:40, only trains left over from the Saturday timetable" exists
to pin this: 14 trains, all of them inherited from Saturday.

## Direction 1 is direction 0 reversed

Every line has two shapes, `shp_XX_0` and `shp_XX_1`, and for all eight lines the direction-1 vertex
list is the exact reverse of the direction-0 list, to the last decimal place. *Checked, by comparing
the vertex sequences.*

**Consequence for the code.** `data/network.json` stores one `path` per line. A direction carries a
`reversed` flag instead, and `pointAt()` measures from the far end when it is set. This halves the
geometry in the file and, more usefully, means both directions of a line share one set of distance
measurements.

## There is no `shape_dist_traveled`

`shapes.txt` has four columns: `shape_id`, `shape_pt_lon`, `shape_pt_lat`, `shape_pt_sequence`.
There is no distance column anywhere in the feed. *Checked.*

That is a problem, because the whole simulation is built on "how many metres along the line is
this?" — for stations as well as trains. So `scripts/build_network_json.py` computes it: for each
station, it finds the nearest point on the line's path and records the distance along the path to
that point, as `at` in `network.json`.

The projection is constrained to move forward: each station must project at or after the previous
one. Without that, two stations close together on a line that doubles back can come out in the wrong
order.

### Stations do not sit on the track

Once projected, the gap between a station's published coordinate and the track can be substantial.
Measured from the shipped `network.json`:

| Line | Worst station-to-track gap |
|---|---|
| Kelana Jaya | 105.3 m, at KJ37 Putra Heights |
| BRT Sunway | 71.3 m, at BRT7 |
| Shah Alam | 44.3 m, at SA26 |
| Putrajaya | 37.5 m, at PY24 |
| Sri Petaling | 34.3 m, at SP20 |
| Kajang | 34.0 m, at KG20 |
| Ampang | 33.1 m, at AG18 |
| Monorail | 18.1 m, at MR4 |

*Checked, by re-projecting every station in `network.json` onto its line's path.*

**Consequence for the code.** Draw a station at its projected point on the track, not at its raw
`stop_lat` / `stop_lon`. Otherwise a train stops at a platform floating a hundred metres off the
rails, which looks like a bug in the simulation when it is really a property of the data.

## `stops.txt` has been through something

The file has ten columns: `stop_id`, `stop_name`, `stop_lat`, `stop_lon`, `category`, `route_id`,
`geometry`, `isOKU`, `status`, `search`. Four of those are not GTFS at all. *Checked.*

- **`geometry` is junk.** All 187 rows contain the literal string `[object Object]` — a JavaScript
  object stringified by accident somewhere upstream. *Checked: there is exactly one distinct value
  in the column.* Ignore it entirely.
- **`route_id` here disagrees with `routes.txt`.** `stops.txt` labels the Kajang line's 29 stops
  `MRT`, while `routes.txt` calls that route `KGL`. `stops.txt` also uses `MR` for the monorail
  where `routes.txt` uses the category `MRL`. *Checked.*
- **Names are ALL CAPS.** `LRT AMPANG`, `KL SENTRAL`, `DATO' MENTERI`. The build script title-cases
  them, with a list of exceptions so that `KL`, `KLCC`, `PWTC`, `UiTM` and similar survive.
- **Six names carry a sponsor after " - ".** `AG6 BANDARAYA - UOB`, `SP6 BANDARAYA - UOB`,
  `KJ15 KL SENTRAL - REDONE`, `KJ16 BANGSAR - BANK RAKYAT`,
  `KJ11 KAMPUNG BARU - CBP COOPBANK PERTAMA`, `SA12 DATO' MENTERI - SA SENTRAL`.
  *Checked: exactly six.* The build script keeps both, as `name`
  (before the dash) and `full` (the whole thing).

### There are three different naming schemes for the same eight lines

This is the quirk most likely to waste an afternoon. The same line is called three different things
depending on which file you are in:

| Line | `routes.txt` `route_id` | `stops.txt` `route_id` | `stop_times.txt` `route_id` | shape id |
|---|---|---|---|---|
| Ampang | `AG` | `AG` | `AGL` | `shp_AG_*` |
| Kelana Jaya | `KJ` | `KJ` | `KJL` | `shp_KJ_*` |
| Sri Petaling | `PH` | `PH` | `SPL` | `shp_PH_*` |
| Kajang | `KGL` | `MRT` | `KGL` | `shp_MRT_*` |
| Putrajaya | `PYL` | `PYL` | `PYL` | `shp_PYL_*` |
| Monorail | `MR` | `MR` | `MRL` | `shp_MR_*` |
| BRT Sunway | `BRT` | `BRT` | `BRT` | `shp_BRT_*` |
| Shah Alam | `SA` | `SA` | `SAL` | `shp_SA_*` |

*Checked, from all four sources.* Note also that the Sri Petaling line is route `PH` but its stop
ids begin `SP`.

**Consequence for the code.** Work out which stops belong to which line through the timetable —
`trips.txt` to `stop_times.txt` to `stop_id` — and never through `stops.route_id`. The build script
does this, and only uses `stops.txt` afterwards to look up a name and a coordinate.

## Interchanges are separate stops, one per line

There is no parent-station grouping in this feed. A station served by two lines appears twice, with
a different `stop_id` each time, at slightly different coordinates.

21 station names are shared by more than one `stop_id`. *Checked.* Some examples:

- KL Sentral is `KJ15` and `MR1`.
- Titiwangsa is four stops: `AG3`, `SP3`, `PY17` and `MR11`.
- Chan Sow Lin, Hang Tuah and Masjid Jamek are three each.

**Consequence for the code.** Version 1 draws every stop as its own marker, so interchanges appear
as a small cluster of rings. Merging them into one station marker is listed in `GUIDE.md` as work
for after version 1, and it is genuinely fiddly: you need a rule for which coordinate wins and how
departures from several platforms are shown together.

## Ampang and Sri Petaling share eleven stations of track

`AG1` to `AG11` and `SP1` to `SP11` carry the same eleven station names, from Sentul Timur through
Titiwangsa, PWTC, Masjid Jamek and Hang Tuah down to Chan Sow Lin. *Checked.*

That reflects reality: the two lines run over the same rails along that stretch and diverge at Chan
Sow Lin. In the feed they are two independent routes with two independent shapes, so their paths lie
on top of each other and their trains will overlap on the map. Offsetting them is on the list for
after version 1.

## Things the feed cannot tell you

Two facts the app needs are simply not in the data, and are applied from outside it.

**Trains keep left.** Malaysia drives and runs its railways on the left, so the two directions of a
line use different tracks, about a carriage-width apart. The feed has one shape per line and no
track information at all, so this cannot be derived from it — it is a fact about Malaysia, applied
by the renderer as a small sideways offset to the left of each train's direction of travel. Without
it, both directions sit exactly on top of each other. *Not verifiable from the feed; stated here as
context for why the offset exists.*

**Where trains actually start.** Every one of the 48 headway definitions has its first window
beginning at `6:00:00`. *Checked: all 48.* So in the simulation, the entire network's first train in
every direction leaves a terminal at exactly 06:00, and the rest of each line is empty until those
first trains work their way along it.

Real operations do not look like that: trains enter service from depots at various points along each
line, so the morning builds up faster than the timetable implies. Roughly 06:00 to 07:30 will
therefore look emptier on the map than the real system does. That is the feed being simplified, not
the simulation being wrong, and the honest thing is to say so in the interface rather than to invent
trains that fill the gap.

## Calendar and validity

- There is **no `calendar_dates.txt`** in the snapshot, so there are no service exceptions of any
  kind. *Checked: the file is not present.* Public holidays run an ordinary timetable in this
  simulation. Hari Raya, Deepavali and Chinese New Year are all treated as ordinary weekdays or
  weekends, which is wrong in reality and cannot be fixed from this data.
- The three service ids actually in use — `MonFri`, `Sat`, `Sun` — run from `20190101` to
  `20261231`. *Checked.* After 31 December 2026, a feed that has not been renewed defines no service
  at all. Worth a calendar reminder.
- Two service ids in `calendar.txt`, `weekday` and `weekend`, end earlier, on `20260331`. *Checked.*
  No trip references them, so this does not matter today, but it is worth knowing that
  "`calendar.txt` ends 2026-12-31" is true of the ids in use rather than of the whole file.
- Every route in `routes.txt` has `status` `valid`, and every stop in `stops.txt` does too.
  *Checked.* The eight valid lines currently include the LRT Shah Alam Line and BRT Sunway, so both
  are drawn. Which lines the feed marks valid is the feed's decision, and the app follows it rather
  than keeping its own list.

## Lines in the current snapshot

| `route_id` | Name | Mode | Colour | Stops | Path length |
|---|---|---|---|---|---|
| `AG` | LRT Ampang Line | LRT | `#E57200` | 18 | 14.9 km |
| `KJ` | LRT Kelana Jaya Line | LRT | `#D50032` | 37 | 45.6 km |
| `PH` | LRT Sri Petaling Line | LRT | `#76232F` | 29 | 37.3 km |
| `KGL` | MRT Kajang Line | MRT | `#047940` | 29 | 51.3 km |
| `PYL` | MRT Putrajaya Line | MRT | `#FFCD00` | 36 | 56.9 km |
| `MR` | KL Monorail Line | MRL | `#84BD00` | 11 | 8.6 km |
| `BRT` | BRT Sunway Line | BRT | `#115740` | 7 | 5.1 km |
| `SA` | LRT Shah Alam Line | LRT | `#00A9E0` | 20 | 37.4 km |

*Checked, from `routes.txt` and the generated `network.json`.* The "mode" column comes from
`category`, a non-standard column in `routes.txt`, because the standard `route_type` is `1` for
seven of the eight lines and does not separate the monorail from the BRT usefully.

## Rules of thumb

- Trust `routes.txt` and the timetable chain. Distrust `stops.route_id`, `geometry`, and any
  assumption that an id means the same thing in two files.
- Anything you derive from the feed — distances along the track, station projections, the list of
  departures — is derived, and should be recomputed when the feed is refreshed rather than kept.
- When the feed and reality disagree, the feed wins on screen and the interface says so. Do not
  patch the data to make the map look right.

## Credits

Data published by Prasarana Malaysia Berhad through Malaysia's open data API at data.gov.my. This is
an unofficial project with no affiliation to Prasarana, Rapid Rail or Rapid KL. Only the official
API is used; operator websites and private endpoints are not scraped.
