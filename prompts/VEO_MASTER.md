# Veo Master Prompt System

## Global Base (prepend to every scene)

```text
Generate one single vertical scene for a cinematic short.
Format: 9:16, 2160x3840, 24fps, stylized 3D cartoon cinematic realism.
Use locked palette only: C01 #0F172A, C02 #22D3EE, C03 #F97316, C04 #EF4444, C05 #8B5CF6, C06 #F2C8A2, C07 #6B7280, C08 #4D7C0F, C09 #F5E6C8, C10 #FACC15.
Texture requirements: skin micro-shading, denim weave, brushed metal, matte plastic, wet reflections, volumetric haze.
Keep exact character continuity for Naya Reed, Tick, Echo, Mina Park.
Keep behavioral continuity from backstory: Naya stabilizes through small actions, Tick maps distraction intensity, Echo maps anxiety intensity, Mina delivers concise practical guidance.
No text overlay unless asked. No logo/watermark. No identity drift.
```

## Scene Wrapper Template

```text
[GLOBAL_BASE]
Framing: [INSERT_FRAMING]
Camera motion: [INSERT_CAMERA]
Lighting: [INSERT_LIGHTING]
Environment: [INSERT_ENV]
Action: [INSERT_ACTION]
Emotional beat: [INSERT_EMOTION]
Continuity note: match previous scene costume, face geometry, and props exactly.
```

## Character Setup Prompts

### Naya Reed

```text
Generate a vertical 4K character model reference for Naya Reed.
Backstory anchor: Naya used drawing as a coping ritual since childhood and is now rebuilding focus in adult creative life.
Naya: warm olive skin C06, short dark wavy hair, amber-brown eyes.
Outfit lock: bomber jacket C01 with seam accents C02, tee C09, cargo pants C07, sneakers C01/C02.
Show neutral turntable sequence equivalent with front, side, 3/4, back and close-up portrait.
Expressions: anxious, focused, relieved.
High texture fidelity and stable identity.
No text, no watermark.
```

### Tick

```text
Generate a vertical 4K creature reference for Tick.
Backstory anchor: Tick is the visual form of "just one more minute" distraction loops and softens when intentional routines start.
Tick is a fox-like neon time sprite with body C01, contour glow C02, tail tip C10.
Show consistent body proportions through multiple action poses.
Preserve the same eye shape and silhouette across all poses.
No text, no watermark.
```

### Echo

```text
Generate a vertical 4K creature reference for Echo with two states.
Backstory anchor: Echo is fear-memory from rejection; base mode is anxious whisper, Grind Mode is deadline panic.
State 1 base: smoky C01 body, C02 glowing eyes, C04 stress pulses.
State 2 Grind Mode: denser tar-like body with office-debris accent details.
Keep the same core face/eye identity in both states.
No text, no watermark.
```

### Mina Park

```text
Generate a vertical 4K character reference for Mina Park.
Backstory anchor: Mina rebuilt her own career from burnout and coaches Naya with small, actionable steps.
Mina: calm mentor presence, dark tied-back hair, warm brown skin.
Outfit lock: blazer C03, top C09, trousers C07, subtle gold accent C10.
Include medium portrait and supportive gesture pose.
No text, no watermark.
```
