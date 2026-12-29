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

28, echo by angle: `echoTS` gives 22 dB side-on, about 14 on the quarters, 8 nose- or tail-on (flat 15 when the pinger is steeply overhead). Used by `enemyPing` and `pingAssess`; the ping message says which way you face it. Echo range of a dipping sonar on a boat below the layer: 3.4 nm nose-on, 5.2 nm side-on. Readout checked on 3,000 random pings: the range band held the truth every time, UNLIKELY was never an echo, LIKELY DETECTED always was.

29, layer by pitch and angle: `World.tl` takes a pitch in Hz (7th argument, before absorption); `crossLoss` gives the loss from pitch, layer depth and angle. Pitches per sensor: `HZ`, `HZ_LISTEN`, `HZ_PING`. Any new `tl` call must pass the right pitch. Towed array range on a destroyer from below a 236 ft layer: 22-23 nm (was 8-9); below a 492 ft layer 13 nm (was 8). Firing at both ships from 12/11 nm, 24 runs: sunk 13 staying at 120 ft, 22 at 300 ft, 21 at 800 ft.

30, shallow layers: `layerRaw` returns null under 20 m; under `THIN` (30 m) the layer blocks little, shows THIN, the briefing says so and ABOVE LAYER leaves the depth alone.

31, noticing a torpedo: noise follows 60*log10(speed), so 40 and 55 kt differ by about 8 dB (was 4.5). A crew needs about 20 s of hearing it when already hunting, 45 s when not expecting an attack, 70 s in peacetime. Median time to notice, 052D with VDS: FAST from 10 nm 47-67 s, SLOW 2-5 min; from 14 nm FAST 2.5-5 min, SLOW 7-10 min.

32, dips on both sides of the layer: in `arrive`, about 4 dips in 10 go above a layer of 35 m or more; after an active echo (`Fleet.echoSide`, kept 15 min) the crew stays on that side 85% of the time. `tut_helo` always dips below. `pingAssess` treats a dipping sonar as possibly on either side, so its range band is wider (still held the truth on 3,000 random pings). Firing at both ships from 12/11 nm, 40 runs each, sunk before -> after: 120 ft 22 -> 28, 300 ft 36 -> 31, 800 ft 34 -> 34.

Item 27's escape test after 28-31 (before 32): attacked 22 of 32, first at 16 min, sunk 13.

Mac trackpad: Control+click or Option+click on the plot steers like a right-click (also measures in the mission review). Input only, recorded as the same `set` order, so `SIM_V` unchanged.

Zoom follows scroll distance (`wheelK`): a mouse notch is about 15%, a light trackpad flick about 6% (was 20% per event, so a swipe zoomed 200x). Display only.

Longer missions (owner's request, more time to stalk): picket, convoy, barrier, strike, carrier surface intercept, wolfpack, hunter-killer and arctic strike 12 h; ambush, amphibious escort and shadowing 10 h; trail, SIGINT and SOF 8 h. The defend-for-6-hours missions and the joint strike keep their times. Transit missions still end when the targets leave or reach their goal. Only `hrs` changed, which is read only by the time-out check, so `SIM_V` unchanged. A 12 h save takes about 5-30 s to restore.

Mission review shows sonobuoys (`record` adds kind BUOY; pink = active with its depth, yellow = listening). Before, the review never showed them, so an active buoy's echo looked like it came from nowhere. Display only.

Tube door warning: the first SHUT on a tube whose torpedo is on the wire and has not acquired only warns; a second press within 20 s cuts the wire and shuts (`tb.askT`).

Missiles: realistic is the only mode. The Generous option is gone.

24, depth: extra loss in `World.tl` with vertical separation, up to 6 dB; some dips go to full cable.

Bugs fixed: surface ships now get OTH reports; a late OTH report no longer replaces a better fix; friendly fire is possible.

## Backlog

Numbers match the owner's list. "Today" describes the current code.

**15. Torpedo routes (hooking).** The owner meant torpedoes, not missiles. Click one or more waypoints on the plot before firing so a torpedo swings out and attacks from a chosen side, then goes back to normal guidance for the final run. Needed: check fuel and wire length along the whole route; show the route, run time and time to target before firing; optionally time several torpedoes to arrive together from different sides; add a way to hand a manually steered torpedo back to automatic guidance. Record every new order for saves and raise `SIM_V`. Today: no route planning. L10/R10 on the wire can bend the path by hand (`act` case `wpn`, `st`), but the first press clears `w.contact`, which permanently turns off automatic steering and wire telemetry for that torpedo. Useful: `torpedoDetected` now searches along the bearing from the listener to the torpedo, not along the torpedo's heading.

**19. Torpedo settings.** Search depth, ceiling and floor, snake search pattern, seeker enable range. Today: fast/slow only; the seeker turns on 2 nm from the aim point (`enableR`); depth stays at launch depth; `seek` ignores depth and the layer, so that has to be modelled first.

**22, remaining.** Real layer depths and sound speed from World Ocean Atlas (now typical seasonal values typed in by hand), a finer sea floor (now 10 arc-minutes with a 1 arc-minute coast), and BELLHOP sound tables. The first two need data files the cloud workspace cannot download: the owner would have to attach them.

Suggested order: 22. Items 15 and 19 were left out of the last three updates.

## Long-term vision (owner's idea, Dec 2026). Do not build until the owner says so

A full 2D military simulation growing out of SUBSIM: ground, naval and air units of many countries, anywhere in the world, with the player as the commander giving every order against an AI that does the same. Not a watch-it-play-out calculator.
- Historical scenarios (WW2, Korea, Vietnam and others): the real setting and forces, but the player makes the decisions.
- Custom conflicts: pick any nations with their real capabilities, force sizes and assets, and fight anywhere within reason (e.g. China vs the US over Taiwan; Mexico vs Panama). The player coordinates strikes with allies and moves submarines, carrier groups, air wings and long-range bombers.
- Two levels (agreed in principle): every domain keeps SUBSIM-level physics underneath (sound, radar, weather, fuel, weapon performance), but the player mostly gives orders at the commander's level and sees reports with their delays and gaps. The physics also governs the AI running each unit: it can only act on what its own sensors and reports really give it. The player can take direct command of any one unit at a key moment (e.g. the submarine sent to sink a carrier), SUBSIM-style, while everything else keeps running under the AI following the player's orders.
- Would almost certainly be a separate, multi-file project rather than this one HTML file. Large parts would be new: land movement and combat, air operations, logistics, order-of-battle data per country, and a theatre-level AI. SUBSIM's sound and sensor model could become its naval layer.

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
