# Tabletop Racing: handover notes

**Version:** 2.0.0 (full rebuild of the v1 single-track prototype)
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

## Save data
- localStorage key `tabletop-racing-save`. Saved after every change, on `visibilitychange` (hidden) and `pagehide`.
- Fields: `kb, owned, car, paint, settings, rec{trackId:{lap, race2/3/5, ghost}}, cups[3], stats, gp`.

## Known limits / honest notes
- Inside the Claude artifact viewer the service worker, install prompt, update check and tilt are blocked by the sandbox. They need the GitHub Pages build.
- A race in progress is not resumed after closing the app (Grand Prix progress between races is).
- AI cars don't drift; they rely on clean lines and boost pads.
- The Time Trial ghost is only saved from Time Trial laps. A faster lap set in a Quick Race still counts as the lap record, which you must beat for a new ghost.
- Lilita One loads from Google Fonts on first visit; offline before that it falls back to a system font.
- Tested in headless Chrome at phone and desktop sizes (menus, a full Grand Prix, Quick Race, Time Trial, keyboard drift). Not yet tested on a real phone, and sound couldn't be heard in testing.
- `window.TR_DEBUG` is a small test hook (autopilot, overview camera). Harmless, but can be removed before Play Store.

## Release checklist for 2.0.0
- [x] VERSION and version.json bumped together
- [x] What's New updated
- [x] SW cache name bumped
- [x] Hub: WIP card + news post added (kralnu90.github.io)
- [x] NOTES.md updated

## Ideas for next versions
- More tracks (kitchen-free themes: bedroom floor, garden table, train set)
- AI drifting and per-rival personalities
- Unlockable decals, horn sounds
- Daily Challenge (seeded track + time target) under Play
