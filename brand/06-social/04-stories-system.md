# 06.4 — Instagram Stories System

Stories are the brand's *whisper channel*. They are intimate, fast, and precise.
The system below covers eight reusable story templates. Every story uses 1080×1920.

## Universal story rules

```
Top safe zone:    250 px (avoid IG header overlay)
Bottom safe zone: 320 px (avoid IG reply UI)
Side margins:     80 px
Surface:          Carbon by default, Bone for editorial
Logo:             monogram, 4% canvas height, bottom-left within safe zone
Type:             Söhne Medium for headlines, Inter for body
Animations:       all transitions ≤ 320 ms, ease cubic-bezier(0.2, 0, 0, 1)
```

---

## ST-01 — Poll Story

```
Surface:        Carbon, with Aurora gradient blurred at 40% opacity behind type
Composition:
  Top:          Question, Söhne Medium 56px, Bone, 2 lines max
  Middle:       Native IG poll sticker, sized to fill 70% canvas width
  Bottom:       small caption "Poll closes in 24h", 14px, Silver
```

Place the sticker so its center sits on the optical center of the canvas
(roughly 48% from top, not 50%).

---

## ST-02 — Question Story

```
Surface:        Bone
Type:           Söhne Light, 44px, Carbon, 1 sentence
Sticker:        IG question sticker, 80% width
Below:          "Replies featured Friday", 14px Silver
```

Editorial calm. The question sticker becomes the whole interface.

---

## ST-03 — Countdown Story

```
Surface:        Aurora gradient
Composition:
  Top:          "INTAKE OPENS", 14px ALL CAPS Bone +8% tracking
  Center:       Native countdown sticker, sized to dominate
  Below:        Course title in Inter Medium 18px, Bone
  CTA:          "Tap to remind →"
```

The Aurora gradient is the only place the brand uses a gradient on a story background.

---

## ST-04 — Course Launch Story (3-frame sequence)

A 3-frame sequence designed to be posted in immediate succession.

**Frame 1 — Tease**
```
Surface:    Carbon
Center:     "Cohort 04" in Söhne Light 96px, Bone
Below:      single line "begins July 18", Silver
```

**Frame 2 — Promise**
```
Surface:    Aurora gradient
Center:     "Twelve weeks. One discipline." in Söhne Medium 48px, Bone
Below:      brief course outline as 3 line items
```

**Frame 3 — CTA**
```
Surface:    Bone
Center:     "Reserve seat →" 32px Söhne Medium, Carbon
Below:      "Limited to 80 places", 14px Silver, ITALIC OFF
Sticker:    IG link sticker, full-width
```

---

## ST-05 — AI Tool Spotlight Story

```
Surface:    Carbon
Composition:
  Top:      "TOOL INDEX — 023", 12px ALL CAPS, +8% tracking, Bone
  Center:   Tool name, Söhne Medium 64px, Bone
  Mid:      Single editorial UI screenshot crop, 60% width, on Fog panel
  Bottom:   "Full review on feed →"
```

The screenshot crop is always one feature — never a full app shot.

---

## ST-06 — Webinar / Live Reminder Story

```
Surface:    Carbon
Composition:
  Top:      Signal-accented live-dot (#3E6CF0), 14px, with "LIVE — IN 02 HOURS"
  Center:   Topic title, Söhne Medium 56px, Bone
  Below:    Host name, 18px Inter, Silver
  Sticker:  IG reminder sticker, full-width
```

The Signal-accented dot is the *only* color in the entire story.

---

## ST-07 — New Lesson / Field Note Alert Story

```
Surface:    Bone
Composition:
  Top:      "FIELD NOTE — №042"
  Mid:      Note title, Söhne Light 56px, Carbon
  Below:    1 sentence preview, 18px Inter, Carbon
  CTA:      "Read in bio →"
Animation:  the title fades in line-by-line over 480ms total
```

This story is the brand's flagship recurring post. Treat it as editorial cover art.

---

## ST-08 — Luxury Teaser Story

```
Surface:    Carbon, Aurora gradient mask at 30%, optionally with single architectural still photo cropped to 1080x1920 dimmed to 25%
Composition:
  Center:   Single sentence in Söhne Light 64px, Bone, tracking -1.5%
  Below:    a tiny date, 12px ALL CAPS Aurora, "07 . 18 . 26"
Animation:  type fades in over 600ms; date fades in 200ms after
```

This is the "Apple keynote" story — used 1–2 times per launch cycle, no more.
Its scarcity is what gives it weight.

---

## Story sequencing rules

- A story drop is **never more than 4 frames** unless it's a course-launch sequence (max 6).
- A frame is on screen for 5–7 seconds — design assuming a 5-second read.
- The first frame and the last frame are anchors: they decide whether the audience watches or skips.
- Use the `link` sticker on the final frame. Never on the first.
- Stickers use the brand's tonal range: black/white sticker styles only, never colored.
- Music: silent by default. If used, single ambient track at -18 LUFS.
