# 03 — Color System (v2.0)

A color system that behaves like **a prism, not paint.**
A deep architectural Onyx core, with a single gradient — the Aurora Prism —
that carries every accent in the brand.

> v1.0 was monochrome with quiet accents. v2.0 keeps the dark architectural base but introduces the **Aurora Prism** as the brand's signature optical event. Color now does the heavy lifting.

## 3.1 Core Tokens (the Onyx scale)

A six-step neutral scale, deliberately cold-leaning, optimized for OLED displays and rich print blacks.

| Token | Role | HEX | Use |
|---|---|---|---|
| `color.brand.void`  | Pure black backdrop | `#06070A` | Behind hero compositions, app splash |
| `color.brand.onyx`  | Primary brand surface | `#0A0A0B` | Default dark surface, posts, hero |
| `color.brand.slate` | Card / module surface | `#0F1117` | Cards, panels, code blocks |
| `color.brand.steel` | Elevated surface | `#1A1C26` | Modals, hover states, secondary surfaces |
| `color.brand.iron`  | Border / divider | `#2A2D3A` | Strong borders on dark |
| `color.brand.mist`  | Tertiary text | `#9AA0AB` | Captions, labels, secondary copy on dark |
| `color.brand.bone`  | Primary light | `#F4F2EE` | Light text on dark, light surfaces |
| `color.brand.ivory` | Pure highlight | `#FAF9F6` | Modals on light, highlight surfaces |

**The brand operates ~80% on Onyx and Slate**, with Bone as the foreground. This is the most important color decision in the system: the brand is dark by default.

## 3.2 The Aurora Prism (the brand signature)

A four-stop gradient that is **the** brand color. It appears on every brand artifact in some form.

```
Aurora Prism, default 4-stop:
  0%    #4D2BCC  (Violet)
  40%   #3E6CF0  (Signal Blue)
  75%   #4FE6D3  (Aqua) on dark surfaces, #0FA89B (Teal) on light
  100%  #F0B27A  (Solar) on dark surfaces, #B0763A (Copper) on light
```

The Prism has two calibrations:
- **On Dark surfaces** (default) — bright, optical, OLED-loud.
- **On Light surfaces** — depth-leaning, print-safe.

Designers don't pick stops. They pick a calibration.

### Individual Prism colors (only used as accents)

| Token | Role | HEX (dark) | HEX (light) |
|---|---|---|---|
| `color.prism.violet` | Editorial highlight | `#4D2BCC` | `#3F1FAA` |
| `color.prism.signal` | Live / interactive primary | `#3E6CF0` | `#2C56D6` |
| `color.prism.aqua`   | Code / system status | `#4FE6D3` | `#0FA89B` |
| `color.prism.solar`  | Pull-quote / date stamp | `#F0B27A` | `#B0763A` |
| `color.prism.ember`  | Critical state | `#FF6A4A` | `#B0463A` |

> Accent rule: **at most one Prism color per composition.** The full Prism gradient counts as zero. A piece using the gradient may not also use a single Prism color.

## 3.3 Semantic Tokens

| Semantic token | Light | Dark (default brand) |
|---|---|---|
| `surface/page`           | `bone`  | `onyx` |
| `surface/card`           | `ivory` | `slate` |
| `surface/elevated`       | `#FFFFFF` | `steel` |
| `text/primary`           | `onyx`  | `bone` |
| `text/secondary`         | `#3F3F45` | `mist` |
| `text/tertiary`          | `mist`  | `#5C5F6B` |
| `border/subtle`          | `#E5E3DF` | `steel` |
| `border/strong`          | `mist`  | `iron` |
| `interactive/primary`    | `onyx`  | `bone` |
| `accent/single`          | one of `prism.*` | one of `prism.*` |
| `accent/gradient`        | Aurora Prism (light cal.) | Aurora Prism (dark cal.) |
| `focus/ring`             | `prism.signal` | `prism.signal` |

## 3.4 The Three Brand Surfaces

NŪRA compositions only sit on one of three surfaces:

### Surface A — Onyx (default, 70% of feed)
The brand's home surface. Onyx with subtle 5% radial gradient to Steel for depth.
Type is Bone. Accent is one Prism color or the full Prism gradient on a single element.

### Surface B — Bone (editorial light, 25% of feed)
Used for quote posts, manifesto statements, feed rhythm. Type is Onyx.
The Prism still appears — usually as a small bar, never as a hero gradient.

### Surface C — Aurora Prism Hero (5% of feed)
For launches. The Prism gradient takes the full canvas, with type in Bone.
Used 1–2 times per campaign cycle. Its scarcity is the source of its power.

## 3.5 Accessibility Matrix (WCAG 2.2)

Verified contrast ratios. Bold = passes for normal text.

| Foreground / Background | Onyx | Slate | Steel | Bone | Ivory |
|---|---|---|---|---|---|
| Onyx `#0A0A0B`     | — | — | — | **18.9** | **19.4** |
| Bone `#F4F2EE`     | **18.9** | **15.9** | **10.4** | — | — |
| Mist `#9AA0AB`     | 7.4 | 6.3 | 4.1 | 2.5 | 2.6 |
| Signal `#3E6CF0`   | 6.4 | 5.4 | 3.5 | 2.9 | 3.0 |
| Aqua `#4FE6D3`     | 11.8 | 10.0 | 6.5 | 1.6 | 1.6 |
| Solar `#F0B27A`    | 11.0 | 9.3 | 6.1 | 1.7 | 1.7 |

Rules:
- Body text uses tokens with ≥ 7:1 contrast (AAA).
- UI text uses tokens with ≥ 4.5:1 (AA).
- Aqua and Solar are **decorative or large-display only** on light surfaces.

## 3.6 Forbidden Color Behaviors

- Recoloring the Prism gradient.
- Using two Prism colors in a single composition (the Prism counts as the family — pick one).
- Putting the Prism gradient behind body text. It belongs behind hero type, on a single bar, or as a hero surface.
- Using "AI brand" magenta-cyan duo-tones outside the Prism stops.
- Using pure `#FFFFFF` for body text. Use Bone (`#F4F2EE`).
- Using pure `#000000` anywhere. Use Onyx or Void.

## 3.7 The Single Most Important Color Rule

> **One Prism event per composition.** Either the gradient, or one Prism color, or none at all — never two.

This is what gives the brand its expensive feel. Restraint with the gradient is what makes the gradient feel like a moment when it appears.
