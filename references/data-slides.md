# Data Slides: Presenting Statistics in Carousels

> If your data slide needs a legend, it is too complex. One data point per slide,
> or one simple comparison. The phone screen is small. Respect it.

---

## The Simplification Rule

Carousel slides are viewed on a phone screen approximately 375px wide. Complex
charts that work in a boardroom presentation are illegible in a carousel. The
fundamental rule: **simplify until it feels almost too simple, then stop.**

A carousel is not a report. It is a story told in glimpses. Each data slide should
communicate one — and only one — insight.

---

## Data Visualization Types for Carousels

### 1. Single Big Number (Most Impactful)
The number takes up 60%+ of the slide area, with 1-2 lines of context below.

```
Layout:
  ┌─────────────────────┐
  │                     │
  │       73%           │  ← Number: text-3xl, bold, brand accent color
  │                     │
  │  of designers fail  │  ← Context: text-lg, neutral text color
  │  this basic test    │
  │                     │
  └─────────────────────┘
```

When to use: When you have one surprising, memorable statistic.
Typography: Number should be 3-4x the size of the context text.
Color: Number in accent color, context in neutral.

### 2. Simple Bar Comparison (2-4 Bars Max)
Horizontal bars are easier to read on mobile than vertical bars.

```
Layout:
  ┌─────────────────────┐
  │ Monthly cost         │
  │                     │
  │ Tool A  ████████ $89│
  │ Tool B  ████ $42    │
  │ Ours    ██ $19      │  ← Highlighted bar in accent color
  │                     │
  │ Same features.      │
  │ A fraction of       │
  │ the price.          │
  └─────────────────────┘
```

Rules:
- Maximum 4 bars. 3 is ideal. 5+ is too many.
- Highlight the bar you want attention on (accent color).
- Other bars in neutral/gray.
- Labels directly on or next to bars — never in a separate legend.
- Sort bars by value (largest to smallest or vice versa) for instant comprehension.

### 3. Before / After Numbers
Two states with a clear directional change.

```
Layout:
  ┌─────────────────────┐
  │                     │
  │  Before    After    │
  │  $2,400 →  $340     │  ← Before in muted, After in accent
  │  /month    /month   │
  │                     │
  │  Same results.      │
  │  92% less cost.     │
  └─────────────────────┘
```

When to use: Transformations, improvements, case study results.
Design: "Before" number in muted/gray, "After" in bold accent color.
Always include the percentage or multiplier change explicitly.

### 4. Progress / Percentage (Donut or Bar)
A single metric shown as progress toward a whole.

```
Layout:
  ┌─────────────────────┐
  │                     │
  │      ╭───╮          │
  │     │ 67%│          │  ← Donut chart, filled portion in accent
  │      ╰───╯          │
  │                     │
  │  of teams don't     │
  │  track this metric  │
  │                     │
  └─────────────────────┘
```

Rules:
- Use donut chart (not pie) or a horizontal progress bar.
- The percentage number should also appear as text (do not rely on visual estimation).
- Fill portion in accent color, unfilled in light neutral.
- Maximum one donut per slide.

### 5. Timeline (3-5 Points Max)
A horizontal or vertical sequence showing progression over time.

```
Layout:
  ┌─────────────────────┐
  │ Our Growth           │
  │                     │
  │ 2020 ● 1K users     │
  │      │               │
  │ 2021 ● 12K users    │
  │      │               │
  │ 2022 ● 85K users    │
  │      │               │
  │ 2023 ● 500K users ← │  ← Highlighted point
  │                     │
  └─────────────────────┘
```

Rules:
- 3-5 time points maximum. More than 5 becomes cluttered.
- Vertical timelines work better on portrait carousel slides.
- Highlight the current/most important point.
- Even spacing between points, regardless of actual time gaps.

### 6. Simple 2x2 Matrix
Two dimensions, four quadrants. Classic strategic framework.

```
Layout:
  ┌─────────────────────┐
  │         High Effort  │
  │    ┌───────┬───────┐ │
  │ Hi │ Build │ Part- │ │
  │ Val│ it    │ ner   │ │
  │    ├───────┼───────┤ │
  │ Lo │ Auto- │ Drop  │ │
  │ Val│ mate  │ it    │ │
  │    └───────┴───────┘ │
  │         Low Effort   │
  └─────────────────────┘
```

Rules:
- Keep labels to 1-2 words per quadrant.
- Highlight the recommended quadrant with accent color.
- Axis labels must be immediately clear.
- Do not use this format unless the 2x2 framing genuinely adds insight.

---

## What NOT to Use in Carousels

### Line Charts
Too many data points, too much detail, illegible on phone screens. If you need to
show a trend, use a timeline with 3-5 discrete points instead.

### Pie Charts
Humans are bad at comparing angles. Pie charts are hard to read on phone screens.
Use a donut (for single metric) or horizontal bars (for comparisons).

### Scatter Plots
Require axis understanding, legend reading, and pattern recognition. Far too complex
for a carousel format.

### Complex Tables
Any table with more than 3 columns is unreadable on mobile. Simplify to a comparison
(2-3 items) or break across multiple slides.

### Multi-Axis Charts
If you need two Y-axes, the visualization is too complex. Split into two slides.

### 3D Charts
Never. They distort proportions and add visual complexity without informational value.

---

## Data Storytelling Sequence

Data without context is noise. Always follow this sequence:

### Context (Why Should I Care?)
Before showing the data, set up why it matters.
- "We surveyed 2,000 designers about their biggest challenge."
- "Most startups die from this one mistake."

### Data Point (What Happened?)
Present the actual number or comparison.
- "73% said pricing was their #1 struggle."
- "The average startup pivots 2.7 times before finding product-market fit."

### Implication (So What?)
Tell the viewer what the data means for THEM.
- "If you're struggling with pricing, you're not alone — and here's how to fix it."
- "Pivoting is normal. Plan for it."

Never show data without the implication slide. A statistic alone is trivia.
A statistic with implication is insight.

---

## Making Numbers Feel Real

Abstract numbers do not create emotional impact. Comparisons do.

### Techniques

**Scale Comparison**:
- "10 million users" → "That's the entire population of Portugal."
- "500 terabytes" → "That's every book ever written, 100 times over."

**Personal Framing**:
- "$3.2 billion in ad spend" → "That's $400 for every person in New York City."
- "2.5 hours per day on social media" → "That's 38 full days per year."

**Time Reframing**:
- "100 millisecond delay" → "Blink once. That's 3x slower."
- "10,000 hours" → "5 years of full-time work."

**Money Reframing**:
- "$50/month" → "$1.67/day — less than your morning coffee."
- "$120,000/year" → "$57.69/hour — is your time worth that?"

---

## Typography for Data

### Number Sizing
Numbers should be 2-3x larger than surrounding text. The data is the star —
everything else is supporting cast.

```
/* Example sizing */
.data-number {
  font-size: var(--text-3xl);  /* 56-80px */
  font-weight: 800;
  font-variant-numeric: tabular-nums;
  color: var(--accent-1);
}

.data-context {
  font-size: var(--text-base);  /* 14-18px */
  font-weight: 400;
  color: var(--neutral-text-secondary);
}
```

### Tabular Figures
Always use `font-variant-numeric: tabular-nums` when displaying numbers,
especially in comparisons or aligned lists. This ensures all digits have equal
width, creating clean visual alignment.

### Number Formatting
- Use commas for thousands: 1,000,000 not 1000000
- Use one decimal place maximum: 73.2% not 73.24%
- Currency: Include symbol and appropriate precision ($42 not $42.00 for round numbers)
- Percentages: Symbol immediately after number, no space: 73% not 73 %

---

## Color Coding in Data Slides

### The Highlight Principle
Use color to direct attention to the important data point, not to decorate.

- **Baseline data**: Gray or muted neutral tone
- **Important data**: Brand accent color at full saturation
- **Negative data**: Desaturated red (not alarming — informative)
- **Positive data**: Brand accent or green (culturally, green = growth/good)

### Color Rules
- Maximum 3 colors in any data visualization
- One color should dominate (the "important" data)
- Gray is your best friend — it makes the colored element pop
- Never use color as the ONLY way to convey meaning (accessibility)
- Always pair color with labels, position, or size differences

### Example
In a bar chart comparing 3 competitors and your product:
- Competitors: all in the same light gray
- Your product: brand accent color
- The viewer's eye goes to your bar instantly

---

## Source Attribution

### Why Include Sources
- Builds credibility (especially for surprising statistics)
- Protects against "where did you get that number?" comments
- Signals that your content is researched, not fabricated

### How to Attribute
- Small text at the bottom of the data slide
- Font size: text-xs (10-12px)
- Color: neutral-text-secondary (not prominent)
- Format: "Source: [Publication/Organization], [Year]"
- If the source is a URL, shorten it: "Source: McKinsey, 2024" not the full URL

### When to Skip Attribution
- Common knowledge statistics that are widely known
- Your own original data (say "Our data" or "n=2,000 survey")
- Directional estimates (qualify with "approximately" or "roughly")

---

## Data Slide Checklist

Before publishing a data slide, verify:

- [ ] One insight per slide (not multiple competing data points)
- [ ] Number is prominently sized (2-3x body text)
- [ ] Context is provided (what does this number mean?)
- [ ] Tabular figures are used for number alignment
- [ ] Color highlights the important data, grays out the rest
- [ ] No legends needed — everything is labeled directly
- [ ] Source is attributed (if applicable)
- [ ] Readable at phone viewport (375px wide)
- [ ] The "so what" is answered (not just raw data)
