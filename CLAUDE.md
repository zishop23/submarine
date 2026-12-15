# SUBSIM: project notes

SUBSIM is a 2D submarine warfare simulator game. It is one self-contained file, `index.html` (about 450 KB, HTML + CSS + JS, no build step). It runs by opening the file in a browser. The optional 3D view loads three.js r128 from cdnjs.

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

## Backlog

Numbers match the owner's list. "Today" describes the current code.

**12. Doppler realism.** Machinery tones drift slowly over time and shift when the target changes speed. Rest-frequency uncertainty widens from 0.1% to about 0.3% (`sf=f0*0.001` in `tmaNormal`, the matching prior in `solveTMA`, and `fOff` in `dopObs`). Goal: frequency TMA converges more slowly and is less reliable alone, so running legs stays the main method. Today: tones never drift. Related gaps: the narrowband display (`nbSweep`) draws lines without Doppler shift (only the DOPPLER view shows it), and the "target has changed course" message in `sweep` reads the target's true heading instead of the measured frequency.

**15. Torpedo routes (hooking).** The owner meant torpedoes, not missiles. Click one or more waypoints on the plot before firing so a torpedo swings out and attacks from a chosen side, then goes back to normal guidance for the final run. Needed: check fuel and wire length along the whole route; show the route, run time and time to target before firing; optionally time several torpedoes to arrive together from different sides; add a way to hand a manually steered torpedo back to automatic guidance. Record every new order for saves and raise `SIM_V`. Today: no route planning. L10/R10 on the wire can bend the path by hand (`act` case `wpn`, `st`), but the first press clears `w.contact`, which permanently turns off automatic steering and wire telemetry for that torpedo. Useful: `torpedoDetected` back-plots along the torpedo's current heading, so a hooked torpedo already makes the enemy look for you in the wrong place.

**16. Manual TMA.** The player sets a range, course and speed guess and sees how well it fits: the bearing dots line up when the guess is right. It sits alongside the automatic solver, as real operators work, and does not replace it. Bearings are in `c.obs` (time, own position, bearing; last 25 min). Feed `estimate` as its own source.

**18. Smarter enemy submarines.** They do their own tracking and need legs to get range, like the player, and they clear their baffles. Today in `updateESub`: they steer straight at the shared fleet datum, start hunting friendly ships from true positions inside a fixed radius (`huntR`), and only the trailed missile submarine clears its baffles (`clearEvery`).

**19. Torpedo settings.** Search depth, ceiling and floor, snake search pattern, seeker enable range. Today: fast/slow only; the seeker turns on 2 nm from the aim point (`enableR`); depth stays at launch depth; `seek` ignores depth and the layer, so that has to be modelled first.

**21b. Contact merge.** The original request was classify, merge and drop. Merge was never built.

**22. Real ocean data.** GEBCO sea-floor maps for real areas (GIUK gap, Taiwan Strait, Barents Sea), World Ocean Atlas layer depths and convergence-zone ranges by area and season, and sound tables pre-computed with BELLHOP. Waiting on GitHub. Data must finish loading before `new Game()` so saves still replay. Loading separate files needs a hosted page such as GitHub Pages, not a double-clicked file.

**24. Depth-dependent sound.** Depth should protect by itself, through distance from buoys, dipping-sonar cable limits and the way sound bends, not only through the layer. Today `World.tl` uses horizontal distance plus the layer. This touches every detection range in the game, so recheck balance: at 5 kts a towed array should hold a slow frigate at about 17-23 nm.

Suggested order: 15, 16, 12, 19, 24, 18, 21b, then 22 once hosted.

## Owner decisions

- No arcade / standard / realistic presets.
- Stays 2D. Real crews see displays, not the ocean.
- Not decided: make Realistic missiles the default and remove the Generous option (suggested, never answered).

## Parked

Missile waypoints: the owner did not ask for these. If ever built, note that the `Missile` give-up test (`run > total*1.12+8`) uses straight-line distance, so long routes fail.

## Known issues

- Surface warships can never raise COMMS (the button is hidden), so they get no OTH reports after the first one. They should probably receive them all the time.
- With realistic missiles on, a time-late OTH report can replace a newer periscope fix (`othReport` always overwrites `c.fix`).
- The fix-history line joins reported positions, which include error. It is not the exact true track.
- The player's torpedoes cannot home on friendly units: `HWT.seek` only checks enemy and merchant ships, although two briefings warn about it.

## Checks before committing

1. The page loads with no console errors.
2. Start a mission, run it at 60x, give orders, reload, RESUME: time, position and contacts match.
3. Run the same seed twice with no orders: results are identical.
