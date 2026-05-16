# NŪRA — Brand Identity & Social Media System

> The applied intelligence academy.
> أكاديمية الذكاء التطبيقي.

A complete production-ready branding package for a luxury AI education and tools platform.
Designed to the standard of Apple, OpenAI, Stripe, Linear, Arc, and Pentagram.

---

## What this is

This repository is the **single source of truth** for the NŪRA brand. It is not a deck, not a moodboard, not a Figma file in disguise. It is a working specification:

- **Strategy** is written so a writer can use it tomorrow.
- **Design tokens** are W3C-style JSON so engineering can consume them directly.
- **Logo** ships as production SVGs.
- **Templates** ship as both written specs *and* preview SVGs you can render now.
- **AI prompts** are copy-paste ready for Midjourney, Flux, DALL·E, and SD.

---

## Index

```
brand/
├── 00-README.md                                         ← you are here
│
├── 01-foundation/
│   ├── 01-brand-strategy.md                             Brand strategy, audience, positioning, naming
│   └── 02-voice-and-tone.md                             Voice, tone, copy patterns, bilingual rules
│
├── 02-logo/
│   ├── 01-logo-system.md                                Logo system, construction, usage
│   ├── 02-logo-svg-specs.md                             Reference SVG construction details
│   └── exports/                                         Production SVGs
│       ├── nura-wordmark-light.svg
│       ├── nura-wordmark-dark.svg
│       ├── nura-monogram-light.svg
│       ├── nura-monogram-dark.svg
│       ├── nura-lockup-horizontal.svg
│       ├── nura-bilingual.svg
│       ├── nura-symbol-horizon.svg
│       └── nura-app-icon.svg
│
├── 03-color/
│   ├── 01-color-system.md                               Palette, gradients, accessibility
│   └── 02-color-swatches.svg                            Visual color reference
│
├── 04-typography/
│   └── 01-typography-system.md                          Type stack, scale, Arabic pairing, CSS
│
├── 05-guidelines/
│   └── 01-master-guidelines.md                          One-page synthesis: layout, imagery, components
│
├── 06-social/
│   ├── 01-social-system.md                              Platform map, rhythm, grid, series, CTAs
│   ├── 02-instagram-templates.md                        T-01 .. T-10 templates
│   ├── 03-carousel-system.md                            7+1 slide carousel architecture
│   ├── 04-stories-system.md                             ST-01 .. ST-08 story templates
│   ├── 05-reels-tiktok-system.md                        Cover, motion, subtitles, idents
│   └── previews/                                        Renderable preview SVGs
│       ├── t01-quote-post.svg
│       ├── t05-course-launch.svg
│       ├── t10-apple-style-slide.svg
│       ├── carousel-slide-03-reframe.svg
│       ├── story-st08-luxury-teaser.svg
│       ├── reel-cover-hook.svg
│       └── yt-thumbnail.svg
│
├── 07-motion/
│   └── 01-motion-system.md                              Easing, durations, ident, UI recipes
│
├── 08-figma/
│   └── 01-figma-architecture.md                         Pages, naming, components, variables, modes
│
├── 09-export/
│   └── 01-export-system.md                              Canvas list, safe areas, compression, naming
│
├── 10-mockups/
│   └── 01-mockup-system.md                              Mockup types, color grading, forbidden mockups
│
├── 11-ai-prompts/
│   └── 01-visual-prompt-system.md                       Midjourney, Flux, DALL·E, SD prompts
│
└── 12-tokens/
    └── design-tokens.json                               Single source of truth for Figma + engineering
```

---

## How to read it

1. Start with `01-foundation/01-brand-strategy.md` — the soul of the brand.
2. Move to `02-logo` → `03-color` → `04-typography` — the visual foundation.
3. `05-guidelines` synthesizes everything into a one-pager.
4. `06-social` and beyond are operational deliverables.
5. `12-tokens/design-tokens.json` is the source of truth for engineering and design ops.

---

## Quality bar

Every artifact in this system must answer YES to all four:
- **Quiet** — does it whisper, not shout?
- **Intentional** — is every pixel justified?
- **Editorial** — does it read like a magazine, not a billboard?
- **Timeless** — will it feel premium in five years?

If any answer is no, it does not ship.

---

## Quick reference (the brand in twelve lines)

1. The brand is **NŪRA** — applied intelligence academy.
2. The visual idea is **a horizon of light reduced to its smallest expression.**
3. The wordmark has a hand-tuned macron. It is non-negotiable.
4. The system is **monochrome by default.** Color is a guest.
5. Display type is **Söhne Medium**. Body is **Inter**. Arabic is **29LT Bukra / IBM Plex Sans Arabic**.
6. Spacing is **8 px-based**. Always.
7. Compositions must read in pure black-and-white before color is added.
8. **One accent per piece** — never two.
9. Photography is editorial, never stocky, never robotic.
10. Motion is calm, slow, and engineered. No bounce.
11. Tone is quiet authority — never hype.
12. If a piece doesn't feel expensive, it isn't done.
