---
title: "Open Graph Images for an Astro Blog"
description: "Social cards that render correctly everywhere: the absolute URL rule, the dimensions that avoid a crop, and how to generate one image per article without a design tool."
pubDate: 2026-12-10
modDate: 2026-12-10
author: "Jun Yang"
category: "SEO Fundamentals"
articleType: "tutorial"
tags: ["Technical SEO", "Astro"]
draft: false
seoTitle: "Open Graph Images for an Astro Blog"
seoDescription: "Social cards that render correctly everywhere: the absolute URL rule, the dimensions that avoid a crop, and how to generate one image per article without a design tool."
---

```bash
grep -rn "og:image" src/ | head -3
```

<figure class="evidence-figure"><img src="/images/evidence/astro-open-graph-images/evidence.png" alt="Terminal output locating the open graph image tag in the source" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. The tag is emitted from one layout, which is what makes a per-article image a data problem rather than a template problem.</figcaption></figure>

A link shared in a chat, a feed reader, or a social network is rendered as a card. The card has a title, a description, and an image, and the image is the part that decides whether anyone reads the rest.

Most sites set the tags and still get a broken card, because the three properties that matter are not the ones people check: the URL must be absolute, the dimensions must match the platform's expectation, and the image must be reachable without a cookie.

## Absolute URLs, always

The `og:image` value must be an absolute URL including the scheme and host. A relative path is ignored by most scrapers, which do not resolve it against the page.

That is the single most common failure, and it is invisible in the browser: the page loads, the meta tag is present, and the card shows no image.

```astro
<meta property="og:image" content={new URL(image, Astro.site).href} />
```

`Astro.site` comes from the `site` value in the configuration. If that is unset, `new URL` throws or produces a relative path, which is why the social image is one of the first things to break on a site that never configured its canonical URL.

## Dimensions that survive a crop

Every platform crops the image to its own aspect ratio. An image that is close to 1.91:1 survives most crops; one that is square loses its edges on the wide cards.

The safe set is 1200 by 630 pixels. It is large enough for a retina display at the size most cards render, and it is the ratio every major platform documents.

Smaller images are upscaled and look soft. Larger ones are downscaled, which is fine but wastes bandwidth for a crawler that only needs the first few hundred kilobytes. There is no benefit to shipping a 2400-pixel image for a card that renders at 600.

## One image per article, generated at build time

A site with fifty articles and one default image has fifty identical cards. The card stops being information and becomes decoration, and readers learn to ignore it, which is worse than having no card at all.

The alternative is a generated image per article: a template with the title, the site name, and a background, rendered to a file at build time. It costs a dependency and a few seconds per build, and it makes every share distinguishable.

The pattern that works is to render the image from the same data the page uses, so the title on the card matches the title on the page. A hand-made image per article drifts the moment a title is edited.

## What the tags should contain

Five properties cover the common platforms.

`og:title` and `og:description` duplicate the page's title and description, which is what you want: the card should describe the page, not a marketing variant of it. `og:type` is `article` for a post and `website` for an index. `og:url` is the canonical URL. `og:image` is the absolute image URL.

A `twitter:card` value of `summary_large_image` makes the large image render on that platform. Without it, the image is shown as a small thumbnail beside the text, which is a different design decision.

## Alt text is not optional here

`og:image:alt` describes the image for a reader who cannot see it. On a generated card the image contains the title, so the alt text is often the title again, which is redundant but harmless.

The case where it matters is a card with a photograph. A reader using a screen reader in a chat client hears the alt text instead of the image, and an empty alt turns the card into an unexplained link.

Two properties are worth adding alongside it: `og:image:width` and `og:image:height`. They let a scraper lay out the card before the image loads, which avoids a shift in the preview.

## Caching and the first share

A scraper caches the card for a while. A page published with a placeholder image and updated an hour later may show the placeholder for days.

Two habits prevent it. Publish the image with the page, in the same commit. And if an image must change, expect the old card to persist until the platform refreshes it, which is not something the site can force.

The check that matters is a fresh scrape, not a browser reload. A card debugger that fetches the page as a scraper does will show what the platform will use.

## Verification

Check four things after adding the tags.

The image URL is absolute and returns `200` without following a redirect. The image is 1200 by 630 or the exact ratio the platform documents. The title and description in the tags match the page. And a scraper debugger renders the card with the image rather than a blank space.

```bash
curl -s https://example.com/blog/example/ | grep -o 'og:image" content="[^"]*"'
```

The output must start with `https://`. A path starting with `/` is the failure that produces a card with no image on every platform at once.

## Limitations and recommendation

This guide covers Open Graph images for a static Astro blog. It does not cover the per-platform size overrides, the card cache duration, or dynamic images generated per request, each of which has its own constraints.

The recommendation is to build the URL from the site configuration, use 1200 by 630, and generate one image per article at build time. A card without an image is a link; a card with the right one is a reason to click.

Continue with [schema markup](/blog/schema-markup-static-blog/) and the [sitemap and canonical setup](/blog/astro-sitemap-rss-canonical/).
