# Highway Bus Driver — Version 10

Live: https://mohdsohailbaig786-lab.github.io/bus-highway/

Static Three.js driving game. All art is original procedural geometry. No brands, music, gambling or turn arrows. Same repository and save format throughout.

## Play
Keyboard: WASD or arrows, Space brake, C camera, P/Escape pause. Fullscreen is available in the HUD. Mobile: large Buttons or optional analog Virtual Joystick (left steering; right accelerate/brake). Controls are saved. Landscape is recommended; portrait is supported. Stop beside a shelter at low speed to board/drop passengers.

## Complete roadmap
- V1: heavy double-decker driving, shelters/passengers, Local 6 km and Long 24 km trips, fares, four cameras, realistic muted materials, PWA.
- V2: 100 formula-driven levels, paginated bus rewards, 100 deterministic bus models, capped AI bus traffic. Existing level saves preserved.
- V3: walking passengers, drifting clouds/haze, bridges/rest stops, blinkers/suspension, saved Auto/High/Low graphics.
- V4: generated engine/road ambience, UI clicks, mute and volume; audio starts only after interaction. No music.
- V5: day/night, lights, clear/cloudy/light rain/fog conditions and wet road appearance.
- V6: town districts, flyovers, toll structures, larger bus stations and terrain variety.
- V7: garage with muted paints and cosmetic trim, saved per bus.
- V8: separate driver XP/rank, achievements, career statistics and earned-money cosmetic badge. Historical statistics start at the update rather than inventing old trips.
- V9: Highway, Coastal and Hills routes; both trip types on every route; route choice saved.
- V10: quality-aware resolution after resize, reduced Low road geometry, fog/cloud consistency, cosmetic-material cleanup and documentation polish.

## Levels and saves
One levelDefinition(n) in game.js defines all 100 goals and capped difficulty. Level 1: 1 trip/$200; 25: 3/$3464; 50: 5/$7170; 100: 9/$15520. Later goals also require passengers/Long Drives. Locked levels are disabled. LocalStorage retains level progress, best earnings, controls, graphics, sound, garage, route and driver career. Nothing is synced between devices automatically. Existing Level 3 progress and Joystick preference were retained during migration.

## Original bus design research
Design families evoke rounded heritage rear-platform buses, boxy city transit, open-top sightseeing, panoramic/intercity coaches, compact town/midibuses, sleeper window bands, modern electric/trolleybus proportions and grand touring buses. Double-deckers dominate. These are original combinations, not replicas or branded liveries. Reference categories:
- https://en.wikipedia.org/wiki/Double-decker_bus
- https://en.wikipedia.org/wiki/Open_top_bus
- https://en.wikipedia.org/wiki/Coach_(bus)
- https://en.wikipedia.org/wiki/Transit_bus
- https://en.wikipedia.org/wiki/Minibus
- https://en.wikipedia.org/wiki/Midibus
- https://en.wikipedia.org/wiki/Articulated_bus
- https://en.wikipedia.org/wiki/Sleeper_bus
- https://en.wikipedia.org/wiki/Trolleybus
- https://en.wikipedia.org/wiki/School_bus
- https://en.wikipedia.org/wiki/AEC_Routemaster
- https://en.wikipedia.org/wiki/Leyland_National

## Files / deployment
index.html, style.css, game.js, models.js; manifest.webmanifest, icons and sw.js. GitHub Pages serves main/root without a build step. Pinned Three.js 0.160.0 is cached along with core assets after a successful online load. Offline support needs that first successful cache installation.

## Testing and limits
Each roadmap release was deployed and regression-tested live. Accelerated tests use the actual driving/update/boarding/drop/fare logic; they are not real-time human drives. Local completed with 52 served/$462 and Long with 105 served/$9203. Live checks include levels/pagination/locks, old-save retention, bus geometry/model samples, AI lanes, keyboard controls/cameras, settings persistence, mobile viewport layout and active service worker. Version 9 completed both trips on all three routes.

The automated software renderer is not a physical phone benchmark. Earlier Low samples were about 19–27 FPS; desktop shadows can be expensive in this environment. Low reduces scenery, draw distance and road geometry; High enables shadows and clouds. Normal Android/PC performance, subjective bus/world appearance, actual app installation and a truly disconnected reload still require device testing. Screenshots from this browser may be privacy-masked; owner phone review remains essential. No photorealism claim is made.

Version 10 ends the agreed roadmap. Further versions require a new owner request.
