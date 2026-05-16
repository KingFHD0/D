# 04 — Typography System

Type is the loudest thing in this brand. Everything else is restraint.

## 4.1 Typeface Selection

NŪRA uses a **two-family system** plus an Arabic pairing. No third family is permitted.

| Role | Primary face | Acceptable substitutes (web/system fallback) |
|---|---|---|
| **Display & Headline** | **Söhne** (Klim) — Buch / Halbfett | Aeonik, GT America, Inter Display |
| **Body & UI** | **Inter** — Regular / Medium / Semibold | system-ui |
| **Mono / Code / Specs** | **JetBrains Mono** — Regular / Medium | ui-monospace |
| **Arabic Display** | **29LT Bukra** (Pro) — Light / Regular / Medium | Noto Naskh Arabic, IBM Plex Sans Arabic |
| **Arabic Body** | **IBM Plex Sans Arabic** — Regular / Medium | Tajawal |

Rationale:
- Söhne carries Apple-tier neutrality with a slightly humanist edge. It does not "look like an AI brand."
- Inter is the most engineered screen face in production today; it pairs invisibly with Söhne.
- 29LT Bukra is the Arabic equivalent of Söhne — geometric, modern, editorial.
- JetBrains Mono is used **only** for prompts, code, and parameter callouts — never for branding.

> If Söhne licensing is unavailable at launch, the project ships on **Inter Display + Inter** until cleared. The system is designed to gracefully degrade.

## 4.2 Type Scale (modular, 1.250 ratio, base 16)

| Token | Use | Size (px) | Line | Tracking |
|---|---|---|---|---|
| `type/display-2xl` | Hero billboard | 96 | 0.95 | -2.5% |
| `type/display-xl`  | Hero | 72 | 0.98 | -2.0% |
| `type/display-l`   | Section title | 56 | 1.00 | -1.5% |
| `type/display-m`   | Sub-section | 44 | 1.05 | -1.0% |
| `type/heading-l`   | H1 in copy | 32 | 1.15 | -0.5% |
| `type/heading-m`   | H2 | 24 | 1.25 | -0.3% |
| `type/heading-s`   | H3 | 20 | 1.30 | 0% |
| `type/body-l`      | Lead paragraph | 18 | 1.55 | 0% |
| `type/body-m`      | Body | 16 | 1.60 | 0% |
| `type/body-s`      | Caption | 14 | 1.55 | 0% |
| `type/label`       | All-caps label | 12 | 1.30 | +8% |
| `type/mono-m`      | Code, prompt | 15 | 1.55 | 0% |
| `type/mono-s`      | Inline code | 13 | 1.55 | 0% |

## 4.3 Weight Logic

Only three weights are ever active in a NŪRA composition:

```
Light    300   →  Editorial display ("magazine cover" titles only)
Regular  400   →  Body copy, captions, default UI
Medium   500   →  Headings, button labels, tabular numbers, brand wordmark
```

**Bold (700) is forbidden.** Emphasis is achieved with size, color (Carbon vs. Silver), and tracking — not weight.

## 4.4 Tracking Rules

- Display sizes (≥ 44 px): negative tracking (-1% to -2.5%).
- Body sizes: 0%.
- All-caps labels: +8% always.
- Wordmark (logo): +4%.
- Arabic: never apply tracking. Letterforms are joined; tracking destroys readability.

## 4.5 Line-Length Rules

```
Display:    1–6 words per line.
Body:       60–75 characters per line, 70 ideal.
Editorial:  45–60 characters per line.
Captions:   ≤ 12 words.
```

Line-length discipline is what makes the brand feel editorial.
A NŪRA paragraph never wraps to a tenth of a line — adjust column width or copy length first.

## 4.6 Vertical Rhythm

Base unit: **8 px**. Every spacing decision in the system is a multiple of 4, preferring 8.

```
Margin between paragraphs:  16 (body) | 24 (lead)
Margin H1 → body:           24
Margin H2 → body:           16
Margin H3 → body:           8
Margin section → section:   96 (web) | 64 (mobile)
```

## 4.7 Bilingual Pairing (AR + EN)

When Arabic and Latin appear in the same composition:

| Latin | Arabic counterpart |
|---|---|
| Söhne Buch (300/400) | 29LT Bukra Light/Regular |
| Söhne Kraftig (500) | 29LT Bukra Medium |
| Inter 400 | IBM Plex Sans Arabic 400 |
| Inter 500 | IBM Plex Sans Arabic 500 |

Optical sizing rules:
- The Arabic optical size is set to **+8%** of the Latin size to match perceived weight.
- Line-height for Arabic is **+10%** the Latin line-height (Arabic descenders need air).
- Mixed-direction lines use Unicode RTL/LTR markers; never a hard `direction` toggle in the middle of a paragraph.

## 4.8 Numerals

- Default: **Inter Tabular Lining** (`font-feature-settings: 'tnum' 1, 'lnum' 1;`).
- Pricing, dashboards, course-counters: **always tabular** for grid alignment.
- Editorial bodies: lining figures, proportional spacing.
- Eastern Arabic numerals (٠–٩) only in pure Arabic editorial — never in dashboards.

## 4.9 Forbidden Type Behaviors

- Justified body copy (creates rivers — use left-aligned, ragged-right).
- Drop-caps (this is not a 1990s magazine).
- Italics for emphasis (use a Color/weight delta instead).
- Underlines outside of links.
- Letter-spaced lowercase.
- Mixing Söhne with Poppins, Montserrat, or any "Google Fonts default."
- Outlining display type and "filling with a gradient."

## 4.10 CSS Implementation (production)

```css
:root {
  --font-display: "Söhne", "Inter Display", system-ui, sans-serif;
  --font-body:    "Inter", system-ui, -apple-system, sans-serif;
  --font-mono:    "JetBrains Mono", ui-monospace, monospace;
  --font-arabic:  "29LT Bukra", "IBM Plex Sans Arabic", "Noto Naskh Arabic", serif;

  --type-display-xl: 4.5rem / 0.98 var(--font-display); /* 72px */
  --type-display-l:  3.5rem / 1.00 var(--font-display); /* 56px */
  --type-heading-l:  2rem   / 1.15 var(--font-display); /* 32px */
  --type-body-m:     1rem   / 1.60 var(--font-body);    /* 16px */
  --type-label:      0.75rem/ 1.30 var(--font-body);
}

.display-xl {
  font: 500 var(--type-display-xl);
  letter-spacing: -0.02em;
}

[lang="ar"] {
  font-family: var(--font-arabic);
  line-height: 1.76;
}
```
