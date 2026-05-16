# 08 — Figma File Architecture

Specification for the master Figma file `NŪRA — Brand & Social System v1.0`.

## 8.1 Page Structure (top-level)

```
00 — Cover
01 — Brand Foundation
02 — Logo System
03 — Color System
04 — Typography
05 — Components
06 — Social Templates / Posts
07 — Social Templates / Stories
08 — Social Templates / Carousels
09 — Reels & TikTok Covers
10 — Motion References
11 — Mockups
12 — Export Assets
13 — Tokens (locked)
14 — Archive (hidden)
```

Each page corresponds to a folder in this brand repo.

## 8.2 Naming Conventions

Frames, components, and styles use a strict scheme:

```
[Type]/[Group]/[Variant]/[State]
```

Examples:
- `Component/Button/Primary/Default`
- `Component/Button/Primary/Hover`
- `Component/Card/Course/Default`
- `Template/Post/T-01-Quote/Bone`
- `Template/Story/ST-04-Launch/Frame-2`

Layers within frames use sentence-case descriptive names:
- `Series label`, `Headline`, `Body block`, `CTA arrow`, `Monogram`.

Never use:
- `Group 12`, `Frame 4`, `Rectangle 47`.

## 8.3 Components

Components are organized in three tiers:

### Tier 1 — Primitives
- Button (Primary, Secondary, Tertiary)
- Input (Text, Search, Code)
- Tag, Badge, Pill
- Icon (Phosphor Light + custom 12 brand icons)
- Divider (Horizontal, Vertical)

### Tier 2 — Compositions
- Series Label
- Slide Counter
- Code Panel
- Pull Quote
- CTA Block
- Monogram Block (with optional sub-brand)

### Tier 3 — Templates
- Each template T-01..T-10, ST-01..ST-08, Carousel slide types, Reel covers

Tier 3 templates compose Tier 2, which compose Tier 1.
This structure means a brand-wide change (e.g., new monogram size) ripples once through the system.

## 8.4 Variables (Figma)

Variables live on the locked `13 — Tokens` page and mirror `12-tokens/design-tokens.json`.

```
Color/Brand/Carbon         #0A0A0B
Color/Brand/Bone           #F4F2EE
Color/Brand/Graphite       #1A1A1D
Color/Brand/Ash            #2B2C32
Color/Brand/Silver         #C9C9CD
Color/Brand/Fog            #E5E3DF
Color/Brand/Ivory          #FAF9F6
Color/Accent/Aurora        #7A8FA6
Color/Accent/Linen         #D9C7B0
Color/Accent/Copper        #A66E3D
Color/Accent/Signal        #3E6CF0

Number/Spacing/4 ... 96    (8px grid + finer)
Number/Radius/Sm/Md/Lg     8 / 12 / 16
Number/Type/Display/Xl     72
...
String/Font/Display        "Söhne"
String/Font/Body           "Inter"
String/Font/Arabic         "29LT Bukra"
```

All components reference variables. **No raw HEX or pixel values inside components.**

## 8.5 Modes

Two color modes are configured at the file level: `Light` and `Dark`.
Components automatically swap surface and text via semantic variables (§03.3 token map).

A third mode `Aurora` is available on Tier-3 templates only — used for launch posters and dark editorial.

## 8.6 Auto-Layout Rules

- All Tier 2 and Tier 3 frames are auto-layout.
- Vertical auto-layout uses 8 / 16 / 24 / 32 / 48 / 64 / 96 spacing only.
- Padding within frames uses the same scale.
- Resizing: hug content vertically; fixed width per template.

## 8.7 Constraints

- Headline blocks: scale-to-frame.
- Monogram: pin bottom-left with fixed size.
- Series label: pin top-left.
- Slide counter: pin top-right.
- CTA: pin bottom or pin to last item in stack, depending on template.

## 8.8 Cover Page

The cover page is the file's hand-off surface. It contains:

```
- The wordmark (large)
- Version + date
- Page index with deep links
- Token snapshot (key colors, key type tokens)
- A single brand-philosophy sentence pulled from §01.1
- A "How to use this file" callout (3 lines)
```

## 8.9 Versioning

```
v1.0    — initial brand release
v1.x    — patch (token fixes, template refinements)
v2.0    — surface change (new sub-brand, new typeface license, new accent)
```

Every shipped version is exported to `12-export/release-history/` with PDF guidelines snapshot.
