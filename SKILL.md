# Picasso Carousel

> AI-powered Instagram carousel creation: from topic to export-ready slides in one pipeline. Built on Picasso's architecture.

**Version:** 2.0.0
**Skill type:** Execution knowledge (Phase 2)
**Trigger:** `/carousel`

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [Prerequisites](#prerequisites)
3. [Command Reference](#command-reference)
4. [Execution Pipeline](#execution-pipeline)
5. [Reference File Manifest](#reference-file-manifest)
6. [Config Integration](#config-integration)
7. [Output Formats](#output-formats)
8. [Quality Standards](#quality-standards)
9. [Command Routing](#command-routing)

---

## Quick Start

### Invocation

```
/carousel        Full pipeline: topic -> content -> design -> HTML slides -> export
/carousel "5 signs your startup will fail"    Direct topic input
```

### What Happens

1. Load `.carousel.md` project config (or run discovery to create one)
2. Reference Loading — pull only the ref files relevant to this task
3. Design Intent Check — lightweight visual sanity check (not a blocker)
4. Content & Strategy — auto-select strategy, defer to strategy-selection.md
5. Visual Execution — typography, color, layout per slide
6. HTML Output — self-contained files at exact IG dimensions
7. Platform Compliance Check — safe zones, text coverage, readability
8. PNG Export — automatic Playwright export to production-ready PNGs

### Minimum Viable Command

```
/carousel "topic or paste content here"
```

If no `.carousel.md` exists, the skill enters discovery mode and asks 4 questions:
- What is your brand / account name?
- What is your niche or content vertical?
- Describe your visual style in 3 words (or link an existing post).
- Preferred aspect ratio: 4:5 portrait (1080x1350) or 1:1 square (1080x1080)?

Answers are written to `.carousel.md` in the project root.

---

## Prerequisites

### Required

- **`.carousel.md`** in the project root — brand config, style tokens, defaults.
  Generated automatically on first run if missing.
- **Node.js 18+** — for Playwright PNG export (optional but recommended).
- **Playwright** — `npx playwright install chromium` for headless screenshot export.

### Optional

- **Reference files directory** (`refs/`) — curated knowledge files for advanced workflows.
- **Font files** (`fonts/`) — custom .woff2 files for self-contained HTML.
- **Asset directory** (`assets/`) — brand logos, recurring visual elements.

---

## Command Reference

| Command | Description | Output |
|---------|-------------|--------|
| `/carousel` | Full pipeline from topic to slides | HTML files + optional PNG |
| `/hook` | Generate 3-5 hook slide variations for A/B testing | HTML files for slide 1 only |
| `/template` | Apply a structural preset to new content | HTML files using preset skeleton |
| `/brand` | Extract style DNA from an existing carousel image | Updated `.carousel.md` |
| `/swipe-test` | Score a carousel against the 6 binary eval criteria | Text report + pass/fail |
| `/roast-carousel` | Brutally honest critique of an existing carousel | Text report with fixes |
| `/export` | Batch export HTML slides to PNG via Playwright | PNG files |
| `/series` | Plan a multi-post content series (3-7 carousels) | Content calendar + outlines |

---

## Execution Pipeline

This file owns the full execution pipeline. Every carousel passes through these steps in order. No step may be skipped.

---

### Step 0: Reference Loading

**Purpose:** Load only the reference files relevant to the current task. Never load all 13 files for every request -- that wastes context and dilutes focus.

#### Loading Protocol

1. Read the user's request and classify the task type:
   - `full-carousel` — needs: strategy-selection, social-typography, color-psychology, carousel-anatomy, platform-specs, cta-patterns
   - `hook-only` — needs: strategy-selection, social-typography, color-psychology
   - `template-apply` — needs: strategy-selection, carousel-anatomy, social-typography, platform-specs
   - `brand-extract` — needs: brand-consistency, color-psychology, social-typography
   - `critique` — needs: anti-patterns, platform-specs, strategy-selection
   - `export` — needs: export-formats, platform-specs
   - `series-plan` — needs: strategy-selection

2. Load files in priority order (critical first, then recommended, skip optional unless the task demands it).

3. After loading, confirm in a brief internal note which files were loaded and why. This prevents reference drift mid-generation.

#### Selective Loading Rules

- **NEVER** load all reference files at once. Maximum per task: 6.
- **ALWAYS** load `strategy-selection.md` for any generative task — this is the primary content driver.
- **ALWAYS** load `platform-specs.md` for any task that produces visual output.
- **SKIP** `anti-patterns.md` unless doing a critique/roast task. Strategy-selection handles content quality.
- **SKIP** `style-presets.md` unless the user asks for template/preset exploration.
- **SKIP** `data-slides.md` unless the content is stat-heavy.
- **SKIP** `export-formats.md` unless the user requests specific export configuration.

---

### Step 0.5: Design Intent Check

A lightweight visual sanity check. This does NOT constrain content — content is driven entirely by `strategy-selection.md`. This step only catches lazy visual defaults.

Before generating, note your design decisions briefly:

```
Strategy: [auto-selected]
Fonts: [chosen fonts]
Palette: [3-4 colors with roles]
Slides: [count]
```

**Visual smell check (warnings, not blockers):**
- Poppins or Montserrat as primary font — pick something with character
- Same layout on every content slide — let content drive layout
- Stock photo background with color overlay — no design effort
- Centered text on every single slide — no visual tension

---

### Step 1: Content & Strategy

**Load `references/strategy-selection.md` — it drives ALL content decisions.** Strategy auto-selection, hook formulas, hook psychology, slide structures, theme sequences, CTA action types, and slide counts all come from that file. Do not add content constraints on top of it.

**Also load `references/cta-patterns.md`** for CTA slide design and action playbooks.

#### Strategy Auto-Selection

Auto-select the strategy from the content. Never ask the user which to use.

| If the content...                                        | Use strategy                    |
|----------------------------------------------------------|---------------------------------|
| Challenges a common belief or conventional wisdom        | **Belief Disruption**           |
| Compares two approaches/people with different results    | **Founder Contrast**            |
| Calls out a mistake or gap the audience doesn't see      | **The Call-Out**                |
| Promotes a resource, lead magnet, or downloadable        | **FOMO / Lead Magnet Stack**    |
| Draws a clear line between two groups/mindsets           | **Us vs Them / Tribal**         |
| Teases a specific framework or result with numbers       | **Curiosity Gap**               |
| Articulates an unspoken feeling or experience            | **Identity Validation**         |
| Shows a before/after transformation with proof           | **Aspiration / Transformation** |
| States a bold, divisive stance most people disagree with | **Unpopular Opinion**           |
| Teaches multiple distinct concepts or tips               | **Educational** or **Listicle** |
| Tells a chronological story or breaks down an event      | **Story Arc**                   |
| Announces a feature or product capability                | **Hook-Features-CTA**           |
| Stacks pain points then reveals a solution               | **Problem-Agitate-Solution**    |

Auto-select the **dominant strategy** based on the content, with the hook being the primary selection driver — whichever strategy produces the strongest hook wins. Then follow that strategy's slide structure, hook formula, and CTA type as defined in `strategy-selection.md`.

#### Slide Brevity Rule

Every slide follows a 3-zone anatomy: **label** (uppercase, small) → **headline** (display font, max ~20 words, key phrases in `<em>`) → **supporting element** (short teaser, quote card, or stat). No body paragraphs. No multi-paragraph explanations. If a slide needs more than 20 words in the headline, split it into two slides. Brevity forces clarity — if you can't say it in 20 words, you don't understand it well enough yet.

---

### Step 2: Visual Execution

**Purpose:** Translate content decisions into a complete visual system. Every visual choice must have a content reason.

#### 2.1 Typography System

**Font Selection Protocol:**

1. Choose a display font for headlines/hook text and a body font for supporting text.
2. They can be the same family at different weights IF the family has enough range (e.g., a variable font with optical sizing).
3. The display font carries the personality. The body font carries the readability.
4. Test at actual phone size: 1080px wide, viewed on a ~6.1 inch screen. That means your "large" text is actually about 2.5 inches wide in the real world.

**Size Hierarchy (for 1080x1350 portrait):**

| Role | Size Range | Usage |
|------|-----------|-------|
| Hook headline | 72-120px | Slide 1 primary text only |
| Slide headline | 48-72px | Content slide titles/key phrases |
| Body text | 28-36px | Supporting explanations, details |
| Caption/label | 20-24px | Slide numbers, small annotations |
| Minimum readable | 20px | Nothing below this. Ever. |

**Line Height Rules:**
- Headlines: 1.0-1.15 (tight, but letters must not collide)
- Body text: 1.4-1.6 (comfortable reading)
- All caps text: add +10-20% letter-spacing to prevent word-blob effect

**Font Weight Strategy:**
- Use a maximum of 3 weights from any single family
- Weight contrast creates hierarchy: Bold headline (700-900) vs. Regular body (400)
- Avoid Medium (500) as your primary weight — it is the "neither here nor there" weight that creates weak hierarchy

**Web Font Loading:**
- Inline fonts as base64 @font-face in the HTML for fully self-contained output
- If the font file exceeds 200KB, use a Google Fonts link as fallback
- Always declare a system font stack as the final fallback:
  ```css
  font-family: 'Your Font', system-ui, -apple-system, sans-serif;
  ```

#### 2.2 Color System

**OKLCH Color Space (mandatory):**

All colors are defined in OKLCH. This is non-negotiable because:
- OKLCH is perceptually uniform: two colors with the same L value actually look equally bright
- HSL lies about lightness (yellow at 50% L is visually much brighter than blue at 50% L)
- OKLCH chroma is more intuitive than HSL saturation
- Supported in all modern browsers (Chrome 111+, Safari 15.4+, Firefox 113+)

**Color Token Structure:**

```css
:root {
  /* Surface colors — backgrounds */
  --surface-primary: oklch(0.98 0.005 90);    /* Near white, barely warm */
  --surface-secondary: oklch(0.94 0.01 90);   /* Subtle warm gray for contrast sections */
  --surface-inverse: oklch(0.20 0.02 265);    /* Dark mode / dark slide backgrounds */

  /* Text colors */
  --text-primary: oklch(0.15 0.02 265);       /* Near black, slightly warm */
  --text-secondary: oklch(0.45 0.02 265);     /* Mid gray for supporting text */
  --text-inverse: oklch(0.95 0.005 90);       /* Light text on dark backgrounds */

  /* Accent colors */
  --accent-primary: oklch(0.65 0.20 145);     /* Your brand's primary pop color */
  --accent-secondary: oklch(0.75 0.15 45);    /* Secondary accent, different hue */

  /* Functional colors */
  --highlight: oklch(0.85 0.18 85);           /* For emphasis, callouts */
  --divider: oklch(0.88 0.01 90);             /* Subtle dividers */
}
```

**Color Rules:**

1. **Maximum 4 colors per carousel.** Surface, text, primary accent, optional secondary accent. More colors = visual chaos on a 1080px canvas.

2. **Contrast ratios for social media.** WCAG AA (4.5:1) is the minimum for body text. But social media is viewed on bright screens in variable lighting. Aim for 7:1 for body text and 3:1 for large headlines.

3. **Dark vs. light slides.** If you mix dark and light backgrounds within a carousel, limit dark slides to 1-2 (hook and/or CTA). Random alternation looks indecisive.

4. **Color as information.** Use accent color to highlight the key phrase on each slide — the one thing you want them to remember. If everything is accented, nothing is.

5. **Test on OLED and LCD.** OLED screens make dark colors pop differently than LCD. True black (oklch(0 0 0)) on OLED is a void; use oklch(0.12 0.02 hue) for "black" that retains depth.

#### 2.3 Layout System

**The Cardinal Rule: No two content slides should have identical layouts.**

This does not mean every slide must be radically different. It means the layout must respond to the content on that slide. A slide with one bold statement gets a different treatment than a slide with 3 bullet points.

**Layout Vocabulary:**

| Pattern | Best For | Description |
|---------|----------|-------------|
| Full-bleed text | Bold statements, hooks | Text fills most of the canvas. Minimal decoration. |
| Split horizontal | Comparison, before/after | Left and right halves carry different content. |
| Split vertical | Step + explanation | Top half is the key point, bottom half is the elaboration. |
| Offset anchor | Tips, insights | Text block anchored to one corner, rest is breathing room. |
| Numbered card | Listicles | Large number as a design element, content beside or below. |
| Pull quote | Testimonials, key stats | One line of text, oversized, with minimal context. |
| Stack | Multi-point slides | Vertically stacked content blocks with clear separation. |
| Asymmetric grid | Complex information | 2-column grid with unequal column widths for visual tension. |

**Layout Variation Strategy:**

For a 7-slide carousel:
- Slide 1 (Hook): Full-bleed text or Pattern interrupt (unique to this slide)
- Slide 2: Offset anchor (ease into the content)
- Slide 3: Split vertical (introduce the framework)
- Slide 4: Numbered card (the most actionable point)
- Slide 5: Pull quote (break the rhythm with a bold statement)
- Slide 6: Stack (bring multiple threads together)
- Slide 7 (CTA): Full-bleed text (mirror slide 1 for bookend effect)

This is an example, not a template. Every carousel should derive its layout sequence from its content structure.

#### 2.4 Safe Zones

Instagram overlays UI elements on carousel slides. Content placed in these zones gets obscured.

**Instagram Safe Zones (1080x1350 portrait):**

```
+----------------------------------+
|  TOP SAFE ZONE: 100px            |  <- IG username, follow button
|  (avoid primary content here)    |
+----------------------------------+
|                                  |
|  LEFT SAFE: 40px                 |
|  RIGHT SAFE: 40px               |
|                                  |
|  CONTENT AREA                    |
|  1000 x 1150 px                  |
|  (your actual canvas)            |
|                                  |
+----------------------------------+
|  BOTTOM SAFE ZONE: 100px         |  <- Like/comment/share buttons, caption preview
|  (avoid primary content here)    |
+----------------------------------+
```

**Safe Zone Rules:**
- Never place readable text in the top or bottom 100px
- Decorative elements (color blocks, subtle patterns) can extend into safe zones
- The slide number or subtle branding can go in the bottom safe zone IF it is not critical information
- Left and right padding of 40px minimum prevents content from feeling like it is touching the screen edge

**Instagram Safe Zones (1080x1080 square):**

Same top/bottom rules. The square format has less vertical space, so content density must be even more controlled.

```
TOP SAFE: 100px
BOTTOM SAFE: 100px
LEFT/RIGHT SAFE: 40px
CONTENT AREA: 1000 x 880 px
```

#### 2.5 Visual Hierarchy Within Each Slide

Every slide has exactly 3 levels of hierarchy. Not 2 (too flat). Not 4+ (too complex for a phone screen).

**Level 1: The one thing.** What is the single most important element on this slide? It gets the largest size, the boldest weight, the accent color, or the most prominent position. There is only one Level 1 element per slide.

**Level 2: The context.** What supports the Level 1 element? A subtitle, an explanation, a source attribution. It is clearly secondary in size and weight.

**Level 3: The furniture.** Slide numbers, brand marks, decorative elements, dividers. These exist but do not compete for attention. They operate at the periphery.

**Testing hierarchy:** Squint at the slide. You should see the Level 1 element first, Level 2 second, and Level 3 should be barely noticeable. If you see everything at once, the hierarchy is broken.

---

### Step 3: HTML Output

**Purpose:** Generate production-ready HTML files for each slide. Each file is self-contained, visually complete, and export-ready.

#### 3.1 File Structure

```
output/
  carousel-{slug}/
    slide-01.html
    slide-02.html
    slide-03.html
    ...
    slide-{n}.html
    export.js         (Playwright export script, generated with slides)
    metadata.json     (carousel metadata: topic, fonts, colors, dimensions)
```

#### 3.2 HTML Template

Each slide follows this base structure:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=1080">
  <title>Slide {n} — {carousel title}</title>
  <style>
    /* Reset */
    *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

    /* Font face declarations (inline base64 or Google Fonts link) */
    @font-face {
      font-family: 'SlideFont';
      src: url(data:font/woff2;base64,...) format('woff2');
      font-weight: 400;
      font-style: normal;
      font-display: block;
    }

    /* Canvas */
    body {
      width: 1080px;
      height: 1350px; /* or 1080px for square */
      overflow: hidden;
      background: var(--surface-primary);
      font-family: 'SlideFont', system-ui, sans-serif;
    }

    /* Color tokens */
    :root {
      --surface-primary: oklch(0.98 0.005 90);
      --text-primary: oklch(0.15 0.02 265);
      --accent-primary: oklch(0.65 0.20 145);
      /* ... full token set */
    }

    /* Slide-specific styles below */
  </style>
</head>
<body>
  <!-- Slide content -->
</body>
</html>
```

#### 3.3 CSS Rules for Slides

**Positioning:** Use CSS Grid or absolute positioning. Flexbox is fine for simple centering, but Grid gives more precise control for editorial layouts.

```css
/* Grid-based layout for a split-vertical slide */
body {
  display: grid;
  grid-template-rows: 100px 1fr auto 100px;
  grid-template-columns: 40px 1fr 40px;
  /* Row 1 and 4 are safe zones, columns 1 and 3 are side padding */
}

.content {
  grid-row: 2 / 4;
  grid-column: 2;
}
```

**Typography in CSS:**

```css
.hook-headline {
  font-size: clamp(72px, 8vw, 120px);
  font-weight: 800;
  line-height: 1.05;
  letter-spacing: -0.02em;
  color: var(--text-primary);
}

.body-text {
  font-size: 32px;
  font-weight: 400;
  line-height: 1.5;
  color: var(--text-secondary);
}

.accent-text {
  color: var(--accent-primary);
  font-weight: 700;
}
```

**Do not use:**
- `vw`/`vh` units (the "viewport" is the fixed canvas, but these can behave unpredictably in export)
- External stylesheets or CDN links for CSS frameworks
- JavaScript for layout (the slides are static images once exported)
- CSS animations (they do not survive PNG export)

**Do use:**
- Fixed `px` values for all dimensions (the canvas is a known fixed size)
- CSS custom properties for consistent token usage
- `oklch()` for all color values
- Grid `fr` units for proportional layouts within the fixed canvas

#### 3.4 Asset Embedding

**Images:** Base64-encode small images (under 100KB) directly into the HTML. For larger images, reference a local path and handle in the export script.

```html
<img src="data:image/png;base64,..." alt="decorative element" />
```

**SVG Icons/Shapes:** Inline SVG directly in the HTML.

```html
<svg width="40" height="40" viewBox="0 0 40 40" fill="none">
  <circle cx="20" cy="20" r="18" stroke="var(--accent-primary)" stroke-width="2"/>
</svg>
```

**Brand Logo:** If provided in `.carousel.md` or the `assets/` directory, embed as base64 in each slide that uses it.

#### 3.5 Responsive Considerations

The slides are NOT responsive. They are fixed-dimension canvases. Do not add media queries. The "responsive" behavior is handled by Instagram's viewer scaling the image to fit the device screen. Your job is to make the content readable at the target dimensions, which Instagram will then display at approximately 50-60% of those pixel values on a typical phone screen.

This means: **what looks good at 1080px on your monitor will be viewed at roughly 540-650px on a phone.** Design accordingly. Err on the side of larger text, more whitespace, and fewer elements per slide.

---

### Step 4: Platform Compliance Check

**Purpose:** Verify every slide meets Instagram's technical and UX requirements before export.

#### 4.1 Dimension Check

| Platform | Aspect Ratio | Dimensions | Max File Size |
|----------|-------------|------------|---------------|
| Instagram Portrait | 4:5 | 1080 x 1350 px | 30MB per image |
| Instagram Square | 1:1 | 1080 x 1080 px | 30MB per image |
| Instagram Story | 9:16 | 1080 x 1920 px | 30MB per image |
| LinkedIn Carousel | 4:5 or 1:1 | 1080 x 1350 or 1080 x 1080 | 10MB per PDF page |

Verify: HTML body dimensions match the selected format exactly.

#### 4.2 Text Coverage Check

Instagram does not enforce a text-to-image ratio for carousel posts (that rule only applied to ads, and even there it has been relaxed). However, for aesthetic and engagement reasons:

- **Aim for 30-50% text coverage per slide.** More than 60% text coverage makes the slide feel like a screenshot of a document.
- **Hook slide can go up to 40%.** The hook needs to be bold.
- **Content slides should stay at 30-50%.** Leave room for the content to breathe.
- **CTA slide can be text-heavy (up to 60%)** if the design supports it.

#### 4.3 Safe Zone Verification

For every slide, verify:
- [ ] No readable text in top 100px
- [ ] No readable text in bottom 100px
- [ ] Minimum 40px padding on left and right edges
- [ ] If dark background, text in safe zones is still somewhat visible (for preview contexts)

#### 4.4 Readability at Phone Size

Simulate phone viewing:
- The 1080px canvas displays at approximately 390px wide on a typical phone (iPhone 14 logical width)
- This means all text sizes are reduced by ~64% in the real viewing experience
- A 32px body font renders at about 12px equivalent on screen
- **Minimum text size of 20px in the HTML** ensures roughly 7.2px equivalent on screen — still readable but the absolute floor
- Strongly prefer 28px+ for any text that is not purely decorative

#### 4.5 Carousel Sequence Check

- [ ] Slide 1 has a clear hook (not just a title)
- [ ] Each content slide adds new information
- [ ] Layout varies across content slides
- [ ] CTA slide has a specific, actionable ask
- [ ] Total slide count is between 4 and 7 (hard rule — no exceptions)
- [ ] Color palette is consistent across all slides
- [ ] Font usage is consistent (same families, same hierarchy rules)
- [ ] Slide numbering (if used) is correct and consistent

### Step 5: PNG Export (Automatic)

**Purpose:** Export all HTML slides to production-ready PNGs. This runs automatically at the end of every `/carousel` pipeline — no user prompt needed.

1. Generate `export.js` alongside the slide HTML files (if not already present)
2. Run: `node output/carousel-{slug}/export.js`
3. Verify all PNGs were created at correct dimensions (1080x1350 default)
4. Report file sizes and confirm export success

**Requirements:** Node.js 18+ and Playwright (`npx playwright install chromium`).
If Playwright is not installed, warn the user and provide the install command — do not silently skip export.

---

## Reference File Manifest

These 13 reference files live in the `references/` directory and contain specialized knowledge for different aspects of carousel creation. They are loaded selectively per Step 0.

| # | Filename | Contains | Load When | Priority |
|---|----------|----------|-----------|----------|
| 1 | `strategy-selection.md` | 14 strategies (9 emotional + 5 structural), auto-selection table, hook system, slide structures, CTA defaults, specificity rule. THE canonical content driver. | Any generative task | **Critical — always load** |
| 2 | `anti-patterns.md` | Engagement bait fingerprints, Canva template detection, banned visual patterns with alternatives. Light reference — never use to override strategy-driven content decisions | `/roast-carousel`, critique tasks | **Optional** |
| 3 | `social-typography.md` | Font pairing guidance, size hierarchy, line-height rules, font personality mapping | Any visual output task | **Critical** |
| 4 | `color-psychology.md` | Color palettes by mood/industry, contrast methods, color psychology for social media | Any visual output task | **Critical** |
| 5 | `carousel-anatomy.md` | Slide structure patterns, layout sequences, visual hierarchy rules | Any visual output task | **Critical** |
| 6 | `platform-specs.md` | Dimension tables, file size limits, safe zones, feature-specific constraints | Any task producing visual output | **Critical** |
| 7 | `brand-consistency.md` | Framework for maintaining brand coherence across slides and carousels | `/brand` command, brand-focused edits | **Recommended** |
| 8 | `cta-patterns.md` | 40+ CTA formulas by goal, 6 action playbooks with HTML templates, auto-select tables mapping strategy to CTA type | Full carousel, CTA-focused edits | **Recommended** |
| 9 | `style-presets.md` | Curated visual presets, mood-to-style mappings | `/template` command, style exploration | **Optional** |
| 10 | `data-slides.md` | Patterns for stat-heavy slides, data visualization in carousel format | Carousels with numbers/stats | **Optional** |
| 11 | `export-formats.md` | Playwright configuration, export scripts, image optimization, PDF generation for LinkedIn | `/export` command, PNG output requested | **Optional** |

**Loading budget per task type:**

| Task | Max Files | Always Load | Conditionally Load |
|------|-----------|-------------|-------------------|
| Full carousel | 6 | strategy-selection, platform-specs | social-typography, color-psychology, carousel-anatomy, cta-patterns (load 2-3 based on need) |
| Hook only | 3 | strategy-selection | social-typography or color-psychology (pick one) |
| Template apply | 4 | strategy-selection, carousel-anatomy, platform-specs | social-typography |
| Brand extract | 3 | brand-consistency, color-psychology, social-typography | — |
| Critique/roast | 3 | anti-patterns, platform-specs, strategy-selection | — |
| Export | 2 | export-formats, platform-specs | — |
| Series plan | 2 | strategy-selection | — |

---

## Config Integration

### `.carousel.md` File Format

This file lives in the project root and persists brand/style configuration across sessions.

```markdown
# Carousel Config

## Brand
name: "Your Brand"
handle: "@yourbrand"
niche: "design education for solo founders"
voice: "direct, slightly irreverent, expert but not condescending"

## Visual Style
primary-font: "Space Grotesk"
secondary-font: "Instrument Serif"
color-mood: "confident minimalism"
colors:
  surface: oklch(0.98 0.005 90)
  text: oklch(0.15 0.02 265)
  accent: oklch(0.55 0.22 265)
  highlight: oklch(0.82 0.15 75)
aspect-ratio: 4:5
dark-mode-preference: "occasional"

## Content Defaults
default-slide-count: 5
default-arc: "auto"
cta-style: "specific action"
cta-handle: true
slide-numbers: true
branding-position: "bottom-right"

## Export
format: "png"
quality: 95
output-dir: "./output"
```

### Config Field Reference

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `name` | string | Required | Brand or account name |
| `handle` | string | "" | Instagram handle, shown on CTA slide |
| `niche` | string | Required | Content vertical — drives content tone |
| `voice` | string | "professional" | Writing voice descriptor — affects hook and CTA copy |
| `primary-font` | string | "Inter" | Display/headline font |
| `secondary-font` | string | same as primary | Body/supporting text font |
| `color-mood` | string | "neutral" | Descriptive label for the palette mood |
| `colors.surface` | oklch | oklch(0.98 0.005 90) | Primary background color |
| `colors.text` | oklch | oklch(0.15 0.02 265) | Primary text color |
| `colors.accent` | oklch | oklch(0.55 0.22 265) | Accent/highlight color |
| `colors.highlight` | oklch | oklch(0.82 0.15 75) | Secondary accent for callouts |
| `aspect-ratio` | enum | "4:5" | "4:5" (1080x1350) or "1:1" (1080x1080) |
| `dark-mode-preference` | enum | "never" | "never", "occasional", "always" |
| `default-slide-count` | int | 5 | Starting slide count (4-7 range, adjusted per content) |
| `default-arc` | string | "auto" | Strategy auto-selected from content (see strategy-selection.md) |
| `cta-style` | string | "specific action" | CTA approach |
| `cta-handle` | bool | true | Show handle on CTA slide |
| `slide-numbers` | bool | true | Display slide numbers |
| `branding-position` | enum | "bottom-right" | "bottom-right", "bottom-left", "top-right", "none" |
| `format` | enum | "png" | "png" or "pdf" |
| `quality` | int | 95 | PNG quality (1-100) |
| `output-dir` | string | "./output" | Directory for exported files |

### Config Resolution Order

1. Explicit user instruction in the current message (highest priority)
2. `.carousel.md` config file
3. Skill defaults (listed in the table above)

If a user says "make it dark mode" but `.carousel.md` says `dark-mode-preference: never`, the user's current instruction wins. The config file is not updated unless the user explicitly says to update it.

### Config Discovery Mode

When no `.carousel.md` exists:

1. Ask the 4 discovery questions (brand, niche, visual style, aspect ratio)
2. Generate a complete `.carousel.md` with sensible defaults for all other fields
3. Show the generated config to the user for approval
4. Save only after approval
5. Proceed to carousel generation

---

## Output Formats

### Primary: HTML Slides

Each slide is a standalone `.html` file at exact target dimensions. This is the primary output format because:
- Full CSS control (typography, color, layout)
- No rasterization artifacts during design iteration
- Easy to preview in any browser
- Playwright can screenshot them to pixel-perfect PNGs

### PNG Export via Playwright

The export script (`export.js`) generated alongside slides:

```javascript
const { chromium } = require('playwright');
const path = require('path');
const fs = require('fs');

async function exportSlides(dir, options = {}) {
  const { quality = 95, format = 'png' } = options;
  const browser = await chromium.launch();
  const context = await browser.newContext({
    viewport: { width: 1080, height: 1350 },
    deviceScaleFactor: 2, // 2x for Retina-quality export
  });

  const files = fs.readdirSync(dir)
    .filter(f => f.startsWith('slide-') && f.endsWith('.html'))
    .sort();

  for (const file of files) {
    const page = await context.newPage();
    await page.goto(`file://${path.resolve(dir, file)}`);
    await page.waitForLoadState('networkidle');

    const outputName = file.replace('.html', `.${format}`);
    await page.screenshot({
      path: path.join(dir, outputName),
      type: format,
      quality: format === 'png' ? undefined : quality,
      fullPage: false,
    });

    await page.close();
    console.log(`Exported: ${outputName}`);
  }

  await browser.close();
}

// Usage: node export.js [directory]
const dir = process.argv[2] || __dirname;
exportSlides(dir);
```

**Export command:** `node output/carousel-{slug}/export.js`

**Device Scale Factor:** Set to 2 for 2160x2700 actual pixel output. Instagram will display this at 1080x1350 logical pixels, meaning the 2x version is crisp on Retina/high-DPI phone screens.

### PDF Export (for LinkedIn Carousels)

LinkedIn carousels are uploaded as PDFs. To convert:

```bash
# After PNG export, combine into a single PDF
npx pdf-lib-merge output/carousel-{slug}/slide-*.png -o output/carousel-{slug}/carousel.pdf
```

Or generate PDF directly from HTML using Playwright's PDF generation (note: PDF export uses letter/A4 sizing by default, so custom dimensions must be set explicitly).

### Metadata Output

Every carousel generates a `metadata.json`:

```json
{
  "title": "5 Typography Rules That Changed My Design Career",
  "slug": "typography-rules",
  "created": "2026-04-10T12:00:00Z",
  "slides": 7,
  "dimensions": { "width": 1080, "height": 1350 },
  "aspect_ratio": "4:5",
  "fonts": ["Space Grotesk", "Instrument Serif"],
  "colors": {
    "surface": "oklch(0.98 0.005 90)",
    "text": "oklch(0.15 0.02 265)",
    "accent": "oklch(0.55 0.22 265)"
  },
  "arc": "listicle",
  "hook_type": "list_tease",
  "files": [
    "slide-01.html", "slide-02.html", "slide-03.html",
    "slide-04.html", "slide-05.html", "slide-06.html",
    "slide-07.html"
  ]
}
```

---

## Quality Standards

### Quality Criteria (6 Binary Checks)

Each criterion is PASS or FAIL. No partial credit. Content strategy is governed by `strategy-selection.md` — these criteria evaluate execution.

#### 1. Typography Is Intentional
Font choice has a reason. Size hierarchy is consistent. Text is readable at phone size (nothing below 20px). Letter-spacing considered for uppercase text.

#### 2. Color Creates Meaning
Palette has clear roles (surface, text, accent). Accent color directs attention, not sprinkled randomly. Contrast ratios: 7:1 body text, 3:1 headings.

#### 3. Layout Responds to Content
Each slide's layout is driven by what it communicates. Layout varies across content slides. Whitespace is intentional. Safe zones are respected.

#### 4. Hook Stops the Scroll
Slide 1 works as a standalone image in the feed. The hook is visible, bold, and creates enough tension or curiosity to trigger a swipe. Passes the 2-second test: would you swipe?

#### 5. Slides Build Momentum
Each slide ends with a reason to swipe to the next. No slide is a dead end. The sequence has forward pull — not just information, but narrative or emotional progression.

#### 6. CTA Is Specific
The final slide asks for one clear action tied to the carousel's content. Not "follow for more" — something concrete the reader can do next.

### Font Legibility Requirements

| Context | Minimum Size | Recommended Size |
|---------|-------------|-----------------|
| Hook headline (1080x1350) | 60px | 80-120px |
| Content headline (1080x1350) | 40px | 48-72px |
| Body text (1080x1350) | 24px | 28-36px |
| Caption/label (1080x1350) | 18px | 20-24px |
| Hook headline (1080x1080) | 48px | 60-96px |
| Body text (1080x1080) | 22px | 26-32px |

### Contrast Requirements

| Element | Minimum Ratio | Target Ratio | Method |
|---------|--------------|-------------|--------|
| Body text on surface | 4.5:1 (WCAG AA) | 7:1 | OKLCH lightness difference |
| Headline text on surface | 3:1 (WCAG AA Large) | 4.5:1 | OKLCH lightness difference |
| Accent text on surface | 3:1 | 4.5:1 | OKLCH lightness difference |
| Text on image background | 4.5:1 | 7:1 | Ensure text area has sufficient overlay |

### Layout Variety Scoring

For a carousel with N content slides (excluding hook and CTA):
- **All unique layouts:** Pass
- **One repeated layout (2 slides share):** Pass if intentional (e.g., a comparison pair)
- **Two or more repeated layouts:** Fail — needs redesign
- **All identical layouts:** Hard fail — fundamental redesign required

---

## Command Routing

### `/carousel` — Full Pipeline

**Trigger:** User types `/carousel` with optional topic text.
**Workflow:**
1. Load config from `.carousel.md` (or enter discovery mode)
2. Execute Step 0 through Step 4 in order
3. Generate HTML files for all slides
4. Run compliance check
5. Export all slides to PNG via Playwright (automatic)

**Input examples:**
```
/carousel "5 mistakes new designers make"
/carousel Here is my blog post about pricing strategies: [paste content]
/carousel Create a carousel about the benefits of morning routines for entrepreneurs
```

### `/hook` — Hook Variations

**Trigger:** User types `/hook` with a topic or existing carousel reference.
**Workflow:**
1. Load refs: strategy-selection.md, social-typography.md or color-psychology.md
2. Generate 3-5 hook slide variations for the same topic
3. Each variation uses a different hook type from the taxonomy
4. Output: 3-5 HTML files, each a standalone hook slide
5. Include a brief rationale for each variation

**Output:** Multiple slide-01 alternatives for A/B testing or selection.

### `/template` — Preset Application

**Trigger:** User types `/template` with a template name or description.
**Workflow:**
1. Load refs: strategy-selection.md, carousel-anatomy.md, platform-specs.md, social-typography.md
2. Present available structural presets (or accept a named preset)
3. User provides content to fill the preset
4. Generate slides using the preset skeleton with strategy-driven content
5. Output: HTML files following the preset structure

**Available presets** (all 4-7 slides, strategy auto-selected):
- `belief-disruption` — Challenge a common belief (5-6 slides)
- `founder-contrast` — Side-by-side comparison (5 slides)
- `call-out` — Expose a blind spot (5 slides)
- `fomo-lead-magnet` — Lead magnet with comment trigger (6 slides)
- `us-vs-them` — Tribal in-group/out-group (5 slides)
- `curiosity-gap` — Specific result + framework reveal (4-5 slides)
- `identity-validation` — Say the quiet part out loud (5-6 slides)
- `aspiration` — Before/after transformation (5 slides)
- `unpopular-opinion` — Bold contrarian take (5-6 slides)
- `pas` — Problem-Agitate-Solve (4-5 slides)
- `educational` — Teaching points (5-7 slides)
- `listicle` — Numbered list (5-7 slides)
- `story-arc` — Narrative with turning point (5-7 slides)
- `hook-features-cta` — Product announcement (4 slides)

### `/brand` — Style Extraction

**Trigger:** User types `/brand` with an image, URL, or description.
**Workflow:**
1. Load refs: brand-consistency.md, color-psychology.md, social-typography.md
2. Analyze the provided visual input
3. Extract: primary colors (converted to OKLCH), typography identification, layout patterns, visual density, mood descriptors
4. Generate or update `.carousel.md` with extracted values
5. Show before/after config diff if updating existing config

### `/swipe-test` — Carousel Scoring

**Trigger:** User types `/swipe-test` with a reference to existing slides.
**Workflow:**
1. Load refs: anti-patterns.md, platform-specs.md, strategy-selection.md
2. Evaluate the carousel against the visual quality criteria
3. Output a structured report:
   - Each criterion: PASS or FAIL with specific evidence
   - Overall verdict: PASS (6/6) or FAIL (with count)
   - Specific fix recommendations for each failure
   - Priority order for fixes (fix the worst problem first)

### `/roast-carousel` — Brutally Honest Critique

**Trigger:** User types `/roast-carousel` with a reference to existing slides or an image.
**Workflow:**
1. Load refs: anti-patterns.md, platform-specs.md, strategy-selection.md
2. Apply the visual quality criteria but also go beyond them
3. Identify the single biggest problem and explain why it kills the carousel
4. Provide 3 specific, actionable fixes ranked by impact
5. Tone: direct, honest, constructive but not gentle. The point is to catch problems that politeness would gloss over.

**Output format:**
```
ROAST: [carousel topic]
========================

THE MAIN PROBLEM:
[One paragraph on the fatal flaw]

WHAT IS ACTUALLY WORKING:
[Credit where due — 1-2 things that are good]

FIX THESE (in order):
1. [Highest impact fix with specific instructions]
2. [Second fix]
3. [Third fix]

VERDICT: [Ship it / Fix and ship / Start over]
```

### `/export` — PNG Batch Export

**Trigger:** User types `/export` with a directory path or carousel reference.
**Workflow:**
1. Load refs: export-formats.md, platform-specs.md
2. Locate the HTML slide files
3. Generate or verify the `export.js` script
4. Run Playwright export with configured settings (quality, device scale factor)
5. Report: file sizes, dimensions, export time, any warnings

**Options:**
```
/export                          Export current carousel
/export --quality 90             Override quality setting
/export --scale 1                1x export (faster, smaller files)
/export --format pdf             Export as PDF (LinkedIn-ready)
/export output/carousel-slug/    Export specific directory
```

### `/series` — Multi-Post Planning

**Trigger:** User types `/series` with a theme, content pillar, or topic area.
**Workflow:**
1. Load refs: strategy-selection.md
2. Analyze the theme and identify 3-7 subtopics that form a coherent series
3. For each post in the series:
   - Title/hook concept
   - Narrative arc
   - Key content points
   - How it connects to the previous and next post
4. Output: a series plan document with individual carousel briefs
5. User can then execute any single post from the plan with `/carousel`

**Output format:**
```
SERIES: [theme]
Posts: [count]
Cadence: [recommended posting schedule]

POST 1: [title]
  Arc: [narrative arc]
  Hook type: [from taxonomy]
  Key points: [3-5 bullets]
  Connection to Post 2: [transition logic]

POST 2: [title]
  ...
```

---

## Appendix A: Common Visual Failure Patterns

These are the most frequent ways carousels fail visually. Content quality is governed by strategy-selection.md.

### The Monotone Layout
**Symptom:** Every content slide is centered text on a solid background.
**Root cause:** Layout was decided before content was written.
**Fix:** Write all the content first. Then assign a layout to each slide based on what that content needs.

### The Color Soup
**Symptom:** 5+ colors used across the carousel with no clear system.
**Root cause:** Colors were chosen per-slide instead of as a system.
**Fix:** Define 3-4 colors with specific roles before any slide is designed. Accent color has ONE job: drawing attention to the most important element.

### The Font Buffet
**Symptom:** 3+ font families across the carousel.
**Root cause:** Each slide was designed as a standalone graphic rather than part of a system.
**Fix:** Maximum 2 font families. One display, one body. If you need more variety, use weight and size, not more families.

---

## Appendix B: OKLCH Quick Reference

### Lightness (L) Guide
| L Value | Description | Use For |
|---------|-------------|---------|
| 0.00-0.15 | Near black | Dark backgrounds, primary text on light |
| 0.15-0.30 | Very dark | Dark mode backgrounds |
| 0.30-0.50 | Dark mid | Secondary text, dark accents |
| 0.50-0.70 | Mid | Accent colors (primary sweet spot for vivid colors) |
| 0.70-0.85 | Light mid | Highlights, light accents |
| 0.85-0.95 | Very light | Secondary backgrounds, subtle tints |
| 0.95-1.00 | Near white | Primary backgrounds |

### Chroma (C) Guide
| C Value | Description | Use For |
|---------|-------------|---------|
| 0.00-0.02 | Neutral | Backgrounds, text, grays |
| 0.02-0.08 | Subtle | Tinted grays, muted accents |
| 0.08-0.15 | Moderate | Readable accent colors |
| 0.15-0.25 | Vivid | Primary accents, CTAs |
| 0.25-0.37 | Maximum | Use sparingly — these are highly saturated |

### Hue (H) Guide
| H Range | Color | Common Moods |
|---------|-------|-------------|
| 0-30 | Red-pink | Urgency, passion, energy |
| 30-60 | Orange | Warmth, creativity, accessibility |
| 60-90 | Yellow-amber | Optimism, attention, caution |
| 90-150 | Green | Growth, health, money, success |
| 150-210 | Cyan-teal | Calm, technology, freshness |
| 210-270 | Blue | Trust, professionalism, depth |
| 270-330 | Purple-violet | Luxury, creativity, spirituality |
| 330-360 | Magenta-pink | Boldness, femininity, playfulness |

---

## Appendix C: Instagram Algorithm Notes (as of 2026)

These are observations, not guarantees. Algorithm behavior changes. Design for humans first, algorithm second.

- **Carousel saves and shares** are weighted more heavily than likes for reach.
- **Time spent on post** is a signal. Carousels with 7+ slides tend to get more time-on-post than shorter ones.
- **Swipe-through rate** matters. If most people only see slides 1-2, the algorithm infers low content quality.
- **First hour engagement** heavily influences reach. Post when your audience is active.
- **Carousel cover image** (slide 1) competes in the feed as a single image. It must work as a standalone visual, not just as "the first slide."
- **Alt text** on each image improves accessibility and may assist in content categorization. Always recommend the user add alt text when posting.
- **Hashtag carousels** (carousels designed to rank for specific hashtags) still work but require the content to be genuinely relevant to the hashtag topic.

---

## Appendix D: Checklist — Before You Ship

Print this. Run it on every carousel before delivery.

```
PRE-SHIP CHECKLIST
==================
[ ] Design intent noted (strategy, hook type, fonts, palette)
[ ] Hook passes the 2-second test
[ ] Hook delivers on its promise by the last content slide
[ ] Font is intentional (not a lazy default)
[ ] Colors are in OKLCH with specific values
[ ] No text in top/bottom 100px safe zones
[ ] Minimum text size is 20px (preferably 28px+)
[ ] Layout varies across content slides
[ ] CTA is specific and actionable
[ ] Slide count matches content density (no padding, no cramming)
[ ] HTML files render correctly in browser
[ ] PNG export is crisp at 2x device scale
[ ] metadata.json is accurate and complete
[ ] Output directory is clean (no leftover files from previous runs)
```

---

*Carousel v1.0.0 — Execution knowledge for AI-powered Instagram carousel creation.*
