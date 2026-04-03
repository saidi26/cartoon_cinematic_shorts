# Midjourney Setup & Referencing Guide

This document provides the foundational prompts, parameters, and workflows to generate consistent character reference sheets and universe backgrounds using Midjourney for your cinematic shorts.

## 1. Midjourney Global Configuration

For the visual style defined in the Style Bible (`stylized 3D cartoon + cinematic realism`), use the following global settings and suffixes:

### **Base Model & Parameters**
Always append these parameters to your prompts:
*   `--v 6.0` (Use Midjourney V6 for best cinematic realism and prompt adherence)
*   `--ar 9:16` (Vertical aspect ratio for shorts/reels)
*   `--stylize 250` (or `--s 250`) to give it a strong artistic 3D stylized cartoon finish.
*   `--style raw` to ensure Midjourney adheres closely to your prompt without over-embellishing.
*   `--niji 6` (Optional alternative: If you want a slightly more anime/spider-verse stylized 3D look, test with niji 6, but V6 is usually better for tactile "cinematic realism").

**Universal Style Prefix (Include in all prompts):**
> *Stylized 3D cartoon, cinematic realism, Unreal Engine 5 render, tactile textures, subsurface scattering, dramatic volumetric lighting, high quality 3D animation style --v 6.0 --style raw --s 250*

---

## 2. Character Reference Sheets (Generation Prompts)

To maintain consistency, first generate **Character Turnarounds/Model Sheets**. Once you have a perfect generation for each character, save the image URL or use it in Discord to use the `--cref <url>` (Character Reference) feature for all future scenes.

*Note: Use `--ar 16:9` or `--ar 3:2` temporarily just for these reference sheets so you get multiple angles.*

### **A. Naya Reed (Main Protagonist)**
> **Prompt:** Character design sheet, multiple angles, turnaround of Naya, a 24-year-old woman, warm olive skin, short dark wavy hair, amber-brown eyes. She is wearing a midnight navy bomber jacket with neon cyan seam accents, a paper beige inner tee, slim street gray cargo pants, and midnight navy sneakers. She holds a cyan-cased smartphone and a paper beige sketchbook. Anxious but focused expression. Stylized 3D cartoon, cinematic realism, Pixar style, tactile fabric textures, soft skin micro-shading, white background, studio lighting --ar 16:9 --v 6.0 --style raw --s 250

### **B. Tick (Fox-like Neon Time Sprite)**
> **Prompt:** Character design sheet, multiple angles, turnaround of "Tick", a small 35cm fox-like neon time sprite creature. Midnight navy body, glowing neon cyan contour lines, elastic and playful anatomy, neon cyan glowing tail tip accent. Playful mischievous expression. Stylized 3D cartoon, cinematic realism, magical glowing particle effects, tactile matte plastic texture, glowing aura, white background, studio lighting --ar 16:9 --v 6.0 --style raw --s 250

### **C. Echo (Ink-Smoke Emotional Sprite)**
> **Prompt:** Character design sheet, multiple angles, turnaround of "Echo", a 30cm floating ink-smoke emotional sprite creature. Midnight navy smoky body that looks like heavy tar and soft fabric fuzz, glowing neon cyan eyes, coral red stress pulse accents radiating from its core. Anxious, heavy, looming presence. Stylized 3D cartoon, cinematic realism, volumetric smoke effects, dense silhouette, white background, studio lighting --ar 16:9 --v 6.0 --style raw --s 250

### **D. Mina Park (Human Support)**
> **Prompt:** Character design sheet, multiple angles, turnaround of Mina, a 31-year-old woman, warm brown skin, straight dark hair tied back neatly. Calm, grounded, confident expression. She is wearing an ember orange blazer, paper beige top, neutral street gray trousers, and thin gold frame glasses. She wears a sleek wireless voice-note headset. Stylized 3D cartoon, cinematic realism, tactile woven fabric textures, white background, studio lighting --ar 16:9 --v 6.0 --style raw --s 250

---

## 3. Shared Universe (Environment Prompts)

Generate these base environments to use as `--sref` (Style References) or to composite your characters into later. Use the exact color palettes from the Style Bible.

### **Environment 1: Naya's Apartment / Workspace (Anxiety -> Focus)**
> **Prompt:** Interior of a cozy, slightly cluttered creative workspace apartment. Midnight navy shadows, glowing neon cyan light emitting from a computer monitor, ember orange desk lamp casting warm volumetric lighting. Scattered paper beige sketchbooks, ceramic mugs, and denim textures. Dust particles in the air. Cinematic realism, stylized 3D cartoon background, rack focus, high detail --ar 9:16 --v 6.0 --style raw --s 250

### **Environment 2: The Street / Cafe (Grounded Reality)**
> **Prompt:** Exterior of a cozy city cafe at dusk. Wet asphalt reflecting neon cyan and ember orange signs. Warm paper beige lighting coming from the cafe window. Street gray concrete and brushed metal textures. Cinematic realism, stylized 3D cartoon background, low-angle hero shot, soft condensation on glass, high detail --ar 9:16 --v 6.0 --style raw --s 250

---

## 4. Referencing Workflow & Parameters (`--cref` & `--sref`)

Once you generate the character sheets and environments above, upscale your favorites and copy their image URLs.

### **Character Consistency (`--cref`)**
Use `--cref <URL>` to keep Naya or Mina consistent across episodes.
*   **`--cw 100`** (Default): Copies the character's face, hair, AND outfit. Use this for 90% of your shots.
*   **`--cw 0`**: Copies ONLY the character's face (useful if you ever need to change their clothes, though your Style Bible locks their outfits).

**Example Application Prompt:**
> Extreme close up of Naya holding a cyan smartphone, looking anxious. Volumetric lighting, stylized 3D cartoon, cinematic realism --ar 9:16 --v 6.0 --cref <NAYA_SHEET_URL> --cw 100

### **Style Consistency (`--sref`)**
To ensure the lighting, textures (denim, brush metal, etc.), and color palette (C01-C10) remain strictly consistent across all generations.
*   Find 1-2 generations that perfectly capture your `stylized 3D cartoon + cinematic realism` vibe.
*   Append `--sref <STYLE_IMG_URL>` to your prompts.
*   Use `--sw 100` to `--sw 500` (Style Weight) to dictate how strongly the style should be applied.

### **Combining Characters and Style**
For the ultimate locked-in cinematic shot:
> Over-shoulder camera shot of Naya looking at Tick the neon fox sprite floating above her desk. Ember orange lamp glow. Stylized 3D cartoon, cinematic realism --ar 9:16 --v 6.0 --cref <NAYA_URL> <TICK_URL> --sref <WORKSPACE_URL> --sw 200

*(Note: Midjourney V6 allows multiple --cref URLs, but it blends them. Since Tick and Naya are separate entities, it's often best to generate them separately and composite, OR use regional prompting/panning if generating them together in one prompt).*