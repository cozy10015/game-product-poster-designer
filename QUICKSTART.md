# ⚡ Quick Start Guide (v2.1.0 Integrated)

## 1. Install Both Skills

Copy the folders inside `src/` into your AI Agent's skills directory, or paste each `SKILL.md` into your AI Skill Manager:

- **Gemini / Custom Skill Manager:**
  - Create `game-product-poster-designer` and paste `src/game-product-poster-designer/SKILL.md`.
  - Create `character-sheet-director` and paste `src/character-sheet-director/SKILL.md`.
- **Claude Code / Cursor / Local Agents:**
  ```bash
  mkdir -p ~/.agent/skills/game-product-poster-designer
  mkdir -p ~/.agent/skills/character-sheet-director
  cp src/game-product-poster-designer/SKILL.md ~/.agent/skills/game-product-poster-designer/SKILL.md
  cp src/character-sheet-director/SKILL.md ~/.agent/skills/character-sheet-director/SKILL.md
  ```

## 2. Standard Poster Prompt Template (Default Character Fallback)

Attach your product/package reference image(s) and run:

```text
@game-product-poster-designer
Create a 2:3 promotional poster from the attached product reference:
- Brand (Top-Left): LEHUI 5656
- Model (Top-Right & Box Label): FAMAS
- Character Aesthetic: Adult female Korean character rendered in authentic 3D photorealistic human skin fidelity (natural micro-pores, subsurface scattering warmth, subtle athletic moisture sheen). Large expressive eyes looking at the camera, sexy lips, bangs hair styled with black-to-white-to-blue gradient highlights, and a cute baby Loki companion on her shoulder. Wearing a random mix-2colour smart fit-exercise-suit (midriff-baring top with shoulder and thigh tactical gear) in a playful sexy half-body action pose, holding ONLY ONE weapon matching the reference image with 100% intact details.
- Background: Valorant-inspired zombie survival ruins rendered with real-world camera lens depth of field (bokeh).
- Bottom-Center HUD Panel: Extract ALL visual accessories, the model-synced retail box, and every item listed in the reference spec table with their original localized labels inside a sci-fi HUD bar at the bottom-center.
```

## 3. Integrated Two-Step Workflow (Custom Locked Character)

1. **Step 1 — Lock Character Identity:** Run `@character-sheet-director` with your character reference image or description to get a **Character DNA** block and **Character Reference Sheet** (`PAGE A` / `3:4` grid).
2. **Step 2 — Generate Poster:** Run `@game-product-poster-designer` with the approved Character Reference Sheet + your product & package images (see `examples/step-by-step-example.md`).

## 4. Clean Remake Prompt Template (Text-Free & Realistic Skin)

Attach an existing generated poster and run:

```text
@game-product-poster-designer
Recreate this attached poster:
- Remove all text, logos, and bottom HUD elements cleanly
- Upgrade the character to authentic photorealistic 3D human skin fidelity (natural pores, subsurface scattering, realistic moisture sheen, and organic textures) while keeping the exact outfit, hair, companion pet, pose, and 100% weapon details
- Render the background with real camera lens depth of field (bokeh)
- Aspect ratio 2:3
```

## 5. Update Your GitHub Repository

```bash
git clone https://github.com/cozy10015/game-product-poster-designer.git
cd game-product-poster-designer
# Copy all extracted files from game-product-poster-designer-v2.1.0-fixed.zip into this folder
git add .
git commit -m "v2.1.0: Integrated skills with assets showcase and aligned documentation"
git push origin main
```
