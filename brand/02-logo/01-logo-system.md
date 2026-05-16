# 02 — Logo System

The NŪRA mark is built on a single geometric idea: **a horizon of light reduced to its smallest possible expression.**
A bar above an N. A line of light above a name.

This is the entire logo system. Everything that follows is variation on that single idea.

## 2.1 Logo Family

| Variant | When to use |
|---|---|
| **Wordmark — Primary** `NŪRA` | Default for web, print, headers, partnerships. |
| **Wordmark — Editorial** `Nūra` | Long-form editorial, footnotes, captions. |
| **Monogram** `N̄` | App icon, favicon, social avatar, watermark, embossing. |
| **Symbol — Horizon** `▔` (a stand-alone horizon bar with a soft vertex) | Pattern, decorative, motion idents, background marks. |
| **Lockup — Horizontal** `N̄  NŪRA` | Hero placements where both mark and word are needed. |
| **Lockup — Stacked** monogram over wordmark | Square containers, merchandise, business cards. |
| **Bilingual lockup** `NŪRA · نُورا` | MENA-facing materials, bilingual launches. |

## 2.2 Construction — the Wordmark

The wordmark is **set in the brand display font (see §04) at a custom configuration:**

```
Font:           NŪRA Display (custom-tuned Söhne / Inter Display variable)
Weight:         Medium (500)
Tracking:       +40 (0.040em) at large sizes; +20 at small sizes
Optical size:   Display (>= 32px)
Case:           ALL CAPS for the primary wordmark
Macron:         A custom-drawn flat bar above the U, 1.4× the cap height in width,
                vertical position aligned to optical cap-line + 0.18em.
                Stroke = stem weight × 0.85.
```

The macron is the only non-systemic glyph in the logo. It is **never** decorative —
it is the brand. It is hand-tuned and replaced as a custom glyph in production files.

### Grid

The wordmark is constructed on a **10×4 unit grid**.
- Cap height = 4 units.
- Letter height = 4 units.
- Macron width = 5.6 units.
- Macron stroke = 0.55 units.
- Tracking unit = 0.4 units between glyphs.

## 2.3 Construction — the Monogram

```
N̄  →  the letter N in NŪRA Display Medium, with the macron extended to span the full
       cap-width of the N. The macron becomes a horizon line above the letter.
```

- Drawn inside a 1×1 square container with **0.5 unit safe-area** on every side.
- Used as the foundation of the app icon, favicon, and avatar.
- The horizon bar always aligns to a 7° optical adjustment above the cap-line — this prevents
  the bar from appearing to sit on top of the letter at small sizes.

## 2.4 Clear Space

```
Clear space = the height of the macron stroke × 8.
```

Approximation: in any layout, the empty space around the logo on every side
must equal at least the height of the capital letter. Twice that is preferred.

## 2.5 Minimum Sizes

| Surface | Minimum size |
|---|---|
| Web — wordmark | 64 px wide |
| Web — monogram | 24 px wide |
| Print — wordmark | 18 mm wide |
| Print — monogram | 6 mm wide |
| Favicon | 16 × 16 px (use monogram, single color, no macron at 16px) |
| App icon iOS | 1024 × 1024 (monogram on a single tonal background) |

> Below 16px, the macron is **dropped** and the monogram becomes a pure `N`. This is
> a deliberate degradation — never compress the macron, never let it touch the letter.

## 2.6 Color Pairings

| Background | Mark color |
|---|---|
| Carbon `#0A0A0B` | Bone `#F4F2EE` |
| Bone `#F4F2EE` | Carbon `#0A0A0B` |
| Graphite `#1A1A1D` | Bone `#F4F2EE` |
| Silver `#C9C9CD` | Carbon `#0A0A0B` |
| Brand gradient (Aurora) | Bone `#F4F2EE` |
| Photographic surfaces | Bone — only over surfaces with ≥7:1 contrast against the mark. |

The logo is **never** used in any accent color. Only Carbon, Bone, or Silver.
This is the single most enforced rule of the system.

## 2.7 Incorrect Usage

Do not:
- Stretch, condense, or rotate the wordmark.
- Recreate the macron in a different font.
- Apply drop shadows, glows, bevels, or strokes.
- Place over photography without the prescribed scrim (see §05.6).
- Use any color other than Carbon, Bone, Silver.
- Animate the wordmark by deforming letterforms — only opacity and translation are permitted.
- Use the monogram inside a circular container at sizes < 64 px (the macron will close the eye of the N).
- Recreate the bilingual lockup with mismatched optical sizes between Latin and Arabic.

## 2.8 Dark / Light Mode

| Mode | Mark color | Background |
|---|---|---|
| Light | Carbon | Bone |
| Dark | Bone | Carbon |
| Editorial dark | Silver | Graphite (rare, used for footers and credits only) |

The logo always uses tonal contrast — **never** an accent color, **never** a brand gradient
applied to the letterforms themselves. Brand gradients sit *behind* the logo, never in it.

## 2.9 Sub-brand Lockups

```
NŪRA  Academy
NŪRA  Studio
NŪRA  Lab
NŪRA  Live
NŪRA  Field Notes
```

Rules:
- The sub-brand name is set in the same font, **regular weight**, at **62%** of the wordmark's optical size.
- A **single fixed-width gap** equal to 1.5 cap-heights separates `NŪRA` and the sub-brand.
- The sub-brand uses sentence case, never all-caps.
- No vertical bar, slash, or bullet between them. The space is the divider.

## 2.10 Motion Identity

The macron is the carrier of motion.

- **Ident in:** the macron draws left-to-right at `cubic-bezier(0.2, 0.0, 0.0, 1.0)` over 600ms,
  then the wordmark fades in beneath it from 0 to 100% opacity over 320ms.
- **Ident out:** wordmark fades to 0 over 240ms, macron retracts right-to-left over 480ms.
- The motion is silent by default. If sound is required, use a single soft tonal swell — never a synth-stab.

## 2.11 Files (production export targets)

```
/02-logo/exports/
  nura-wordmark-light.svg
  nura-wordmark-dark.svg
  nura-monogram-light.svg
  nura-monogram-dark.svg
  nura-lockup-horizontal.svg
  nura-lockup-stacked.svg
  nura-bilingual.svg
  nura-app-icon-1024.png
  nura-favicon-32.png
  nura-favicon-16.png      ← macron-stripped variant
  nura-social-avatar-1080.png
```

Every SVG ships with `viewBox`, no embedded CSS, no filters, no raster fallbacks.
