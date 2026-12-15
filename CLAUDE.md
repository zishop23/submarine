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

22, real ocean, first version: four areas (GIUK, Barents, Luzon, Miyako) with real sea floor and coast. Only the missions in `REAL_OK`.

24, depth: extra loss in `World.tl` with vertical separation, up to 6 dB; some dips go to full cable.

Bugs fixed: surface ships now get OTH reports; a late OTH report no longer replaces a better fix; friendly fire is possible.

## Backlog

Numbers match the owner's list. "Today" describes the current code.

**15. Torpedo routes (hooking).** The owner meant torpedoes, not missiles. Click one or more waypoints on the plot before firing so a torpedo swings out and attacks from a chosen side, then goes back to normal guidance for the final run. Needed: check fuel and wire length along the whole route; show the route, run time and time to target before firing; optionally time several torpedoes to arrive together from different sides; add a way to hand a manually steered torpedo back to automatic guidance. Record every new order for saves and raise `SIM_V`. Today: no route planning. L10/R10 on the wire can bend the path by hand (`act` case `wpn`, `st`), but the first press clears `w.contact`, which permanently turns off automatic steering and wire telemetry for that torpedo. Useful: `torpedoDetected` back-plots along the torpedo's current heading, so a hooked torpedo already makes the enemy look for you in the wrong place.

**19. Torpedo settings.** Search depth, ceiling and floor, snake search pattern, seeker enable range. Today: fast/slow only; the seeker turns on 2 nm from the aim point (`enableR`); depth stays at launch depth; `seek` ignores depth and the layer, so that has to be modelled first.

**22, remaining.** Real layer depths and sound speed from World Ocean Atlas (now typical seasonal values typed in by hand), a finer sea floor (now 10 arc-minutes with a 1 arc-minute coast), more areas, and BELLHOP sound tables.

**26. Surface warship start.** In a Picket Hunt, a surface warship that does nothing was sunk by missiles after 95 s on a Close start and 15 min on Standard. Check whether the start is fair.

**27. Fair search after a launch.** Agreed with the owner, not built yet. Today `playerTransient` turns one noise heard by one ship into a tight position. Measured with a Seawolf firing from 10 nm in a Picket Hunt, then turning and creeping away at 9 kts (24 runs): first guess 0.6 nm off after 1 launch, 0.3 nm after 4; first hunting ping about 6 min later at about 1 nm; attacked in 24 of 24, sunk in 20-21. The wanted changes:
- One listener gives a bearing with only a rough range (a long thin area). Two well-separated listeners can cross bearings for a real fix.
- Launches close together count as one noise: they may firm up the bearing slightly, never the range.
- Crew reaction delay, varied from about 30 s to 2 min.
- Helicopters search that area and spread out from it as time passes, instead of going to a point. Also make the true miss match the stated error (it is half of it now: `gauss()*err*0.5`).
- Whether the launch is heard at all depends more on distance, depth and sea state. At 10 nm the first launch is heard 20 of 24 times now.
- Keep the back-plot from the torpedo's own track.
Goal: creeping away quietly gives a fair chance; running loud or firing from close in still usually gets you caught. Rerun the same test. Raises `SIM_V`.

Suggested order: 27, 26, 22, then 15 and 19.

## Owner decisions

- No arcade / standard / realistic presets.
- Stays 2D. Real crews see displays, not the ocean.
- Not decided: make Realistic missiles the default and remove the Generous option (suggested, never answered).

## Parked

Missile waypoints: the owner did not ask for these. If ever built, note that the `Missile` give-up test (`run > total*1.12+8`) uses straight-line distance, so long routes fail.

## Known issues

- Shutting the outer door of a tube whose torpedo is still on the wire cuts the wire (`doorTube`) with no warning beforehand.
- The fix-history line joins reported positions, which include error. It is not the exact true track.

## Checks before committing

1. The page loads with no console errors.
2. Start a mission, run it at 60x, give orders, reload, RESUME: time, position and contacts match.
3. Run the same seed twice with no orders: results are identical.
