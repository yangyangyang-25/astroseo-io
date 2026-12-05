---
title: "Measure Astro Image Output Instead of Guessing"
description: "A practical Astro image workflow based on dimensions, byte size, formats, responsive markup, and build verification."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Astro Guides"
articleType: "tutorial"
tags: ["Astro", "Performance"]
draft: false
seoTitle: "Measure Astro Image Output Instead of Guessing"
seoDescription: "A practical Astro image workflow based on dimensions, byte size, formats, responsive markup, and build verification."
---

Image optimization advice usually stops at "use WebP and add width and height." Both are correct and neither is measurable. The question that matters is what your build actually emitted: how many bytes, at what dimensions, in which formats, and whether the markup lets the browser choose.

This tutorial measures the output rather than the intention. It uses Astro's built-in image handling, checks the generated files, and sets a byte budget you can enforce.

## Prerequisites

- Astro 5 with `astro:assets`
- Source images in `src/assets/` rather than `public/`
- `sharp` installed as the image service dependency

```bash
npm ls sharp
```

If `sharp` is missing, Astro falls back to a slower or unavailable service depending on version. Installing it explicitly is the difference between a build that processes images and one that copies them.

## Move images out of public

Files in `public/` are copied verbatim. That is the right place for `favicon.ico` and verification files, and the wrong place for article images, because nothing in `public/` gets dimensions, format conversion, or a content hash.

```text
src/assets/images/
  evidence/
    deploy-astro-to-cloudflare-pages.png
public/
  favicon.ico
  google1234.html
```

The move has one consequence: paths change. Every Markdown reference to `/images/foo.png` has to become an import or a relative path resolved by the image component.

## Render with the Image component and explicit dimensions

```astro
---
import { Image } from "astro:assets";
import evidence from "../../assets/images/evidence/deploy.png";
---
<Image
  src={evidence}
  alt="Terminal output of an Astro production build"
  width={1200}
  height={675}
  widths={[480, 800, 1200]}
  sizes="(max-width: 800px) 100vw, 800px"
  format="webp"
/>
```

Four attributes carry the whole optimization. `width` and `height` prevent layout shift by reserving space before the image loads. `widths` and `sizes` let Astro emit a `srcset` so a phone does not download a 1200-pixel image. `format` selects the output encoding.

The `sizes` value must describe your actual layout. A `sizes` attribute that claims 100vw for an image constrained to 800 pixels will make the browser choose a file that is too large, and the markup will look optimized while the transfer is not.

## Measure what the build emitted

The build directory is the source of truth. After `npm run build`, list the generated image variants with their byte sizes.

```bash
find dist/_astro -name "*.webp" -exec du -h {} + | sort -h | tail -20
```

Three things to look for. Variants should exist at the widths you requested, not only at the original size. The largest variant should be close to the displayed size, not the camera resolution. And the total image weight for a page should be a number you can state, not a guess.

A per-page total is more useful than a per-file number:

```bash
du -ch dist/_astro/*.webp | tail -1
```

That is the total for every image on the site, which is a different metric from the weight of one article. For a page-level number, read the HTML and sum the referenced files:

```bash
grep -o '/_astro/[^"]*\.webp' dist/blog/deploy-astro-to-cloudflare-pages/index.html | sort -u | xargs -I{} du -b dist{} | awk '{s+=$1} END {print s " bytes"}'
```

## Set a budget and enforce it

A budget turns optimization into a decision with a threshold. For a technical article with one evidence screenshot, a defensible budget is 250 KB of images on a desktop viewport and 150 KB on mobile, because the mobile variant should be smaller.

Enforce it in the build with a small script rather than a habit:

```js
// scripts/image-budget.mjs
import { readdir, stat } from "node:fs/promises";
import path from "node:path";

const dir = "dist/_astro";
const files = (await readdir(dir)).filter((f) => /\.(webp|avif|png|jpg)$/.test(f));
let total = 0;
for (const file of files) total += (await stat(path.join(dir, file))).size;
const mb = total / 1024 / 1024;
console.log(`image payload: ${mb.toFixed(2)} MB across ${files.length} files`);
if (mb > 8) process.exit(1);
```

The threshold is site-specific; the mechanism is not. A budget that fails the build is the only kind that survives a busy week.

## Know when not to convert

Format conversion is not free. Screenshots with sharp text often compress better as PNG than as lossy WebP at the quality Astro defaults to, and converting them produces visible ringing around glyph edges. Photographs are the opposite case.

The practical rule: screenshots of terminal output or UI stay PNG or move to lossless WebP; photographs and illustrations go to WebP or AVIF. Measure both and compare, because the answer depends on the content, not on the format's reputation.

```bash
# Compare the same source at two encodings
du -h dist/_astro/evidence.*.webp dist/_astro/evidence.*.png 2>/dev/null
```

If the PNG is smaller, keep the PNG. A larger WebP is a worse outcome than a smaller PNG, regardless of which one is newer.

<figure class="evidence-figure"><img src="/images/evidence/astro-image-optimization-guide/evidence.png" alt="Astro build output showing generated image variants and route generation"><figcaption>Recorded build for this site. The image service runs during the build, so the emitted variants and their sizes are inspectable before deployment rather than discovered in a performance report afterward.</figcaption></figure>

## Treat alt text as part of the optimization

An image that loads in 40 KB but has `alt="screenshot"` has not been optimized, because the alt text is the only version of the image that a reader using a screen reader, or a crawler, will encounter.

Describe the artifact, not the file type. "Terminal output showing three redirect rules and their targets" is useful. "Image" is not. If the image is decorative — a divider, a background texture — use an empty alt attribute so assistive technology skips it, rather than inventing a description.

Captions and alt text should not repeat each other. The caption explains what the image proves and when it was captured; the alt text describes what is visible. When they are identical, one of them is redundant.

## Verification

Build the site and confirm four things. The `dist/_astro` directory contains multiple widths for each responsive image. The HTML for one article contains a `srcset` with more than one candidate. The rendered page reserves space for the image before it loads, so the layout does not jump. And the total image payload for that page is within the budget you set.

Then load the page with a throttled connection and confirm the browser picks a smaller variant. If it always picks the largest, the `sizes` attribute is lying about the layout.

## Limitations and recommendation

Astro's image pipeline optimizes files, not decisions. It cannot know that a 1400-pixel screenshot of a terminal is mostly empty space that could be cropped, and it cannot know that an image is decorative and should not be in the article at all. Those judgments happen before the build.

The recommendation is to keep article images in `src/assets`, set an explicit budget, and measure the total per page rather than per file. A single oversized image is easy to miss when you are looking at individual files; it is impossible to miss when the page total exceeds the budget and the build fails.

Continue with [verifying sitemap, RSS, and canonical together](/blog/astro-sitemap-rss-canonical/) and [auditing internal links](/blog/astro-internal-linking-guide/).
