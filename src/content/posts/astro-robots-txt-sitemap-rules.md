---
title: "robots.txt Rules for an Astro Site"
description: "What belongs in robots.txt on a static Astro build: the sitemap line, the paths that must stay crawlable, and why a disallow is not a noindex."
pubDate: 2026-12-05
modDate: 2026-12-05
author: "Jun Yang"
category: "SEO Fundamentals"
articleType: "tutorial"
tags: ["Technical SEO", "Astro"]
draft: false
seoTitle: "robots.txt Rules for an Astro Site"
seoDescription: "What belongs in robots.txt on a static Astro build: the sitemap line, the paths that must stay crawlable, and why a disallow is not a noindex."
---

```bash
grep -n "User-agent\|Sitemap" public/robots.txt
```

<figure class="evidence-figure"><img src="/images/evidence/astro-robots-txt-sitemap-rules/evidence.png" alt="Terminal output showing the robots.txt directives for this site" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. The file is short enough to read in full, which is the point: every line is a claim about what a crawler may fetch.</figcaption></figure>

Astro copies `public/robots.txt` into the build untouched, so the file is part of the repository rather than something the framework generates. That makes it easy to review and easy to forget.

The forgetting is the problem. A robots file written once during setup keeps making decisions years later, and a single `Disallow: /` left over from staging can remove an entire site from search without producing an error anywhere.

## The four lines that matter

Most static sites need four things: a user-agent group, an allow or an empty disallow, a sitemap reference, and nothing else.

```text
User-agent: *
Allow: /

Sitemap: https://example.com/sitemap-index.xml
```

`Allow: /` is not required when nothing is disallowed, but it documents the intent and survives a later edit that adds a disallow for one path. The sitemap line must be an absolute URL, and it must point at the file that actually exists — Astro's sitemap integration emits `sitemap-index.xml`, not `sitemap.xml`.

The sitemap line is also the only place many sites declare the canonical hostname. If it names `example.com` while the site is served from `www.example.com`, the crawler is told about URLs that redirect, which wastes a fetch on every entry rather than discovering the real ones.

That mismatch is the most common defect in an Astro robots file: the integration is configured, the index is generated, and the robots line still names `sitemap.xml` from an older setup. The crawler fetches a 404 and the sitemap is discovered late or not at all.

## Do not disallow the build directories

A reflex from server-rendered sites is to disallow `/assets/`, `/static/`, or anything that looks like an internal path. On a static site that removes the CSS, the JavaScript, and the images from the crawler's view.

Google renders pages to evaluate layout and Core Web Vitals. A blocked stylesheet produces a render that looks nothing like the page, and the resulting assessment is based on a broken layout rather than on the real one.

The directories that legitimately deserve a disallow are ones with no indexable content: a search results page with query parameters, an internal preview path, and any endpoint that returns JSON. Hashed asset directories are the opposite of that.

## Disallow is not noindex

The two controls do different things, and combining them produces the worst outcome.

`Disallow` prevents a crawler from fetching a URL. `noindex` prevents an indexed URL from being shown. A URL that is disallowed is never fetched, so its `noindex` header is never read, and the URL can still be indexed from links pointing at it — with no snippet and no way to remove it.

The correct order for a page that should leave the index is to allow crawling, serve `noindex`, wait for removal, and only then consider a disallow. For a page that must never be crawled at all — a tokenised URL, an admin path — a disallow is correct and noindex is irrelevant.

For a static site the practical case is a staging deployment on `pages.dev`. That host should be `noindex` rather than disallowed, because a disallowed preview host can still be indexed if anything links to it.

## Write per environment, not per site

A single robots file cannot serve both a preview host and production, because the preview host must not be indexed while production must.

Two options work. The first is to keep production permissive and add a `X-Robots-Tag: noindex` header for the preview hostname through `_headers` or a Transform Rule. The second is to generate the file at build time from an environment variable, so the preview build emits a full disallow.

The first is simpler and does not risk the production file. The second is more explicit and keeps the decision in the repository. Either is defensible; the failure mode to avoid is a single file that tries to do both with a conditional comment, which no crawler reads.

## Check what the crawler sees, not what the file says

A robots file is interpreted per user-agent, and the interpretation is not always what the syntax suggests.

Two checks cover it. Fetch the file from the deployed hostname, which confirms it is being served rather than shadowed by a redirect. And fetch a URL that should be allowed, which confirms the rule set does not accidentally match it.

```bash
curl -s https://example.com/robots.txt
curl -sI https://example.com/blog/ | head -3
```

The second request returning `200` is the proof that the path is crawlable. A `403` or a redirect to a login page is a blocking rule that no line in robots.txt explains.

## Verification

Check four things after any change.

The deployed `robots.txt` matches the repository version, byte for byte. The `Sitemap:` line names a file that returns `200`. A request to a representative article returns `200` rather than a redirect or a block. And a search console fetch of the file reports success rather than a parse error.

```bash
grep -c "^User-agent" public/robots.txt
```

More than one user-agent group is a sign the file has accumulated rules from different eras. Each group should be justifiable, and a group for a crawler you do not care about is a line to maintain for no benefit.

## Limitations and recommendation

This guide covers robots.txt for a static Astro site. It does not cover crawl budget for very large sites, sitemap index splitting, or the `noindex` behaviour of specific search engines, each of which differs.

The recommendation is to keep the file to four lines, point the sitemap at the index Astro actually emits, and never disallow a build directory. Treat `noindex` and `disallow` as different tools, because they are.

Continue with [sitemap and canonical setup](/blog/astro-sitemap-rss-canonical/) and the [indexability checklist](/blog/indexability-checklist-content-sites/).
