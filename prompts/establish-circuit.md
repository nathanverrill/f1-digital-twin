# Establish a circuit

> F1 Digital Twin · © 2027 Nathan Verrill · github.com/nathanverrill/f1-digital-twin · BSD 3-Clause License · Unofficial: not affiliated with, endorsed by or supported by Formula 1, the FIA, any team or circuit, or Anthropic.

**Draft, awaiting approval.** One prompt for every circuit. Fill in the first block and give Claude Code the rest as it stands. If a circuit seems to need a change
to the text below, that is a finding about the process: report it, do not work around it.

```
Circuit:            <name and folder, e.g. Suzuka Circuit, suzuka>
Reference season:   2026
Race to replay:     <year and session, or "none yet">
Already held:       circuits/<folder>/inputs.json  <or "nothing yet">
May be fetched:     <nothing | the sources named here>
Stop after:         <approval 1 | approval 2 | the whole circuit>
```

---

Establish this circuit as a digital twin: the real place, how the reference season used it, and a real race replayed on it. Read `docs/plan.md` for the process and
`docs/contract.md` for the files. Work through the steps in order. Use the programs in `twin/` as they are.

## Rules that hold throughout

1. **Agents interpret. Scripts execute. Approved geography governs.** Where a thing is comes from evidence, never from taste.
2. **Invent nothing.** If it cannot be seen or is not stated, write that down. A gap is a result.
3. **Every feature says** where it came from, the date of that evidence, how it is known, how sure you are, and who made it.
4. **Keep three things apart:** the permanent place, what one season does with it, and space we choose to reserve.
5. **The race never shapes the circuit.** Do not open race data until the map is locked.
6. **Fetch nothing that is not allowed above,** and never fetch again what is held. Respect each source's terms. Nothing licensed goes into the public repository.
7. **Nothing about this circuit goes in code.** Settings go in `circuit.toml`, geography in the GeoJSON.
8. **Look.** Passing a check is not the same as being right. Open the picture, and never say a stretch was looked at unless it was.
9. **Report plainly:** what was done, what was not, what is weak.

## The steps

**0. Inputs.** List what is held in `inputs.json`: file, date, licence, checksum, use. Check every checksum. List what is missing and what that will cost the result. If
something worth having is free but not held, ask once, for all of it together.

**1. Read the documents first.** The FIA's event document, every page; the circuit operator's own; the circuit's reference agent. Write `checklist.json`: everything they say exists,
where it is said, and whether it is permanent or belongs to the season. Service roads, paddocks, escape roads, tunnels, second circuits, pit lines. Read positions only from a
drawing shown to be to scale. Never place a mark from a printed distance to a corner.

**2. Set the frame.** The national metre grid. What heights are measured from. Choose the best-placed picture and move the others onto it. Measure what misfit is left, at places not
used for the fit. Shade the heights and look: walls and banks show in a real scan, not in a blurred one. State what this evidence can support, from the table in the plan, and hold the work to
that and no more.

**3. Draw the place.** Start from OpenStreetMap. Measure the white lines where there are any; trace where there are not; between walls, trace the walls. Track edges, left and right, each on
its own evidence. Then the pit lane, kerbs, run-off, escape and service roads, barriers, aprons, paddocks, verges, stands, buildings, water and woods. Keep real
widths, even when a published figure differs. Give every crossing its levels, and carry heights through where a scan sees only one road. Specialists edit the working map directly,
under their own names, with the checklist open.

**4. Review.** Close the checklist: each item found, not visible, or season and not placed. Then give the map to an inspector who drew none of it, with the pictures and documents but
not your conclusions. Look for what is missing, what is there twice, and what is in the wrong place. Settle each finding on evidence. Every stretch of the lap is signed in `review.md` by two different
pairs of eyes. Run `check.py`. Then **lock the map**: record its checksum.

**5. Lay the race on it.** One shift, turn and scale for the session; no local stretching; no car pulled to the track. Report the whole race, with the main track and the pit lane
apart. Measure this session's clock offset; never reuse another's. Mark what is inferred or missing. Check every pit stop shows a standing car. Show that a race moved by 5 m fails.
If a place misfits, go back to the photographs. Move the map only if they say so; unlock it, say why, and lock it again.

**6. Show it.** One page, offline: the map over the picture, and the whole race from start to flag. Watch the start, a stop, any crossover or tunnel, and the finish yourself before you
show anyone.

> **STOP. Approval 1.** Give Nathan the page and a short report: what is good, what is weak, what is unknown, what you need decided. Do not continue without a yes. On a
> yes, tag version 1. From then on the map is read-only: suspected errors and new discoveries go in `findings.geojson` and wait for the next version.

**7. Reserve the ground.** From the approved map, decide by eye what must stay free: the vehicle areas (track, pit lane, garages, kerbs, run-off, escape roads, clearance) and the operational ones (service
roads, paddocks, transporters, support). The documents say what ground is for; the map says where it ends. Draw each area whole, along real edges: a wall, a fence, a road's far side. Lean towards
enough. Leave no sliver, pocket or jog without a reason. An infield is not reserved because the circuit goes round it. Keep road levels apart where they cross. Do not compute it from the
centre line, and do not change the map to suit it.

> **STOP. Approval 2.** Show it over the photograph, whole and close up, with everything you were unsure about.

**8. Package.** Write the circuit folder and the race package as the contract says. Rebuild them from their inputs and confirm every file is identical. List each source whose terms
limit who may have the result.

## Where circuits differ

| If | Then |
|---|---|
| It is a street circuit | The lap follows ordinary roads; walls are the edges. Most of the place exists for one week: date every picture, and put race-week walls in the season file |
| There is a tunnel or a roof | Edges from a plan or by hand; heights carried through; race positions there are inferred |
| It crosses itself | Two levels, and a car is matched by level and direction as well as place |
| The pits are unusual | More than one pit lane, pits on the other side of a building, an exit through a tunnel: follow the document, not the usual pattern |
| There is one picture, or none good | Say so at step 2, and accept a plainer map. Do not guess to make it look full |
| The layout changed since the race | That race cannot be laid on this map. Say so, or choose another |
| There is no race | Stop at approval 1 with the map alone, and mark the race check as not done |
