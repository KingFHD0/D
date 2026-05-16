# 06 — Social Media System

A complete operating system for NŪRA's social presence.
Designed so that any post made by any team member fits the family on first glance.

## 6.1 Platform Map

| Platform | Posting cadence | Format priority | Tone shift |
|---|---|---|---|
| **Instagram** | 4–5/week | Carousels > single posts > Reels covers | Editorial, slowest pace |
| **TikTok / Reels** | 3–4/week | Hook reels, AI-tool demos | Faster — but never frantic |
| **LinkedIn** | 2/week | Long-form post + 1 carousel | Professional, declarative |
| **YouTube** | 1–2/week | Long-form, masterclasses | Lecture-grade |
| **YouTube Shorts** | 3/week | Repurposed Reels | Same as Reels |
| **Facebook** | 2/week | Mirrored Instagram posts | Identical to IG |
| **X / Twitter** | Daily | Text + occasional image | Sharp, restrained |

## 6.2 Universal Visual Rhythm

Every NŪRA post — regardless of platform — uses these constants:

```
Surface:           Bone (#F4F2EE) or Carbon (#0A0A0B). No third surface for daily posts.
Padding:           8% of shorter edge on every side, on every canvas.
Type:              Söhne Medium for headline. Inter Regular for caption/source.
Brand mark:        Monogram bottom-left, 4% canvas height, with macron.
Sub-brand label:   Optional. Top-left, all-caps, +8% tracking, 1.5% canvas height.
Accent:            ≤ 1 per post, used only for the hook word, the highlight, or the CTA arrow.
```

## 6.3 Universal Safe Areas

| Canvas | Top safe zone | Bottom safe zone | Left/right |
|---|---|---|---|
| 1080×1350 (IG portrait post) | 88 px | 88 px | 88 px |
| 1080×1080 (IG square)        | 64 px | 64 px | 64 px |
| 1080×1920 (Story / Reel)     | 250 px (UI overlay risk) | 320 px (CTA UI) | 80 px |
| 1280×720 (YT thumb)          | 64 px | 80 px (duration overlay) | 80 px |
| 1200×630 (LinkedIn / OG)     | 64 px | 64 px | 80 px |

**Rule:** No critical type or logo within the platform's UI overlay area.

## 6.4 Grid System for Composition

A single 12-column grid scales across formats:

```
Cols:  12
Gutter:  4% of canvas width
Margins: 8% of canvas width
Baseline: 1.5% of canvas height (typography snaps to multiples)
```

This produces the "editorial calm" used on every post.

## 6.5 The Three-Tier Post System

Every NŪRA post is one of three tiers. The tier dictates layout and pacing.

### Tier 1 — Editorial (60% of feed)
Educational, quiet, white-space dominant.
- Single sentence headline. Single supporting line. Single CTA.
- 1 image OR 0 images (pure type).
- Surface: Bone.

### Tier 2 — Tonal (30% of feed)
Course launches, premium series, brand campaigns.
- Aurora gradient or Carbon surface.
- Display type, more dramatic.
- Optional editorial photo.

### Tier 3 — Performance (10% of feed)
Promotions, deadlines, launches with urgency.
- Carbon surface, Signal accent only.
- Strong CTA. Larger type.
- Used sparingly so it never loses power.

## 6.6 Series Architecture

Every recurring post belongs to a series. Each series has its own template.
The series label appears top-left, all-caps, +8% tracking.

| Series | Label | Cadence |
|---|---|---|
| **Field Notes** | `FIELD NOTES — №42` | 1/week (deep editorial) |
| **Prompt Patterns** | `PROMPT PATTERN — 07` | 2/week |
| **AI Tool Index** | `TOOL INDEX — 023` | 2/week |
| **Workflow Cuts** | `WORKFLOW — 012` | 1/week |
| **Cohort** | `COHORT 04 — DAY 17` | live during cohorts |
| **Quote Card** | `MARGIN NOTE` | 1/week |
| **Course Launch** | `INTAKE OPEN` | per launch |
| **Webinar** | `LIVE — JUL 18` | per webinar |

The label is the single most important consistency anchor on the feed.

## 6.7 CTA System

CTAs use a single pattern across the system:

```
[Verb] [Object]   →
```

Examples:
- `Read note   →`
- `Save patterns   ↓`
- `Open intake   →`
- `Reserve seat   →`

Rules:
- CTA always at the bottom of the composition.
- The arrow is a glyph from the brand icon set, not a Unicode arrow.
- CTA color = primary text color, never an accent.
- If the post has a Signal accent, the arrow inherits Signal — nothing else.

## 6.8 Engagement Pattern Logic

### Hook construction
```
[3–6 word claim, lowercase, declarative]
[1 supporting line, often a contradiction or pivot]
```

Examples:
- `most prompts fail. // not because models are weak. because briefs are.`
- `you don't need more tools. // you need fewer, used precisely.`
- `AI doesn't replace taste. // it amplifies it. ruthlessly.`

### Caption construction
```
[Lede — restate hook in your own voice]

[2–4 short paragraphs, each one idea]

[Optional list: 3 or 5 items, never 4 or 6]

[Closing line — quiet, not a sell]

— نُورا
```

The em-dash signature `— نُورا` (or `— NŪRA`) is the closing of every post over 80 words.

## 6.9 Hashtag Discipline

- 5 hashtags max, never 30.
- Lowercase: `#applied_intelligence` `#prompt_craft` `#ai_design` `#nura_field_notes`
- Two are brand-owned. Three are domain.
- Never trending-jacking. Never `#ai #love #motivation`.

## 6.10 Distribution Cadence (week template)

```
Mon  Editorial carousel — Field Notes or Prompt Pattern
Tue  Tool Index single post + Story spotlight
Wed  Quote card + LinkedIn long-post mirror
Thu  Reels — workflow cut
Fri  Course/cohort touchpoint
Sat  Repurpose: Reels → Shorts; Carousel → Twitter thread
Sun  Quiet day (1 quote story max)
```
