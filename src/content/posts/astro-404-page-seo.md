---
title: "404 Handling That Does Not Hurt SEO"
description: "How a static Astro site should return 404s, why a soft 404 is worse than a missing page, and how to turn a dead link into a redirect instead of a dead end."
pubDate: 2026-12-05
modDate: 2026-12-05
author: "Jun Yang"
category: "SEO Fundamentals"
articleType: "tutorial"
tags: ["Technical SEO", "Diagnostics"]
draft: false
seoTitle: "404 Handling That Does Not Hurt SEO"
seoDescription: "How a static Astro site should return 404s, why a soft 404 is worse than a missing page, and how to turn a dead link into a redirect instead of a dead end."
---

```bash
ls -l src/pages/404.astro && head -4 src/pages/404.astro
```

<figure class="evidence-figure"><img src="/images/evidence/astro-404-page-seo/evidence.png" alt="Terminal output showing the 404 page template and its noindex directive" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. The template exists and declares itself non-indexable, which is the two-part minimum for a 404 page.</figcaption></figure>

A 404 is not an error to be hidden. It is the correct response for a URL that does not exist, and search engines rely on it to remove pages that are gone.

The problems start when a site returns something else: a `200` with an apology, a redirect to the homepage, or a blank page. Each of those looks harmless in a browser and each of them confuses a crawler in a different way.

## A soft 404 is the expensive mistake

A soft 404 is a URL that returns `200 OK` while showing "page not found". To a crawler it is a real page with thin content, so it gets indexed, and the site accumulates hundreds of near-empty URLs that dilute the pages that matter.

The cause is usually a router that catches every path and renders a not-found component without changing the status code. On a static host the equivalent is a `404.html` that the platform serves with a `200` because the rewrite was configured as a proxy rather than an error document.

Astro avoids this by convention: `src/pages/404.astro` is emitted as `404.html`, and static hosts serve it with a `404` status for unmatched paths. The convention only works if the host is configured to use it, and Cloudflare Pages, Netlify, and GitHub Pages all do by default.

## Redirecting every miss to the homepage is worse

A redirect from a missing page to the homepage returns `301`, which tells a crawler that the old URL permanently lives at the new one. Do that for hundreds of unrelated URLs and the homepage becomes the canonical target of every dead link on the web.

The consequences are concrete. The homepage's own ranking signals get diluted by hundreds of irrelevant redirects. Users who follow an old link land somewhere unrelated and leave. And the redirect map becomes impossible to audit because every entry points at the same place.

A `404` is the honest answer for a URL that has no replacement. A `301` is the right answer only when a specific replacement exists.

## Decide per URL: redirect, replace, or remove

Three outcomes, and the decision is per URL rather than per site.

**Redirect** when the content moved and a close equivalent exists. A renamed slug, a merged article, a section restructured into a hub — each deserves a `301` to the closest match.

**Replace** when the topic still matters but the page was thin. Rewriting is better than redirecting, because a redirect loses the URL's history.

**Remove** when the content is obsolete and has no successor. Return `404`, keep the page out of the sitemap, and let the crawler drop it.

The mistake is treating all three as one category and redirecting everything to the blog index. That produces a site where every old link lands on a list, which is the same experience as a 404 with extra steps.

## Make the 404 page useful

A 404 page has one job beyond returning the right status: help the visitor find the thing they wanted.

Three elements do most of the work. A search box or a link to the archive, so the visitor has a path forward. A short list of the most-read articles, which covers the common cases without a full sitemap. And an explicit statement that the page does not exist, rather than a cheerful illustration that leaves the visitor unsure whether the site is broken.

The page should also carry `noindex`. A 404 is not indexed under normal circumstances, but a soft 404 is, and the directive costs nothing.

A fourth element is worth adding once the site has more than a few dozen articles: a link to the sitemap or to a full archive page. It is the difference between a visitor who leaves and one who finds the article under a slightly different slug.

## Find the dead links before a crawler does

Internal dead links are the ones you can fix. External ones are the ones you can only redirect.

Two sources cover it. The build output can be crawled locally to check that every internal `href` resolves to a file, which catches a renamed slug before deploy. The server logs show requests that returned `404`, which catches links from other sites and from old bookmarks.

```bash
grep -rho 'href="/[^"]*"' dist --include=*.html | sort -u | wc -l
```

The count is the size of the internal link surface. A check that every one of those paths exists in `dist` is a few lines of script and catches the class of error that a visual review always misses.

## Verification

Check four things after changing 404 behaviour.

A non-existent path returns status `404`, not `200` and not a redirect. The 404 page renders with the site's layout rather than a bare server message. Every internal link in the built output resolves to an existing file. And the sitemap contains no URL that returns `404`.

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://example.com/definitely-not-a-page/
```

A `200` here means a catch-all route or a proxy rewrite is intercepting, and the site has a soft 404 problem regardless of what the page displays.

## Limitations and recommendation

This guide covers 404 handling for a static Astro site. It does not cover 410 responses, which some hosts support for permanently removed content, or the redirect rules of a specific CDN, each of which is configured outside the build.

The recommendation is to return a real `404`, keep the page useful and `noindex`, and decide per URL whether to redirect, rewrite, or remove. A site that redirects every miss to the homepage has not solved 404s, it has hidden them.

Continue with the [indexability checklist](/blog/indexability-checklist-content-sites/) and the [technical SEO audit](/blog/technical-seo-audit-static-site/).
