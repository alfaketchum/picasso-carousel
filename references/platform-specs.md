# Platform Specs: Technical Specifications for Social Media Carousels

Hard numbers. No opinions here — just the technical constraints that determine
what is and isn't possible across platforms. These specs change; last verified
April 2026.

---

## Instagram Carousel Specifications

### Slide Limits
- **Maximum slides:** 20 (increased from 10 in mid-2024)
- **Minimum slides:** 2 (a single image is not a carousel)

### Dimensions & Aspect Ratios
| Format | Dimensions | Aspect Ratio | Recommendation |
|---|---|---|---|
| Portrait | 1080 x 1350 | 4:5 | RECOMMENDED — maximum feed real estate |
| Square | 1080 x 1080 | 1:1 | Acceptable for certain layouts |
| Landscape | 1080 x 608 | 16:9 | NOT recommended — loses ~30% feed height |

**Why 4:5 portrait is king:** In the Instagram feed, posts are displayed at full
width. A 4:5 portrait image occupies significantly more vertical screen space than
a 1:1 square, meaning it pushes competing content off-screen. More screen
domination = more attention = higher engagement probability.

**All slides must be the same aspect ratio.** You cannot mix 4:5 and 1:1 within
a single carousel. Instagram will crop to match the first slide's ratio.

### File Formats & Quality
| Format | Support | Notes |
|---|---|---|
| JPG | Yes | Smaller file size, lossy compression |
| PNG | Yes | PREFERRED for text-heavy slides — survives compression better |
| WEBP | Yes | Good quality/size ratio, but less predictable compression |
| HEIC | Yes | iOS native, auto-converted on upload |
| GIF | No | Not supported in carousels |

**Maximum file size:** 30MB per image
**Recommended export:** PNG at 2x resolution (2160 x 2700 for 4:5) — Instagram
will downscale, but starting at 2x gives the algorithm a higher-quality source.
The result is noticeably sharper text on high-density phone screens.

### Color Space
- **Required:** sRGB
- If you design in Display P3 or AdobeRGB, convert to sRGB before export.
  Instagram does not properly handle wide-gamut color spaces and will display
  colors incorrectly — usually desaturated and shifted.
- Embed the sRGB color profile in your export file.

### Safe Zones (Critical)
Instagram overlays UI elements on top of carousel images. Content in these
areas will be partially or fully obscured:

**Top safe zone: 100px from top edge**
- Username + follow button overlay on first view
- On subsequent slides: less overlay, but still risky
- Keep critical content below the 100px line from top

**Bottom safe zone: 120px from bottom edge**
- Like, Comment, Share, Save buttons
- Caption preview text
- Slide indicator dots
- Never place text or critical visual elements in this zone

**Left/right safe zones: 40px from each edge**
- Touch targets for swipe gestures
- Slight visual cropping on some devices

**Effective canvas:** After accounting for safe zones on a 1080x1350 slide, your
usable content area is approximately 1000 x 1130 pixels (starting 40px from left,
100px from top, ending 40px from right, 120px from bottom).

### Caption Specs
- **Visible before "more":** First 125 characters (approximately — varies by username length)
- **Maximum length:** 2,200 characters
- **Hashtag limit:** 30 (but 5-10 targeted hashtags outperform 30 generic ones)
- **Line breaks:** Supported. Use invisible characters or the app's native line
  break to create spacing.
- **Mentions:** Up to 20 per caption

### Algorithm Signals for Carousels
Instagram's algorithm evaluates carousels on:
1. **Saves** — strongest engagement signal for carousels
2. **Carousel completion rate** — how many users swipe through all slides
3. **Time spent** — total time the post is on screen
4. **Shares** — particularly shares via DM (private shares)
5. **Comments** — especially substantive comments (> 4 words)
6. **Profile visits after viewing** — signals content quality

Carousels have a natural advantage over single images because they generate
more time-on-post and multiple engagement opportunities per view.

---

## LinkedIn Carousel Specifications

### Upload Format
LinkedIn carousels are uploaded as **PDF documents**, not individual images.
Each page of the PDF becomes one slide.

### Dimensions
| Format | Dimensions | Notes |
|---|---|---|
| Square | 1080 x 1080 | Most common on LinkedIn |
| Portrait | 1080 x 1350 | Less common but works |
| Custom | Various | LinkedIn is more flexible on ratios |

**Recommendation:** 1080 x 1080 for LinkedIn. The platform's feed layout
favors square format, and LinkedIn's audience (desktop-heavy) doesn't benefit
as much from portrait's vertical dominance.

### Technical Limits
- **Maximum pages:** 300 (effectively unlimited)
- **Maximum file size:** 100MB
- **File format:** PDF only
- **Recommended:** Keep to 10-15 slides for optimal engagement

### Safe Zones
LinkedIn's UI overlay is different from Instagram:
- **Top:** 60px — profile name and "Follow" button
- **Bottom:** 80px — reaction buttons and slide counter
- **Slide navigation arrows:** Appear on left and right edges on desktop

### LinkedIn-Specific Considerations
- LinkedIn audience is more text-tolerant than Instagram (professional context)
- Higher word count per slide is acceptable (up to 60 words vs Instagram's 40)
- Data and charts perform exceptionally well on LinkedIn
- Professional photography outperforms illustration on this platform
- Posting times: Tuesday-Thursday, 8-10am local time for highest visibility

---

## TikTok Photo Carousel Specifications

### Dimensions
| Format | Dimensions | Aspect Ratio | Notes |
|---|---|---|---|
| Full screen | 1080 x 1920 | 9:16 | Maximum immersion, native TikTok feel |
| Portrait | 1080 x 1350 | 4:5 | Works but doesn't fill screen |

**Recommendation:** 1080 x 1920 (9:16) for TikTok. The platform is built for
full-screen vertical content. Anything less wastes screen space and looks
like repurposed Instagram content.

### Technical Limits
- **Maximum images:** 35
- **Minimum images:** 2
- **File formats:** JPG, PNG
- **File size:** 20MB per image

### TikTok-Specific Considerations
- **Music overlay:** TikTok adds a music player bar at the bottom. Account for
  this in safe zones (additional 60px from bottom)
- **Auto-advance:** TikTok carousels can auto-advance (user configurable).
  Design slides to work at both manual and auto-advance speed.
- **Text overlay:** TikTok's native text tools are separate from your images.
  Bake all text into your images to maintain design control.
- **Caption:** Appears above the music bar. First ~70 characters visible.
- **Demographic:** Younger audience, lower attention threshold, more visual
  density expected. Higher chroma colors perform well.

---

## Cross-Platform Design Strategy

### The Repurposing Matrix
| Original Format | Instagram | LinkedIn | TikTok |
|---|---|---|---|
| 1080 x 1350 (4:5) | Native | Works | Add top/bottom bars for 9:16 |
| 1080 x 1080 (1:1) | Acceptable | Native | Add top/bottom bars for 9:16 |
| 1080 x 1920 (9:16) | Crop to 4:5 | Crop to 1:1 | Native |

**Best practice:** Design at 1080 x 1350 first (Instagram primary), then adapt.
This ratio crops cleanly to 1:1 (take center) and extends to 9:16 (add branded
header/footer bars).

### Universal Safe Zone
If designing once for multiple platforms, the universal safe zone is:
- **Top:** 120px from top edge
- **Bottom:** 140px from bottom edge
- **Left/Right:** 50px from each edge
- **Effective universal canvas:** 980 x 1090 (on a 1080x1350 base)

---

## Text Coverage Rules

### Instagram's Text Detection
Instagram's old 20% text rule for ads is officially retired. However:
- The algorithm still analyzes text density per image
- Slides with >30% text coverage receive lower distribution in Explore
- The 30% threshold is approximate and based on OCR detection, not pixel coverage
- Large, bold text triggers the detector more than small body text

### Practical Implications
- Keep text coverage under 30% of total slide area
- When you need more text, increase slide count rather than text density
- Use visual hierarchy (size contrast) to make key text readable even at
  lower coverage
- Diagrams, charts, and code screenshots are generally not flagged as text

### Text-Heavy Exceptions
- Educational carousel slides (known educational accounts get algorithmic leniency)
- Code/technical content (programming screenshots are treated differently)
- Data visualizations (charts with labels are not penalized)

---

## Compression & Export Best Practices

### Instagram Compression Behavior
Instagram recompresses every uploaded image. You cannot prevent this.
What you can control is how well your content survives compression:

**PNG survives better than JPG for text-heavy content.** JPG compression
creates artifacts around sharp edges (text, lines, icons). PNG's lossless
compression maintains edge clarity. When Instagram recompresses your PNG
to JPG internally, you get one generation of compression instead of two.

**Export at 2x resolution.** Upload 2160 x 2700 (for 4:5) rather than 1080 x 1350.
Instagram will downscale, but the higher source resolution means more data
survives compression. The difference is visible, especially for text.

**Avoid heavy gradients.** Smooth gradients are compression nightmares — they
create banding artifacts. If you must use gradients, add a subtle noise
texture (1-2% grain) to break up the banding.

### Export Checklist
1. Color space: sRGB (convert from P3/AdobeRGB)
2. Format: PNG for text-heavy, JPG (quality 95+) for photo-heavy
3. Resolution: 2x (2160 x 2700 for 4:5 portrait)
4. Profile: Embed sRGB ICC profile
5. File size: Under 30MB per image (shouldn't be an issue at these dimensions)
6. Naming: Sequential (slide-01.png, slide-02.png) for upload order clarity

---

## Accessibility: Alt Text

### Instagram Alt Text
Instagram supports custom alt text per image in a carousel. This is accessed
via "Advanced Settings" > "Write Alt Text" during posting.

**Why it matters:**
- Screen readers use alt text for visually impaired users
- Instagram's AI uses alt text for content classification and discovery
- Alt text improves SEO for Instagram content indexed by search engines
- It's the right thing to do

### Writing Good Alt Text for Carousels
- Describe the CONTENT, not the design ("Chart showing 45% increase in retention"
  not "Blue bar chart with white text")
- Include key text from the slide (screen readers can't OCR your PNG)
- Keep each alt text under 125 characters for compatibility
- Don't start with "Image of..." — screen readers already announce it as an image
- For text-heavy slides: summarize the key point rather than transcribing every word

### Alt Text Template by Slide Type
| Slide Type | Alt Text Pattern |
|---|---|
| Hook slide | "[Topic]: [Main claim or question]" |
| Data slide | "[Metric]: [Key number and trend]" |
| Step slide | "Step [N]: [Action and brief description]" |
| Quote slide | "Quote: [Attribution]: [Key phrase]" |
| CTA slide | "[Action]: [Value proposition]" |
