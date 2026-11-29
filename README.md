# Highway Bus Driver — Version 1

Play: https://mohdsohailbaig786-lab.github.io/bus-highway/

An original low-poly Three.js countryside driving game. This repository is the home for every future version; existing unrelated repositories are not used or changed.

## Version 1
- One detailed two-floor bus, spinning/steering wheels, body lean, lights and a gently curving, hilly, procedurally recycled highway.
- Reused roadside shelters, benches, signs, painted stopping bays and waiting passengers. Stop fully on the right shoulder near the neutral stopping marker for 2.5 seconds.
- Local Drive: 6 km, stops every 400 m, $5 per passenger/km, $150 completion bonus. Long Drive: 24 km, stops every 800 m, $18 per passenger/km, $600 bonus. Drop passengers at their destination stops.
- Ten levels with trip, earnings and passenger goals; best earnings and career progress stored locally on this browser. No account or cross-device sync.
- Four camera views, pause/restart, task summary, optional simple engine sound (off by default).
- Mobile uses fewer scenery objects/road segments, shorter fog distance and lower pixel-ratio cap. Desktop uses antialiasing, denser scenery and a longer view. Soft desktop shadows are enabled by default; mobile defaults to shadows off. A title/pause Shadows switch is saved separately.
- Installable PWA manifest and service worker precache, including the pinned Three.js library, for offline use after a successful online load.

## Controls
Desktop: W/Up accelerate; S/Down/Space brake; A/D or Left/Right steer; C camera; P/Esc pause. Fullscreen button enters/exits fullscreen where supported.

Mobile: hold Accelerate and Brake on the right. Choose Buttons or Virtual Joystick in Controls on the title or pause menu. The joystick only steers: a small horizontal movement makes a gentle turn; full movement makes a wide full turn. Default is Buttons. Choice is saved locally. Portrait and landscape are supported. Camera is a separate button.

There are no turn arrows: watch the road. Cars and going off-road only slow the bus.

## Structure
index.html: accessible UI; style.css: responsive layouts; game.js: tasks/physics/world/levels/input; models.js: original bus geometry; manifest.webmanifest + sw.js: PWA; original icons. No build step. GitHub Pages serves main/root.

## Browser verification — 29 November 2026
- Live title/help/levels/task menus, initial 3-passenger boarding, HUD updates.
- Automated accelerated simulation through the actual update/stop/fare logic: Local completed 6 km, 52 served, $462; Long completed 24 km, 105 served, $9,203. This is not a real-time human-driven 30 km test. Test API only runs with #test.
- Career advanced from Level 1 to Level 3 across those trips and survived reload. Locked buttons remained disabled.
- Desktop key acceleration, steering/lean and braking to zero; four camera positions; fullscreen entry/exit; pause. No captured runtime errors.
- Live same-origin 390x844 iframe: mobile defaults, no horizontal overflow, 3 passengers boarded, touch pointer down/up handlers, both control schemes and smooth joystick ramp/release. Approximately 30–34 FPS in the automated browser (not a physical Android benchmark). Saved control choice survived reload.
- Active service worker and populated asset cache verified. A genuine disconnected-network reload and physical-device installation have not yet been verified.
- Automated live screenshots are privacy-masked black in this browser, so final live visual review cannot be certified from those screenshots.

V1 is not a photorealistic simulator. The 100-level expansion, new bus collection/research, AI buses and further graphics expansion are deliberately deferred. Do not begin the next version until V1 review and owner approval.

## Version 1 realism visual revision
Muted maroon painted-metal bus, dark reflective glazing, rubber tires and metallic hubs; proportional passengers and metal/glass shelters. Procedural asphalt grain and wear, dirt shoulders, guarded road sections, streetlights, milestones, muted fields/foliage and hazy mountains. Gradient sky, warm directional sunlight, hemisphere light, generated reflection environment and ACES filmic tone mapping. All geometry and texture detail is generated in code. Gameplay, ten levels, fares, tasks and existing save keys are unchanged. This is an understated browser simulator style, not photorealism. Final visual acceptance remains with the owner on his phone.

### Live realism regression — 29 November 2026
The new deployed build completed Local (52 served, $462) and Long (105 served, $9,203) in accelerated actual gameplay logic. Fresh Level 1 had nine disabled levels; trips advanced to Level 3 and persisted after reload. Desktop acceleration, lean/steering, braking to zero, pause, four cameras and Shadows toggle worked. Live 390×844 / 844×390 iframe tests had no horizontal overflow; boarding, touch acceleration, Buttons/Joystick selection, smooth analog ramp/release and saved controls worked. No captured runtime errors; active realism-2 service worker had all 10 core assets cached with 200 responses. Automated software-rendered FPS sampled about 22–27 mobile, 11–12 desktop with shadows, not representative of Android/PC hardware. Fullscreen availability is browser-dependent. Visual screenshots are privacy-masked, so owner phone review, physical-device performance, installation and truly disconnected reload remain unverified. No Version 2 work has begun.
