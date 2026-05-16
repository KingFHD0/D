# 06.5 — Reels & TikTok System

The motion language of NŪRA. A discipline, not a style.
This system is what prevents short-form content from becoming the cliché AI-edu hype reel.

## Canvas
`1080 × 1920` for everything. Single source export, repurposed to TikTok, Reels, and Shorts.

## 6.5.1 The Three Reel Formats

| Format | Duration | Use | Pacing |
|---|---|---|---|
| **Editorial Reel** | 35–60s | Field Notes adaptations | 1 idea every 6–8s |
| **Workflow Cut** | 25–40s | AI tool demonstrations | 1 step every 3–4s |
| **Hook Reel** | 8–15s | Single-idea hooks | 1 beat every 1.5s |

## 6.5.2 Cover System (every reel ships with a deliberate cover)

```
Canvas:         1080 × 1920
Surface:        Carbon for hooks, Bone for editorial, Aurora for launches
Type:
  Hook word:    Söhne Light, 120px, single word in 100% width column
  Sub-line:     Inter Medium, 18px, Silver/Carbon
Composition:
  Hook word vertically centered (optical center, not geometric).
  Sub-line directly below, 24px gap.
  Series label top-left.
  Monogram bottom-left.
```

Cover examples:
```
[ Carbon background ]
prompts.            ← 120px Söhne Light, Bone, single-word
they're not the work.

[ Bone background ]
brief.              ← 120px Söhne Light, Carbon, single-word
not prompt.
```

The cover is **always a single word** as the hook anchor. Never two words. Never a sentence.

## 6.5.3 Subtitle Style (the Apple Keynote rule)

Subtitles are not afterthoughts. They are the brand on every frame.

```
Font:           Inter Medium (mono fallback for prompts)
Size:           48px (5% of canvas height)
Color:          Bone on Carbon background; Carbon on Bone background.
Outline:        none
Shadow:         none
Background:     a 12px-radius pill in Carbon @ 70% opacity (only on Bone surfaces or video)
Position:       bottom safe zone center, 280px from bottom edge
Word reveal:    1–3 words at a time, never the full line
Line length:    ≤ 5 words per visible chunk
Reveal timing:  word appears 80ms before it's spoken; clears 120ms after
```

Subtitles are **not karaoke-style highlight-the-word.** Words appear and disappear in clean cuts.
This is what separates NŪRA from creator-economy default.

## 6.5.4 Hook Animation Direction

The first 1.5 seconds of every reel is fixed:

```
Frame 0–600ms:    surface only — Carbon or Bone fades in from black
Frame 600–1200ms: hook word fades in, slight upward translate (8px), 600ms ease
Frame 1200–1500ms: sub-line fades in
Frame 1500ms+:     content begins
```

**No zooms. No whip-pans. No glitch transitions. No mid-frame text bouncing.**

## 6.5.5 Motion Graphics Language

Allowed motion vocabulary (the *only* allowed motion vocabulary):

| Motion | Purpose | Curve | Duration |
|---|---|---|---|
| **Fade** | Type entry/exit | `ease-out`, `cubic-bezier(0.2,0,0,1)` | 240–480ms |
| **Translate** | Slide up/down ≤ 16px | same | 240–360ms |
| **Mode flip** | Surface flip Bone↔Carbon | linear with 1-frame snap | 1 frame (33ms) |
| **Macron draw** | Brand ident only | `cubic-bezier(0.6,0,0.2,1)` | 600ms |
| **Crop reveal** | Image reveals from a clipping rect | ease-out | 480ms |

Forbidden motion:
- Bounce, elastic, overshoot.
- Scale that crosses 1.05x.
- Rotation outside of 0° (icons stay orthogonal).
- Whip pan.
- RGB split / chromatic aberration.
- Glitch.
- Page-curl.

## 6.5.6 Editing Pacing (the metronome)

Each reel is cut on a hidden metronome:

| Reel format | Beat length | Cuts per minute |
|---|---|---|
| Editorial | 6 sec | ~10 cuts/min |
| Workflow Cut | 3 sec | ~20 cuts/min |
| Hook | 1.5 sec | ~40 cuts/min |

Cuts always happen on the syllable, not between sentences.
Audio cross-fades are 80ms — never hard cuts unless intentional.

## 6.5.7 Intro / Outro Idents

**Intro ident** (first 1.5s):
```
Frame 1:  black
Frame 2-12 (33-400ms):  the macron draws left-to-right
Frame 13-22 (400-720ms):  monogram letter "N" fades in below
Frame 23-30 (720-1000ms):  "NŪRA" wordmark fades in for editorial reels only
```

**Outro ident** (last 1.5s):
```
Hold final frame for 600ms.
Type fades down.
Monogram resolves at center.
A single white horizon line draws across the bottom 30% of the frame, 480ms.
Hold 240ms.
End.
```

The outro is the brand promise visualised. It plays on every reel without exception.

## 6.5.8 Audio Direction

- Voiceover only. No music under voiceover for editorial reels.
- For Workflow Cuts, ambient pad at -24 LUFS allowed.
- For Hook Reels, single hit on the brand mark only — no bass-drop sound effects.
- Voiceover EQ: light high-shelf at +1.5dB above 6kHz; gentle de-essing.

## 6.5.9 Title Cards (Mid-reel)

Used to break a reel into chapters.
```
Surface:    Mode-flipped from previous frame
Type:       Söhne Light 64px, single word, centered
Hold:       0.8s
Transition: hard cut to next chapter
```

Single-word title cards are a brand signature — `method.`, `proof.`, `caveat.`, `next.`

## 6.5.10 Caption Card (Reel description)

Reel captions follow the social caption pattern (§06.8) but are 1–3 lines maximum.
Always ends with `— نُورا` or `— NŪRA`.
