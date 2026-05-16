# Logo — Reference SVG Specifications

These specifications let a designer reproduce the logo precisely in Figma or Illustrator
without reverse-engineering it from a raster file.

## Wordmark — primary

```
viewBox: 0 0 480 160
Cap height: 96
Tracking: 40 / 1000 em
Glyphs: N Ū R A
Font: NŪRA Display, Medium (500)
Macron over U:
  Type: filled rectangle with rounded ends, radius = stroke / 2
  Width: cap-height × 1.40 = 134.4
  Height: stem-weight × 0.85 ≈ 11.0
  Position: horizontally centered over U; vertically (cap-top - 0.18 × cap-height)
Color: token color.brand.carbon (#0A0A0B) on light surfaces;
       token color.brand.bone   (#F4F2EE) on dark surfaces.
```

## Monogram

```
viewBox: 0 0 160 160
Glyph: N at cap-height 96, horizontally and optically centered (optical center = +1.5px right)
Macron above N:
  Width: stem-to-stem distance of N, extended ±2px each side
  Height: stem-weight × 0.85
  Y-offset: cap-top - 0.20 × cap-height (deeper than wordmark for square balance)
Padding: 32px on every side (safe area)
```

## Symbol — Horizon

```
viewBox: 0 0 160 24
A single rounded rectangle:
  Width: 120
  Height: 6
  Radius: 3
  Center-aligned in viewBox
Used decoratively as a brand mark, divider, or motion ident asset.
```

## Bilingual lockup

```
[ NŪRA ]   [ ·  ]   [ نُورا ]
- Latin wordmark at full size.
- Arabic word "نُورا" optically size-matched to the cap-height of NŪRA.
- Separator: a single dot from the body font at 60% opacity.
- Gap: cap-height × 1.5 on each side of the dot.
- Baseline: Arabic baseline aligned to Latin baseline; verify optically per cut.
```

## Notes for Figma reconstruction

- Use **Inter Display** as a temporary stand-in until the licensed display face (Söhne / Aeonik / GT America Mono) is selected. The macron is drawn manually as a Rectangle layer — never typed.
- Letter outlines are flattened in production exports (no live text in the master logo file).
- Source file ships with the live-text version on a hidden layer for future re-tuning.
