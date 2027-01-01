# What the experiments taught

> F1 Digital Twin · © 2027 Nathan Verrill · github.com/nathanverrill/f1-digital-twin · BSD 3-Clause License · Unofficial: not affiliated with, endorsed by or supported by Formula 1, the FIA, any team or circuit, or Anthropic.

**Draft, awaiting approval.** 1 January 2027. From the Suzuka, Silverstone and Monaco work in `craft-with-claude`, which stays there as
reference: tag `suzuka-experiment-1`, described in its `mvp/circuits/suzuka/EXPERIMENT.md`.

## The short version

**The results were good. The way there was not.** The Suzuka map measures 5,807.3 m against 5,807 official, and a whole race lies on it a middle 1.0 m from the
centre line without being pulled there. But three things caused most of the rework:

1. **Official documents were read last.** The FIA's plans name service roads and paddocks. The map was already frozen when an agent
   compared the two and found them missing. A late reading became a candidate map, a corrections file and a second review.
2. **The same place was described more than once.** Suzuka had two circuits (an early coarse one and the surveyed one) and two race
   programs, one on each. The compact race package still sits on the wrong one.
3. **Shapes were drawn in coordinates nobody can look at.** Tracing in "metres along, metres sideways", in two pictures
   that disagree by metres, needed rules about which picture each number belonged to. Mixing them put a wall 3 m out.

The new process reads the documents first, keeps one circuit, and draws in one frame.

## Area by area

| Area | Worked: keep | Did not: replace or discard |
|---|---|---|
| **Sources** | OpenStreetMap for the lap, pit lane, buildings and roads. National survey pictures and laser heights. Each with date, licence, checksum | Worldwide 30 m heights; predicted building and tree heights; anything with no licence |
| **Fetching** | Once, kept as received, a checksum per file, a cut-off reply refused | One program with eight kinds of source. Write the few a circuit needs |
| **Pictures and registration** | Two pictures, one newest, one best placed. Local shifts measured between them | Moving the traced *shapes* afterwards. Move the *picture* once, then trace in one frame |
| **Heights** | 5 m laser heights, stating the zero. Stretches under bridges carried across and marked inferred | Trusting one grid at a crossover: it sees one of the two roads. Forgetting this showed as an 18% gradient |
| **FIA and operator documents** | The FIA's circuit map is drawn to scale: fitted to the lap within 0.2 m (Suzuka) and 0.5 m (Silverstone), it places timing lines within 3 m. Its plans say what exists and what it is for | Placing a mark by its printed "x m after T15": up to 168 m out. Taking positions from the pit sketch. Reading it late |
| **Track geometry** | White lines measured separately in two pictures; the widths agree to a middle 0.43 m. The track pulled straight for looking. Real widths kept, even under 10 m | Widening to match published figures. Straightened views inside tight bends, where the ground folds over and was traced twice |
| **Agents looking** | AdamsApple found the service roads, paddocks, verges and aprons. An inspector who had not drawn the map found 17 faults | Looking once, late. Partial looks reported as a review. 73 verges cut by script with the surface guessed from colour |
| **Corrections** | Proposed apart from the map, each with evidence and a yes or no | 120 numbered pieces in a design file, and a script to merge them. A short list of findings does it |
| **Reservation** | Drawn by eye over the photograph, by what the ground is for. Separate from the map | Computing it from the centre line (most of a session lost at Monaco). Patch upon patch at Suzuka: 8 m jogs in the edge, and no levels at the crossover |
| **Race on the map** | One shift, turn and scale for the whole race. No car pulled to the track, no map moved to the cars. Moving the race by 5 m makes the check fail, so it means something | Two programs with two answers |
| **Pit lane and stops** | The pit lane as its own line. All 21 Suzuka stops show a standing car, within 0.7 s of the official time | Reporting the pit lane inside one overall figure. Saying where a car stood in its box: the data cannot |
| **Timing** | Positions and the timing clock differ by a constant that can be measured at three lines. Left unapplied and stated | **A Monaco figure (0.28 s) fixed in the code and written into Suzuka's file.** Suzuka measures 0.51 s. Measure it for each session |
| **Tunnels and gaps** | Cars carried through, marked inferred | Trusting positions in tunnels: 16 m out at Monaco |
| **Looking at the race** | One page that opens by itself, with the whole race and every map feature | A second viewer that needed a server |
| **Race package** | Positions along the road, so cars do not cut corners between samples. 0.64 MB for a race | Resampling to 2 Hz, which adds 0.6 m of error (95%). Every recorded sample fits in about 1.1 MB. Flags were left out |
| **Season** | A reference season, and a season on each item | Season items mixed into the map of the place |
| **Provenance** | Every feature names its source, date and evidence. A frozen version has a tag and checksums, and rebuilds to the same bytes | Ids numbered by the script's order: a new feature can rename the others |
| **Race footage** | Not tried | Left for later |

## Code

Not carried over as a whole. Suzuka took about 20 programs and 3,900 lines before any Minecraft, and five kinds of hand-written file. About 1,700 more
lines served only Monaco. These pieces earned a second look, one function at a time, each read before it is used:

| Piece | Why |
|---|---|
| The fit in `replay/on_map.py` and its "would it show a bad match?" test | The best single idea in the experiment |
| Its page, `on_map.html` | 76 lines, works offline, already the thing people used to judge |
| The white line finder in `edges.py`, with `strips.py` | Real measurement; for permanent circuits only |
| The scale-drawing fit in `fia_map.py` | Independent check of the lap, and the timing lines |
| The local shift measurement in `align.py` | Used once, on the picture |
| The one-request-per-car fetch in `openf1.py` | Few, polite requests |

Everything else is left: the 513-line map builder, the trace file's 16 kinds of entry, the corridor and reservation programs, the candidate
maker, the overlay, and the early circuit chain.

## Carried over as rulings, not as shapes

Nathan's decisions during the experiment still stand and are listed in `circuits/suzuka/inputs.json` under `decisions_kept`. The shapes are
drawn again from the sources.
