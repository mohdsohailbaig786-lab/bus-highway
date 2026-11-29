# Asset sources and realism review

All assets currently shipped in this game are original procedural code/Canvas textures. Three.js r160 is MIT-licensed: https://github.com/mrdoob/three.js/blob/r160/LICENSE . No third-party character/model packs are bundled in this revision.

## Free asset review (2026-11-29)
These source pages and their previews were inspected, not downloaded or incorporated. Their stated licenses do not create an attribution requirement for our original geometry.

- Kenney Car Kit — https://kenney.nl/assets/car-kit — CC0. Toy-like proportions in preview; retained original traffic rather than downgrade realism.
- Kenney Nature Kit — https://kenney.nl/assets/nature-kit — CC0. Geometric cones/teardrops in preview do not solve the reported foliage issue; replaced our crowns with original irregular multi-lobe geometry instead.
- Kenney City Kit Suburban — https://kenney.nl/assets/city-kit-suburban — CC0. Stylized chunky houses; retained and detailed original muted buildings.
- Kenney City Kit Roads — https://kenney.nl/assets/city-kit-roads — CC0. Modular simplified roads, signs, shelters and lamps reviewed. Existing procedural shelters/rails/lights are better integrated with our curved road and weathering, so no pack included.
- Quaternius Background Posed Humans — https://quaternius.com/packs/backgroundposedhumans.html — CC0. Static posed figures, FBX/OBJ/Blend rather than animated GLB; not used.
- Animated Human Low Poly by Quaternius — https://opengameart.org/content/animated-human-low-poly — CC0. Walk/idle etc. listed; preview is angular/stylized and lacks everyday clothed realism. Not used.
- Quaternius catalog — https://quaternius.com/ — animated-men and stylized-nature previews reviewed; stylized faces and foliage are not a clear realism upgrade.
- Sketchfab CC0 + Downloadable search for realistic tree — https://sketchfab.com/search?features=downloadable&licenses=7c23a1ba438d4306920229c12afcb5f9&type=models&q=realistic%20tree — no results displayed in this browser. No unverified model/license was used.

Fallback: passengers use original adult-proportioned geometry, fabric textures, muted clothing and natural opposite arm/leg motion. Trees use cached original irregular multi-lobe crowns, tapered leaning trunks and branches. No imported model means no GLTFLoader or additional model payload is needed. This review does not claim no suitable free assets exist elsewhere; it records only candidates inspected.

## Reference images
Owner-provided reference images informed visual goals only. They are not shipped as textures or models. The game remains a lightweight procedural browser simulator, not photorealistic imagery.
