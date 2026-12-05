---
title: "Core Web Vitals on a Static Astro Site"
description: "Why a static build still fails Core Web Vitals: the LCP element that is not the hero image, CLS from late fonts, and INP from hydration that no one measured."
pubDate: 2026-12-05
modDate: 2026-12-05
author: "Jun Yang"
category: "SEO Fundamentals"
articleType: "tutorial"
tags: ["Performance", "Astro"]
draft: false
seoTitle: "Core Web Vitals on a Static Astro Site"
seoDescription: "Why a static build still fails Core Web Vitals: the LCP element that is not the hero image, CLS from late fonts, and INP from hydration that no one measured."
---

```bash
find dist -name "*.html" | wc -l
```

<figure class="evidence-figure"><img src="/images/evidence/astro-core-web-vitals-static/evidence.png" alt="Terminal output counting the generated HTML pages for this site" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. Every page in this count is a candidate for the same three metrics, and a regression on one template propagates to all of them.</figcaption></figure>

A static site removes a whole class of performance problems: no database query, no server render, no cold start. It does not remove the three metrics that decide whether a page feels fast, because those are measured in the browser after the HTML arrives.

An Astro site can score well and still fail field data. The gap is usually one of three things: the wrong element is being optimised as the LCP candidate, layout shifts come from fonts rather than images, or an island hydrates late and blocks interaction.

## Find the real LCP element

The LCP element is not always the hero image. It is the largest image or text block in the viewport, and on a text-heavy article it is often the headline or the first paragraph.

That matters because the optimisation differs. An image LCP needs a preload, a correct size, and a format that decodes quickly. A text LCP needs the font to be available, because a headline rendered in a fallback font and swapped later counts as a later paint.

The way to find it is to measure rather than guess. A local Lighthouse run names the element; a field data report names the element for real visitors, which is not always the same one.

## Preload the one image that matters

A preload hint tells the browser to fetch a resource before the parser reaches it. For an LCP image it removes the discovery delay, which is often the largest single improvement available.

```html
<link rel="preload" as="image" href="/images/hero.webp" fetchpriority="high" />
```

Two details decide whether it helps. The `href` must match the URL the page actually requests, including the hashed path if the image goes through the asset pipeline. And the element must not also be lazy-loaded, because lazy loading and preloading the same image is a contradiction that usually resolves in favour of the lazy attribute.

Everything below the fold should be the opposite: `loading="lazy"` and `decoding="async"`, with explicit `width` and `height` so the space is reserved before the bytes arrive.

## CLS usually comes from fonts

Layout shift is caused by content that changes size after paint. Images without dimensions are the textbook case, but on a static site the font swap is the more common cause.

A web font that loads after first paint replaces the fallback and changes the width of every line. A headline that occupied two lines in the fallback may occupy three in the real font, pushing everything below it down.

Three fixes, in order of effect. Use `font-display: swap` so text is visible immediately, accepting a brief reflow. Match the fallback metrics with `size-adjust` and `ascent-override` so the swap changes as little as possible. And self-host the font, which removes a DNS lookup and a connection from the critical path.

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter.woff2") format("woff2");
  font-display: swap;
  size-adjust: 100%;
}
```

A preload on the font file is worth it for the one weight used above the fold, and wasteful for the other three.

## INP is about hydration, not speed

Interaction to Next Paint measures the delay between a user input and the next frame the browser paints. A static page with no JavaScript scores well by default; a page with an island scores according to what that island does when it hydrates.

The common failure is a component that hydrates on load and attaches listeners to the whole document. The handler runs before hydration finishes, the click is queued, and the delay is attributed to the interaction.

`client:visible` and `client:idle` move the work off the critical path. For anything that is not interactive above the fold, they are the correct default, and they cost nothing in functionality.

A second cause is a large third-party script that runs on load. Analytics that block for 200 milliseconds show up as INP on the first interaction, not as a network problem.

## Measure the build, then measure the field

Lab data and field data answer different questions, and a site needs both.

Lab data — Lighthouse, or a local trace — is reproducible and catches regressions before deploy. It runs on a fast machine with a warm cache unless throttling is enabled, so it tends to be optimistic.

Field data is what real visitors experience, aggregated over 28 days. It lags, it cannot be reproduced, and it is the only number that counts for ranking.

The workflow that works: keep a lab budget in CI to catch regressions, and read field data monthly to confirm the budget reflects reality. A site that only measures in the lab optimises for the lab.

## Verification

Check four things after a performance change.

The LCP element named by a local run matches the one you optimised. Cumulative layout shift is below 0.1 on a cold load with an empty cache. The largest island uses `client:visible` or `client:idle` unless it is interactive above the fold. And the field data trend for the affected template moves in the expected direction within a month.

```bash
grep -c "client:load" src/**/*.astro 2>/dev/null || echo 0
```

A high count of `client:load` is not automatically wrong, but each one is a decision that the component must be interactive immediately. Most are not.

## Limitations and recommendation

This guide covers the three Core Web Vitals for a static Astro site. It does not cover server response time, which is irrelevant for prerendered pages, or the attribution tooling needed to split a metric by template.

The recommendation is to identify the real LCP element before optimising, treat fonts as the primary source of layout shift, and default islands to `client:visible`. Then keep a lab budget and check it against field data rather than trusting either alone.

Continue with [image optimization](/blog/astro-image-optimization-guide/) and the [technical SEO audit](/blog/technical-seo-audit-static-site/).
