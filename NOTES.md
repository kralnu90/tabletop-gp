# Tabletop Racing: handover notes

**Version:** 2.6.0 (2.0.0 was the full rebuild of the v1 single-track prototype)
**Repo plan:** repo `kralnu90/tabletop-gp`, GitHub Pages at kralnugames.com/tabletop-gp/ (Kris enables Pages), listed on the hub WIP page

## Files
- `index.html`: the whole game (HTML, CSS, JS). `VERSION` constant near the top of the script.
- `manifest.json`: PWA manifest (portrait, standalone, icons 192 + 512).
- `sw.js`: service worker. Cache name `tabletop-racing-v2.0.0`. Network-first for `version.json`, cache-first for everything else, Google Fonts cached after first use.
- `version.json`: `{ "version": "2.0.0" }`. Compared with `VERSION` on launch; a newer one shows the update banner.
- `icon-192.png`, `icon-512.png`: app icons (generated, no third-party art).

## What's in the game
- 3 tracks built from Catmull-Rom splines: Study Desk (oak), Workshop Bench (plywood), Game Night (felt). Props are placed by a seeded scatter that keeps tall props off the track.
- Arcade physics: grip vs slip, drift with 2-tier charge (blue/orange sparks) and release boost, boost pads, coffee spills (spin-out), rails with bounce and sparks, car-to-car collisions with weight.
- AI: follows the centreline with lookahead, brakes for bends, dodges spills, aims for boost pads, mild rubber-banding (Easy/Normal only catch-up both ways; Hard only helps them catch up).
- Modes (under Play): Grand Prix (3 races, points 10/6/3/1, trophy per difficulty, saved between races so Continue appears on the menu), Quick Race, Time Trial with a ghost of your best lap.
- Garage: 6 cars (2 free), 8 paints. Bought with K-Buks (Kb icon sprite as `.kb`).
- K-Buks: Quick/GP race 120/80/50/30 x difficulty (0.8/1/1.3); GP bonus 300/180/100; Time Trial lap record +40 first time, +25 per improvement.
- Controls: on-screen buttons (auto-accelerate on by default), tilt (optional), keyboard (arrows/WASD, Space/Shift drift, Esc/P pause), gamepad.
- Audio: all generated with Web Audio (engine, SFX, looping music). Separate Music/SFX volumes.
- Menus follow the Kralnu Standard: Play / Garage / Settings / More / Records, More holds How to Play, What's New, Credits, Review, Support, Get Latest Version. Install button only when installable.

## 2.6.0 changes (Track builder)
- Play › My Tracks (`#mytracks`): up to 8 custom tracks in `S.custom` (`{id,name,theme,W,H,col,seed,pts(flat ints),clutter,props:[[type,x,y,rot,v]]}`).
- Builder (`#builder`, object `B`): pick Desk / Bench / Felt / Photo, draw one loop with a finger. `bFinish` resamples every 170 world px, clamps to the table, checks with `checkLoop` (length 2200-16000, no self-overlap, min corner radius half+14) and auto-smooths tight corners up to 3 times (Chaikin). The Smooth button smooths the raw stroke. Portrait screens get a portrait table (1650x2200).
- Decorate step: theme props plus toy box extras (Rubber duck, Toy brick, 250 Kb each, `S.tb`); props can't sit on the track; clutter on/off; 5 track colours; name.
- Photo tracks: the picture is downscaled to 1400px JPEG and stored in its own localStorage key (`tabletop-racing-photo-<id>`) so a big photo can't break the main save. If it doesn't fit, the track falls back to the desk with a toast. The photo is drawn as the table (`T.photoImg`); no auto props on photos.
- Racing: `customTrack(id)` builds and caches; Race (Quick), Time trial, Drift. Records stored under `S.rec['c-<id>']`. Custom races pay half K-Buks.
- Share codes: `TTR1:` + base64 JSON (points and props at 5px precision). Import validates the loop again and clamps everything. Photos don't travel in codes; shared photo tracks arrive on the desk.
- Limits: no undo while drawing (Clear and redraw); no editing a saved track (delete and redraw); custom tracks aren't in Grand Prix or Daily Races.

## 2.5.0 changes (Toy motors)
- Each car has a stock motor (`CARS[].motor`): Pocket Rocket and Phantom R battery, Bubble and Stinger GT wind-up, Bolt Buggy pull-back, Brick Van flywheel. The player can swap motors per car (`S.motor[car]`) once the kit is bought (`S.mk`, 400 Kb each, works on all cars). `motorMul` and `motorStep` hold the logic; `c.energy` drives the new HUD meter (`#hEnC`).
  - **Battery**: drains over about 6 laps (not in Endurance, which has its own battery); under 20% it loses speed and pickup. A blue charger pad on every track (`haz t:'charge'`) adds 40% (1.5s cooldown).
  - **Pull-back** (player): hold Brake below 130px/s (or on the grid during the countdown) to wind; let go for a boost of up to 1.4-1.5s. 0.8s grace after the launch before you can rewind. AI pull-back cars get a random launch boost.
  - **Wind-up** (player): drift-boost tiers go into the spring instead of an instant boost, plus slow winding while drifting; the spring then gives +16% top speed and extra pickup on the straights while it unwinds.
  - **Flywheel**: builds to +12% top speed / +10% pickup while you stay above 80% speed; any bump (`c.fwHit`) cuts it to 30%. Works for AI too.
- Gadgets (`GADGETS`, 450 Kb each, one per car `S.gad`): Magnet (half the shove from car hits, paws, phones and hand thumps), Lolly-stick spoiler (+25% grip above 230px/s), Big cell (energy ×1.4), Eraser bumper (half the speed lost on rail hits).
- Upgrades renamed as toy parts (Rubber-band tyres, Bigger motor, Gear set); same effects and save fields.
- Garage "Upgrades" tab is now "Mods" (motor, gadget, parts). The Car tab shows the current motor and gadget.
- Bug found while testing: the pull-back release ran during the countdown and wiped the winding, so stepCar now skips it until GO.
- Limits: AI doesn't use the pull-back or wind-up tricks (passive motors only). Charger pads can sit on gentle bends.

## 2.4.0 changes (The living table)
- Event system (`initEvents`, `startEvent`, `updateEvents`, `drawEventsLow/High`), one event at a time, aimed just ahead of the player (or the leader in the menu race). Every event shows a yellow warning banner (`#evWarn`) and an on-track telegraph first.
  - **Hand**: shadow + dashed red ring for 1.6s, then a hand sets a mug on one side of the track (solid circle in `R.temp`, AI plans around it; thud + camera shake + push). It stays 10-14s, then the hand comes back and lifts it.
  - **Cat paw**: red stripes across the road and a paw shadow for 1.3s, then the paw sweeps across (0.8s), shoving cars (and a short spin) and batting loose clutter.
  - **Phone**: a phone lies beside the track (`R.phone`); it buzzes when the player is 260-480px before it (at most every 45s). Screen lights up, then 2s of shaking for cars within 300px.
  - **Coffee**: a mug/glass near a clear straight wobbles with a "!" then tips (drawn by `drawTipped`), leaving a new spill on the track (added to `R.haz`). Only on clear straights (`spotFree`) to avoid unwinnable pile-ups, so it's rarer on the desk.
  - **Lights out**: 1s flicker, 8s dark (`R.dark` drives `drawNight`), 1s fade back.
- Settings › Living table: Off / Some / Lots (`S.settings.chaos`, default Some). Off in Time Trial. New daily twist "Busy table" (= Lots). The menu background race shows events too, without sounds or banners.
- Placement safety: hand mugs avoid clutter, spills, the grid and the endurance pit box. Every car finished in all simulated races with Lots.
- Debug: `TR_DEBUG.ev('hand'|'paw'|'phone'|'coffee'|'lights')` forces an event.

## 2.3.0 changes (Race Modes)
- Play › Race Modes screen (`#rmodes`) with four modes.
- **Sprint** (`type:'sprint'`): open point-to-point courses in `SPRINTS` (Desk Dash, Bench Run, Felt Rally), built by `buildGeom` with `open:true` (clamped indices `T.wi`, start line at `T.startK`=20, finish at `T.finK`=N-32, runoff and end blocks; `T.lapLen` is the start-to-finish distance). `locate` sets `raceDist` directly on open courses. Best time stored as `S.rec['sp-…'].race1`.
- **Drag** (`type:'drag'`): its own scene (`startDrag`, `dragStep`, `dragShift`, `renderDrag`, `dragResults`, HUD `#dragHud`). 1400px ruler strip. Tap SHIFT on green to launch (under 0.22s = perfect; tapping in the last ~1.6s of the countdown = jump start, +0.5s). 4 gears; shift quality by RPM: Perfect 0.80-0.94 (+45 speed), Good 0.62+, Early below, Late at the limiter. Rival drives the same car model (no upgrades). Balance tested by script: perfect play beats Hard; average play loses on Normal/Hard. Reward 90/30 Kb × difficulty + 10 per perfect. Best time `S.rec.drag.best`.
- **Drift** (`type:'drift'`): solo, 2 laps. Points while drifting (drift button or big slip) at speed: per second about speed/8 × (1 + slip/120), multiplier +1 every 1.5s up to ×5; banks after 0.8s off-drift; a rail hit, clutter hit or spin breaks the chain. Medals per lap 700 / 1500 / 2400 (`DRIFT_MEDAL`) are a first guess, so tune them after real play. Kb = score/25 (max 400) + medal bonus. Best score `S.rec[recKey].drift`.
- **Endurance** (`type:'endu'`): 10 laps. Tyres wear over about 5.5 laps (×2.2 while sliding, rail hits cost extra) and the battery over about 6.5 laps; low tyres cut grip (to 55%), a flat battery cuts top speed (to 72%). Pit box on the start straight (`R.pitK`=N-30, `R.pitLat`): stop in it for a 2.4s service. AI pits at tyres below 45% or battery below 25%, not on the last lap. "Box, box!" warning for the player. Rewards ×2.
- Fixes found while testing: cars in service or finished on open courses no longer reverse (braking at a standstill = reverse).

## 2.2.0 changes
- **Daily Races** (`dailySet`, `dailyState`, `dailyResult`): 3 races a day from a seed of the local date (`hashStr('tabletop-'+date)`), Easy/Normal/Hard. Each gets a different twist from `TWISTS` (night, spills, borrowed car, no drifting, 5 laps, 1 lap, slippery), a shuffled track, sometimes Reverse (free to race in dailies). Rewards: first finish 100/200/350, medal bonus paid only on improvement (gold 60/120/200), streak bonus min(streak,7)*20 on the first finish of a day. Daily races don't touch track records. Rivals depend on the player's car, so they can differ between players; the track and twist are the same for everyone.
- **K-Buks uses**: upgrades `S.up[car]={t,m,g}` (levels 1-3, 150/350/700 Kb; tyres +6% grip +3% turn, motor +4% top speed, gearing +7% pickup per level; applied to the player only via `upStats`). Liveries (`LIVS`, 250 Kb each, chosen per car in `S.liv`) and boost flames (`FLAMES`, 200 Kb, global `S.flame`), owned list `S.cos`. Track variants: Reverse 300 Kb, Night 400 Kb per track, in `S.unlock` (`desk-r`, `desk-n`...), toggled on the track cards; records are kept per variant (`recKey`).
- Reverse tracks are built from the reversed control points (`TRR`), with their own clutter layout. Night = darkness overlay with headlight cones and a couple of lamp pools (`drawNight`).
- Race hazards moved to a per-race list `R.haz` so twists can add spills.
- Fixed clutter: tip lateral now measured on its own nearest sample, only placed on gentle sections, a bit shorter. AI still occasionally clips a spill or a tip, but every car finished in all simulated races.
- Toy box (props for your own tracks) is deferred to the track builder (v2.5).

## 2.1.2 changes
- Full screen: manifest `display: fullscreen` (with `display_override` fallback to standalone) so the installed Android app hides the status bar. Settings › Full screen (`S.settings.fs`, default on) also calls the Fullscreen API on the first tap or keypress, for browser play. Browsers only allow this from a user gesture.
- iPhone: the Fullscreen API isn't available for pages, so the note reads "Not supported on this device" and the status bar stays.
- Existing installs pick up the manifest change when Chrome refreshes the app (can take up to a day); the in-game setting works straight away.

## 2.1.1 changes
- Install button bug: `.btn{display:inline-flex}` beat the `hidden` attribute, so the button showed even inside the installed app. Added a global `[hidden]{display:none!important}`.
- Installed check now also counts fullscreen/minimal-ui display modes, the Android app referrer and `getInstalledRelatedApps` (manifest `related_applications` + explicit `id`), and remembers an `appinstalled` event for the session.
- Manifest icons split into separate `any` and `maskable` entries.

## 2.1.0 changes
- Grid fix: cars are held still during the countdown (they used to reverse because the countdown held the brake at 0 speed, and braking at a standstill means reverse).
- Track clutter, placed by each track's seed in `buildTrack` (tables `OBST`, `OBDIM`, `LOOSESC`, `SLOWCOL`):
  - Fixed capsules (`T.obs`): pencils/ruler (desk), screwdrivers/spanner/pencil (bench), dominoes/pencil (felt). They start under a rail and lean downstream, so there's no pocket to get trapped in. They cover at most about half the width.
  - Loose objects (`T.loose`, runtime copy `R.loose`, `updateLoose`): erasers, paperclips, pins, sharpener / bolts, nuts, washers / dice, chips, meeples. Pushed by cars, kept inside the rails, bounce off clutter and each other.
  - Slow patches (`T.slow`): shavings / sawdust / popcorn, extra drag while inside.
  - Spills cut from 3 to 2 per track to make room.
- AI lane planner: collects every blocker within 300px ahead, subtracts them from the track width, and takes the free gap nearest its current line. Safety net: an AI car (or the autopilot) stuck below 45px/s for 0.9s reverses for 0.6s.
- Landscape: manifest orientation `any`; landscape media queries for menus, HUD, editor and track select.
- Touch layout editor (Settings › Touch buttons): drag to move, slider to resize; saved per orientation in `S.layout.portrait/landscape` as screen fractions plus a size multiplier (`TBASE` = base px). Reset clears the current orientation. Buttons can overlap if you put them on top of each other; there's no guard against that.
- Track select: the carousel can now centre every card, and the selected one is outlined.

## Save data
- localStorage key `tabletop-racing-save`. Saved after every change, on `visibilitychange` (hidden) and `pagehide`.
- Fields: `kb, owned, car, paint, settings, rec{trackId:{lap, race2/3/5, ghost}}, cups[3], stats, gp, layout{portrait,landscape}`.

## Known limits / honest notes
- Inside the Claude artifact viewer the service worker, install prompt, update check and tilt are blocked by the sandbox. They need the GitHub Pages build.
- A race in progress is not resumed after closing the app (Grand Prix progress between races is).
- AI cars don't drift; they rely on clean lines and boost pads.
- The Time Trial ghost is only saved from Time Trial laps. A faster lap set in a Quick Race still counts as the lap record, which you must beat for a new ghost.
- Lilita One loads from Google Fonts on first visit; offline before that it falls back to a system font.
- 2.1.0: AI stress-tested with a fast simulation (9 races, every car finished, lap times steady). The obstacle layout changed the tracks, so 2.0.0 lap records are now a bit harder to beat.
- Tested in headless Chrome at phone and desktop sizes (menus, a full Grand Prix, Quick Race, Time Trial, keyboard drift). Not yet tested on a real phone, and sound couldn't be heard in testing.
- `window.TR_DEBUG` is a small test hook (autopilot, overview camera). Harmless, but can be removed before Play Store.

## Release checklist for 2.6.0
- [x] VERSION and version.json bumped together
- [x] What's New updated
- [x] SW cache name bumped
- [x] Hub: WIP card refreshed + news post added (kralnu90.github.io)
- [x] NOTES.md updated

## Roadmap (agreed Dec 2026)
- **v2.2 Daily Races + K-Buks overhaul** (DONE in 2.2.0): 3 date-seeded races a day (Easy / Normal / Hard), each with a twist; medals, first-clear rewards and a streak bonus. K-Buks gain real uses (see the proposal in chat: car upgrades, cosmetics, track variants, toy box).
- **v2.3 Race modes** (DONE in 2.3.0): Sprint (point-to-point), Drag (straight ruler strip, timing-based gears), Drift (score points for drift chains), Endurance (long race with battery/tyre wear). Also feed the daily-race twists.
- **v2.4 A living table** (DONE in 2.4.0): giant hand moving the mug, cat paw, phone buzz, live coffee spill, lights-out lap; each telegraphed first.
- **v2.5 Toy mechanics** (DONE in 2.5.0): battery / pull-back / wind-up cars, pit lane, Garage becomes toy modding.
- **v2.6 Track builder** (DONE in 2.6.0): draw your own track on any table theme (and place toy-box props), then the photo version: snap your real table, draw a loop, race it. Share by code; runs on the device, no server.
- **v3.0 The Big House campaign**: books as ramps, loops, desk drops, room-by-room story to the garden.
- Dropped: face-to-face party mode.
- Still open: mode-7 behind-the-car view later; a real 3D bonnet view only if the game earns it.
