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
- Any change to simulation code makes older saves replay differently. `SAVE` writes `v:1` but `load()` never checks it. Add a version check and raise the number with each simulation change.

## Done

Items 1-11: hit alert, torpedo status cards, ping range bands, damage noise tied to casualties, furthest-on circles for stale fixes, starting distance option, realistic missile option, Doppler display, frequency TMA, bow/towed cross bearings, D/E ranging (convergence-zone paths only; bottom bounce is not modelled).

Also: fix history (13), mission review range tools (14), sonar audio (17), mid-mission save (20), contact manager (21, classify and drop only), narrow-window layout.

## Backlog

Numbers match the owner's list. "Today" describes the current code.

**First: save version check.** See the save rules above. Do this before any simulation change.

**12. Doppler realism.** Machinery tones drift slowly over time and shift when the target changes speed. Rest-frequency uncertainty widens from 0.1% to about 0.3% (`sf=f0*0.001` in `tmaNormal`, the matching prior in `solveTMA`, and `fOff` in `dopObs`). Goal: frequency TMA converges more slowly and is less reliable alone, so running legs stays the main method. Today: tones never drift. Related gaps: the narrowband display (`nbSweep`) draws lines without Doppler shift (only the DOPPLER view shows it), and the "target has changed course" message in `sweep` reads the target's true heading instead of the measured frequency.

**15. Missile waypoints.** Click a route on the plot before launch, choose the attack direction, and time arrivals so missiles land together. Range must be checked along the whole route. Today: `Missile` picks one automatic dogleg. Watch out: the give-up test compares distance flown with the straight-line distance (`run > total*1.12+8`), so a long dogleg is discarded about 20 nm short if the seeker finds nothing on its first look. Use route length there and in the time-on-target sums.

**16. Manual TMA.** The player sets a range, course and speed guess and sees how well it fits: the bearing dots line up when the guess is right. It sits alongside the automatic solver, as real operators work, and does not replace it. Bearings are in `c.obs` (time, own position, bearing; last 25 min). Feed `estimate` as its own source.

**18. Smarter enemy submarines.** They do their own tracking and need legs to get range, like the player, and they clear their baffles. Today in `updateESub`: they steer straight at the shared fleet datum, start hunting friendly ships from true positions inside a fixed radius (`huntR`), and only the trailed missile submarine clears its baffles (`clearEvery`).

**19. Torpedo settings.** Search depth, ceiling and floor, snake search pattern, seeker enable range. Today: fast/slow only; the seeker turns on 2 nm from the aim point (`enableR`); depth stays at launch depth; `seek` ignores depth and the layer, so that has to be modelled first.

**21b. Contact merge.** The original request was classify, merge and drop. Merge was never built.

**22. Real ocean data.** GEBCO sea-floor maps for real areas (GIUK gap, Taiwan Strait, Barents Sea), World Ocean Atlas layer depths and convergence-zone ranges by area and season, and sound tables pre-computed with BELLHOP. Waiting on GitHub. Data must finish loading before `new Game()` so saves still replay. Loading separate files needs a hosted page such as GitHub Pages, not a double-clicked file.

**23. Clearer OTH timing.** So the player does not come shallow when no report is due.
- Countdown on the COMMS button ("COMMS / OTH 12:34"), green "OTH READY" when one is available, "NO OTH" if the mission has none.
- Same countdown in the top bar, readable at depth.
- Warning when ordering periscope depth or raising COMMS more than a couple of minutes early.
- With realistic missiles on, say that the report may still not arrive.
- Today: small text in the MISSION panel on some mission types. Time is `nextOTH` (1e12 means none). Display only, so it does not affect saves.

**24. Depth-dependent sound.** Depth should protect by itself, through distance from buoys, dipping-sonar cable limits and the way sound bends, not only through the layer. Today `World.tl` uses horizontal distance plus the layer. This touches every detection range in the game, so recheck balance: at 5 kts a towed array should hold a slow frigate at about 17-23 nm.

**25. Clearer incoming torpedo picture.** Mark the splash or launch point on the plot. Give each enemy torpedo contact an estimated range band and CLOSING / OPENING / PASSING. Use only what the boat could know (loudness, bearing drift), never the true position. Today: bearings only.

Suggested order: save check, 23, 25, 15, 16, 12, 19, 24, 18, 21b, then 22 once hosted.

## Owner decisions

- No arcade / standard / realistic presets.
- Stays 2D. Real crews see displays, not the ocean.
- Not decided: make Realistic missiles the default and remove the Generous option (suggested, never answered).

## Known issues

- With realistic missiles on, a time-late OTH report can replace a newer periscope fix (`othReport` always overwrites `c.fix`).
- The fix-history line joins reported positions, which include error. It is not the exact true track.
- The player's torpedoes cannot home on friendly units: `HWT.seek` only checks enemy and merchant ships, although two briefings warn about it.

## Checks before committing

1. The page loads with no console errors.
2. Start a mission, run it at 60x, give orders, reload, RESUME: time, position and contacts match.
3. Run the same seed twice with no orders: results are identical.
