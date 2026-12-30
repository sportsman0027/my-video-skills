---
name: technical-vocabulary-prompts
description: Replace vague quality words (smoother, realistic, make it pop) with exact technical vocabulary when prompting AI for animation, 3D, snow/water/materials, poster/design. Each term is one switch; show before/after with only that switch changed. Use for map/space/Ricks/Eclecta animation prompts and Claude/helper briefs.
---
# Technical Vocabulary Prompts
Source method: @ali.builds.things (analysed 2026-12-30; original wording ours, method only).
## Rule
Never brief "smoother / realistic / better / pop". Name the mechanism:
- Run cycle: gait, foot locking, counter-rotation, overlapping action, additive lean
- Sprint: stride warping. Jump: anticipation, hang time, landing recovery
- Tricks/fight: motion warping, surface normal, hand IK, inertialization, kinetic chain, active ragdoll
- Snow/materials: skylight (blue shadows), snowdrifts, accumulation, deformation, subsurface scattering, refill
- Poster/design: cutout, gradient map, overlap, negative space, scale, exploded view
- Creature build order: concept art -> image-to-3D -> rigging (bones per feather/limb) -> locomotion (flap-glide) -> environment reaction (downwash) -> sound synthesis (formant)
- Tiny 3D world scale: anchor one known object (car) first; size streets/doors/windows around it; one moving detail per scene.
## Proof format
Same scene, same camera, one switch ON at a time — before/after pairs. This is also the QC method: if the switch shows no visible change, the prompt failed.

## Full vocabulary sets (page analysis 2026-12-30, top reels by views)
- Realistic (10.2M views): procedural noise (flat colour -> sand/terrain), normal mapping (cracks/detail without geometry), roughness map (kill plastic shine, give shine only to chrome/metal), subsurface scattering (light through flag/snow/skin).
- Cinematic (1.47M): hydraulic erosion (mountains), crepuscular rays (god rays through ridge/cloud), vapor cone (Mach), interior mapping (room behind every window), quaternion rotation (roll without gimbal lock).
- Epic ocean (843k): Gerstner waves, buoyancy (ships climb waves), PBR materials (wet oak), Voronoi fracture (break into planks), inverse kinematics (kraken/character grabs target).
- Performance (807k): frustum culling, light baking, mesh quantization, procedural generation from one seed. Numbers prove it: 16->60fps, 147MB->1.4MB.
- Scary/jungle (327k): L-systems (trees/plants), parallax occlusion mapping (ruts/depth), skeletal animation, marching cubes (carve cave/terrain), behavior tree (enemy sees/reacts, not statue).
- Fight impact (191k): 12 single-job steps, never one AI for everything. Impact recipe: power-up charge ~40 frames -> hit stop freeze ~10 frames -> shockwave knockback -> physics breaks environment -> one low sun/key light. Without charge+hit-stop, a hit lands like a slap. Pipeline: front/side/back drawings -> image-to-3D (Pixal3D) -> detail carve (Direct3D) -> face (GNM) -> Flow films action -> GEM-X extracts skeleton -> Blender closes gaps.
- Snow: skylight blue shadows, snowdrifts, accumulation, deformation tracks, subsurface scattering, refill.
- Creature: concept art -> image-to-3D -> rigging bones per feather -> flap-glide locomotion -> downwash environment reaction -> formant synthesis voice. Shell fur = layered feather/fur shells.
- Tiny worlds: scale anchor first (car), one moving detail per scene, day/night switch, everything code-drawn (no models/keyframes) for isometric rooms.
- Self-improvement loop: let the AI watch its own output video, change ONE thing, repeat 10x. Applies to our builds: render -> frame-check -> one fix -> re-render.
- Free animation tools list: Remotion (have), Motion Canvas, Theatre.js, anime.js, Lottie, OpenToonz, FreeMoCap, Friction.
## Application to our lines
- Map flags fight: anticipation, foot locking, counter-rotation, overlapping action, charge frames, hit stop, shockwave, kinetic chain — brief Claude/helpers with these exact words.
- Space/PlanetOra: procedural noise terrain, normal/roughness maps, subsurface scattering atmosphere, crepuscular rays, Gerstner ocean, buoyancy.
- Eclecta construction: Voronoi fracture, deformation, accumulation, interior mapping windows, hydraulic erosion landscape.
- Ricks Clips characters: gait, additive lean, landing recovery, behavior tree reactions.
## Full 12-word realistic set (verified from the 10.2M-view reel itself, 2026-12-30)
Procedural noise, normal mapping, roughness map, ambient occlusion (darkens gaps), soft directional shadows (grounds objects — without it characters float), subsurface scattering, planar reflection, water caustics, Fresnel rim light (traces edges), volumetric fog, emissive bloom (fire/glow), ACES filmic tone mapping (balances all colour last).
Order matters: surface -> grounding -> light -> atmosphere -> glow -> tone map last.

## Top-20 reels analysed inside (transcript + on-screen text, 2026-12-30)
Animation-relevant sets (full 12 each):
- Cinematic flight: hydraulic erosion, geometry clipmaps (world to horizon), texture splatting (grass/rock/snow blend), Rayleigh scattering (far peaks blue — use for space atmosphere), image-based lighting, crepuscular rays, wingtip vortices, shock diamonds, vapor cone, wave function collapse (procedural streets), interior mapping, quaternion rotation.
- Epic ocean: Gerstner waves, buoyancy, Jacobian foam (white crests), PBR materials, cloth simulation (sails/flags), GPU instancing (one palm -> jungle; one tree -> forest), depth absorption, raymarched clouds, GPU particles, fractal lightning, Voronoi fracture, inverse kinematics.
- Performance: frustum culling, occlusion culling, draw call batching, level of detail, billboard impostors, light baking, object pooling, mesh quantization, trim sheets, tree shaking, audio synthesis, procedural generation.
- Scary jungle: L-systems, Poisson disk sampling (natural scatter), parallax occlusion mapping, skeletal animation, spring bones (tails/ears/flags whip), triplanar mapping, marching cubes, boids (flock), blackbody radiation (lava red->white), flow maps, fluid simulation, behavior tree.
- Snow full set: skylight, snowdrifts, accumulation, deformation, subsurface scattering, crystal grains, glints, powder burst, snowfall, spindrift, refill, ice halo.
- Body movement 15: gait (heel-toe), foot locking, counter-rotation, overlapping action, additive lean, stride warping, anticipation, hang time, landing recovery, motion warping, surface normal, hand IK, inertialization, kinetic chain, active ragdoll.
- Multiplayer (game only): websocket, authoritative server, client prediction, interpolation, clock sync, lag compensation, matchmaking, spectator mode.
- UI/micro-interaction reels (glass, dot-matrix, loaders): lesson = real physics/material words (Snell refraction not blur, spring/Verlet, magnetic snap) and object-metaphor loaders (seatbelt/calendar/lamp cord). Useful for Shalini app UI + dashboard, not video.
- Longboard lesson: AI watches its own run, finds obstacle, removes it — self-QC loop.
## Story formula of every top reel
"You asked for X. You got this (bad first try shown). Don't type '<vague words>'. Use these twelve words." Then same scene, one switch at a time, position counter improving (6th -> 1st), end "Same race, twelve words later" + comment keyword. Reusable for our educational Shorts structure.
