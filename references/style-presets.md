# Style Presets: Curated Carousel Aesthetics

> Each preset is a complete, ready-to-use design system. Every token is specified
> precisely — no ambiguity, no "choose something similar." Copy the values directly.

---

## 1. Editorial

**Description**: Clean, magazine-inspired aesthetic with serif headlines and generous
whitespace. Feels like reading a premium publication on your phone.

**Mood**: Sophisticated, authoritative, calm.
**When to use**: Thought leadership, in-depth analysis, long-form educational content, essays.

**Tokens**:
```
headline-font:       "Playfair Display", Georgia, serif
body-font:           "Inter", system-ui, sans-serif

bg-primary:          oklch(0.98 0.005 80)       /* warm off-white */
bg-secondary:        oklch(0.94 0.008 80)       /* slightly darker warm */
text-primary:        oklch(0.18 0.01 60)        /* near-black warm */
text-secondary:      oklch(0.45 0.01 60)        /* dark gray warm */
accent-1:            oklch(0.45 0.12 25)        /* muted burgundy */
accent-2:            oklch(0.55 0.08 80)        /* warm tan */
border:              oklch(0.85 0.01 80)        /* subtle warm gray */

text-hook:           80px / 800 weight
text-headline:       48px / 700 weight
text-body:           18px / 400 weight
text-caption:        12px / 400 weight

layout-style:        centered, generous vertical spacing
padding:             80px horizontal, 96px vertical
accent-elements:     thin horizontal rules, pull-quote marks, drop caps
```

---

## 2. Tech Minimal

**Description**: Dark mode with monospaced accents and electric highlights. Code-editor
energy translated into a carousel format.

**Mood**: Technical, precise, modern.
**When to use**: Developer content, SaaS product features, engineering blogs, tech tutorials.

**Tokens**:
```
headline-font:       "JetBrains Mono", "Fira Code", monospace
body-font:           "Inter", system-ui, sans-serif

bg-primary:          oklch(0.16 0.01 260)       /* dark navy-black */
bg-secondary:        oklch(0.20 0.015 260)      /* slightly lighter dark */
text-primary:        oklch(0.92 0.01 260)       /* off-white cool */
text-secondary:      oklch(0.65 0.01 260)       /* mid-gray cool */
accent-1:            oklch(0.72 0.19 250)       /* electric blue */
accent-2:            oklch(0.78 0.17 160)       /* terminal green */
border:              oklch(0.30 0.02 260)       /* subtle dark border */

text-hook:           72px / 800 weight
text-headline:       42px / 700 weight
text-body:           17px / 400 weight
text-caption:        11px / 400 weight (monospace)

layout-style:        left-aligned, tight grid
padding:             72px horizontal, 80px vertical
accent-elements:     code blocks, terminal-style bullets, glowing text effects
```

---

## 3. Bold Coach

**Description**: High-energy, large-type aesthetic with warm, motivational colors.
Every slide feels like a pep talk.

**Mood**: Energetic, empowering, direct.
**When to use**: Coaching, motivational content, personal development, fitness, leadership.

**Tokens**:
```
headline-font:       "Montserrat", system-ui, sans-serif
body-font:           "Open Sans", system-ui, sans-serif

bg-primary:          oklch(0.99 0.002 90)       /* clean white */
bg-secondary:        oklch(0.25 0.05 30)        /* deep warm dark */
text-primary:        oklch(0.15 0.02 30)        /* near-black warm */
text-secondary:      oklch(0.50 0.02 30)        /* warm gray */
accent-1:            oklch(0.65 0.22 35)        /* bold orange */
accent-2:            oklch(0.55 0.20 15)        /* fiery red-orange */
border:              oklch(0.80 0.04 35)        /* warm light border */

text-hook:           88px / 900 weight (uppercase)
text-headline:       52px / 800 weight
text-body:           20px / 500 weight
text-caption:        13px / 600 weight (uppercase, tracked)

layout-style:        centered, large type dominant
padding:             64px horizontal, 72px vertical
accent-elements:     bold underlines, highlight boxes, oversized numbers
```

---

## 4. Data Story

**Description**: Chart-friendly design with structured grids and subtle backgrounds.
Built for presenting numbers clearly without visual distraction.

**Mood**: Credible, structured, informative.
**When to use**: Statistics, research findings, B2B content, industry reports, case studies.

**Tokens**:
```
headline-font:       "IBM Plex Sans", system-ui, sans-serif
body-font:           "IBM Plex Sans", system-ui, sans-serif

bg-primary:          oklch(0.97 0.005 250)      /* cool off-white */
bg-secondary:        oklch(0.93 0.008 250)      /* light cool gray */
text-primary:        oklch(0.20 0.01 250)       /* dark cool */
text-secondary:      oklch(0.50 0.01 250)       /* mid cool gray */
accent-1:            oklch(0.55 0.18 260)       /* data blue */
accent-2:            oklch(0.70 0.15 150)       /* data teal */
border:              oklch(0.82 0.01 250)       /* grid lines */
data-muted:          oklch(0.85 0.01 250)       /* baseline bars */
data-negative:       oklch(0.55 0.15 25)        /* decline red */
data-positive:       oklch(0.60 0.15 155)       /* growth green */

text-hook:           72px / 700 weight
text-headline:       40px / 600 weight
text-body:           17px / 400 weight
text-data-number:    64px / 700 weight (tabular-nums)
text-caption:        11px / 400 weight

layout-style:        grid-based, structured columns
padding:             72px horizontal, 80px vertical
accent-elements:     data bars, donut charts, grid lines, source attributions
```

---

## 5. Luxury Minimal

**Description**: Black, gold, and cream with thin fonts and extreme whitespace.
Every element breathes. Less is more, taken seriously.

**Mood**: Premium, exclusive, refined.
**When to use**: High-end services, luxury brands, premium consulting, executive content.

**Tokens**:
```
headline-font:       "Cormorant Garamond", Georgia, serif
body-font:           "Nunito Sans", system-ui, sans-serif

bg-primary:          oklch(0.97 0.01 90)        /* warm cream */
bg-secondary:        oklch(0.12 0.01 60)        /* near-black */
text-primary:        oklch(0.15 0.01 60)        /* charcoal */
text-secondary:      oklch(0.50 0.01 60)        /* warm gray */
accent-1:            oklch(0.72 0.10 85)        /* muted gold */
accent-2:            oklch(0.80 0.06 85)        /* light gold */
border:              oklch(0.82 0.02 85)        /* gold-tinted border */

text-hook:           76px / 300 weight (light, tracked wide)
text-headline:       44px / 300 weight
text-body:           16px / 300 weight
text-caption:        11px / 400 weight (uppercase, letter-spacing: 0.15em)

layout-style:        centered, extreme whitespace, minimal elements
padding:             96px horizontal, 120px vertical
accent-elements:     thin gold lines, restrained typography, no icons
```

---

## 6. Startup Pitch

**Description**: Clean and confident with blue-purple gradient accents. Slides feel
like a polished investor deck adapted for social.

**Mood**: Confident, innovative, forward-thinking.
**When to use**: Fundraising content, product launches, startup culture, growth stories.

**Tokens**:
```
headline-font:       "Sora", system-ui, sans-serif
body-font:           "Inter", system-ui, sans-serif

bg-primary:          oklch(0.99 0.002 270)      /* near-white cool */
bg-secondary:        oklch(0.14 0.03 275)       /* dark blue-purple */
text-primary:        oklch(0.15 0.02 270)       /* near-black cool */
text-secondary:      oklch(0.50 0.02 270)       /* cool mid-gray */
accent-1:            oklch(0.55 0.22 280)       /* vibrant purple */
accent-2:            oklch(0.60 0.20 250)       /* bright blue */
gradient:            linear-gradient(135deg, oklch(0.55 0.22 280), oklch(0.60 0.20 250))
border:              oklch(0.88 0.02 270)       /* light cool border */

text-hook:           76px / 800 weight
text-headline:       44px / 700 weight
text-body:           18px / 400 weight
text-caption:        12px / 500 weight

layout-style:        left-aligned, structured sections
padding:             72px horizontal, 80px vertical
accent-elements:     gradient text, rounded cards, metric callouts, subtle shadows
```

---

## 7. Creative Studio

**Description**: Playful asymmetry with mixed fonts and vibrant colors. Breaks grid
conventions intentionally. Feels like a design agency's portfolio.

**Mood**: Playful, creative, energetic.
**When to use**: Design agencies, creative services, portfolio showcases, creative tutorials.

**Tokens**:
```
headline-font:       "Space Grotesk", system-ui, sans-serif
body-font:           "DM Sans", system-ui, sans-serif

bg-primary:          oklch(0.99 0.005 300)      /* near-white with pink hint */
bg-secondary:        oklch(0.15 0.04 290)       /* dark purple */
text-primary:        oklch(0.15 0.02 290)       /* dark */
text-secondary:      oklch(0.45 0.02 290)       /* muted */
accent-1:            oklch(0.70 0.22 330)       /* hot pink */
accent-2:            oklch(0.75 0.18 145)       /* lime green */
accent-3:            oklch(0.72 0.16 75)        /* golden yellow */
border:              oklch(0.82 0.04 300)       /* pink-tinted border */

text-hook:           84px / 700 weight (mixed case, playful tracking)
text-headline:       46px / 600 weight
text-body:           17px / 400 weight
text-caption:        12px / 500 weight

layout-style:        asymmetric, overlapping elements, broken grid
padding:             56px-96px (deliberately varied)
accent-elements:     rotated text, colored blobs, mixed font weights, stickers
```

---

## 8. Health & Wellness

**Description**: Sage, cream, and soft pink with rounded elements and gentle typography.
Feels calming and approachable, like a wellness retreat.

**Mood**: Calming, nurturing, natural.
**When to use**: Wellness, fitness, nutrition, mental health, self-care, yoga.

**Tokens**:
```
headline-font:       "DM Serif Display", Georgia, serif
body-font:           "Nunito", system-ui, sans-serif

bg-primary:          oklch(0.96 0.01 95)        /* warm cream */
bg-secondary:        oklch(0.92 0.02 140)       /* light sage */
text-primary:        oklch(0.25 0.03 150)       /* deep sage green */
text-secondary:      oklch(0.50 0.02 140)       /* muted sage */
accent-1:            oklch(0.65 0.08 150)       /* sage green */
accent-2:            oklch(0.80 0.06 20)        /* soft blush pink */
border:              oklch(0.88 0.02 140)       /* light sage border */

text-hook:           68px / 400 weight (elegant, not bold)
text-headline:       42px / 400 weight
text-body:           18px / 400 weight (generous line-height: 1.7)
text-caption:        12px / 400 weight

layout-style:        centered, generous spacing, soft edges
padding:             80px horizontal, 96px vertical
accent-elements:     rounded corners (16px+), organic shapes, botanical line art
```

---

## 9. Finance Pro

**Description**: Navy, gold, and white with structured grids and authoritative serif
headlines. Communicates trust, stability, and expertise.

**Mood**: Authoritative, trustworthy, professional.
**When to use**: Financial services, investing, banking, economics, B2B finance.

**Tokens**:
```
headline-font:       "Lora", Georgia, serif
body-font:           "Source Sans 3", system-ui, sans-serif

bg-primary:          oklch(0.99 0.002 260)      /* clean white */
bg-secondary:        oklch(0.20 0.05 255)       /* deep navy */
text-primary:        oklch(0.20 0.04 255)       /* navy text */
text-secondary:      oklch(0.50 0.02 255)       /* cool gray */
accent-1:            oklch(0.72 0.10 85)        /* gold */
accent-2:            oklch(0.40 0.10 255)       /* medium navy */
border:              oklch(0.85 0.01 255)       /* cool border */

text-hook:           72px / 700 weight
text-headline:       44px / 700 weight
text-body:           17px / 400 weight
text-data-number:    60px / 700 weight (tabular-nums)
text-caption:        11px / 500 weight (uppercase, tracked)

layout-style:        grid-based, structured, top-aligned
padding:             72px horizontal, 80px vertical
accent-elements:     gold accent lines, structured tables, watermark logo
```

---

## 10. Education

**Description**: Warm tones with friendly sans-serif and clear visual hierarchy.
Feels like a well-designed textbook adapted for social.

**Mood**: Friendly, clear, encouraging.
**When to use**: Teachers, course creators, tutorials, explainers, how-to content.

**Tokens**:
```
headline-font:       "Poppins", system-ui, sans-serif
body-font:           "Rubik", system-ui, sans-serif

bg-primary:          oklch(0.97 0.01 80)        /* warm off-white */
bg-secondary:        oklch(0.93 0.02 80)        /* warm light gray */
text-primary:        oklch(0.20 0.02 60)        /* warm dark */
text-secondary:      oklch(0.48 0.02 60)        /* warm gray */
accent-1:            oklch(0.58 0.18 260)       /* friendly blue */
accent-2:            oklch(0.65 0.18 145)       /* green for success */
accent-3:            oklch(0.72 0.15 55)        /* amber for highlights */
border:              oklch(0.85 0.02 80)        /* warm border */

text-hook:           72px / 700 weight
text-headline:       44px / 600 weight
text-body:           18px / 400 weight (line-height: 1.65)
text-caption:        12px / 500 weight
text-step-number:    56px / 800 weight (accent color)

layout-style:        structured sections, numbered steps, clear hierarchy
padding:             72px horizontal, 80px vertical
accent-elements:     numbered circles, colored callout boxes, checkmarks, icons
```

---

## 11. Ecommerce

**Description**: Product-focused with clean backgrounds and prominent pricing.
Every design decision puts the product front and center.

**Mood**: Clean, commercial, conversion-focused.
**When to use**: Product showcases, sales announcements, collection launches, deals.

**Tokens**:
```
headline-font:       "DM Sans", system-ui, sans-serif
body-font:           "DM Sans", system-ui, sans-serif

bg-primary:          oklch(0.98 0.003 60)       /* warm white */
bg-secondary:        oklch(0.94 0.005 60)       /* product backdrop */
text-primary:        oklch(0.15 0.01 60)        /* near-black */
text-secondary:      oklch(0.50 0.01 60)        /* gray */
accent-1:            oklch(0.50 0.18 25)        /* sale red */
accent-2:            oklch(0.55 0.15 155)       /* available green */
price-color:         oklch(0.30 0.02 60)        /* dark, prominent */
price-sale:          oklch(0.50 0.20 25)        /* red sale price */
border:              oklch(0.90 0.005 60)       /* subtle border */

text-hook:           72px / 700 weight
text-headline:       40px / 600 weight
text-body:           16px / 400 weight
text-price:          52px / 700 weight (tabular-nums)
text-price-old:      28px / 400 weight (strikethrough)
text-caption:        11px / 500 weight (uppercase)

layout-style:        product-centered, clean grid, minimal distraction
padding:             64px horizontal, 72px vertical
accent-elements:     sale badges, price callouts, product shadows, clean cards
```

---

## 12. Personal Brand

**Description**: Photo-forward design with consistent color filtering and a signature
accent. The person IS the brand.

**Mood**: Authentic, approachable, distinctive.
**When to use**: Influencers, creators, consultants, personal thought leadership.

**Tokens**:
```
headline-font:       "Outfit", system-ui, sans-serif
body-font:           "Inter", system-ui, sans-serif

bg-primary:          oklch(0.97 0.008 55)       /* warm cream */
bg-secondary:        oklch(0.22 0.03 55)        /* dark warm */
text-primary:        oklch(0.18 0.02 55)        /* dark warm */
text-secondary:      oklch(0.50 0.02 55)        /* warm gray */
accent-1:            oklch(0.62 0.18 40)        /* signature warm coral */
accent-2:            oklch(0.55 0.10 55)        /* muted warm brown */
overlay:             oklch(0.18 0.03 55 / 0.6)  /* photo text overlay */
border:              oklch(0.85 0.02 55)        /* warm border */

text-hook:           76px / 700 weight
text-headline:       44px / 600 weight
text-body:           18px / 400 weight
text-caption:        12px / 500 weight
text-handle:         14px / 600 weight (accent color)

layout-style:        photo-forward, text overlay, signature elements
padding:             72px horizontal, 80px vertical
accent-elements:     signature color bar, consistent photo filter, personal logo mark
photo-treatment:     warm desaturation filter, slight grain, consistent tone
```

---

## 13. SaaS Feature

**Description**: Screenshot-centric design with annotated UI elements and clean
technical presentation. Shows the product in action.

**Mood**: Clear, technical, product-focused.
**When to use**: Product updates, feature launches, changelog highlights, onboarding tips.

**Tokens**:
```
headline-font:       "Inter", system-ui, sans-serif
body-font:           "Inter", system-ui, sans-serif

bg-primary:          oklch(0.97 0.005 270)      /* cool off-white */
bg-secondary:        oklch(0.14 0.02 270)       /* dark mode option */
text-primary:        oklch(0.18 0.01 270)       /* near-black cool */
text-secondary:      oklch(0.50 0.01 270)       /* cool gray */
accent-1:            oklch(0.60 0.20 270)       /* product purple */
accent-2:            oklch(0.70 0.15 200)       /* highlight blue */
annotation-bg:       oklch(0.60 0.20 270 / 0.9) /* callout background */
annotation-text:     oklch(0.98 0.005 270)      /* callout text white */
border:              oklch(0.88 0.01 270)       /* cool border */
screenshot-shadow:   oklch(0.15 0.02 270 / 0.15) /* UI shadow */

text-hook:           68px / 700 weight
text-headline:       40px / 600 weight
text-body:           16px / 400 weight
text-annotation:     14px / 600 weight
text-caption:        11px / 400 weight

layout-style:        screenshot-centered, annotation callouts, clean framing
padding:             64px horizontal, 72px vertical
accent-elements:     annotation arrows, numbered callouts, UI mockup frames, subtle shadows
screenshot-style:    rounded corners (12px), drop shadow, browser chrome optional
```

---

## 14. News / Media

**Description**: High contrast with bold headlines and source attribution. Feels like
a news ticker or editorial brief translated to carousel format.

**Mood**: Urgent, informative, authoritative.
**When to use**: News roundups, industry updates, trend reports, breaking developments.

**Tokens**:
```
headline-font:       "Archivo", system-ui, sans-serif
body-font:           "Source Serif 4", Georgia, serif

bg-primary:          oklch(0.99 0.002 0)        /* pure white */
bg-secondary:        oklch(0.12 0.01 0)         /* near-black */
text-primary:        oklch(0.10 0.01 0)         /* very dark */
text-secondary:      oklch(0.45 0.01 0)         /* medium gray */
accent-1:            oklch(0.55 0.22 30)        /* breaking-news red */
accent-2:            oklch(0.50 0.15 260)       /* category blue */
border:              oklch(0.80 0.005 0)        /* clean gray border */
category-bg:         oklch(0.55 0.22 30)        /* red label background */
category-text:       oklch(0.99 0.002 0)        /* white label text */

text-hook:           80px / 900 weight (uppercase, tight tracking)
text-headline:       46px / 800 weight
text-body:           17px / 400 weight (serif body for readability)
text-source:         11px / 500 weight (uppercase, tracked)
text-date:           12px / 400 weight

layout-style:        top-aligned, structured, newspaper-column feel
padding:             64px horizontal, 72px vertical
accent-elements:     red category labels, horizontal rules, source lines, date stamps
```

---

## 15. Storytelling

**Description**: Warm tones with narrative flow and emotional typography. Each slide
feels like turning a page in a compelling story.

**Mood**: Emotional, personal, immersive.
**When to use**: Personal stories, case studies, brand origin stories, testimonials.

**Tokens**:
```
headline-font:       "Merriweather", Georgia, serif
body-font:           "Lato", system-ui, sans-serif

bg-primary:          oklch(0.95 0.015 70)       /* warm parchment */
bg-secondary:        oklch(0.18 0.03 50)        /* deep warm brown */
text-primary:        oklch(0.20 0.02 50)        /* warm dark brown */
text-secondary:      oklch(0.48 0.02 50)        /* warm mid-brown */
accent-1:            oklch(0.58 0.14 50)        /* warm amber */
accent-2:            oklch(0.50 0.12 25)        /* muted terracotta */
overlay:             oklch(0.18 0.03 50 / 0.5)  /* story image overlay */
border:              oklch(0.82 0.02 70)        /* warm border */

text-hook:           72px / 400 weight (italic, elegant)
text-headline:       40px / 700 weight
text-body:           19px / 400 weight (line-height: 1.75, generous)
text-pullquote:      32px / 400 weight (italic, accent color)
text-caption:        12px / 400 weight (italic)

layout-style:        centered, generous line-height, narrative spacing
padding:             80px horizontal, 96px vertical
accent-elements:     pull quotes, chapter markers, thin rules, story progression indicators
```

---

## Using Presets

### Applying a Preset
1. Choose the preset that matches your content type and audience
2. Copy all token values into your carousel's CSS custom properties
3. Apply headline-font and body-font
4. Use the layout-style guidance for slide structure
5. Reference accent-elements for visual details

### Mixing Presets
Do not mix presets within a single carousel. If you need elements from two presets,
choose the primary one and borrow at most one specific element (e.g., a color or
accent treatment) from the secondary.

### Customizing a Preset
To make a preset your own:
1. Start with all tokens as-is
2. Replace accent-1 with your brand's signature color
3. Adjust bg-primary if it conflicts with your brand
4. Keep the typography pairing — it was chosen for complementary characteristics
5. Maintain the layout-style philosophy even if adjusting specific padding values

### Preset Selection Guide

| Content Type        | Primary Preset    | Secondary Option  |
|---------------------|-------------------|-------------------|
| Thought leadership  | Editorial         | Finance Pro       |
| Developer content   | Tech Minimal      | SaaS Feature      |
| Coaching/Motivation | Bold Coach        | Personal Brand    |
| Data/Research       | Data Story        | Finance Pro       |
| Luxury/Premium      | Luxury Minimal    | Editorial         |
| Startup/Product     | Startup Pitch     | SaaS Feature      |
| Creative/Design     | Creative Studio   | Personal Brand    |
| Wellness/Health     | Health & Wellness | Storytelling      |
| Finance/Investing   | Finance Pro       | Data Story        |
| Education/Teaching  | Education         | Data Story        |
| Products/Sales      | Ecommerce         | Startup Pitch     |
| Personal brand      | Personal Brand    | Storytelling      |
| Product updates     | SaaS Feature      | Tech Minimal      |
| News/Trends         | News / Media      | Editorial         |
| Stories/Case study  | Storytelling      | Personal Brand    |
