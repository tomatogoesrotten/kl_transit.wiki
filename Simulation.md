# Simulation

This page explains the maths in `src/sim/`, properly rather than in passing. It is the heart of the
project: everything else is drawing.

The whole module is pure. No function in it reads the clock, touches the DOM or knows the map
exists. Time comes in as an argument, positions go out as numbers. That is why all of this can be
checked against a recorded file instead of by squinting at the screen.

This page explains how the code works. The *decisions* taken while writing it — why bearings are
computed in metre space, why `pointAt` returns longitude and latitude, why `prepare` copies rather
than mutates, why distances stay Euclidean, and why one known bug was kept — are recorded once, in
[0002. Conventions fixed by the simulation port](https://github.com/tomatogoesrotten/kl_transit/blob/main/docs/decisions/0002-sim-port-conventions.md),
and are not repeated here.

Four questions, in order:

1. Given a train that left N seconds ago, where is it along the line? — `progress()`
2. Which trains are running at all right now? — `activeTrains()`
3. Given metres along a line, where is that on the map and which way is it facing? — `pointAt()`
4. What time is it in Kuala Lumpur? — `klNow()`

## 1. `progress()`: how far along, and doing what

A train's whole identity, as far as the simulation is concerned, is "it is running the direction-0
template of the Ampang line, and it left 847 seconds ago". `progress()` turns that offset into a
position and a status.

The direction's `stops` array has, for each stop, `arr` and `dep` in seconds since the trip started,
and `at` in metres along the line's path. For `AGL_MonFri_0`, stop 0 is `{ arr: 0, dep: 18 }`, stop
1 is `{ arr: 123, dep: 141 }`, and so on — a uniform 18-second dwell on that line.

First, find which stop the train has not yet left:

```ts
const s = dir.stops
let i = 0
while (i < s.length && offset >= s[i].dep) i++
if (i >= s.length) return null // trip finished
```

A linear scan, not a binary search. These arrays are between 7 and 37 entries long, and the scan is
easier to read.

Returning `null` matters: it is how a train disappears at the end of its run. `activeTrains()` drops
anything that returns `null`.

Next, is it standing at a platform?

```ts
if (i === 0 || offset >= s[i].arr) {
  return { at: s[i].at, dwelling: true, stop: i, secs: s[i].dep - offset }
}
```

If `offset` has passed stop `i`'s arrival time but not its departure time, the train is sitting at
stop `i` with its doors open. It stays at that stop's exact position, and `secs` counts down to
departure. The `i === 0` case is the train still waiting at its origin terminal, before it has
pulled away at all.

Otherwise it is between two stops:

```ts
const a = s[i - 1]
const b = s[i]
const run = b.arr - a.dep
if (run <= 0) return { at: b.at, dwelling: true, stop: i, secs: b.dep - offset }
const f = (offset - a.dep) / run
const eased = f * f * (3 - 2 * f)
return { at: a.at + (b.at - a.at) * eased, dwelling: false, stop: i, secs: b.arr - offset }
```

`f` is the fraction of the run completed: 0 the instant the train leaves `a`, 1 the instant it
reaches `b`. If you used `f` directly, the train would appear at a constant speed and then change
velocity instantly at each end — leaving the platform at full speed and hitting the next one at full
speed. Real trains accelerate and brake.

### The smoothstep, `f * f * (3 - 2 * f)`

This is the cubic known as smoothstep. It maps 0 to 0 and 1 to 1, but its derivative — the speed —
is zero at both ends and highest in the middle. Written out:

| `f` | `eased` | What you see |
|---|---|---|
| 0.00 | 0.000 | stopped at the platform |
| 0.25 | 0.156 | pulling away, still slow |
| 0.50 | 0.500 | halfway, at maximum speed |
| 0.75 | 0.844 | braking |
| 1.00 | 1.000 | stopped at the next platform |

Two things are worth being clear about. It is cosmetic, not physical: real acceleration is not a
cubic, and this curve has no idea what a train weighs. And the arrival time is unaffected, because
smoothstep is exactly 1 at `f = 1` — the train is still at stop `b` at exactly `b.arr`. All the
easing changes is where the train appears *between* two timetabled points, which the timetable has
no opinion about anyway.

The `run <= 0` guard is for a run scheduled to take no time at all. Dividing by zero would give
`NaN`, which propagates silently through every later calculation and puts the train nowhere. Calling
it arrived is the honest answer.

`secs` means two different things depending on `dwelling`: seconds until departure when stopped,
seconds until arrival when moving. That is what a station board would tell you in each case.

## 2. `activeTrains()`: which trains exist

`progress()` handles one train. `activeTrains()` works out which trains there are.

Remember from [[Data Feed]] that the feed contains no list of trains — only "a train every 180
seconds from 06:00 to 09:00". `prepare()` has already expanded those windows into a sorted array of
departure seconds per direction and day type:

```ts
function expand(windows: HeadwayWindow[]): number[] {
  const deps: number[] = []
  for (const [start, end, headway] of windows) {
    for (let t = start; t < end; t += headway) deps.push(t)
  }
  return deps
}
```

`t < end`, not `t <= end`: the windows abut, so a train exactly at the boundary belongs to the next
window, which will generate it. Getting this wrong gives a duplicated train every time the headway
changes.

### Finding the handful that are running

The Ampang line has 249 weekday departures in one direction. Across the network that is a few
thousand, and at any one moment maybe 200 are on the tracks. Checking all of them every frame would
work, but there is no need — the departures are sorted, so a binary search finds the start of the
relevant slice:

```ts
for (let k = lowerBound(deps, t - dir.duration); k < deps.length && deps[k] <= t; k++) {
  const p = progress(dir, t - deps[k])
  if (!p) continue
  out.push({ ...p, line, dir, dep: deps[k], id: `${line.id}${dir.dir}${svc}${shift}_${k}` })
}
```

`dir.duration` is how long the whole trip takes, so any train that left more than `duration` seconds
ago has finished. `lowerBound(deps, t - dir.duration)` is the first departure recent enough to still
be running, and the loop stops at the first departure that has not happened yet. That is the exact
window of live trains, found in a handful of comparisons.

The `id` is built from line, direction, day type, which pass it came from, and the index. It is
stable across frames, which is what lets deck.gl animate a train rather than redraw a different one
in its place, and what lets a selected train stay selected.

### Two passes: today and yesterday

Headway windows can end at `24:00:00`, and the longest trip in this feed takes 98 minutes, so a
train that left at 23:59 is still moving at 01:37. At 00:40 on a Sunday, every train on the network
is running Saturday's timetable.

```ts
const passes: [DayType, number][] = [
  [svcToday, 0],
  [svcYesterday, DAY],
]
```

The second pass adds `DAY` (86,400) to the current time before searching. A departure at 23:00
yesterday is 82,800 in yesterday's numbering; at 00:40 today, `nowSec` is 2,400, and `2400 + 86400 =
88800` is 6,000 seconds after that departure. The arithmetic works out without any date handling at
all, because both numbers are just seconds within one service day.

The order of the output is fixed and deliberate: lines in file order, direction 0 then 1, today's
departures then yesterday's, each ascending. The golden file pins that order, so a change to it is a
change someone has to make on purpose.

## 3. `pointAt()`: metres to a place on the map

`progress()` gives metres along a line. `pointAt()` turns that into `{ lon, lat, bearingDeg }`.

### The flat projection

`prepare()` has already converted every path vertex into local metres:

```ts
xs[i] = (line.path[i][0] - origin.lon) * origin.kx
zs[i] = -(line.path[i][1] - origin.lat) * origin.ky
```

This is an equirectangular projection about a fixed origin — `3.12 N, 101.62 E`, roughly the middle
of the network. `kx` is metres per degree of longitude at that latitude
(`cos(3.12°) × 111320 ≈ 111155`), and `ky` is metres per degree of latitude (110574). `x` runs east
and `z` runs south, which is why `z` carries a minus sign.

It is the simplest projection there is, and over an area 60 km across it is accurate to well within
a metre — far better than the station coordinates themselves, which are off the track by up to 105
metres. Something like a Web Mercator or a proper geodesic calculation would be more correct over a
continent and would buy nothing here.

Working in metres is what makes the rest easy. Once every vertex is a pair of metre coordinates,
`prepare()` can add up plain Euclidean distances:

```ts
cum[i] = cum[i - 1] + Math.hypot(xs[i] - xs[i - 1], zs[i] - zs[i - 1])
```

Doing that in degrees would be meaningless, because a degree of longitude and a degree of latitude
are different distances. Doing it with a great-circle formula would be correct but slow, and would
disagree with the flat version by less than the rounding already in the data.

### Finding the point

```ts
const d = Math.max(0, Math.min(line.total, reversed ? line.total - at : at))
```

`reversed` measures from the far end, which is how one stored path serves both directions. The clamp
means asking for a point past either end gives you the terminal rather than an extrapolated position
off the end of the line.

Then a binary search over `cum` for the segment containing `d`, and a linear interpolation within
it. One detail deserves its comment in the source:

```ts
const seg = line.cum[hi] - line.cum[lo] || 1
```

`|| 1` rather than `?? 1`. A duplicate vertex in the path gives a zero-length segment; `?? 1` only
catches `null` and `undefined`, so it would let a zero through and the division would produce `NaN`.

### Why the bearing must come from metres

The bearing is the one place where the projection genuinely matters:

```ts
const tx = (sign * dx) / seg
const tz = (sign * dz) / seg
bearingDeg: ((Math.atan2(tx, -tz) * 180) / Math.PI + 360) % 360
```

`dx` and `dz` are the segment's direction in metres. `tx` is the eastward component, `-tz` the
northward one, so `atan2(east, north)` is a compass bearing: 0 north, 90 east, increasing clockwise.
The `+ 360) % 360` folds `atan2`'s negative results into the 0-to-360 range.

Take the bearing from longitude and latitude differences instead, and every angle is wrong. At this
latitude a degree of longitude is about 111,155 m and a degree of latitude about 110,574 m — close,
but not equal. A track running exactly north-east on the ground would come out at about 44.85
degrees rather than 45, and the error depends on the ratio of the two scales, not on how far you
have travelled. Small, but systematic, and it would tilt every
train on the map by the same amount in the same direction: exactly the kind of error that looks like
"the models are slightly off" rather than like a bug.

`sign` flips the tangent for a reversed direction, so a train running the other way points the other
way. There is a test for this: the same point on the line, read in both directions, gives bearings
exactly 180 degrees apart.

## 4. The Kuala Lumpur clock

Kuala Lumpur is UTC+8 all year, with no daylight saving — one of the few time zone problems with a
clean answer. But the app must show KL time regardless of where the viewer is, and JavaScript's
`Date` has no way to ask for "the wall clock in a particular zone" without either `Intl` gymnastics
or a date library.

The trick is one line:

```ts
const k = new Date(epochMs + KL_OFFSET_MS)
const dow = k.getUTCDay()
```

Shift the timestamp forward by eight hours, then read only the `getUTC*` fields. Because
`getUTCHours()` and friends ignore the host's zone entirely, and the instant has been moved forward
by exactly KL's offset, the UTC fields of the shifted date read as KL's wall clock. It works
identically on a machine in Kuala Lumpur, in London, or in Denver, with no dependency.

**The shifted `Date` is a lie about every other thing.** `k.getHours()` would add the host's own
offset on top of the eight hours already added. `k.toISOString()` would claim a time that is not the
UTC time of that instant. `k.toLocaleDateString()` would be wrong twice over. So the object never
leaves the function: `klNow()` returns plain numbers.

```ts
return {
  year: k.getUTCFullYear(),
  month: k.getUTCMonth() + 1,
  day: k.getUTCDate(),
  dow,
  sec: k.getUTCHours() * 3600 + k.getUTCMinutes() * 60 + k.getUTCSeconds() + k.getUTCMilliseconds() / 1000,
  today: override === 'auto' ? svcOf(dow) : override,
  yesterday: override === 'auto' ? svcOf((dow + 6) % 7) : override,
}
```

`sec` keeps the milliseconds as a fraction, because the animation runs at 60 frames a second and a
whole-second clock would make trains move in visible jerks. There is a golden case at
`nowSec = 64770.5` to keep fractional seconds working.

`today` and `yesterday` are both returned because of the trips-past-midnight problem. `(dow + 6) % 7`
is yesterday's day of the week without any date arithmetic. When someone overrides the day type in
the interface, both are forced to the same value, so an overridden Saturday does not quietly inherit
Friday's leftovers.

`setTimeOfDay()` is the same trick backwards — round the shifted timestamp down to KL midnight, add
the seconds, shift back — and is how the time slider will work without ever changing the date under
the user's feet.

There is a test that sets `process.env.TZ` to `America/New_York` and checks the answer is unchanged.
It first asserts that the host really is somewhere other than UTC+8, because otherwise it would pass
for the wrong reason.

## The golden file

`reference/sim-golden.json` is the recorded output of the prototype's simulation for the exact
`data/network.json` that ships in the repository. `src/sim/golden.test.ts` reproduces it.

It pins seven cases, chosen to cover the awkward parts rather than the easy ones:

| Case | Time | What it catches |
|---|---|---|
| Weekday morning peak | 08:00 | 196 trains, 33 at platforms, and every train's exact position |
| Weekday midday | 13:00 | 125 trains — the off-peak headways |
| Saturday midday | 13:00 | 126 trains — the Saturday headways, on the identical template |
| Sunday 00:40 | 00:40 | 14 trains, all inherited from Saturday. The past-midnight logic |
| Weekday 03:00 | 03:00 | Zero trains. The empty case, which must not throw |
| Weekday 06:01 | 06:01 | 16 trains, exactly two per line. The 06:00 cold start |
| Weekday 17:59:30.5 | fractional | 184 trains. Sub-second times |

For the cases that list trains, each one is pinned to `alongMetres` at 0.1 m, `lon` and `lat` at six
decimal places, and `bearingDeg` at 0.1 degree. There is also a `nextDepartures` case: from Pasar
Seni (`KJ14`) on the Kelana Jaya line at 08:00, the next three departures are 77, 317 and 557
seconds away.

### What it is for, and what it is not

It is a port harness. Milestone 2 moved the simulation from a single-file prototype into typed
TypeScript, and the golden file is the evidence that the move changed nothing. It catches the
mistakes that are easy to make and hard to see: an off-by-one in the departure expansion, a sign
error in the bearing, a smoothstep applied to the wrong variable, a rounding difference.

It is **tied to this snapshot of the feed**. When the daily refresh in Milestone 7 pulls a new
timetable with different headways, every number in it becomes wrong — and that is correct behaviour,
not a regression. Prasarana changed the timetable; the simulation is faithfully reproducing the new
one.

The way to live with that is to keep the golden test pinned to a saved copy of `network.json` that
does not move, and to write the checks that run against the *fresh* feed as general rules instead:
every line has trains at 08:00 on a weekday, nothing runs at 03:00, no train goes implausibly fast,
station projections stay within a few hundred metres of the track. Those stay true across timetable
changes, and they are the ones that should fail a refresh loudly.

One trap in that last idea, worth knowing before the check is written. `GUIDE.md` suggests "no train
moves faster than 120 km/h" as a refresh rule. Measure that against the **timetabled average between
two stops** and the current feed's fastest run is 89.9 km/h, on the Sri Petaling line between `SP24`
and `SP25`: 1,747 metres in 70 seconds. Measure it against the **eased position on screen** and the
same run peaks at about 135 km/h, because smoothstep's maximum speed is 1.5 times the average. The
data is fine; the naive version of the check is not. Write it against the timetable, not against the
animation.

## One ported bug, left in on purpose

`nextDepartures()` carries a flaw over from the prototype: the yesterday pass runs first and shares
the same `out.length < count` quota, so in principle a full quota of leftovers could stop today's
departures from being considered at all. It does not bite on this feed, and the brief was to
reproduce the prototype exactly, so it was ported as written with a comment saying so rather than
quietly fixed. The reasoning, and what would have to change to fix it, is in
[ADR 0002](https://github.com/tomatogoesrotten/kl_transit/blob/main/docs/decisions/0002-sim-port-conventions.md)
under "The bug we chose to keep".
