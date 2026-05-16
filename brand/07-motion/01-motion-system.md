# 07 — Motion System

Motion in NŪRA is a discipline of restraint.
The brand earns its premium feel from how things *don't* move.

## 7.1 Motion Principles

1. **Calm pace** — the eye is never asked to chase.
2. **Deliberate entry** — every animated element must justify why it moves.
3. **No bounce** — anywhere. Ever. Bounce is the cheapest motion in software.
4. **Mode flips, not zooms** — the brand prefers a clean change of surface to a camera move.
5. **Sound-aware silence** — motion is designed to work in silence. Sound is added only when it adds.

## 7.2 The Easing Library

Three curves. No more.

```css
--ease-soft:    cubic-bezier(0.2, 0.0, 0.0, 1.0);   /* default for fades, slides */
--ease-precise: cubic-bezier(0.4, 0.0, 0.2, 1.0);   /* for UI state changes */
--ease-ident:   cubic-bezier(0.6, 0.0, 0.2, 1.0);   /* the macron-draw curve */
```

The macron-draw curve is reserved for the brand ident only. Using it on UI is forbidden — it has too much weight.

## 7.3 Duration Library

```
--dur-50:   80ms    /* micro-interactions: hover, focus */
--dur-100:  160ms   /* small UI state changes */
--dur-200:  240ms   /* default for type fades */
--dur-300:  360ms   /* layout transitions */
--dur-500:  480ms   /* image reveals */
--dur-700:  600ms   /* hero entries, ident */
--dur-1000: 1000ms  /* "Apple keynote" hold-then-resolve moments */
```

Never use intermediate values. The system breathes on these tokens.

## 7.4 Movement Vocabulary

| Action | Property | Default |
|---|---|---|
| Fade | `opacity` | 0 → 1 over `--dur-200`, `--ease-soft` |
| Slide | `translateY` | 8px → 0 over `--dur-300`, `--ease-soft` |
| Slide-in (hero) | `translateY` | 24px → 0 over `--dur-700`, `--ease-soft` |
| Mode flip | `background-color` | linear over 33ms (1 frame) |
| Image reveal | `clip-path` | inset(100% 0 0 0) → inset(0 0 0 0) over `--dur-500` |
| Macron draw | `stroke-dashoffset` | full → 0 over `--dur-700`, `--ease-ident` |

**translateX is only used on the macron ident.** Horizontal slides on UI are not part of the system.

## 7.5 Stagger Logic

When multiple elements enter, they stagger by 80ms (no exceptions):

```
Element 1:   delay   0ms
Element 2:   delay  80ms
Element 3:   delay 160ms
Element 4:   delay 240ms
Element 5+:  cap at 320ms total to keep entries under 1s perceived
```

Maximum 5 staggered elements per scene. If you have more, group them.

## 7.6 The Brand Ident

The single piece of motion the entire system rests on.

```
0–600ms:   the macron stroke draws left → right with --ease-ident.
600–840ms: the wordmark "NURA" fades in from 0 to 1 opacity, with translateY(4px → 0).
840–1200ms: hold.
1200–1500ms: macron retracts right → left (240ms).
1500–1800ms: wordmark fades out.
```

Total ident length: **1.8s**.
A short variant (0.9s) exists for low-attention surfaces (story interstitials, reel intros).
A long variant (3.0s) exists for keynote / video opener — adds a 1.2s held breath after the wordmark.

## 7.7 UI Motion Recipes

### Button hover
```
80ms ease-precise.
background → primary-hover token, transform: none.
```

### Modal entry
```
overlay:     opacity 0 → 1, 200ms ease-soft.
modal:       opacity 0 → 1, translateY 16 → 0, 360ms ease-soft, delay 80ms.
```

### Card reveal on scroll
```
Each card:  opacity 0 → 1, translateY 24 → 0, 480ms ease-soft.
Stagger:    80ms between cards in the same row.
Triggered when 30% of card is in viewport.
```

### Section anchor
```
A horizon line (1px Silver) draws left → right over 700ms ease-soft when section enters viewport.
Headline fades in 80ms after the line begins drawing.
```

## 7.8 Sound Direction

If sound is added (rare):
- Single tonal swell, no synth-stab, no riser, no whoosh.
- Mastered to -18 LUFS.
- Tonal palette: low-frequency pad + a single soft bell on the macron's resolution beat.
- Never licensed pop music in a brand-led piece.
