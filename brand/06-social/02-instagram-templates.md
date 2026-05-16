# 06.2 — Instagram Templates

Production-ready templates for every Instagram surface.
Each template is grid-defined, type-defined, and color-defined.
A designer should be able to rebuild any of these in under 20 minutes in Figma.

---

## Canvas conventions

```
Portrait post:  1080 × 1350
Square post:    1080 × 1080
Story / Reel:   1080 × 1920
Carousel slide: 1080 × 1350
```

All templates use the universal grid (§06.4) and the safe areas (§06.3).

---

## T-01 — Quote Post

**Use:** Margin Notes series, founder quotes, editorial pull-quotes.

```
Surface:         Bone
Layout:          Single block, vertically centered, 70% canvas width
Type:
  Display:       Söhne Light, 88px, line-height 1.05, tracking -1.5%
  Attribution:   Inter Regular, 14px, tracking +8%, ALL CAPS, Silver
Composition:
  ┌──────────────────────────────────────────┐
  │  MARGIN NOTE  №18                        │  ← series label, top-left, 14px label
  │                                          │
  │                                          │
  │                                          │
  │  most prompts fail.                      │  ← display, light weight
  │  not because models are weak.            │
  │  because briefs are.                     │
  │                                          │
  │                                          │
  │                                          │
  │  N̄    NŪRA · Field Notes                 │  ← monogram + sub-brand
  └──────────────────────────────────────────┘
Accent:          none — pure tonal
```

---

## T-02 — AI Tip Post (single)

**Use:** Daily quick-hit tip with a 1-prompt example.

```
Surface:         Bone
Layout:          Top label / centered hook / bottom code block / monogram
Type:
  Label:         Inter 12px ALL CAPS +8% tracking, Carbon
  Hook:          Söhne Medium, 64px, -1.5% tracking, Carbon, max 2 lines
  Code:          JetBrains Mono 18px, Carbon on Fog (#E5E3DF) panel, 16px radius
Composition:
  Top:    PROMPT PATTERN — 07
  Mid:    "Write the brief, not the prompt."
  Btm:    Code panel (60% width), 1 line of prompt example
  CTA:    "Save full pattern  →"
Accent:          Aurora on the arrow only.
```

---

## T-03 — Educational Carousel (8-slide system)

See §06.3-carousels.md for the full 8-slide architecture.

Master-frame conventions:
```
All 8 slides:    1080×1350, identical safe area, identical monogram position
Series label:    same on every slide, with a slide counter (`01 / 08`)
```

Slide-to-slide consistency rules:
- Hook size identical across slides 1, 4, 8 (book-end frames).
- Body slides 2, 3, 5, 6, 7 use the smaller heading size.
- Every slide has the slide-counter top-right.
- Every slide has the monogram bottom-left.

---

## T-04 — Tool Recommendation Post

**Use:** AI Tool Index — single tool spotlighted.

```
Surface:         Bone
Composition:
  ┌──────────────────────────────────────────┐
  │  TOOL INDEX — 023                        │
  │                                          │
  │  [ Tool name display, 56px Söhne Med ]   │
  │  [ One-line position, 18px Inter ]       │
  │                                          │
  │  ┌──────────────────────────────────┐    │
  │  │  Editorial-toned UI screenshot  │    │
  │  │  cropped to a single feature    │    │
  │  └──────────────────────────────────┘    │
  │                                          │
  │  Strengths        — terse, 3 bullets     │
  │  Trade-offs       — terse, 2 bullets     │
  │  Best for         — single sentence      │
  │                                          │
  │  N̄  Save full review →                   │
  └──────────────────────────────────────────┘
```

The screenshot is the only photographic content. It is always on a Fog panel with 1px Silver border.

---

## T-05 — Course Launch Poster

**Use:** Tier-2 (Tonal) post for new course / cohort intake.

```
Surface:         Aurora gradient (135deg)
Type:
  Label:         "INTAKE OPEN — COHORT 04", Bone, 14px +8% tracking
  Display:       Söhne Light, 96px, Bone, tracking -2%
  Sub-display:   Inter Regular, 18px, Silver
  CTA:           Söhne Medium, 18px, Bone, with Aurora-accented arrow
Composition (rule of thirds):
  Top third:     Series label
  Middle third:  Course title (display)
  Bottom third:  Two-line course brief + CTA + monogram
Photography:     None. Type carries the post entirely.
Accent:          Aurora is the surface itself, so accent = Bone.
```

---

## T-06 — Webinar / Live Announcement

```
Surface:         Carbon
Composition:
  Top-left:    LIVE — JUL 18 · 19:00 GST  (Signal-accented dot before LIVE)
  Center:      Topic, Söhne Medium, 64px, Bone
  Below:       Speaker name + role, 16px Inter, Silver
  Bottom-right: countdown frame: "in 03 days"
  CTA:         "Reserve seat →"
```

The single Signal-accent (#3E6CF0) live-dot is the only color. Everything else is tonal.

---

## T-07 — Testimonial Post

```
Surface:         Bone
Type:
  Quote:       Söhne Light, 44px, Carbon
  Person:      Inter Medium, 16px, Carbon
  Role:        Inter Regular, 14px, Silver
Composition:
  ┌──────────────────────────────────────────┐
  │  ALUMNI · COHORT 02                      │
  │                                          │
  │  "I stopped writing prompts and          │
  │   started writing briefs.                │
  │   The work changed in a week."           │
  │                                          │
  │  ──────                                  │
  │                                          │
  │  Layla R.                                │
  │  Brand Designer · Riyadh                 │
  │                                          │
  │  N̄                                       │
  └──────────────────────────────────────────┘
```

A single 64px-wide silver rule sits between the quote and the attribution — the only horizontal divider in the brand.

---

## T-08 — Feature Comparison Post

**Use:** Side-by-side comparison of two AI tools / two prompts / two workflows.

```
Surface:         Bone, with vertical 1px Silver divider at center
Each side:       Independent label (top), 24px display heading, terse 4-line body
Bottom:          Single takeaway sentence centered across both columns
Monogram:        Centered bottom
```

The divider's vertical centering is non-negotiable. It is the visual signature of this template.

---

## T-09 — Minimal Promotional Poster

```
Surface:         Carbon
Type:
  Display:     Söhne Light, 120px, Bone, max 1 line
  Date:        Inter Medium, 18px, Aurora
  CTA:         16px, Bone, arrow Aurora
Composition:    type stack centered. Nothing else on the canvas. Monogram bottom-left.
```

The "less is more" piece. Used once a month maximum to preserve power.

---

## T-10 — Apple-Style Educational Slide

**Use:** Single-concept teaching post in the style of Apple keynote slides.

```
Surface:         Carbon (or sometimes Aurora gradient)
Composition:
  Center:      A single number, word, or symbol — Söhne Light, 240px
  Below:       One sentence of explanation, 24px, Silver
Example:
  ┌──────────────────────────────────────────┐
  │                                          │
  │                                          │
  │                  47                      │  ← display 240px
  │                                          │
  │   The number of prompt patterns          │
  │   that cover 90% of professional         │
  │   AI work.                               │
  │                                          │
  │  N̄                                       │
  └──────────────────────────────────────────┘
```

This template is the most copied — make sure the type sits on the optical center, not the geometric center (raise by ~3% canvas height).
