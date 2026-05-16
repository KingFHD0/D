# 02 — Logo System (v2.0)

The NŪRA mark is built on a single architectural idea:
**a gateway of light — two pillars, a lintel above, and a prism beam passing through.**

This is the entire logo system. Every variant is a reduction of that one image.

> v1.0 of this system was a wordmark with a small macron. v2.0 elevates the mark to a structural symbol — the **Aperture-N** — which gives the brand a real ownable shape.

## 2.1 Logo Family

| Variant | When to use |
|---|---|
| **Aperture-N Monogram** | Default mark. App icon, favicon, social avatar, stationery, embossing. |
| **Wordmark — Primary** `NURA` with prism macron | Web, print, headers, partnerships. |
| **Lockup — Horizontal** Monogram + wordmark | Hero placements, business cards, signage. |
| **Bilingual Lockup** `NURA · نورا` | MENA-facing materials, bilingual launches. |
| **Prism Bar** | Decorative, dividers, motion idents, background mark. |
| **Wordmark — Editorial** `Nūra` (mixed-case) | Long-form editorial, footnotes only. |

## 2.2 The Aperture-N Monogram (the new flagship mark)

```
[ ━━━━━━━━━━━━━━━━━ ]    ← lintel (the macron, now structural)
[ █ ]   ╲    [ █ ]
[ █ ]    ╲   [ █ ]       ← prism diagonal cuts from
[ █ ]     ╲  [ █ ]         top-left pillar to bottom-right pillar
[ █ ]      ╲ [ █ ]
[ █ ]       ╲[ █ ]
```

**Construction (200×200 viewBox):**
- Lintel: 112×6 rounded rectangle, top.
- Two pillars: 22×140, vertical, separated by a clear column.
- Prism polygon: a parallelogram from the inside-top of the left pillar to the inside-bottom of the right pillar, filled with the **Aurora Prism** gradient.

The prism diagonal is the critical element — it transforms an architectural N into the **pass-through of light** that the brand is named for.

## 2.3 The Wordmark

```
  ┌━━━━━━━━━━┐                     ← prism macron over the U
N U R A
```

- Set in a heavy display weight (Söhne Buch / Halbfett at Medium 600).
- Tracking: -2.5% at display sizes — confidence, not delicacy.
- The macron is hand-tuned, drawn as a **prism gradient bar**, not a typeface glyph.
- The macron sits above the U and spans 84/720 of the wordmark width.

This is no longer a quiet wordmark — it's a confident one. The prism in the macron carries all the brand's color in a single 8-pixel-tall ribbon.

## 2.4 Clear Space

```
Clear space = the height of the lintel × 8.
```

In any layout, the empty space around the logo on every side must equal at least the height of the capital letter. Twice that is preferred.

## 2.5 Minimum Sizes

| Surface | Minimum size | Note |
|---|---|---|
| Web — wordmark | 96 px wide | macron at 12 px width minimum |
| Web — monogram | 32 px wide | prism diagonal preserved |
| Print — wordmark | 22 mm wide | |
| Print — monogram | 8 mm wide | |
| Favicon | 16 × 16 px | use **flat-prism** mono variant — see §2.10 |
| App icon iOS | 1024 × 1024 | full Aperture-N centered on Onyx, prism preserved |

> Below 16px, the prism diagonal is rendered as a flat single color (Signal Blue), and the lintel is dropped. This is the **Compact Aperture** form.

## 2.6 Color Pairings

| Background | Mark color | Prism |
|---|---|---|
| Onyx `#0A0A0B` | Bone `#F4F2EE` | full prism gradient |
| Bone `#F4F2EE` | Onyx `#0A0A0B` | full prism gradient |
| Slate `#0F1117` | Bone | full prism gradient |
| Mist `#9AA0AB` | Onyx | mono — Signal Blue only |
| Photographic surfaces | Bone over a 25% Onyx scrim | full prism gradient |

**The prism is never replaced by a single color (other than in the Compact Aperture sub-16px form).** Recoloring the prism is the single most enforced rule of the system.

## 2.7 Incorrect Usage

Do not:
- Stretch, condense, or rotate any element.
- Recreate the lintel or prism in a different gradient.
- Apply drop shadows, glows, bevels, or strokes to the mark itself.
- Put the prism diagonal on a different angle.
- Place over photography without the prescribed scrim.
- Animate by deforming the pillars — only opacity, translation, and the prism's left-to-right reveal are permitted.
- Use the bilingual lockup with mismatched optical sizes between Latin and Arabic.

## 2.8 Dark / Light Mode

| Mode | Pillars | Prism |
|---|---|---|
| Dark (default brand) | Bone | Full Aurora Prism gradient |
| Light | Onyx | Full Aurora Prism gradient |
| Editorial dark | Mist | Full Aurora Prism gradient (rare, footers/credits only) |
| Compact (≤16px) | inherits | Signal Blue (#3E6CF0) only |

## 2.9 Sub-brand Lockups

```
NURA  Academy
NURA  Studio
NURA  Lab
NURA  Live
NURA  Field Notes
```

Rules:
- The sub-brand name is set in the same display family at **40%** of the wordmark's optical size, **regular weight**.
- A vertical hairline divider (1px Mist) sits between `NURA` and the sub-brand, with 1.5 cap-heights of clear space on each side.
- Sub-brand uses sentence case, never all-caps.

## 2.10 Motion Identity

The prism diagonal is the carrier of motion.

- **Ident in (1.0s):**
  Frame 0–600ms — the lintel draws left-to-right at `cubic-bezier(0.6, 0, 0.2, 1)`.
  Frame 100–800ms — the two pillars fade in from below, staggered 80ms.
  Frame 400–1000ms — the prism diagonal reveals via clip-path from top-left to bottom-right.
- **Ident out (0.6s):**
  Reverse order, half durations.
- **Idle loop (subtle, 4s cycle):**
  The prism diagonal pulses its saturation by ±3% only. No movement of the geometry.

Sound (optional): a single tonal swell, no synth-stab.

## 2.11 Files

```
brand/02-logo/exports/
  nura-monogram-light.svg      ← Aperture-N on light
  nura-monogram-dark.svg       ← Aperture-N on dark
  nura-wordmark-light.svg      ← NURA + prism macron, dark on light
  nura-wordmark-dark.svg       ← NURA + prism macron, light on dark
  nura-lockup-horizontal.svg   ← Aperture-N + wordmark
  nura-bilingual.svg           ← NURA · نورا
  nura-symbol-horizon.svg      ← Prism bar (decorative)
  nura-app-icon.svg            ← 1024 app icon, Aperture-N on Onyx
  nura-feature-board.svg       ← Logo system reference board
```

Every SVG ships flat (no embedded CSS, no filters, no raster fallbacks).
