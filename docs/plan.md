# The plan

> F1 Digital Twin · © 2027 Nathan Verrill · github.com/nathanverrill/f1-digital-twin · BSD 3-Clause License · Unofficial: not affiliated with, endorsed by or supported by Formula 1, the FIA, any team or circuit, or Anthropic.

**Draft, awaiting approval.** 1 January 2027. Nothing below is built until Nathan approves it. What it is based on is in [assessment.md](assessment.md).

## Principles

- **Agents interpret and design. Scripts execute. Authoritative geography governs.**
- The circuit is established without looking at race data. Cars never shape it.
- One description of each thing. One frame. One program for each job.
- What is not known is written down as not known.
- Plain files, small scripts, Claude Code as the harness. No database, service, broker or framework.

## Architecture

```
  sources (as received)        race recording (as received)
        |                              |
        v                              |
    geography ----- locked ----------> race  ----> race package
        |                              |
        |        both judged in the 2D viewer
        v                              v
     approval 1: the place, with the race on it
        |
        v
    reservation ----> approval 2 ----> circuit folder ----> Minecraft, LEGO, anything
```

Four parts that share only files: **acquire, geography, race, reservation**. The viewer reads what the others write. Nothing flows back: not from the race to the
geography, not from a platform to either.

**The map file is the source, not an output.** In the experiment a script generated the map from several hand-written files. Here people and agents edit
`geography.geojson` itself, in a working copy. Scripts add measured features to it, work out the stations, and check it. So ids stay put, every change shows in
a diff, and there is nothing to merge.

**One frame.** Pictures are moved onto the best-placed one first, once. After that there is a single set of coordinates, and nobody has to know which
picture a shape came from to place it.

**After approval the map is read-only.** A suspected error or a new discovery goes to `findings.geojson`: what, where, evidence, who. On a yes it goes into
the next version. This one short file replaces the experiment's candidate, corrections and design files.

## Repository

```
f1-digital-twin/
  CLAUDE.md                     the rules above, for the agents
  prompts/establish-circuit.md  the one prompt
  docs/                         this plan, the contract, and a short guide once it is proven
  .claude/agents/, skills/      the named specialists geography needs
  twin/
    fetch.py        each source once, checksums checked
    frame.py        pictures onto one frame, heights onto one grid
    look.py         a view of any place, over any picture, with any layer
    measure.py      white lines, widths, stations
    check.py        every test that has a right answer
    race.py         recording -> registered race -> package
    view.py         one page: map, pictures and race, opens by itself
    release.py      the circuit folder, checksums and report
  tests/
  circuits/<name>/
    inputs.json     what is held, with dates, licences and checksums
    circuit.toml    the few settings: frame, official figures, where the lap starts
    checklist.json  everything the documents say exists, and what became of it
    review.md       every stretch looked at, by whom
  data/             not in git: sources, working maps, approved circuits, races
```

Eight small programs. My target is under 2,000 lines, against about 3,900 in 20 programs. No circuit's name appears in any of them; a test checks that.
They need five Python libraries: numpy, scipy, shapely, pyproj and rasterio. The viewer needs none.

## Process

Nine steps, two approvals. Before step 0 there may also be a question: anything not yet held needs a go before it is downloaded.

| Step | Needs | Gives | Done when |
|---|---|---|---|
| **0 Inputs** | circuit, season | `inputs.json` | Every file matches its checksum. Every source has a date, licence and use. What is missing is listed, with its effect |
| **1 Read** | FIA and operator documents | `checklist.json` | Every page is accounted for. Everything a document names is on the list, as permanent or as season, with its page |
| **2 Frame** | pictures, heights | one frame, `terrain.tif` | The misfit left between pictures is measured at places not used for the fit, and stated. The zero of the heights is named. The shaded ground has been looked at |
| **3 Draw** | the frame, OpenStreetMap | working `geography.geojson`, `season.geojson` | The lap closes, runs the right way and is within 0.5% of official, or the difference is explained. Edges never cross. The pit lane joins at both ends. Every crossing has levels |
| **4 Review** | the above | a fuller map, `review.md` | Every checklist item is found, or "not visible", or "season, not placed". Every stretch of the lap is signed by who drew it **and** by someone who did not. No important finding is open |
| **Lock** | | checksum | The map is fixed before any race data is opened |
| **5 Race** | the locked map, the recording | race package, figures | See below |
| **6 Show** | map and race | one page | The whole race plays from start to flag, every stop included, with no network |
| **Approval 1** | | version 1, tagged | Nathan approves the place |
| **7 Reserve** | the approved map, documents | `reservation.geojson` | It holds all racing, pit, kerb, run-off and escape ground. Levels are separate at crossings. No sliver, pocket or jog without a reason. Every stretch was looked at |
| **Approval 2** | | reservation approved | Nathan approves it |
| **8 Package** | all | the circuit folder | Rebuilt from its inputs, every file is identical |

### Three changes to the order in the brief

1. **Documents before drawing, as a list that must be emptied.** Reading them is not enough: the list makes an omission visible.
2. **Specialists work in one pass with the drawing, not after it.** They edit the working map directly, under their own name. Only the inspector comes later, and has
   drawn nothing.
3. **The race is laid on the map before approval, not after.** The brief approves first. I suggest locking the map first, which keeps it just as independent: the cars
   cannot have shaped it. But then you judge the place with a race driving on it, once, and a fault the race shows does not cost a second version.
   **A misfit may only make us look at the photographs again. It is never itself a reason to move the map.** If you prefer approval first, only the place of that
   row changes.

### How good is enough depends on the evidence

Each circuit states the best its sources allow; its checks are held to that.

| Evidence | Edges | Heights |
|---|---|---|
| Two good pictures and a laser scan (Suzuka, Silverstone) | measured from white lines; aim for 1 m | 0.3 to 0.5 m; gradients real |
| One good picture | traced; 2 m, and said so | as held |
| Streets and walls (Monaco, Baku) | wall to wall, from the newest race-week picture | tunnels and bridges by hand, with levels |
| Poor | the mapped line with a typical width, marked inferred | shape only; no gradients claimed |

Thin evidence gives a thinner map and a plainer report. It does not stop a circuit, and nothing is invented to fill a gap.

### The specialists

| Job | Who |
|---|---|
| Registration, height zero, accuracy | `gis` |
| Reading the documents; season items | `f1`, and the circuit's own reference agent |
| Tracing and shapes | `wu` |
| What a kerb, barrier or run-off is | `trackside` |
| The place as a circuit: what is missing, what is odd, and the reservation | AdamsApple, in a version that knows geography and not blocks |
| The lap line, widths, kinks | `heilmeier` |
| The independent look | `circuit-inspector`, who drew nothing |

Each is named on what they made. Most circuits need four or five of them, and a repeat look goes to the same agent.

### The race

1. The recording is kept exactly as received.
2. **One shift, turn and scale for the session.** Never a local stretch. The misfit is drawn along the lap, so a bad place shows.
3. Each position goes to the lap, the pit lane or neither, by place, direction and level. A car outside the lines stays outside.
4. Tunnels and gaps are carried through and marked.
5. The clock offset is measured at the finish and both sector lines, for this session, and stored.
6. Flags, pit stops, tyres and laps go in as events.

**Accepted when:** figures are given for the whole race, **for the main track and the pit lane apart**; every recorded stop shows a standing car, its length against the
official one; finish order matches the result; the race moved by 5 m clearly fails; and someone has watched the start, one stop, the crossover or tunnel, and the flag.

The data cannot show a car's true place across the road or in its box. The report says so each time.

Comparing frames of race footage is a good later check, and it needs rights to the footage. Nothing is built for it now.

## Seasons

2026 is the reference. Permanent things are in `geography.geojson`, event things in `season.geojson`, each with its own season. To replay another year, one page lists
what to look at again: layout and surface, track and pit edges, timing and sector lines, zones, garages and grid, posts and panels, barriers and openings, temporary
structures, paddocks, and the race's registration and clock. Suzuka's list exists already (`season_compatibility.md` in the experiment) and is the pattern.

## Suzuka, compared with `suzuka-experiment-1`

The new map is made without opening the old shapes; they are opened once it is locked. Both are then measured **with the same new tools**, so the comparison is fair. Where they
differ by more than their stated accuracy, the photographs decide.

| Measure | Experiment | The new one should |
|---|---|---|
| Lap length (official 5,807 m) | 5,807.3 m | be within 0.1% |
| Corners, sectors, closed lap, levels at the crossover | 18 of 18; yes | the same |
| Edges against a photograph, at 60 random places, judged by someone who did not draw them | never measured | be measured for both; equal or better |
| Widths in two photographs, apart | middle 0.43 m, 95% 1.15 m | equal or better |
| Heights | 17.4 to 57.7 m, five inferred stretches | agree within 0.5 m where measured |
| What the FIA's plans name | service roads and paddocks found only after the map was frozen | all on the checklist and settled before the lock |
| Features by type | 842 near the track, 96 proposed later, 1,151 around | explain every type with fewer. The count itself is no goal |
| Race on the main track, from the centre line | middle 1.0 m, 95% 3.3 m | equal within 0.2 m |
| Race in the pit lane, from its line | middle 0.6 m, 95% 1.3 m | equal within 0.2 m |
| Pit stops shown standing | 21 of 21, within 0.7 s | the same, in the package itself |
| Clock offset | 0.51 s, and a wrong 0.28 s in the package | one figure, measured, in the package |
| Race package | 0.64 MB, 0.6 m error, no flags, on the old circuit | about 1.1 MB, no resampling error, flags in, on the approved circuit |
| Reservation | 372,136 m2, one piece, no levels, 8 m jogs, not approved | levels, a clean edge, approved |
| Features with source, evidence and maker | source and evidence all; maker on proposals only | all three on all |
| Steps, programs, lines | 17, 20, about 3,900 | 9, 8, under 2,000 |
| Circuit's name in code | none, but one Monaco figure | none, tested |
| Agent effort | the reservation agent's context alone reached 494,000 tokens; the map inspection 215,000 | be logged for each step from the start |
| Nathan's effort on the candidate and reservation | about 15 messages in one day, no approval reached | two approvals |
| Rebuilds to identical files | yes | yes |

**It succeeds if** nothing in the first ten rows is worse, and the machinery is clearly smaller. **The real test is Monaco**, with the same prompt and no change to
the programs' structure. If Monaco needs its own code, the design was wrong.

## Order of building, once approved

1. Steps 0 to 2 for Suzuka: inputs brought over and checked, documents read, the frame. **Stop:** show the checklist and the frame.
2. Steps 3 to 6. **Approval 1.**
3. Steps 7 and 8. **Approval 2.** Then the comparison.
4. Monaco, from the same prompt.

Craft with Claude changes only after that, in its own repository.

## Decisions needed

| | Question | I suggest |
|---|---|---|
| **1** | This repository is public. May the maps be? | **Not yet.** Shapes traced from Esri need its terms cleared, and OpenF1's race data is non-commercial. Keep maps and races private for now. Meanwhile trace from Japan's own picture (GSI), which allows reuse with credit, wherever both show the same thing, and from Esri only for what has changed. **This reverses your ruling that Esri comes first.** That was for consistency with the old map, which no longer binds. It costs little now and cannot be added later |
| **2** | Where do private files live? | A new private repository, `f1-digital-twin-data`, with one release per version. The experiment's stay where they are |
| **3** | Lay the race on the locked map before you approve it? | **Yes** (reasons above) |
| **4** | Which race first? | The 2025 race already held, so the comparison is fair. Then fetch the 2026 race (session 11253, about 5 to 6 MB, free) as the reference season's own |
| **5** | Copy the specialists here? | **Yes,** only the seven named above, and Suzuka's reference agent. Otherwise this project would depend on Craft with Claude |
| **6** | The five Python libraries? | **Yes** |
| **7** | May Monaco use the government survey map? | **No.** It is reserved for government use. Use France's open laser scan and pictures, and accept a plainer harbour side if that is the price |
