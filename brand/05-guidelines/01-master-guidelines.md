# 05 — Master Brand Guidelines

This file is the single-page synthesis. Hand it to anyone — designer, developer,
agency partner, intern — and they can produce on-brand work in under a day.

## 5.1 The Brand In Twelve Lines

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

## 5.2 Layout System

### Grid
- **Web:** 12 columns, 96 px max gutter, 1440 max content width, 1280 default.
- **Mobile web:** 4 columns, 24 px gutter, 16 px page padding.
- **Print/social:** 12 columns, edge margin = 1/12 of canvas width.
- **Baseline grid:** 8 px (4 px allowed for fine-tuning labels only).

### Vertical pacing
- Hero block: 25–40% of viewport height.
- Section anchors: top of section starts at multiple of 8 px from previous section.
- Bottom of hero → first content block: 96 px desktop, 64 px mobile.

### Negative space
- A NŪRA layout has **40–55% empty surface** on hero areas.
- Empty space is a design element — not failure to fill.

## 5.3 Imagery Direction

| Image type | Use | Treatment |
|---|---|---|
| **Editorial portraits** | Instructors, founders, interviews | Available light, neutral wardrobe, shallow depth, soft contrast |
| **Architectural details** | Section anchors, course intros | Concrete, glass, brutalist surfaces, monochromatic |
| **Object stills** | AI tools, devices, books | Single object, single light source, hard shadow |
| **Generated AI imagery** | Hero campaigns | See §11 prompt system. Never literal robots. |
| **Screenshots / UI fragments** | Educational content | Always cropped to a meaningful region; never full-screen |

### Forbidden imagery
- Stock photos of "diverse team smiling at laptop."
- Robots, holograms, neon-lit faces.
- Generic AI brain or neural-network meshes.
- Floating hands typing in mid-air.
- "Code rain" or Matrix-style animations.
- Glitch effects.

### Approved photographic look
- Color grade: **muted shadows, neutral highlights, slight warm tilt** in midtones.
- Contrast: tonal — never crushed blacks.
- Grain: a trace, never aesthetic.
- Lens: 35mm or 50mm equivalent, no fisheye, no extreme wide.

## 5.4 Iconography

- **Stroke style:** 1.5 px on a 24 px grid. Round caps, round joins.
- **Single weight only.** No filled icons in the same composition as stroke icons.
- **Geometry:** orthogonal where possible; 45° diagonals; rare arcs.
- **Source:** Phosphor Icons (Light or Regular weight) or in-house extensions.
- Icons are **always Carbon or Bone** — never colored.

## 5.5 Component-Level Rules

### Buttons
- Primary: Carbon fill, Bone label, 8 px radius, 14 px Y / 20 px X padding.
- Secondary: 1px Carbon stroke, transparent fill, Carbon label.
- Tertiary: text-only, no underline until hover.
- No drop shadow on any button.

### Cards
- Radius: 16 px on hero cards, 12 px on content cards.
- Border: 1 px Fog (light) / 1 px Ash (dark).
- Shadow: only at elevation level 2+, and even then `0 8px 24px rgba(10,10,11,0.06)`.

### Inputs
- 1 px border. Carbon focus ring with 2 px Signal accent inside.
- 16 px X padding. 12 px Y padding.

## 5.6 Photography on Logos (the scrim rule)

When the logo sits over photography:
- A **15–25% Carbon scrim** sits behind the logo on light or busy imagery.
- The scrim is a soft radial fade — never a hard rectangle.
- Logo is always Bone over scrim, regardless of underlying image.

## 5.7 Don't / Do Reference Card

| Don't | Do |
|---|---|
| Use neon and glow effects. | Use tonal contrast and editorial lighting. |
| Stack three accent colors. | Use one accent per piece. |
| Crowd a hero with five elements. | Hero = mark + headline + a single concrete object. |
| Bold display type. | Medium display type. |
| Justify body copy. | Left-align, ragged-right. |
| Use stock laptop photos. | Use one architectural detail or no image at all. |
| Hide CTAs in 12 px text. | CTA is at least 16 px Medium, with a clear arrow. |
| Mix three fonts. | Two families. Three weights. Always. |
