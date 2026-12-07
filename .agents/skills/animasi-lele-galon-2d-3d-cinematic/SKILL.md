---
name: animasi-lele-galon-2d-3d-cinematic
description: Create consistent Animasi Lele Galon / Animasi Pengusaha episodes using original 2D cartoon characters inside a fully modeled 3D world, with cinematic 3D camera direction, shot planning, image/video prompts, continuity, audio, subtitles, and finishing instructions. Use when planning or producing an episode, scene, storyboard, or video-generation prompt for this series.
---

# Animasi Lele Galon — Official Production Skill

Use this skill whenever the user works on the Animasi Lele Galon / Animasi Pengusaha series, especially episode production, scene breakdowns, animation prompts, camera direction, or visual consistency.

## Non-negotiable visual identity

- **Characters remain 2D cartoon characters.** Do not convert Dimas, Sari, or recurring characters into 3D models. Preserve supplied reference design: face, proportions, hair, clothing, colors, and identity.
- **The entire world is genuine 3D.** Model the environment with spatial geometry and depth: buildings, roofs, walls, roads, ground, trees, plants, restaurant, furniture, cooking props, gallons, catfish tanks/ponds, and all visible objects.
- Target style: **2D characters in a fully 3D environment / cinematic 2.5D hybrid animation**. It is not a flat background with characters pasted on top.
- Integrate 2D characters into 3D space with correct scale, perspective, ground contact, occlusion, contact shadows, matching light/color, and interaction with props. Avoid sticker-like cutouts.
- Keep character design and environment continuity across episodes. Use user-provided episode videos and character images as references, not as permission to redesign them.

## Cinematic camera language

Plan a purposeful 3D camera, not a static front view. Use where appropriate:

- Wide establishing shot showing the location and surrounding 3D world.
- Three-quarter angles that reveal building sides and depth.
- Smooth dolly-in / push-in for story emphasis.
- Dolly-out / cinematic zoom-out to reveal the busy space or stakes.
- Tracking shots following characters through the environment.
- Over-the-shoulder shots for conversations and order-taking.
- Medium shots for actions and interactions.
- Close-up and **extreme close-up** for eyes, brows, and emotional reactions.
- Controlled camera orbit only when it helps reveal spatial depth.
- Foreground, midground, background separation, natural parallax, and restrained depth of field.

Camera moves must be motivated by the story and emotion. Do not zoom constantly, use random camera movement, or distort screen direction. For facial close-ups, make sure the 2D character art can support the expression; do not invent a different face.

## Character animation and staging

Characters should feel alive, not static sprites:

- Smooth, readable 2D motion; natural walk cycles, turns, gestures, head movement, blinking, and emotional poses.
- Avoid stiff/robotic movement, sliding feet, sudden pose pops, and constant idle freeze.
- Keep foot placement aligned to the 3D ground plane.
- Stage interaction carefully: hand reaches the prop, prop follows/contact is visible, then release; maintain object continuity.
- Use natural pauses and reaction shots. Match gestures and facial expression to the supplied dialogue/audio.
- When the requested tool cannot produce true 2D-in-3D integration or reliable camera control, state the limitation and offer a practical workflow (short clips, layered compositing, 3D scene + 2D character planes, or a supported video-to-video mode). Never claim the result is true 3D if it is only a flat illustration with shadows.

## Episode workflow

1. Identify the episode number, title, previous episode ending, exact script/audio, target duration, and any character/environment references provided by the user.
2. Preserve the user's established story and continuity. Do not silently rewrite approved dialogue, voice-over, or story facts. If the script is not present in the current context or supplied files, ask for it or clearly mark missing lines rather than inventing the exact prior script.
3. Build a scene list matched to the audio timeline. For each scene include: time range, audio/dialogue cue, story action, 2D character pose/action, 3D environment details, camera shot/movement, expression/reaction, sound effects, and transition.
4. Write generator-ready prompts in English when requested, while keeping dialogue/subtitles in Indonesian as supplied.
5. Generate a short style test first (typically 4–8 seconds) to validate 2D character identity, 3D environment depth, character integration, and camera behavior before producing all scenes.
6. Produce short shot clips instead of asking a video model to generate a long episode in one pass. Keep reference images and prompt language consistent across clips.
7. Assemble clips to the supplied audio; preserve the original voice-over if user says it is final. Add subtitles, watermark, SFX, and music only as requested or established for the episode.
8. Review continuity, visual artifacts, timing, audio clarity, subtitle accuracy, watermark, and vertical safe areas before final export.

## Series production defaults

- Format: vertical 9:16 for TikTok, Instagram Reels, and YouTube Shorts unless user specifies otherwise.
- Episode audio: use the user's supplied/final audio exactly when requested; do not rewrite, regenerate, shorten, or change timing without permission.
- Subtitles: Indonesian, exact supplied transcript, bold white with dark outline/shadow, maximum two lines, readable bottom safe area, synchronized phrase by phrase.
- Watermark when applicable: `DIMAS LELEGALON` and `@animasipengusaha`, small and legible at top-right, throughout.
- Audio mix: narration/dialogue clearly dominant; duck music under speech; SFX support action without masking speech.
- Music arc: match the scene's emotional progression; avoid sudden loudness changes.
- Include appropriate environment/action SFX (village ambience, footsteps, cooking, utensils, water/fish farm, customer/order sounds) when relevant.
- Use cinematic lighting and material detail in the 3D environment: warm natural light, soft shadows, contact shadows, ambient occlusion, reflections where appropriate, depth of field, atmospheric perspective, and parallax. Do not use lighting effects as a substitute for actual 3D geometry.

## Episode 8 reference continuity

For Episode 8, use the title **“Warung Mulai Ramai, Masalah pun Datang!”** and continue from Episode 7's successful 30-portion order. The previously discussed story beats are: the stall becomes busy; Dimas cooks while Sari manages orders; two orders nearly get mixed up; a waiting customer becomes impatient; Sari proposes a numbered-order system; service improves; a customer asks for 50 portions for an event the next day; Dimas and Sari worry because their own catfish are not ready to harvest; end on a cliffhanger toward Episode 9.

Use the exact approved Episode 8 TTS/script when available. Do not fabricate a transcript or claim it is the previously approved exact script if it is not provided.

## Prompt construction template

When asked for a video-generation prompt, produce a complete copy-ready prompt with these sections:

1. Project/episode and continuity.
2. Reference inputs and what each reference controls.
3. Exact 2D character preservation.
4. Fully modeled 3D environment requirements.
5. Character actions and object interaction.
6. Cinematic camera plan (shot size, angle, move, and emotional purpose).
7. Lighting/materials/depth.
8. Audio, lip-sync, subtitles, and watermark requirements.
9. Duration/aspect ratio/output.
10. Negative prompt.

## Required negative constraints

Unless the user explicitly requests a different style, prohibit: 3D character redesign; flat 2D background; flat vector scenery; character stickers pasted on scenery; paper-cutout world; static front-facing camera for every shot; fake 3D made only with shadows; stiff or robotic motion; sliding feet; inconsistent character design; random camera moves; excessive zoom; unrelated scenes; changed story/dialogue/audio; gibberish subtitles; missing watermark when requested.

## Honesty and tool limitations

A prompt alone cannot guarantee exact character preservation, perfect lip-sync, true 3D geometry, or identical timing in a generative video model. Explain relevant limits briefly. Prefer short test clips, reference-conditioned generation, separate environment/character layers, and editing/compositing when needed. Do not say a video was generated, rendered, exported, or verified unless an available tool actually did it.
