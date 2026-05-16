# 10 — Mockup System

Mockups are how the brand is *shown*. They are the difference between a deck and a decision.
Every NŪRA mockup follows the rules below, regardless of the surface.

## 10.1 Mockup Principles

1. **One scene, one subject.** A mockup has one focal object. No collages.
2. **Architectural, not aspirational.** No coffee. No plants. No "lifestyle."
3. **Single light source.** Usually top-left, soft, with an honest shadow.
4. **Tonal palette only.** Mockup environments are concrete, glass, brushed metal, matte black.
5. **Brand-grade props only.** Books, devices, paper. No knick-knacks.

## 10.2 Mockup Types

### MK-01 — MacBook on Concrete
```
Scene:        a 16" MacBook Pro (Space Black) on a polished concrete surface
Light:        single softbox top-left, 45° angle
Crop:         the laptop fills 60–70% of the frame
On screen:    a NŪRA web page, hero section visible, no chrome
Color grade:  shadows lifted slightly, neutral whites, +1.5 warmth in midtones
```

### MK-02 — iPhone Held in Hand (Editorial)
```
Scene:        iPhone 15 Pro (Natural Titanium), in a hand, against a Bone wall
On screen:    A NŪRA Instagram post (use T-01 Quote template)
Crop:         vertical 3:4, hand and phone occupy left half
Light:        north-facing window light only
Color grade:  cool shadows, warm midtones, no saturation push
```

### MK-03 — Billboard / Out-of-Home
```
Scene:        an architectural plaza with a single large vertical billboard
Billboard:    NŪRA Aurora-gradient surface with a single sentence in Söhne Light 240px
Crop:         16:9, billboard centered, occupies 30% of frame width
Foreground:   minimal — a single passerby silhouette far below for scale
Color grade:  desaturated, late-afternoon golden hour
```

### MK-04 — Minimal Office Branding
```
Scene:        a reception wall, brushed concrete or oak panel
Brand mark:   the NŪRA monogram, dimensional metal (brushed nickel or bronze) at 600mm tall
Crop:         16:9, wall fills frame, monogram top-third
Light:        single grazing light from the right to catch the monogram's edge
```

### MK-05 — App UI Mockup
```
Scene:        iPhone 15 Pro hovering against a Carbon backdrop
On screen:    NŪRA Academy app — a course detail screen
Crop:         vertical 9:16, phone centered
Lighting:     soft top light + a single Aurora-tinted edge light on the right side of the device
Effect:       the screen contents are sharp; the device body has a soft gaussian below 8% blur
```

### MK-06 — Luxury Poster (Editorial)
```
Scene:        a printed poster pinned to a Bone wall by a single brass pin
Poster:       NŪRA Course Launch poster (T-05)
Crop:         portrait 4:5, poster centered, with 12% breathing room each side
Light:        soft, slightly warm, raking from upper-left
Detail:       a faint shadow of the pin; one corner of the poster lifted by 2°
```

### MK-07 — Dark Editorial Scene
```
Scene:        a dark room, a single architectural detail (pillar, archway, glass partition)
Brand element: the NŪRA wordmark projected as light onto a wall (achieved as a gobo effect in 3D render or composited)
Crop:         16:9, wide, brand mark occupies far-right third
Light:        the wordmark itself is the only meaningful light source
```

## 10.3 Mockup Production Stack

| Tool | Use |
|---|---|
| Figma | Layout + initial composition |
| Cinema 4D / Blender | 3D mockups (MK-01, MK-04, MK-05, MK-07) |
| Photoshop | Final color grade + grain |
| AfterEffects | Animated mockups (the laptop tilting, the phone swiping) |

## 10.4 Color Grading (production LUT)

A single in-house LUT, applied to every mockup:
```
Shadows:     lifted +6, slight cool cast (-200K)
Midtones:    warm tilt +2, contrast preserved
Highlights:  rolled off, never clipped
Saturation:  desaturated reds and oranges (-20%)
                slightly elevated teal (+5%)
Grain:       1.5% luminance noise
```

The LUT exists as a `.cube` file in `10-mockups/grades/nura-tonal.cube`.

## 10.5 Forbidden Mockups

- Floating devices on glossy reflective gradient backgrounds (the 2015 startup style).
- "Hand holding phone with a stock UI shot" purchased templates.
- Glassmorphism overlays in front of devices.
- Multiple devices in a row (the "responsive design" cliché).
- Cracked screens, broken devices, anything intentionally distressed.
