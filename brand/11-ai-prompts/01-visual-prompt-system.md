# 11 — AI Visual Prompt System

The brand's image-generation playbook for Midjourney, Flux, DALL·E, and Stable Diffusion.
Every prompt below was tuned to produce on-brand imagery. Use them as-is, then iterate.

## 11.1 Prompt Architecture

Every NŪRA AI image prompt is built on five layers:

```
[ Subject ] · [ Material / Texture ] · [ Lighting ] · [ Composition ] · [ Style anchors ]
```

A complete prompt always names all five. Missing any layer produces generic output.

### Universal anchors (append to every prompt)
```
editorial photography, monochromatic palette, matte surfaces,
single soft light source, deep shadow, architectural restraint,
shot on Hasselblad, 50mm, f/2.8, no people in frame unless specified,
no neon, no holograms, no robots, no glow, no glitch
```

### Universal negatives (always apply)
```
--no neon, glow, holograms, robot, cyberpunk, glitch, lens flare,
HDR, oversaturated, plasticky, generic AI render, low contrast,
cliche AI brain, neural mesh, floating particles, motion blur
```

## 11.2 Master Style Strings

### Style — Editorial
```
editorial photography, soft natural light, muted shadows, warm-neutral midtones,
35mm or 50mm lens, shallow depth of field, architectural calm, premium minimal aesthetic,
1.5% luminance grain
```

### Style — Architectural
```
architectural still life, brushed concrete and matte metal, single softbox top-left,
hard shadow, deep negative space, monochrome palette, deliberate tonal gradient
```

### Style — Cinematic
```
cinematic still, 2.39:1 framing, soft directional lighting, faint atmospheric haze,
desaturated palette with a single warm temperature reference, ARRI Alexa color science
```

### Style — Editorial-Light (Bone)
```
soft daylight on bone-toned wall, warm cream undertone, single subject,
high-key photography but never blown out, gentle gradient on background
```

### Style — Editorial-Dark (Carbon)
```
charcoal graphite background, low-key photography, single grazing light,
matte black surfaces, soft tonal gradient toward edge of frame
```

## 11.3 Composition Library (the recurring scenes)

### C-01 — Solitary device on concrete
```
A single matte black device resting on polished concrete,
single softbox 45° from upper left, hard shadow falling to lower right,
empty space dominates the frame, monochromatic, editorial photography,
shot on Hasselblad 50mm f/2.8.
```

### C-02 — Architectural detail with brand mark
```
A clean architectural detail — a pillar, archway, or recessed alcove —
with a single horizontal light bar above eye level,
shot in monochrome, brutalist palette, soft natural light,
faint warm tilt in midtones, no people.
```

### C-03 — Editorial portrait of a maker
```
Portrait of a designer or technologist working at a calm desk,
warm available light from a north-facing window,
neutral wardrobe (charcoal, bone, oat),
medium-format film aesthetic, shallow depth of field at f/2,
no laptops in frame, focus on hands or face only.
```

### C-04 — Type as object
```
A single word or letter rendered as a physical object — extruded, cast in matte metal,
or carved from concrete — sitting on a clean surface,
single overhead softbox, hard shadow on the right,
monochromatic, no brand colors, editorial still life.
```

### C-05 — Aurora gradient backdrop
```
A seamless gradient backdrop from deep charcoal at the top to soft graphite at the bottom,
no objects, no text, just light and tone,
faint vignetting at the edges, used as a hero plate for typography.
```

### C-06 — Glass surface light study
```
A pane of glass on matte concrete, with a single light source casting a soft refraction
on the surface beneath, monochromatic, no people, no objects beyond the glass,
shot on a 50mm lens, film grain, cinematic stillness.
```

## 11.4 Subject Library (the recurring brand subjects)

| Subject | Prompt fragment |
|---|---|
| Course launch hero | `a single sentence carved into a concrete wall, raking light, no people` |
| AI workflow | `a precise paper diagram on a desk, hand-drawn, calm overhead light, no devices visible` |
| Field Note cover | `a closed leather notebook on bone-colored linen, single window light, editorial` |
| Cohort kickoff | `a wide architectural staircase ascending into soft top-light, no people, monochrome` |
| Tool index | `a single device, screen-off, on a polished surface, soft top-left light` |
| Live webinar | `a dim auditorium with a single illuminated lectern, deep wide shot` |
| Premium poster | `a billboard on an empty plaza at dusk, faint city skyline, golden-hour grade` |
| Editorial frame | `a single horizontal line of light across a matte black wall, cinematic, 2.39:1` |

## 11.5 Platform-Specific Notes

### Midjourney
- Append `--ar [aspect] --style raw --stylize 200 --v 6.1` for editorial photography.
- For graphic compositions: `--style raw --stylize 50 --v 6.1`.
- Use `--chaos 0` always — chaos is the enemy of brand consistency.
- For brand idents: keep stylize ≤ 100 to preserve graphic precision.

### Flux
- Pro/Dev models work well for the editorial style.
- Include `cinematic, sharp focus, professional photography, 8K detail, film grain` for higher fidelity.
- Lower CFG (3.0–4.5) for natural results; higher (6.0+) for graphic compositions.

### DALL·E 3 (via API or ChatGPT)
- DALL·E rephrases prompts internally. Front-load the most important constraints.
- Always include `monochromatic`, `editorial photography`, `no people unless specified`.
- For brand idents, request `vector art style` rather than describing photography.

### Stable Diffusion (SDXL / SD3 / Flux)
- Use a brand-trained LoRA if available.
- Negative prompt is critical — copy §11.1 universal negatives in full.
- Sampler: DPM++ 2M Karras, 30 steps, CFG 5.5.
- Hires fix at 1.5x for production.

## 11.6 Sample Production Prompts (copy-paste ready)

### Hero — Course Launch
```
A single horizontal bar of warm light cutting across a matte black concrete wall,
the bar appears to hover slightly off the surface, faint ambient glow beneath,
deep negative space above and below, cinematic 16:9, monochromatic,
no people, no text, editorial photography, shot on Alexa, 50mm,
single soft directional light, deep shadow, premium minimal aesthetic
--ar 16:9 --style raw --stylize 100 --v 6.1
```

### Field Note Cover
```
A closed leather-bound notebook resting on a bone-colored linen surface,
single north-facing window light, soft shadow falling away to the right,
warm-neutral palette, faint film grain, no other objects in frame,
editorial still life, shot on Hasselblad, medium format, 80mm, f/2.8,
muted shadows, restrained composition
--ar 4:5 --style raw --stylize 150 --v 6.1
```

### Reel Cover — Hook
```
A single capital letter "N" cast in matte black graphite, sitting on polished concrete,
a thin horizontal bar of light hovering above the letter, deep shadow,
cinematic stillness, monochromatic, editorial photography,
single softbox upper-left, 50mm, shallow depth of field
--ar 9:16 --style raw --stylize 100 --v 6.1
```

### Architectural Mood
```
A wide brutalist plaza at dusk, single illuminated horizontal line on a far wall,
soft atmospheric haze, no people, deep wide-angle composition,
monochromatic palette with faint warm tilt in midtones, cinematic 2.39:1,
shot on ARRI Alexa, 35mm
--ar 21:9 --style raw --stylize 150 --v 6.1
```

### Editorial Portrait — Instructor
```
A portrait of a thoughtful designer in their mid-30s, available light from a window,
charcoal wool sweater, shallow depth of field at f/2, no laptops or devices in frame,
focus on hands resting on a wooden desk, medium format film aesthetic,
warm-neutral grade, restrained editorial photography
--ar 4:5 --style raw --stylize 200 --v 6.1
```

## 11.7 Quality Gate (before shipping any AI image)

- [ ] No people unless explicitly part of the editorial portrait series.
- [ ] No neon, no glow, no robots, no holograms, no neural-mesh visuals.
- [ ] Single light source, single subject.
- [ ] Reads in pure black-and-white before color is checked.
- [ ] Composition has at least 30% negative space.
- [ ] Grain present but not stylized.
- [ ] Color grade matches the LUT in §10.4.
- [ ] Image is 4K minimum on the long edge for hero use, 2K for social.
