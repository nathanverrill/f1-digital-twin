# The files a consumer reads

> F1 Digital Twin · © 2027 Nathan Verrill · github.com/nathanverrill/f1-digital-twin · BSD 3-Clause License · Unofficial: not affiliated with, endorsed by or supported by Formula 1, the FIA, any team or circuit, or Anthropic.

**Draft, awaiting approval.** Craft with Claude is the first consumer. Nothing here knows about it, or about any platform.

## A circuit

One folder per approved version. A new version is a new folder; an old one is never changed.

```
suzuka-2026-v1/
  circuit.json          start here: name, version, reference season, frame, and the checksum of every file below
  geography.geojson     the real place
  terrain.tif           ground heights, a GeoTIFF in metres
  season.geojson        how the 2026 event uses the place
  reservation.geojson   ground protected for vehicles and operations
  sources.json          where everything came from, and on what terms
  validation.md         what was checked, what was not, and how good it is
```

| Need | File | Required? |
|---|---|---|
| Describes the real place | `geography.geojson`, `terrain.tif` | yes |
| The applicable season's arrangement | `season.geojson` | yes, may be thin |
| Protected space | `reservation.geojson` | for building; not for replay |
| Provenance and usage restrictions | `sources.json` | yes |
| Fidelity, evidence, limits | `validation.md` | yes |
| What happened | a race package, its own download | for replay |

### Frame

GeoJSON is longitude and latitude (WGS 84), as its standard requires. `circuit.json` names the national metre grid the work was done in, for
anyone who needs metres, and what heights are measured from. **Every length, width and height is in metres.** Heights are properties, not
third coordinates.

### Every feature

| Property | Meaning |
|---|---|
| `id` | given once by hand, like `suzuka-barrier-041`. Never reused, never renumbered |
| `type` | from the short list below |
| `name`, `note` | plain words |
| `level` | 0 on the ground, 1 above, -1 below; only where things cross |
| `sources`, `as_of` | ids in `sources.json`; the date of the evidence, not of the work |
| `evidence` | `measured`, `mapped`, `traced`, `drawing`, `inferred` |
| `confidence`, `accuracy_m` | high, medium or low; empty accuracy means not measured |
| `by` | who made it: a person, a named agent or a script |

### Types

- **Geography:** `centreline`, `track_edge`, `track_surface`, `station` (a point every 10 m with height, gradient, widths and level), `pit_lane`,
  `pit_surface`, `kerb`, `runoff`, `escape_road`, `service_road`, `verge`, `apron`, `paved`, `barrier`, `bridge`, `tunnel`, `stand`, `building`, `structure`,
  `road`, `path`, `other_track`, `water`, `vegetation`, `landmark`, `corner`.
- **Season:** `timing_line`, `zone` (straight mode, overtaking, DRS), `light_panel`, `marshal_post`, `garage`, `grid_slot`, `pit_line`, `barrier_opening`,
  `paddock`, `temporary`. An item that uses a piece of ground names it: `"on": "suzuka-paved-007"`.
- **Reservation:** `racing_surface`, `pit_lane`, `garages`, `kerbs`, `runoff`, `escape_roads`, `trackside`, `service_roads`, `paddocks`, `transporters`,
  `support`, each with its `level`, and one `whole` per level.

A new type is added when a real feature needs it. A consumer ignores types it does not know.

## A race

One compressed JSON file per race, for example `suzuka-2025-race.json.gz`.

```
{ "format": 1,
  "session":  "OpenF1 10006, 2025 Japanese Grand Prix, race",
  "circuit":  "suzuka-2026-v1",
  "clock":    { "start": "2025-04-06T05:03:47Z", "offset_s": ..., "offset_spread_s": ... },
  "lines":    { "lap": [...], "pit": [...] },         east, north, height, level: what positions are measured along
  "cars":     { "1": { "code": "VER", "team": "...", "colour": "...", "samples": [...], "state": [...] } },
  "events":   [ { "t": 812.4, "type": "pit_in", "car": 7 }, { "t": 901.0, "type": "flag", "flag": "yellow", "sector": 9 } ],
  "sources":  [ ... ] }
```

(The values show the shape of the file; they are not data.)

- **A sample** is a time, which line the car is on (lap, pit, or neither), metres along it and metres to the side. So a car on a bridge is never
  mistaken for the one beneath, and drawing between samples follows the road. A car on neither line is given as east and north.
- **The package carries its two lines** (a few kilobytes), so it replays correctly even if the circuit is revised later, and can be drawn with no
  circuit at all.
- **Every recorded sample is kept at its own time.** Nothing is resampled. The player fills in between.
- **`state`** says from when a car is racing, in the pits, stopped, finished or retired, and whether its position is `measured`, `inferred`
  (in a tunnel) or `missing`. Anything the player draws between samples is interpolated, and that is the player's to say.
- **Two clocks.** Positions and official timing disagree by a constant. Samples and events keep their own times; `offset_s` is the
  difference measured for this session. The player applies it. No time is altered.
- **Live data, later.** Samples and events, read in time order, are already a stream. A live source would send the same two kinds of record. Nothing
  else is built for that now.

## What stays with the consumer

Scale, origin, orientation, vertical placement, materials, layers and composition. For Minecraft that is one small placement file in Craft with Claude.
**Changing its scale changes nothing here.**

A consumer must:

1. check the checksums in `circuit.json`;
2. never move, resize or reinterpret a feature; report a suspected error as a finding against its `id`;
3. keep `by` and `sources` through to whatever it makes, so credit survives;
4. honour the terms in `sources.json`;
5. turn the reservation into protected space in its own way. In Minecraft, full height is its rule, not ours.

There is no service and no library to install. Plain files are the whole interface.
