---
title: "Diagnose Why a Static Content Page Is Not Indexed"
description: "A decision sequence for status codes, robots rules, canonicals, sitemap membership, internal discovery, duplication, and content value."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "SEO Fundamentals"
articleType: "troubleshooting"
tags: ["Technical SEO", "Diagnostics"]
draft: false
seoTitle: "Diagnose Why a Static Content Page Is Not Indexed"
seoDescription: "A decision sequence for status codes, robots rules, canonicals, sitemap membership, internal discovery, duplication, and content value."
---

## The symptom

A page is published, it returns 200 in a browser, and it does not appear in search results. The sitemap was submitted. Weeks have passed.

The temptation is to resubmit the sitemap and wait longer. That is only correct if the page passed every earlier check, and most pages that fail do not. Work the sequence in order: each step assumes the previous one passed.

## Step 1: Confirm the response a crawler receives

A page that returns 200 for you can return something else for a crawler, especially behind a CDN with bot rules.

```bash
curl -sI https://example.com/blog/slug/ | head -12
curl -s -A "Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)" -o /dev/null -w "%{http_code}\n" https://example.com/blog/slug/
```

If the second command returns something other than 200, stop here. A firewall rule, a bot challenge, or a redirect is blocking the crawler and nothing downstream matters.

Also check that the page is not returning a soft 404: a 200 response whose body is an error message or an empty layout. That happens when a static host serves a fallback page for a missing route.

## Step 2: Check robots rules

Two places can block crawling: `robots.txt` and a `noindex` meta tag. They do different things, and conflating them wastes time.

```bash
curl -s https://example.com/robots.txt
curl -s https://example.com/blog/slug/ | grep -o '<meta name="robots"[^>]*>'
```

`robots.txt` with `Disallow: /blog/` prevents crawling entirely, which means the crawler never sees the `noindex` even if it exists. `noindex` allows crawling and prevents indexing. A page blocked by `robots.txt` can still be indexed if other pages link to it, because the crawler cannot read the instruction that would remove it.

If both are present, remove the `robots.txt` block first, then the `noindex`.

## Step 3: Verify the canonical points at this page

A canonical pointing elsewhere tells the crawler which URL to index. If every article's canonical points at the homepage — a common layout bug — the homepage gets indexed and the articles do not.

```bash
curl -s https://example.com/blog/slug/ | grep -o 'rel="canonical" href="[^"]*"'
```

The value must be this page's own URL, on the production origin, with the trailing-slash form the site actually serves. A canonical with `http://` instead of `https://`, or with the `pages.dev` preview hostname instead of the custom domain, sends the signal to a different URL.

## Step 4: Confirm sitemap membership

The sitemap is a hint, not a command, but a missing entry removes the easiest discovery path.

```bash
curl -s https://example.com/sitemap-0.xml | grep -c "blog/slug"
```

If the page is absent, the filter that builds the sitemap is excluding it — usually because `draft` is true, the date is in the future, or the route is excluded by a filter pattern.

If the page is present but the sitemap was submitted before the page existed, that is a timing issue rather than a defect.

## Step 5: Check internal discovery

A page with no inbound internal links is reachable only through the sitemap and archives. That is weak. Crawlers allocate attention based on links, and an orphan page may sit unvisited for a long time.

```bash
# Count internal links to this page across the built site
grep -rl 'href="/blog/slug/"' dist --include="*.html" | grep -v "blog/slug/" | wc -l
```

A count of zero or one is the problem. Add contextual links from at least two related articles, and confirm the archive pages list it.

## Step 6: Look for duplication

Two pages targeting the same intent split whatever signal they have. Check whether the page's title, description, or opening paragraph closely matches another page on the site.

```bash
grep -rl "distinctive phrase from the intro" dist --include="*.html" | wc -l
```

More than one result means the content is duplicated, and the crawler will choose one. The fix is consolidation with a 301, not a canonical tag — a canonical between two pages you both want indexed does not resolve the conflict.

## Step 7: Judge the content, honestly

If steps one through six all pass, the remaining explanation is that the page does not offer enough to justify indexing. That is not a technical fault and no technical fix addresses it.

The signals that matter: the page answers the query in its first screen, it contains something the existing results do not, and it is long enough to demonstrate the answer rather than assert it. A 450-word page restating documentation is a candidate for "crawled, not indexed" regardless of how clean its markup is.

## The decision table

| Last passing step | Most likely cause | Action |
| --- | --- | --- |
| Step 1 fails | Bot blocking or soft 404 | Fix host rules or the fallback route |
| Step 2 fails | robots or noindex | Remove the block, then request indexing |
| Step 3 fails | Canonical points elsewhere | Fix the URL builder, rebuild |
| Step 4 fails | Sitemap filter excludes it | Check draft flag and date |
| Step 5 fails | Orphan page | Add two contextual links |
| Step 6 fails | Duplicate intent | Consolidate and redirect |
| All pass | Content value | Rewrite or merge, do not resubmit |

<figure class="evidence-figure"><img src="/images/evidence/indexability-checklist-content-sites/evidence.png" alt="Build output listing generated routes used to verify indexable URLs"><figcaption>Recorded build for this site. Comparing the route list against the sitemap is the fastest way to find pages that exist but are not advertised, or that are advertised but do not exist.</figcaption></figure>

## Verification

After applying a fix, re-run the checks in order and confirm each passes before requesting indexing. Then request indexing for the single URL rather than resubmitting the whole sitemap, and record the date.

Check the page again after a crawl cycle. If it remains unindexed after every step passes, the issue is content value or site-level trust, and further technical changes will not help.

## Limitations and recommendation

This sequence cannot force indexing, and it cannot diagnose a site-level problem from a single page. If ten pages all fail at step seven, the issue is the site, not the pages.

The recommendation is to keep the checks scriptable and run them on a schedule rather than in response to a suspicion. The most common failure — a canonical pointing at the wrong origin after a domain change — is invisible in a browser and obvious in a script.

Continue with [verifying sitemap, RSS, and canonical together](/blog/astro-sitemap-rss-canonical/) and [running a technical SEO audit](/blog/technical-seo-audit-static-site/).
