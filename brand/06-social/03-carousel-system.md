# 06.3 — Instagram Carousel System

A 7-slide narrative spine + an optional CTA slide. Inspired by Linear, Stripe Press,
and editorial long-form. Every NŪRA carousel ships in this exact structure.

## Canvas
`1080 × 1350` per slide. Same safe area, same monogram position, same series label across all slides.

## Architecture (the 7+1 spine)

```
Slide 01 — Hook
Slide 02 — Problem
Slide 03 — Reframe
Slide 04 — Method
Slide 05 — Example
Slide 06 — Counter
Slide 07 — Summary
Slide 08 — CTA (optional)
```

Each slide has a fixed role. Designers and writers fill the role; they do not invent new ones.

---

## Slide 01 — Hook

```
Surface:        Bone
Series label:   top-left, 12px ALL CAPS +8% tracking, Carbon
Slide counter:  top-right, "01 / 08", 12px Mono, Silver
Headline:       Söhne Light, 88px, Carbon, max 6 words, 2 lines
Sub-line:       Inter Regular, 18px, Silver, 1 line
Visual cue:     bottom-right small "swipe" arrow icon, 24px, Silver
Monogram:       bottom-left
```

The hook headline is the *only* place in the system where the type is intentionally over-sized.

---

## Slide 02 — Problem

```
Surface:        Bone
Headline:       Söhne Medium, 44px, Carbon, "The problem isn't ___"
Body:           Inter Regular, 18px, Carbon, 3 short paragraphs
Composition:    Headline at top third; body block at left half; right half empty (negative space)
```

The empty half is the design. Do not fill it.

---

## Slide 03 — Reframe

```
Surface:        Carbon (mode flip — this is the brand's signature carousel beat)
Headline:       Söhne Medium, 44px, Bone, "Try this instead:"
Body:           Inter Regular, 18px, Silver, single short paragraph
Single mark:    A small horizon symbol (§02) sits at top-center as a visual breath
```

The mode flip from Bone to Carbon is the carousel's emotional pivot.
Every NŪRA carousel uses it on slide 03 — never on a different slide.

---

## Slide 04 — Method

```
Surface:        Carbon
Headline:       Inter Medium, 24px, Aurora-accented number prefix, Bone text
Body:           Inter Regular, 18px, Silver
Layout:         Numbered list, 3 or 5 items (never 4 or 6)
                Each item is its own paragraph block with 32px gap
```

The Aurora numbering is the single accent for the entire carousel — used only here.

---

## Slide 05 — Example

```
Surface:        Carbon
Type:           Söhne Medium, 24px label "Example 01"
Code panel:     JetBrains Mono 16px on Graphite (#1A1A1D), 16px radius, 24px padding
                Up to 8 lines of prompt example.
Caption:        Inter Regular, 14px, Silver, below the panel
```

Code panels are the *only* containers used in the brand. They appear nowhere else.

---

## Slide 06 — Counter

```
Surface:        Bone (mode flip back)
Headline:       Söhne Medium, 44px, Carbon, "What this isn't:"
Body:           Inter Regular, 18px, Carbon, 3 short bullet points
                Bullets are em-dashes (—), never round dots
```

Slide 06 is where you defuse the cliché interpretation of your method.
This slide is what separates editorial education from listicles.

---

## Slide 07 — Summary

```
Surface:        Bone
Headline:       Söhne Light, 56px, Carbon, single sentence summary
Pull quote:     Optional. Söhne Light italic 24px (rare exception to "no italics" rule —
                allowed only here, only for pull quotes ≤ 12 words).
```

The summary slide is the screenshot. Design assuming it will be saved.

---

## Slide 08 — CTA (optional)

```
Surface:        Carbon
Composition:    Single-line CTA centered.
Type:           Söhne Medium, 32px, Bone
                "Read the full Field Note  →"
Below:          Inter Regular, 14px, Silver, single line:
                "nura.studio/notes/047"
Monogram:       large, 80px, centered above CTA
```

If the CTA slide is omitted, slide 07's summary becomes the post's outro and the caption carries the link.

---

## Carousel-wide rules

- Every slide has the same monogram size and position.
- Every slide has the slide counter (`xx / 08`).
- The mode-flip beat is **always** slide 03 (Bone→Carbon).
- The mode-flip back is **always** slide 06 (Carbon→Bone).
- One accent (Aurora) per carousel, used only on slide 04 numbering.
- Maximum 8 slides. A carousel that "needs" 10 slides is two carousels.

## QA checklist (run before publishing)

- [ ] Slide 01 reads in under 2 seconds.
- [ ] Slide 03 surface is Carbon.
- [ ] Slide 06 surface is Bone.
- [ ] Slide 07 holds up as a screenshot, on its own.
- [ ] No slide uses bold weight.
- [ ] Monogram is in the same position on every slide.
- [ ] Series label is identical on every slide.
- [ ] Caption ends with `— نُورا` or `— NŪRA`.
