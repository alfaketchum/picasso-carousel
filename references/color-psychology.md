# Color Psychology: Social Media Color Theory & Palette Design

Color is the first thing processed by the brain — before text, before imagery,
before layout. On social media, where attention is measured in fractions of a second,
your color palette communicates mood, credibility, and brand positioning before
a single word is read. This file defines the color system, mood palettes,
and strategic rules for carousel design.

---

## The OKLCH Color System

### Why OKLCH Over Hex/HSL
Traditional color systems (hex, RGB, HSL) have a fundamental flaw: they are not
perceptually uniform. In HSL, lightness 50% for blue looks dramatically darker
than lightness 50% for yellow. This makes it nearly impossible to create harmonious
palettes by adjusting numbers — you have to eyeball everything.

OKLCH solves this. It's a perceptually uniform color space where:
- Equal lightness values actually LOOK equally light
- Chroma adjustments don't shift perceived lightness
- Hue rotations maintain consistent vibrancy

This means you can generate mathematically harmonious palettes that actually look
harmonious to human eyes.

### OKLCH Syntax
```
oklch(L C H)
```
- **L (Lightness):** 0 to 1. 0 = black, 1 = white. Perceptually linear.
- **C (Chroma):** 0 to ~0.4. 0 = gray, higher = more saturated. Most useful range is 0.05-0.25.
- **H (Hue):** 0 to 360. Color wheel position. 0/360 = pink-red, 90 = yellow, 150 = green, 250 = blue, 320 = magenta.

### Practical OKLCH Ranges for Social Media
- **Backgrounds:** L 0.12-0.20 (dark mode) or L 0.92-0.97 (light mode). C 0-0.03.
- **Primary text:** L 0.95-0.98 (on dark) or L 0.15-0.25 (on light). C 0-0.02.
- **Accent colors:** L 0.55-0.75. C 0.12-0.22. (This is the "pop" range.)
- **Muted accents:** L 0.45-0.60. C 0.05-0.10. (Supporting colors, secondary elements.)

---

## Color Mood Palettes

Each palette below is designed for a specific emotional positioning. These are
starting points — adjust lightness and chroma to match specific brand needs while
maintaining the emotional direction.

### Trust / Authority
**Use for:** Finance, consulting, B2B, enterprise, legal, professional services.
**Emotional signal:** Reliability, competence, stability, seriousness.

| Role | OKLCH Value | Description |
|---|---|---|
| Background (dark) | oklch(0.16 0.02 250) | Deep navy, nearly black with blue undertone |
| Background (light) | oklch(0.97 0.005 250) | Cool off-white with blue hint |
| Primary text | oklch(0.95 0.01 80) | Warm near-white for dark backgrounds |
| Headline accent | oklch(0.75 0.12 85) | Muted gold — authority without flashiness |
| Secondary accent | oklch(0.55 0.08 250) | Medium blue-gray for supporting elements |
| Highlight | oklch(0.82 0.10 80) | Soft warm gold for emphasis |

### Energy / Excitement
**Use for:** Fitness, events, startups, product launches, entertainment, sports.
**Emotional signal:** Urgency, passion, vitality, action, momentum.

| Role | OKLCH Value | Description |
|---|---|---|
| Background (dark) | oklch(0.14 0.03 25) | Very dark warm gray with red undertone |
| Background (light) | oklch(0.95 0.02 60) | Warm cream-white |
| Primary text | oklch(0.97 0 0) | Clean white for dark, or oklch(0.18 0.02 25) for light |
| Headline accent | oklch(0.65 0.22 30) | Warm red-orange, high chroma |
| Secondary accent | oklch(0.72 0.15 55) | Amber-orange for variation |
| Highlight | oklch(0.80 0.18 65) | Bright warm yellow-orange |

### Calm / Wellness
**Use for:** Health, meditation, skincare, therapy, nutrition, self-care, yoga.
**Emotional signal:** Peace, balance, natural, healing, gentle, trustworthy softness.

| Role | OKLCH Value | Description |
|---|---|---|
| Background (dark) | oklch(0.18 0.02 155) | Deep sage-charcoal |
| Background (light) | oklch(0.96 0.01 90) | Warm cream with green hint |
| Primary text | oklch(0.20 0.02 155) | Deep green-gray for light bg |
| Headline accent | oklch(0.60 0.10 155) | Sage green, medium saturation |
| Secondary accent | oklch(0.78 0.06 45) | Soft warm pink, barely there |
| Highlight | oklch(0.85 0.08 155) | Light sage for emphasis areas |

### Tech / Innovation
**Use for:** SaaS, AI, dev tools, crypto, cybersecurity, data, engineering.
**Emotional signal:** Cutting-edge, intelligent, precise, forward-thinking.

| Role | OKLCH Value | Description |
|---|---|---|
| Background (dark) | oklch(0.13 0.02 265) | Near-black with blue-purple undertone |
| Background (light) | oklch(0.96 0.008 265) | Cool near-white with blue tint |
| Primary text | oklch(0.95 0.005 200) | Slightly cool white |
| Headline accent | oklch(0.68 0.18 240) | Electric blue, high chroma |
| Secondary accent | oklch(0.72 0.14 195) | Cyan-teal for variation |
| Highlight | oklch(0.78 0.12 280) | Soft purple for emphasis |

### Luxury / Premium
**Use for:** Fashion, jewelry, real estate, high-end services, premium brands.
**Emotional signal:** Exclusivity, sophistication, wealth, elegance, minimal.

| Role | OKLCH Value | Description |
|---|---|---|
| Background (dark) | oklch(0.10 0.005 60) | Near-true-black with warm undertone |
| Background (light) | oklch(0.95 0.01 80) | Warm ivory |
| Primary text | oklch(0.95 0.008 80) | Warm off-white |
| Headline accent | oklch(0.72 0.10 85) | Champagne gold, restrained |
| Secondary accent | oklch(0.45 0.04 60) | Dark warm gray for supporting |
| Highlight | oklch(0.80 0.08 85) | Soft gold for subtle emphasis |

### Playful / Creative
**Use for:** Design, illustration, children's brands, social media, content creation.
**Emotional signal:** Fun, vibrant, expressive, imaginative, youthful.

| Role | OKLCH Value | Description |
|---|---|---|
| Background (dark) | oklch(0.15 0.03 340) | Deep plum-charcoal |
| Background (light) | oklch(0.97 0.01 60) | Warm near-white |
| Primary text | oklch(0.18 0.02 340) | Deep plum for light bg |
| Headline accent | oklch(0.68 0.18 20) | Coral, vibrant but not neon |
| Secondary accent | oklch(0.65 0.15 185) | Teal for contrast |
| Highlight | oklch(0.80 0.14 90) | Warm yellow for pop |

### Education / Growth
**Use for:** Courses, coaching, mentorship, books, learning platforms, career development.
**Emotional signal:** Knowledge, progress, depth, reliability, natural intelligence.

| Role | OKLCH Value | Description |
|---|---|---|
| Background (dark) | oklch(0.15 0.03 145) | Deep forest green-black |
| Background (light) | oklch(0.96 0.01 80) | Warm off-white |
| Primary text | oklch(0.18 0.02 145) | Deep green for light bg |
| Headline accent | oklch(0.55 0.12 145) | Forest green, rich and deep |
| Secondary accent | oklch(0.72 0.10 75) | Warm amber for accents |
| Highlight | oklch(0.82 0.08 80) | Soft warm gold |

---

## Background Strategy

### The Daypart Principle
Social media engagement patterns vary by time of day, and background color
should account for viewing context:

**Dark backgrounds (L 0.10-0.20):**
- Higher engagement after 7pm (evening scrolling, bedrooms, dark mode users)
- Easier on eyes in low light
- Creates a "cinema" effect — content feels immersive
- Text appears to glow, increasing visual impact
- Works for: Serious content, tech, luxury, evening posting

**Light backgrounds (L 0.92-0.97):**
- Better for professional/daytime content (lunch break scrolling, office viewing)
- Feels clean, approachable, editorial
- Higher perceived trustworthiness in certain niches (wellness, education)
- Works for: Business, educational, wellness, daytime posting

### Never Pure White or Pure Black
**Pure white (#ffffff / oklch(1 0 0))** creates maximum screen glare and feels
clinical. Instead, use slightly tinted off-whites:
- Warm: oklch(0.97 0.01 80) — cream undertone
- Cool: oklch(0.97 0.005 250) — blue undertone
- Neutral: oklch(0.96 0 0) — pure gray, no color

**Pure black (#000000 / oklch(0 0 0))** on OLED screens creates a "floating text"
effect where pixels literally turn off. This causes visual discomfort during
scrolling as text appears to smear. Instead:
- Warm: oklch(0.12 0.02 60) — charcoal with warmth
- Cool: oklch(0.12 0.02 260) — deep blue-black
- Neutral: oklch(0.10 0 0) — near-black gray

---

## Color Consistency Across Slides

### The Anchor-Rotate-Accent System
A carousel needs color rhythm — enough consistency to feel unified, enough
variation to stay visually interesting across 4-7 slides.

**Primary (Anchor):** Appears on EVERY slide. Usually the background or a
consistent element (header bar, border, text color). This is the thread
that tells the viewer "this is all one carousel."

**Secondary (Rotate):** Appears on most slides but may shift position or
emphasis. Creates variation within the system. Might be the headline color
on some slides and a background element on others.

**Accent (Sparingly):** Used on 1-2 slides maximum. Marks the most important
moments — the key insight slide, the transformation moment, the CTA.
Because it's rare, it carries maximum visual weight when it appears.

### Slide-by-Slide Color Mapping Example
```
Slide 1 (Hook):    Primary bg + Accent headline (earn attention)
Slide 2 (Context): Primary bg + Secondary text
Slide 3 (Content): Secondary bg + Primary text (variation!)
Slide 4 (Content): Primary bg + Secondary element
Slide 5 (Key):     Accent bg + Primary text (THIS is the important slide)
Slide 6 (CTA):     Primary bg + Accent CTA button
```

This creates a rhythm: consistent-shift-consistent-POP-resolve. For a 4-5 slide carousel, simplify to: hook-content-content-POP-CTA.

---

## Colors to Avoid

### Default Tailwind Palette
Tailwind's default colors (blue-500, green-500, etc.) are technically well-chosen,
but their prevalence in web development makes them instantly recognizable.
Using tailwind defaults on social media signals "I'm a developer who grabbed
defaults" rather than "I made an intentional design choice."

### Canva Default Palettes
See anti-patterns.md for the specific hex values. The short version: if your
palette appears in Canva's suggested colors, change it.

### Pure Primary Colors
Pure red (oklch(0.63 0.26 29)), pure blue (oklch(0.45 0.25 264)), and pure
green (oklch(0.52 0.18 145)) are too juvenile and too harsh. They lack the
sophistication that comes from shifting hue slightly, reducing chroma, or
adjusting lightness. Every color should feel "considered," not "picked from
a 6-color crayon box."

### Neon on White
High-chroma colors (C > 0.20) on white or near-white backgrounds create
vibrating visual artifacts and are nearly impossible to read. Neon colors
require dark backgrounds to function. This is non-negotiable.

---

## Contrast for Social Media

### Higher Than You Think
Standard web contrast ratios assume controlled indoor viewing on a calibrated
monitor. Social media is viewed:
- On buses with overhead sun hitting the screen
- In bed with auto-brightness at minimum
- Outdoors in direct sunlight
- On screens with blue light filters enabled
- On screens with cracked glass reducing clarity

### Minimum Ratios
| Element | Minimum Ratio | Target Ratio |
|---|---|---|
| Body text (< 32px) | 7:1 (AAA) | 8:1+ |
| Large text (> 48px) | 4.5:1 (AA) | 7:1 (AAA) |
| Decorative text | 3:1 | 4.5:1 |
| Icons with meaning | 3:1 | 4.5:1 |
| Purely decorative | No minimum | - |

### Quick Contrast Reference
**On dark backgrounds:** Text lightness should be L > 0.85 when background is L < 0.20
**On light backgrounds:** Text lightness should be L < 0.30 when background is L > 0.90
**Danger zone:** Any combination where text and background L values are within 0.40
of each other needs careful checking.

---

## Generating Custom Palettes with OKLCH

### The Hue Neighborhood Method
Pick a base hue. Your palette lives within a 60-degree hue range centered on
that base. This ensures color harmony while allowing variety.

Example: Base hue 250 (blue)
- Primary: oklch(0.55 0.15 250) — core blue
- Secondary: oklch(0.65 0.10 220) — blue shifted toward cyan
- Accent: oklch(0.70 0.18 280) — blue shifted toward purple

### The Complementary Accent Method
Use your base hue for primary/secondary, then add an accent that's 150-210
degrees away on the hue wheel (rough complement). This creates tension and
visual interest.

Example: Base hue 145 (green)
- Primary: oklch(0.55 0.12 145) — forest green
- Secondary: oklch(0.70 0.08 130) — lighter green
- Accent: oklch(0.72 0.12 25) — coral-red complement

### The Lightness Scale Method
For monochromatic or near-monochromatic palettes, fix the hue and chroma,
then create variety through lightness alone:
- Background: L 0.14
- Secondary bg: L 0.22
- Muted element: L 0.40
- Body text: L 0.70
- Headline: L 0.90
- Highlight: L 0.95

This creates a sophisticated, unified palette that relies on value contrast
rather than color contrast.
