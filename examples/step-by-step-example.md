# Step-by-Step Example: Character Sheet + M134 HD845A Poster

## Step 1: Lock the Character Identity

Invoke `@character-sheet-director` with your character reference image (e.g., `assets/character_ref.png`).

**What you get:**
1. A **Character DNA** block (60–100 words in English) capturing hair, eyes, facial marks, proportions, outfit, and 3 identity anchors.
2. A **Sheet Prompt** for generating a clean multi-view `Character Reference Sheet` (`3:4` Editorial Grid).

Generate the sheet image using the Sheet Prompt + your original reference image, and save it (e.g., `assets/character_01_sheet.jpeg`).

## Step 2: Prepare Product & Package References

Gather the product images you want showcased on the poster:
- Main product hero image (e.g., `assets/product-ref-01.png` — M134 Gatling rotary blaster)
- Package / accessory diagram or spec sheet (e.g., `assets/product-ref-03.jpg`, `assets/product-ref-04.png` — kraft box `HD845A`, rotary barrel, nylon handle, grip, USB cable, modular battery)

## Step 3: Generate the Promotional Poster

Invoke `@game-product-poster-designer` and attach **both**:
1. Your locked Character Reference Sheet (`assets/character_01_sheet.jpeg`)
2. All product & package reference images (`assets/product-ref-01.png`, `assets/product-ref-03.jpg`, `assets/product-ref-04.png`)

Optional prompt instructions:
```text
@game-product-poster-designer
Brand (top-left): M134
Model (top-right): HD845A
Character: Use the attached Character Reference Sheet (CHARACTER 01)
Companion: Small stylized white fox perched on shoulder
HUD Panel: Include the HD845A kraft box and all 5 parts with original Chinese labels
```

## Step 4: Verify Output

Check the generated `2:3` poster against both references:
- Character face, hair, scars, and palette match `assets/character_01_sheet.jpeg`.
- Weapon silhouette, barrel count, handle placement, and markings match `assets/product-ref-01.png`.
- Corner typography (`M134` / `HD845A`) matches the model code printed on the box inside the bottom HUD panel.
- All 5 package components and localized labels appear cleanly without clipping.
