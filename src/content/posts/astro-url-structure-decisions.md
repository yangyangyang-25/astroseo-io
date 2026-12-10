---
title: "Choosing a URL Structure You Can Keep"
description: "The path a page lives at outlives the framework, the design, and often the author. How to choose one, and the two decisions that are expensive to reverse."
pubDate: 2026-12-10
modDate: 2026-12-10
author: "Jun Yang"
category: "SEO Fundamentals"
articleType: "tutorial"
tags: ["Technical SEO", "Astro"]
draft: false
seoTitle: "Choosing a URL Structure You Can Keep"
seoDescription: "The path a page lives at outlives the framework, the design, and often the author. How to choose one, and the two decisions that are expensive to reverse."
---

```bash
find dist -maxdepth 2 -type d | sort | head -8
```

<figure class="evidence-figure"><img src="/images/evidence/astro-url-structure-decisions/evidence.png" alt="Terminal output listing the directory layout of the built site" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. The output directory is the URL structure; changing it later means changing every inbound link at once.</figcaption></figure>

A URL is the one part of a site that cannot be restyled. The design changes, the framework changes, the content moves between generators, and the path stays where it was, in bookmarks and in links from sites you do not control.

That is why the structure deserves a decision rather than an accident of the file layout, and why two of the decisions are expensive to reverse.

## Flat or nested

Two shapes dominate. A flat structure puts every article at `/blog/slug/`. A nested one mirrors a taxonomy: `/blog/category/slug/`.

Flat is easier to maintain. An article that changes category does not change URL, which means no redirect and no loss of accumulated signals. It also makes the path short, which matters more for sharing than for ranking.

Nested communicates hierarchy in the URL itself, which helps a reader who sees the path in a search result. The cost is that reclassifying an article breaks its URL, and the categories become permanent whether or not they stay useful.

For a site that expects to reorganise, flat is the safer choice. For a site with a stable, small taxonomy, nested is defensible.

## Include the date or do not

A dated path such as `/2026/12/slug/` signals recency and is a convention inherited from blogging platforms.

It also dates the article permanently. A guide updated every year carries a URL from its first publication, which reads as stale even when the content is current. And a site that publishes irregularly produces gaps that look like missing content.

The exception is news, where the date is part of the meaning. For evergreen content, a dated path is a cost with no benefit.

## Slugs should be readable, not clever

A slug is read by people in search results and in shared links. It should be the title, lowercased, hyphenated, with the stop words that make it long removed only when the meaning survives.

`/blog/how-to-choose-a-url-structure/` is better than `/blog/url-structure/` because it names the question. It is also better than `/blog/2026-12-10-choosing-url-structure-final-v2/`, which is a filename that escaped into a public interface.

Changing a slug later requires a redirect, which is a permanent maintenance cost. Choosing it once, deliberately, avoids a list of redirects that grows with every edit.

## Trailing slashes are a decision too

`/blog/slug` and `/blog/slug/` are different URLs to a crawler. Serving both without a canonical is a duplicate; redirecting one to the other is the correct handling.

The choice is arbitrary. The requirement is consistency: every internal link, every canonical tag, and every sitemap entry should use the same form.

A site that mixes the two produces a redirect on half its internal links, which is a small performance cost on every navigation and a confusing signal to a crawler.

## Case and characters

Lowercase is the convention and the safer choice. A path with uppercase letters is case-sensitive on most static hosts, which means a link typed with a capital produces a 404 rather than a redirect.

Non-ASCII characters in a slug are encoded in the URL, which makes it unreadable when pasted and inconsistent across tools. A transliterated slug is uglier and more reliable.

The same applies to underscores, which some tools render as italics in Markdown, and to spaces, which become `%20` in some contexts and `+` in others.

## Migrating a structure later

If the structure has to change, the migration is a redirect map plus a canonical update plus a sitemap regeneration, in that order.

The redirect map is the part that must be complete. Every old URL that has an inbound link needs a `301` to the new one, and the map has to be reviewed against the actual list of old URLs rather than against memory.

A partial migration is worse than none, because it splits signals between the old and new paths and leaves some readers on a 404.

## Redirects belong in the repository

A structure change produces a redirect map, and the map should live beside the content rather than in a dashboard.

The reason is review. A redirect added in a hosting panel has no diff, no history, and no test. A redirect file in the repository can be checked at build time: every entry points at a path that exists, and every removed URL has an entry.

That check is the difference between a migration that is complete and one that is mostly complete, which is the state that leaves a fraction of visitors on a 404 months later.

## Verification

Check four things after settling the structure.

Every internal link uses the same trailing-slash convention. Every canonical matches the URL that is actually served. The sitemap contains no URL that redirects. And a sample of old URLs, if any exist, returns `301` to the new path rather than `404`.

```bash
grep -c 'href="/blog/[^"]*/"' dist/index.html
```

A count that mixes trailing and non-trailing forms is the signal that the convention is enforced in templates rather than in one helper.

## Limitations and recommendation

This guide covers URL structure for a static content site. It does not cover internationalised paths, which add a language segment, or the redirect rules of a specific host.

The recommendation is to choose flat unless the taxonomy is stable, avoid dates on evergreen content, and enforce one trailing-slash convention everywhere. A URL is a commitment, and the cheapest time to make it is before the first link exists.

Continue with the [sitemap and canonical setup](/blog/astro-sitemap-rss-canonical/) and [dynamic routes](/blog/astro-dynamic-routes-content/).
