# 09 — Export System

The production pipeline from Figma to delivery.
Every asset shipped by NŪRA passes through this system.

## 9.1 Canvas Sizes (master list)

| Asset | Size (px) | Aspect | Use |
|---|---|---|---|
| Instagram portrait post | 1080 × 1350 | 4:5 | Daily feed |
| Instagram square post | 1080 × 1080 | 1:1 | Retro / cross-post |
| Instagram story / Reel | 1080 × 1920 | 9:16 | Stories, Reels |
| TikTok | 1080 × 1920 | 9:16 | Same as Reel |
| YouTube thumbnail | 1280 × 720 | 16:9 | Long-form |
| YouTube end-card | 1920 × 1080 | 16:9 | Outro frame |
| Facebook post | 1200 × 630 | 1.91:1 | Feed |
| LinkedIn post | 1200 × 627 | 1.91:1 | Feed |
| LinkedIn carousel | 1080 × 1350 | 4:5 | Document carousel |
| X / Twitter post | 1600 × 900 | 16:9 | Feed |
| Open Graph (web) | 1200 × 630 | 1.91:1 | Social previews |
| App icon (iOS) | 1024 × 1024 | 1:1 | App stores |
| Favicon | 32 × 32, 16 × 16 | 1:1 | Web |

## 9.2 Safe Areas (canonical)

| Canvas | Top | Bottom | Left/Right | Notes |
|---|---|---|---|---|
| 1080×1350 | 88 | 88 | 88 | |
| 1080×1080 | 64 | 64 | 64 | |
| 1080×1920 | 250 | 320 | 80 | Top reserves IG header; bottom reserves reply UI |
| 1280×720 | 64 | 80 | 80 | Bottom reserves YT duration badge |
| 1200×630 | 64 | 64 | 80 | |

## 9.3 Export Settings

### Raster
```
Default:        PNG, sRGB, 8-bit, no embedded color profile (or sRGB if required)
Photography:    JPEG, sRGB, quality 88
Animations:     MP4, H.264, 60fps, CRF 18, no audio (audio added in post)
                          or 30fps for editorial reels
```

### Vector
```
Logo SVGs:      flattened, no <style>, no filters, no fonts (text outlined)
Icons:          24x24 viewBox, stroke 1.5, no fill, currentColor
Brand graphics: clean SVG with viewBox, ARIA title, no JS
```

### File naming
```
nura_[surface]_[template]_[variant]_[size].ext

Examples:
nura_ig_t01-quote_bone_1080x1350.png
nura_story_st04-launch_frame2_1080x1920.png
nura_reel_workflow-cut_cover_1080x1920.png
nura_yt_thumbnail_field-notes-042_1280x720.jpg
nura_logo_wordmark_dark_v1.svg
```

Never use spaces. Never use uppercase. Never use special characters.

## 9.4 Compression

| Asset | Tool | Target |
|---|---|---|
| PNG (text-heavy) | OxiPNG / pngquant | < 250 KB |
| JPEG (photo) | mozjpeg quality 88 | < 400 KB |
| MP4 (60s reel) | x264 CRF 18 → CRF 22 if needed | < 12 MB |
| SVG | SVGO with safe preset | comment headers preserved |

## 9.5 Thumbnail Optimization (YouTube)

```
Cover layout:
  - Single large word (Söhne Light, 240px)
  - Sub-line in Inter Medium (24px)
  - Optional editorial portrait, right third only, cropped to a single eye/feature
  - Brand monogram, bottom-left
Color check:
  - Surface contrast ≥ 12:1 against headline word
  - No accent — pure tonal
QA:
  - Read at 200×112 (the size YT shows on mobile)
  - If unreadable at that size, shrink content, increase margin
```

## 9.6 Pre-Flight Checklist

Before any asset ships, verify:

- [ ] Canvas size is exact, no rounding.
- [ ] Safe areas respected (no critical type in UI overlay zones).
- [ ] Type is outlined (vector exports) or font fully embedded (raster).
- [ ] Color uses tokens — no off-system HEX values.
- [ ] Brand monogram present and in correct position.
- [ ] Series label present and consistent.
- [ ] CTA exists where required.
- [ ] One accent maximum.
- [ ] Filename follows §9.3 convention.
- [ ] Compression target met.
- [ ] WCAG contrast verified (AA for UI, AAA for body).
- [ ] Mirrored variant exported if Arabic locale.

## 9.7 Localization (AR mirrors)

For RTL/Arabic posts:
- The series label moves to top-right.
- The slide counter moves to top-left.
- The monogram stays bottom-left (it is a logo, not flow content).
- Text is set in 29LT Bukra / IBM Plex Sans Arabic.
- Numerals: see §02.4 voice guidelines.
- File suffix: `_ar` before size: `nura_ig_t01-quote_bone_ar_1080x1350.png`
