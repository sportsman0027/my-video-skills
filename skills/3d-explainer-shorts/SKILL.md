---
name: 3d-explainer-shorts
description: Make vertical 3D explainer Shorts (Zack D Films style) with code-built 3D (Three.js/Blender), staged workflow. Use for 3D how-it-works/story Shorts.
---
# 3D Explainer Shorts (Ai Edit Pro video Tz4OYtZcZ4U + theaieditpro.com, analysed 2026-12-30)
Staged, user approves each creative choice:
1. Story: 10 ideas if no topic (hidden mechanisms, cutaways, everyday engineering); opening shot shows problem, final reveal named. ~30-40s, 70-80 English words.
2. Script for moving camera: hook in first 2s, start inside action, problem -> attempted fix exposes next problem -> fix demonstrated before naming part; end payoff/visual joke. Fact-check; label invented scenarios.
3. Casting: 3 numbered cast options (role, build, clothing, props, setting) with previews; distinguish real assets vs concepts; hands/objects-only allowed.
4. Voiceover first (user recording or TTS); audio is the clock — phrase starts/pauses/emphasis drive cue list; never replace voice or add music unasked.
5. Build true 3D (Three.js/Blender): rigged humans, grounded feet (foot locking), weight shift, eye direction, hands follow props, contact shadows (soft directional shadows + ambient occlusion), believable thickness/joints/pivots, practical lighting, atmospheric depth (volumetric fog), ACES tone mapping last. Camera reveals cause-effect; cutaway when hidden; arrows sparingly; no flat photo animation, no primitive placeholder actors.
6. Render/verify: 9:16 1080x1920@30 (720x1280 light), inspect frames (face/hands/contact/transitions/reveal) before full export; fix clipping/sliding/floating/scale; bold white captions dark outline, 2-5 words, clear of face/mechanism; deliver captioned + clean MP4, SRT, contact sheet; name unresolved flaws.
Notes: video claims Claude Opus 5.6 + ElevenLabs + free 3D characters; "free" = skill/prompt free, model/voice limits apply. Forked reference engine: sportsman0027/3d-shorts-claude-skill (MIT, Blender+ffmpeg+Piper, demo jet-engine) — NOT installed/run (execution-risk check failed on clone); ask user before running its code.

## Extra routes (Ai Edit Pro other tutorials + related, 2026-12-30)
- Gemini Canvas route: 3 prompts — (1) 45s script 90-110 words, one problem/solution, one label/scene; (2) build playable 3D in Canvas, labels face camera, no audio; (3) reuse style for new topic. Free plan, usage limits.
- GPU-less Three.js render tricks: TTS first (audio clock), render 720x1280 at 12fps then ffmpeg to 24fps, fake floor shadow instead of real shadows/glass, restart browser every ~50 frames, check one sample frame before full render, text away from edges, first frame = title/thumbnail, no black screen.
- VOX paper-collage (see vox-explainer skill): off-white newsprint grain, halftone cut-outs white sticker border, torn red-orange circle, kraft strips+tape, serif headline slip rotated, one word yellow highlight, red marker circle draws on in 1s; motion = slow push-in 5%/5s, parallax layers, no morphing. Numbers not adjectives: hex colours, fps, easing, layers, shadows. Beat map + one style frame before generating; quote cost first.
- Roblox/Ghibli/stickman tutorials: same skill-file pattern, no new method beyond above; not taken as separate skills.
