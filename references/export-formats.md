# Export Formats: HTML to PNG Pipeline

> The export pipeline transforms HTML/CSS carousel slides into Instagram-ready PNG files.
> Playwright provides pixel-perfect rendering with full CSS support and custom fonts.

---

## Primary Export Pipeline: HTML → Playwright → PNG

### Why Playwright
- Headless Chromium browser renders CSS exactly as a real browser would
- Full support for Google Fonts, custom @font-face, CSS Grid, Flexbox, OKLCH colors
- Consistent, reproducible output across environments
- Programmatic screenshot API with precise viewport and clip control
- Handles web font loading, image loading, and CSS animation completion

### Core Screenshot Command

```javascript
const { chromium } = require('playwright');

async function exportSlide(htmlPath, outputPath) {
  const browser = await chromium.launch();
  const page = await browser.newPage();

  // Set viewport to exact carousel dimensions
  await page.setViewportSize({ width: 1080, height: 1350 });

  // Load the HTML file
  await page.goto(`file://${htmlPath}`, { waitUntil: 'networkidle' });

  // Wait for fonts to load
  await page.evaluate(() => document.fonts.ready);

  // Screenshot with exact dimensions
  await page.screenshot({
    path: outputPath,
    type: 'png',
    clip: { x: 0, y: 0, width: 1080, height: 1350 }
  });

  await browser.close();
}
```

### Retina / High-DPI Export
For sharp text on high-resolution phone screens, render at 2x and let Instagram
downscale. This produces noticeably crisper text.

```javascript
async function exportSlideRetina(htmlPath, outputPath) {
  const browser = await chromium.launch();
  const page = await browser.newPage();

  // 2x device pixel ratio for retina sharpness
  await page.setViewportSize({ width: 1080, height: 1350 });
  await page.emulateMedia({ colorScheme: 'light' });

  // Use deviceScaleFactor for true 2x rendering
  const context = await browser.newContext({
    viewport: { width: 1080, height: 1350 },
    deviceScaleFactor: 2
  });
  const retPage = await context.newPage();
  await retPage.goto(`file://${htmlPath}`, { waitUntil: 'networkidle' });
  await retPage.evaluate(() => document.fonts.ready);

  // Output will be 2160x2700 pixels
  await retPage.screenshot({
    path: outputPath,
    type: 'png',
    clip: { x: 0, y: 0, width: 1080, height: 1350 }
  });

  await context.close();
  await browser.close();
}
```

The resulting PNG is 2160x2700 pixels. Instagram will downscale it to fit the
display, but the extra resolution ensures text and fine details remain crisp.

---

## HTML Template Structure

### Base Template

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=1080, initial-scale=1">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      width: 1080px;
      height: 1350px;
      overflow: hidden;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
      text-rendering: optimizeLegibility;
    }

    /* Slide content styles below */
  </style>

  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
</head>
<body>
  <!-- Slide content here -->
</body>
</html>
```

### Critical CSS Rules
- `width: 1080px; height: 1350px;` — Exact Instagram carousel dimensions (4:5 ratio)
- `overflow: hidden;` — Nothing bleeds outside the slide boundary
- `box-sizing: border-box;` — Padding included in dimensions (prevents overflow)
- `-webkit-font-smoothing: antialiased;` — Smoother font rendering in the screenshot
- `text-rendering: optimizeLegibility;` — Better kerning and ligatures

### Template Variations

**Full-bleed background:**
```css
body {
  width: 1080px;
  height: 1350px;
  overflow: hidden;
  background: oklch(0.97 0.01 90);
}
```

**Padded content area:**
```css
body {
  width: 1080px;
  height: 1350px;
  overflow: hidden;
  padding: 80px 72px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}
```

**Grid layout:**
```css
body {
  width: 1080px;
  height: 1350px;
  overflow: hidden;
  display: grid;
  grid-template-rows: auto 1fr auto;
  padding: 64px;
  gap: 32px;
}
```

---

## Font Loading

### Google Fonts (Recommended)
Use the link tag in the HTML head. Google Fonts are loaded over the network, so
`waitUntil: 'networkidle'` in Playwright ensures they are fully loaded before
the screenshot.

```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700&family=Playfair+Display:wght@700&display=swap" rel="stylesheet">
```

Always include `display=swap` to prevent invisible text during load.

### Custom Fonts (Base64 Inline)
For fonts not on Google Fonts, inline them as base64-encoded @font-face declarations.
This ensures the font is always available, regardless of network access.

```css
@font-face {
  font-family: 'CustomFont';
  src: url(data:font/woff2;base64,d09GMgABAAAAA...) format('woff2');
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}
```

To convert a font file to base64:
```bash
base64 -w 0 font.woff2 > font-base64.txt
```

### Font Loading Verification
Always wait for fonts before screenshotting:

```javascript
// Wait for all fonts to be loaded and ready
await page.evaluate(() => document.fonts.ready);

// Optional: verify specific font loaded
await page.evaluate(() => {
  return document.fonts.check('700 16px "Inter"');
});
```

If a font fails to load, Playwright will render the fallback font silently.
Always verify output visually after export.

---

## Batch Export Script

### Full Node.js Batch Exporter

```javascript
const { chromium } = require('playwright');
const path = require('path');
const fs = require('fs');

async function exportCarousel(slideDir, outputDir, options = {}) {
  const {
    deviceScaleFactor = 2,
    format = 'png',
    quality = undefined, // Only for JPEG
    prefix = 'slide'
  } = options;

  // Ensure output directory exists
  fs.mkdirSync(outputDir, { recursive: true });

  // Find all HTML files, sorted numerically
  const slides = fs.readdirSync(slideDir)
    .filter(f => f.endsWith('.html'))
    .sort((a, b) => {
      const numA = parseInt(a.match(/\d+/)?.[0] || '0');
      const numB = parseInt(b.match(/\d+/)?.[0] || '0');
      return numA - numB;
    });

  const browser = await chromium.launch();
  const context = await browser.newContext({
    viewport: { width: 1080, height: 1350 },
    deviceScaleFactor
  });

  for (let i = 0; i < slides.length; i++) {
    const page = await context.newPage();
    const htmlPath = path.resolve(slideDir, slides[i]);
    const slideNum = String(i + 1).padStart(2, '0');
    const outputFile = `${prefix}-${slideNum}.${format}`;
    const outputPath = path.join(outputDir, outputFile);

    await page.goto(`file://${htmlPath}`, { waitUntil: 'networkidle' });
    await page.evaluate(() => document.fonts.ready);

    const screenshotOptions = {
      path: outputPath,
      type: format,
      clip: { x: 0, y: 0, width: 1080, height: 1350 }
    };

    if (format === 'jpeg' && quality) {
      screenshotOptions.quality = quality;
    }

    await page.screenshot(screenshotOptions);
    await page.close();

    console.log(`Exported: ${outputFile}`);
  }

  await context.close();
  await browser.close();
  console.log(`\nDone. ${slides.length} slides exported to ${outputDir}`);
}

// Usage
exportCarousel('./slides', './output', {
  deviceScaleFactor: 2,
  format: 'png',
  prefix: 'my-carousel'
});
```

### Running the Export
```bash
# Install Playwright if not already installed
npm init -y
npm install playwright

# Run the export script
node export.js
```

---

## File Naming Convention

### Standard Format
```
{carousel-name}-slide-{zero-padded-number}.{extension}
```

Examples:
```
pricing-tips-slide-01.png
pricing-tips-slide-02.png
pricing-tips-slide-03.png
...
pricing-tips-slide-10.png
```

### Rules
- Use kebab-case for carousel names (lowercase, hyphens)
- Zero-pad slide numbers to 2 digits (01, 02, ... 10)
- Consistent extension (all .png or all .jpg, not mixed)
- No spaces in filenames (Instagram upload can be unreliable with spaces)
- Include the carousel name in each file (helps when managing multiple carousels)

### Directory Structure
```
output/
  pricing-tips/
    pricing-tips-slide-01.png
    pricing-tips-slide-02.png
    ...
  design-principles/
    design-principles-slide-01.png
    ...
```

---

## Compression and Format Selection

### PNG (Lossless) — Default Choice
Use PNG for:
- Text-heavy slides (most carousel slides)
- Slides with sharp edges, flat colors, geometric shapes
- Any slide where text readability is critical

PNG advantages: Lossless compression preserves every pixel. Text stays sharp.
Typical file size: 200KB-1.5MB per slide at 2160x2700.

### JPEG (Lossy) — Photo-Heavy Slides
Use JPEG at 95% quality for:
- Photo-dominant slides where text is minimal
- Slides with photographic backgrounds
- When file size must be minimized

```javascript
await page.screenshot({
  path: outputPath,
  type: 'jpeg',
  quality: 95,
  clip: { x: 0, y: 0, width: 1080, height: 1350 }
});
```

Never go below 90% quality. JPEG artifacts are visible on text and sharp edges.

### File Size Limits
- Keep each image under 5MB for fast, reliable Instagram upload
- Instagram's maximum is 30MB per image, but larger files upload slowly and may timeout
- If a PNG exceeds 5MB, run it through a PNG optimizer:

```bash
# Using pngquant (lossy PNG compression, nearly invisible quality loss)
pngquant --quality=90-100 --speed 1 slide-01.png --output slide-01-opt.png

# Using optipng (lossless PNG optimization)
optipng -o7 slide-01.png
```

---

## Color Profile

### sRGB is Mandatory
Embed the sRGB color profile in all exported images. Instagram strips non-sRGB
profiles during upload, and the re-interpretation can cause noticeable color shifts.

Playwright's Chromium renderer outputs sRGB by default, so no additional
configuration is needed for standard exports.

### Verifying Color Profile
```bash
# Check color profile with ImageMagick
identify -verbose slide-01.png | grep -i "colorspace\|profile"
```

### Common Color Issues
- **Colors look washed out after upload**: Usually a Display P3 → sRGB conversion issue.
  Ensure all OKLCH values are within sRGB gamut.
- **Dark colors shift**: Instagram's compression affects dark tones more than light.
  Avoid pure black (#000) backgrounds — use very dark grays (oklch(0.15 0 0)) instead.
- **Vibrant colors desaturate**: Instagram's JPEG recompression reduces saturation slightly.
  Design with this in mind — colors will be ~5% less saturated after upload.

---

## Quality Verification

### Phone Viewport Test
After export, verify each PNG at actual phone dimensions. The slide is designed at
1080px wide but viewed at approximately 375px (iPhone) or 360px (Android).

```javascript
// Quick verification: resize to phone viewport
const sharp = require('sharp');

async function verifyReadability(pngPath) {
  await sharp(pngPath)
    .resize(375) // iPhone viewport width
    .toFile(pngPath.replace('.png', '-phone-preview.png'));
}
```

Review the phone-preview images and confirm:
- All text is readable at phone size
- Numbers and data points are legible
- Small text (source attribution, fine print) is still parseable
- Visual hierarchy is maintained at reduced size

### Checklist Before Upload

- [ ] All slides exported at correct dimensions (1080x1350 or 2160x2700 at 2x)
- [ ] Font rendering is correct (no fallback fonts visible)
- [ ] Colors match the design intent (no unexpected shifts)
- [ ] Text is readable at phone viewport size (375px)
- [ ] File sizes are under 5MB each
- [ ] Files are named sequentially and correctly ordered
- [ ] No blank or broken slides in the sequence
- [ ] sRGB color profile is embedded
- [ ] Slide count matches the carousel plan (no missing slides)

### Common Export Issues and Fixes

| Issue                        | Cause                            | Fix                                      |
|------------------------------|----------------------------------|------------------------------------------|
| Fallback font rendered       | Google Font failed to load       | Check network, add `waitUntil: 'networkidle'` |
| Blank/white screenshot       | HTML path incorrect              | Use absolute `file://` path              |
| Content cut off at bottom    | Overflow not hidden              | Add `overflow: hidden` to body           |
| Blurry text                  | Exporting at 1x                  | Use `deviceScaleFactor: 2`               |
| Colors look wrong            | Non-sRGB profile                 | Verify Chromium default sRGB output      |
| Slide dimensions wrong       | Viewport not set correctly       | Confirm `setViewportSize` before goto    |
| Large file size              | Complex gradients or images      | Use PNG optimizer or switch to JPEG 95%  |

---

## Alternative Export Methods

### Puppeteer (Alternative to Playwright)
Same concept, different library. Playwright is preferred for better cross-browser
support and more reliable font loading, but Puppeteer works similarly:

```javascript
const puppeteer = require('puppeteer');
const browser = await puppeteer.launch();
const page = await browser.newPage();
await page.setViewport({ width: 1080, height: 1350, deviceScaleFactor: 2 });
await page.goto(`file://${htmlPath}`, { waitUntil: 'networkidle0' });
await page.screenshot({ path: outputPath, clip: { x: 0, y: 0, width: 1080, height: 1350 } });
```

### html2canvas (Client-Side Alternative)
For browser-based tools where server-side rendering is not available. Less reliable
than Playwright for complex CSS but works for simple layouts.

### wkhtmltoimage (Legacy)
Older tool, WebKit-based. Does not support modern CSS (Grid, OKLCH, custom properties).
Not recommended for new projects.
