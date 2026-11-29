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

## Final Version 10 live regression — 29 November 2026
Live code deployment #64 succeeded. Desktop completed both trip types on Highway, Coastal and Hills using accelerated actual gameplay logic; 390px mobile completed both too ($462/52 served Local, $9203/105 served Long). Keyboard acceleration/steering/body lean/braking and all four camera states passed. Level 100 and formula samples 1/25/50/100 passed. A fresh Level 1 run unlocked Level 3 after the two trips; reload preserved Level 3, completed 2, Joystick and Low settings. Locked Level 10 stayed inaccessible. Ten level cards on page 10, portrait 390×844 and landscape 844×390 had no horizontal overflow or captured game errors. Sample bus models 1/10/25/50/75/100 entered the renderer; three AI buses remained capped. Analog handler samples progressed smoothly from 0.2 to full deflection and back during a real pointer interaction; physical touchscreen feel remains unverified. High enabled shadows; Low disabled them; fog hid clouds. The v10-2 service worker controlled the page and ten core resources/library were cached with 200 responses.

A final Low software-renderer sample was about 10 FPS (77 frames in the approximately 8-second sampling window), slower than earlier measurements. This is not evidence of smooth physical Android performance. Hardware performance and owner visual acceptance remain open checks; the code is not represented as photorealistic. Actual installation/disconnected reload and physical touch-device testing remain unverified.


## Deep realism and Interior revision — 29 November 2026

The reference set informed a material/geometry pass rather than a claim of photographic equivalence. Cached original procedural canvas maps now supply asphalt grain/cracks/tire wear, concrete seams, soil variation, brushed/weathered metal, glass streaks and fabric weave. Bus coachwork has beveled edges and wheel-arch trim. Irregular vertex-shaded foliage, textured undulating verges, broader mountain silhouettes, clothed passenger surfaces and route/time-dependent lighting reduce flat uniform surfaces. High adds subtle vignette and surface relief; Low retains texture color but omits expensive bump relief and uses lighter foliage geometry.

A fifth Interior camera adds a model-sized dashboard, instrument dials, animated steering wheel, windshield frame/tint, mirror surface, wipers, driver seat and handrail. High includes a hint of rear seating/stairs. The cockpit is built lazily and hidden in exterior views; the exterior body is hidden in Interior. The mirror is not a real-time rear reflection. C and Camera cycle all five views.

Live regression on deployment #78: no recorded GameErrors on desktop or 390px mobile; accelerated actual gameplay completed Local ($462, 52 served) and Long ($9203, 105 served) on both. Keyboard and simulated touch handlers accelerated, steered and braked; cockpit wheel rotation followed steering. Five camera states and bus models 1/10/25/50/75/100 entered the render path without errors. High/Low/Auto switched shadows, relief and cockpit detail. Level 100 pagination/locks, garage/career/controls menus and 390x844 / 844x390 layouts had no measured horizontal overflow. Highway/Coastal/Hills clear, night-rain and fog states ran without recorded errors. The realism-4 service worker was active and cached core resources returned 200. Existing Level 3 / completed 2, Joystick and Low settings were retained; test-generated progress was removed afterward.

Limits: these automated journeys are accelerated update-loop tests, not real-time human drives. Mobile iframe Low samples were about 30–34 FPS, while desktop software rendering sampled about 9 FPS; neither establishes physical Android/PC performance. Browser captures were black, so visual similarity, cockpit framing and clipping could not be reliably judged. True disconnected reload, app installation and physical touchscreen feel remain unverified. Foliage/humans, surface reflections and fine photographic detail remain simpler than the supplied reference images. Owner review on the phone remains essential.
