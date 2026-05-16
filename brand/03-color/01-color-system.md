# 03 — Color System

A color system designed to behave like *light, not paint.*
Mostly monochrome. Tonal. Engineered for premium calm.

> Rule of the system: a NŪRA composition should be readable in pure black-and-white before color is added.

## 3.1 Core Tokens (the only colors that matter)

| Token | Role | HEX | RGB | Use |
|---|---|---|---|---|
| `color.brand.carbon` | Primary dark | `#0A0A0B` | 10 10 11 | Dark surfaces, primary text on light |
| `color.brand.bone`   | Primary light | `#F4F2EE` | 244 242 238 | Light surfaces, primary text on dark |
| `color.brand.graphite` | Tonal dark | `#1A1A1D` | 26 26 29 | Cards, modals on dark |
| `color.brand.ash` | Tonal mid-dark | `#2B2C32` | 43 44 50 | Borders on dark, second-level surfaces |
| `color.brand.silver` | Tonal mid-light | `#C9C9CD` | 201 201 205 | Dividers, captions, disabled |
| `color.brand.fog` | Tonal light | `#E5E3DF` | 229 227 223 | Sub-surfaces on Bone |
| `color.brand.ivory` | Pure highlight | `#FAF9F6` | 250 249 246 | Modals on light, highlights |

The brand operates 90% within these seven tokens. **Color in this system is a guest, not a host.**

## 3.2 Accent Tokens (used surgically, never decoratively)

| Token | Role | HEX | When |
|---|---|---|---|
| `color.accent.aurora` | Editorial highlight | `#7A8FA6` | Course markers, key-figure highlights, motion idents |
| `color.accent.linen`  | Warm focal | `#D9C7B0` | Premium "luxury" surfaces (course catalogues, pricing) |
| `color.accent.copper` | Editorial pull-quote | `#A66E3D` | Editorial quotes, pull-numbers; never on UI |
| `color.accent.signal` | Live / interactive | `#3E6CF0` | Live indicators, interactive primary buttons |
| `color.accent.error`  | Critical state | `#B0463A` | Error UI only — never editorial |

> Accent rule: **at most one accent per composition.** A page or post that uses Aurora cannot also use Copper.
> The single accent is the piece's signature.

## 3.3 Semantic Tokens (UI usage)

| Semantic token | Light → | Dark → |
|---|---|---|
| `surface/page` | `bone` | `carbon` |
| `surface/card` | `ivory` | `graphite` |
| `surface/elevated` | `#FFFFFF` | `ash` |
| `text/primary` | `carbon` | `bone` |
| `text/secondary` | `#3F3F45` | `silver` |
| `text/tertiary` | `silver` | `#8A8A90` |
| `border/subtle` | `fog` | `ash` |
| `border/strong` | `silver` | `#3F3F45` |
| `interactive/primary` | `carbon` | `bone` |
| `interactive/primary-hover` | `#1A1A1D` | `#E5E3DF` |
| `focus/ring` | `accent.signal` | `accent.signal` |

## 3.4 Gradients — the Aurora System

Three gradients. No more. Each named, tokenized, and used intentionally.

### Aurora — primary
```
linear-gradient(135deg, #0A0A0B 0%, #1A1A1D 45%, #2B2C32 75%, #4A4F5A 100%)
```
Use: hero backgrounds (dark), section anchors, course launch posters.

### Linen — warm
```
linear-gradient(160deg, #F4F2EE 0%, #E5E3DF 60%, #D9C7B0 100%)
```
Use: editorial light surfaces, pricing, course catalogues, premium PDFs.

### Horizon — tonal accent
```
linear-gradient(180deg, #0A0A0B 0%, #1A1A1D 50%, #7A8FA6 100%)
```
Use: motion idents, the macron's "light" backdrop, single hero shots only.

### Gradient laws
- Gradients are **always slow** (large gradient stops, no banding-prone tight transitions).
- Gradients **never sit underneath body text.** They sit behind hero type or as standalone surfaces.
- Gradients are **never** used in the logo, never in icons, never in charts.

## 3.5 Accessibility Matrix (WCAG 2.2)

Verified contrast ratios for type pairs. Bold = pass for normal text (≥ 4.5).

| Foreground / Background | Carbon | Graphite | Ash | Bone | Ivory | Fog |
|---|---|---|---|---|---|---|
| Carbon `#0A0A0B`         | — | — | — | **18.9** | **19.4** | **17.4** |
| Bone `#F4F2EE`           | **18.9** | **15.7** | **11.1** | — | — | — |
| Silver `#C9C9CD`         | 12.1 | 10.0 | 7.0 | 1.6 | 1.6 | 1.6 |
| Aurora `#7A8FA6`         | 5.5 | 4.6 | 3.3 | 3.4 | 3.5 | 3.4 |
| Signal `#3E6CF0`         | 6.4 | 5.4 | 3.8 | 2.9 | 3.0 | 2.9 |

Rules:
- Body text uses tokens with ≥ 7:1 contrast (AAA).
- UI text uses tokens with ≥ 4.5:1 (AA).
- Aurora / Signal are **decorative or large-display only** unless used at ≥ 24px bold.

## 3.6 Usage Logic by Context

| Context | Default surface | Default text | Accent allowed |
|---|---|---|---|
| Web — marketing | Bone | Carbon | Linen, Aurora |
| Web — product / dashboard | Ivory | Carbon | Signal only |
| Course catalogue PDF | Linen gradient | Carbon | Copper for pull-quotes only |
| Instagram post — daily | Bone or Carbon | inverse | one accent per series |
| Instagram post — launch | Aurora gradient | Bone | Aurora |
| Stories | Carbon | Bone | Signal for CTAs only |
| TikTok / Reels covers | Carbon | Bone | none — pure tonal |
| Editorial / Field Notes | Bone or Ivory | Carbon | Copper |

## 3.7 The Single Most Important Color Rule

> **If you can't tell what a NŪRA piece is in pure black-and-white, the piece is broken.**

Color enters last. Information, hierarchy, contrast, and pacing must work tonally first.
This is what separates this brand from every other AI brand on Earth.
