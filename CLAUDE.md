# SUBSIM: project notes

SUBSIM is a 2D submarine warfare simulator game. It is one self-contained file, `index.html` (about 560 KB, HTML + CSS + JS, no build step). It runs by opening the file in a browser. The optional 3D view loads three.js r128 from cdnjs.

Read this file first, then only the parts of `index.html` the task needs. Work on one backlog item per session and commit when it works.

## Design rules (from the owner)

- As realistic as possible. No arcade / standard / realistic presets.
- Stay 2D, control-room style displays.
- Winning must not come down to long-range missile salvos. Torpedo attacks have to matter.
- Keep it one HTML file unless an item cannot be done that way (item 22 may need data files).

## Code map (search for these names)

| Part | Where |
| --- | --- |
| Boats, factions, missions | `SUBS`, `FACTIONS`, `MISSIONS` |
| Sea floor, layer, sound propagation | `class World`: `depthAt`, `layerAt`, `tl` |
| Real ocean areas | `AREAS`, `areaGrid`, `REAL_OK` |
| Enemy ships and submarines | `class Ship`, `class ESub`, `updateShip`, `updateESub`, `subShoot` |
| Enemy fleet behaviour | `class Fleet`: `think`, `updateDatum`, `torpedoDetected` |
| Player torpedo / missile | `class HWT`, `class Missile`, `fireTube`, `fireVLS`, `launchMissile` |
| Player sonar | `playerSweep`, `updContact`, `dopObs`, `nbSweep` |
| Target solution | `tmaUpdate`, `solveTMA`, `solveTMAz`, `estimate`, `solQuality` |
| Input | `act`, `applyKey`, `onKey`, `initUI` |
| Save / resume | `SAVE`, `logIn`, `applyIn`, `resumeGame`, `GAME_ACTS` |
| Drawing | `drawTac`, `drawWF`, `drawNB`, `drawDop`, `updatePanels` |
| Replay after a mission | `REV`, `revDraw` |

Units: x east and y north in nautical miles, seconds, knots. Depth is stored in metres and shown in feet. Sound levels use one internal game dB scale.

## Rules that keep saves working

A save is the mission seed plus every recorded order. Resuming re-runs the mission from the start.

- Simulation code must use `rnd()`, `rr()`, `gauss()`, `pick()`. Never `Math.random()` or the clock.
- Every new player control that affects the simulation must be recorded: add its action name to `GAME_ACTS`, or call `logIn` and handle it in `applyIn`.
- Any change to simulation code makes older saves replay differently. Raise `SIM_V` (next to `SAVE`) with every simulation change: saves from another version are then refused with a message instead of resuming wrongly. Display-only changes keep the same number. Drawing an extra random number counts as a simulation change.

## Done

Items 1-11: hit alert, torpedo status cards, ping range bands, damage noise tied to casualties, furthest-on circles for stale fixes, starting distance option, realistic missile option, Doppler display, frequency TMA, bow/towed cross bearings, D/E ranging (convergence-zone paths only; bottom bounce is not modelled).

Also: fix history (13), mission review range tools (14), sonar audio (17), mid-mission save (20), contact manager (21, classify and drop only), narrow-window layout.

Save version check (`SIM_V`).

23, clearer OTH timing: `othState`, `updOth`, `othWarn`. Countdown in the top bar and on the COMMS button, early warning. Display only.

25, incoming torpedo picture: `torpTrack` (range band from loudness, trend from loudness and bearing drift), `markIncoming` (splash and launch marks), `drawIncoming`. Draws no random numbers, so saves are unaffected. The band is wide (about 7x from near to far edge) when there is a layer, because the torpedo's depth is unknown; it narrows to about 2x once it is homing. The label must never say OPENING for a torpedo that is closing.

12, Doppler realism: `toneK` (0.25% spread between hulls, slow drift, shift with speed), prior 0.3%, zig detection from the measured line in `dopObs`, `restEst` for the displays. Checked against truth: sitting still on Doppler alone gives about 0.3-2 nm error with a stated 2-6 nm; legs give 0.1-0.5 nm.

16, manual TMA: `MT` (panel), `manualState`, `manualSolve`, act `mt`. An entered solution (`c.msol`, source MAN) overrides the automatic one until cleared; its uncertainty comes from the fit to the bearings.

18, enemy submarines: `subHear` (own track, range improves only with its own legs), `subListen` (must hear friendly ships to hunt them), baffle clearing, listening on both sides of the layer, fleet broadcast every 20 min. Check: in barrier missions, 6 kts is rarely heard, 16 kts usually gets you shot at.

21, contact merge: a contact lost for 15 min without identification returns under a new number; `mergeContact` joins the tracks.

22, real ocean: seven areas (GIUK, Barents, Luzon, Miyako, Denmark Strait, south of Crete, South China Sea) with real sea floor and coast. Only the missions in `REAL_OK`.

26, surface warship start: a warship never starts closer than 34 nm on Close, a radar intercept gives the enemy a bearing with a rough range instead of a tight fix, and a ship needs 2-5 min before its first salvo. Idle Burke in a Picket Hunt, 12 runs each: first missile after 6-19 min on Close (was 0-1), 5-17 min on Standard (was 1).

27, fair search after a launch: the enemy's estimate (`Fleet.datum`) is now an ellipse (`a` long half-axis, `b` short, `ang`). `reportBearing` = one listener, bearing plus a rough range with a persistent bias; repeating it never shrinks the long axis. Two listeners with crossing bearings do (`obsB`). `playerTransient` groups launches within 180 s as one event and passes them on after 20-75 s; `datum.reactT` delays helicopters. `torpedoDetected` needs about 20 s of hearing the torpedo and gives a strip along its bearing. `hot()` = live contact: helicopters drop the buoy pattern and go to it. `datumPos(lead)` carries the fix forward on an estimated course and speed. Active sonobuoys are weaker (205, was 212).
Test: Seawolf fires one torpedo from 10 nm in a Picket Hunt, turns across the line at 9 kts, uses noisemakers and runs from torpedoes; 32 runs, 40 min. Before: attacked 32, first at 1 min, sunk 21. Now: attacked 24, first at 17 min, sunk 15. Running at 25 or 35 kts: attacked 32 of 32, sunk 10 and 12, because a Seawolf can outrun the torpedoes. Firing from 5 nm: attacked 32, first at 3 min, sunk 27. Virginia creeping: attacked 26, sunk 23; running at 28 kts: attacked 31, sunk 20. Leaving along the torpedo's line is worse than across it.

Tube door warning: the first SHUT on a tube whose torpedo is on the wire and has not acquired only warns; a second press within 20 s cuts the wire and shuts (`tb.askT`).

Missiles: realistic is the only mode. The Generous option is gone.

24, depth: extra loss in `World.tl` with vertical separation, up to 6 dB; some dips go to full cable.

Bugs fixed: surface ships now get OTH reports; a late OTH report no longer replaces a better fix; friendly fire is possible.

## Backlog

Numbers match the owner's list. "Today" describes the current code.

**15. Torpedo routes (hooking).** The owner meant torpedoes, not missiles. Click one or more waypoints on the plot before firing so a torpedo swings out and attacks from a chosen side, then goes back to normal guidance for the final run. Needed: check fuel and wire length along the whole route; show the route, run time and time to target before firing; optionally time several torpedoes to arrive together from different sides; add a way to hand a manually steered torpedo back to automatic guidance. Record every new order for saves and raise `SIM_V`. Today: no route planning. L10/R10 on the wire can bend the path by hand (`act` case `wpn`, `st`), but the first press clears `w.contact`, which permanently turns off automatic steering and wire telemetry for that torpedo. Useful: `torpedoDetected` now searches along the bearing from the listener to the torpedo, not along the torpedo's heading.

**19. Torpedo settings.** Search depth, ceiling and floor, snake search pattern, seeker enable range. Today: fast/slow only; the seeker turns on 2 nm from the aim point (`enableR`); depth stays at launch depth; `seek` ignores depth and the layer, so that has to be modelled first.

**22, remaining.** Real layer depths and sound speed from World Ocean Atlas (now typical seasonal values typed in by hand), a finer sea floor (now 10 arc-minutes with a 1 arc-minute coast), and BELLHOP sound tables. The first two need data files the cloud workspace cannot download: the owner would have to attach them.

**28. Target strength by aspect (idea, not agreed yet).** `enemyPing` uses the same echo strength from every angle. Really a submarine returns much more from the side than nose or tail on, so pointing at the pinger would become a real tactic. `pingAssess` (what the player is told) must change with it.

**29. Layer loss by frequency and angle.** Asked for by the owner. Today `World.tl` charges the same 8-22 dB (`lossAt`) for any crossing, at any frequency and any range, even almost overhead, and narrowband uses the same figure; `dz` can add 6 dB more. Wanted:
- Loss depends on frequency. The cutoff of a surface duct is about 1500/(0.008*D^1.5) Hz with D in metres (about 300 Hz at 72 m, 2 kHz at 21 m). Well below it, crossing costs little; well above it, the present loss. `tl` needs a frequency: ship tones and towed arrays low, broadband middle, hull sonar pings (several kHz) high, torpedo seekers highest.
- Little loss at steep angles (short range against depth difference), full loss only for shallow angles.
- It must work both ways: enemy towed arrays also hear the player's low tones better. Deep boats should track from below, hull sonars should still be blocked.
- Update the tutorial step and help text about the layer, and rerun the stay-above / dive-under test and the launch test from item 27.

**30. Very shallow layers.** Asked by the owner after seeing a layer about 10 ft under periscope depth. That is realistic in summer (20-60 m is used for deep water in summer, and calm sunny afternoons pull it shallower), but `layerRaw` can go to 15 m (49 ft), above periscope depth, and a layer that thin still blocks sound as strongly as a thick one. Wanted: a layer thinner than about 25 m is weak (mostly follows from 29), the floor in deep water is raised or the layer disappears, and the setup or briefing says when the layer is too thin to use, so ABOVE LAYER does not push the player to periscope depth for nothing.

**31. When a torpedo is noticed.** Idea, not agreed yet. The launch is rarely heard now (0-1 of 12 at 6-14 nm), but the running torpedo gives the player away. Measured against an 052D with VDS, median time to recognition: FAST from 10 nm 19-45 s, from 14 nm 2-4 min; SLOW from 10 nm 25 s-3 min, from 14 nm 4-8 min. The 40 kt and 55 kt settings differ by only 4.5 dB (`(w.vmax-40)*0.3` in the enemy sweep). Real figures are not public. Possible changes: a bigger difference with speed, loss by frequency from 29, crew alertness (peacetime or not expecting attack = slower), false alarms.

Suggested order: 29, 30, 28, 31, then 22. Do 29 first: 28, 30 and 31 depend on it. Items 15 and 19 were left out of the last update.

## Owner decisions

- No arcade / standard / realistic presets.
- Stays 2D. Real crews see displays, not the ocean.
- Realistic missiles always. No Generous option.

## Parked

Missile waypoints: the owner did not ask for these. If ever built, note that the `Missile` give-up test (`run > total*1.12+8`) uses straight-line distance, so long routes fail.

## Known issues

- The fix-history line joins reported positions, which include error. It is not the exact true track.

## Checks before committing

1. The page loads with no console errors.
2. Start a mission, run it at 60x, give orders, reload, RESUME: time, position and contacts match.
3. Run the same seed twice with no orders: results are identical.
