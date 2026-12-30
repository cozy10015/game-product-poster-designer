# 🎮 Game Product Poster Designer (Integrated Edition v2.0.0)

Repository: `https://github.com/cozy10015/game-product-poster-designer`

An AI Agent Skill suite designed to generate cinematic **2:3 promotional posters** featuring custom 2.5D/3D photorealistic characters holding exact reference products (gel blasters, tactical weapons, toys, or gadgets) alongside a complete **Bottom-Center Sci-Fi HUD Packaging & Accessory Breakdown**.

Now integrated with **`character-sheet-director`** so you can lock a custom character's identity (Character DNA + Reference Sheet) before generating posters, while keeping the default Korean tactical agent fallback when no sheet is attached.

## ✨ Key Features

- **100% Hard-Surface Product & Grip Fidelity:** Preserves exact weapon geometry, scopes, bipods, markings, and surface textures while holding strictly **one** primary weapon.
- **Locked Character Identity (`character-sheet-director` Integration):** Optionally generate a standardized **Character DNA** block and multi-view **Character Reference Sheet** first, then pass it directly into poster generation.
- **Complete Bottom-Center HUD Breakdown:** Parses both visual product boxes and text-based specification tables (e.g., Chinese spec sheets) to render every accessory, battery, cable, manual, and localized label inside a sci-fi HUD bar.
- **Dual Rendering Modes (2.5D Game Art & Authentic Human Skin):** Supports both stylized 2.5D/3D game art and **Authentic Photorealistic Human Skin** (micro-pores, subsurface scattering, natural moisture sheen, and organic textures).
- **Custom Character & Companion Styling:** Default Korean tactical agent in a midriff-baring smart fit-exercise-suit or military nano-suit (`mix-2colour`), multi-tone gradient hair highlights, shoulder companions (white fox, baby Thor/Loki), and real camera lens depth of field (`bokeh`).
- **Clean Remake Support:** Supports text-free and HUD-free poster remakes on demand.

## 📁 Repository Structure

```text
game-product-poster-designer/
├── README.md
├── QUICKSTART.md
├── LICENSE
├── .gitignore
├── src/
│   ├── game-product-poster-designer/
│   │   └── SKILL.md                           # Main poster designer skill (with character-sheet handoff)
│   └── character-sheet-director/
│       └── SKILL.md                           # Companion identity-lock skill (Thai UI, English prompts)
├── references/
│   └── integration-workflow.md                # Exact DNA -> Sheet -> Poster handoff rules
└── examples/
    ├── prompt-thai.md                         # Thai poster prompt template
    ├── prompt-english.md                      # English poster prompt template
    └── step-by-step-example.md                # Full walkthrough (CHARACTER 01 + M134 HD845A)
```

## 🚀 Installation & Usage

See [QUICKSTART.md](./QUICKSTART.md) for setup instructions, copy-paste prompt templates, and GitHub deployment steps.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](./LICENSE) file for details.
