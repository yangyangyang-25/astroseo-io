---
title: "An HTML Sitemap Page Worth Visiting"
description: "The XML sitemap is for crawlers. A human sitemap is for readers who are lost: what to include, how to group it, and why it is not a list of every URL."
pubDate: 2026-12-10
modDate: 2026-12-10
author: "Jun Yang"
category: "SEO Fundamentals"
articleType: "tutorial"
tags: ["Technical SEO", "Internal Links"]
draft: false
seoTitle: "An HTML Sitemap Page Worth Visiting"
seoDescription: "The XML sitemap is for crawlers. A human sitemap is for readers who are lost: what to include, how to group it, and why it is not a list of every URL."
---

```bash
ls src/pages
```

<figure class="evidence-figure"><img src="/images/evidence/astro-html-sitemap-page/evidence.png" alt="Terminal output listing the page templates in this project" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. A sitemap page is a template like any other; the question is whether it earns a slot in this list.</figcaption></figure>

A site with thirty articles does not need a sitemap page. A site with three hundred does, and the reason is not search engines.

The XML sitemap exists so a crawler can discover URLs. A reader who cannot find something does not read XML. The HTML page is for that reader, and it fails when it is generated as a dump of every URL rather than written as a navigable index.

## It is a reading order, not a list

The difference between a useful sitemap page and a useless one is grouping. A flat list of 300 titles sorted alphabetically is technically complete and practically unreadable, because the reader does not arrive knowing the title of the thing they want.

Grouping by the question the reader has — getting started, a specific task, troubleshooting — turns the page into a decision tree. The reader scans three headings instead of 300 lines.

That grouping is editorial work. It cannot be derived from the tag taxonomy unless the taxonomy was designed for readers rather than for filtering, which is rare.

## What to include

Three kinds of entry belong.

**Sections**, one per group, with a one-line description of what the group covers. **Articles**, with their titles only — a description under each turns the page into a second blog index and triples its length. **Utility pages**, linked at the bottom: about, contact, privacy, terms.

What does not belong: tag archives, pagination pages, and any URL that exists for navigation rather than for reading. A sitemap page that lists every tag is a page that links to thin archives, which is the opposite of what it is for.

## Generate the list, write the grouping

The list should come from the content collection, so a new article appears without an edit. The grouping should be written by hand, because it is a judgement about the reader.

A workable arrangement keeps a mapping from category to a display order in one file, and the page renders the collection grouped by that mapping. An article whose category is missing from the mapping is a build error rather than a silent omission.

That check is worth adding: a sitemap page that silently drops a category is worse than one that fails the build, because nobody notices the omission.

## When the list gets too long

At some point the page stops being scannable. A hundred entries under one heading is a list a reader scrolls past, not a list they read.

Two responses work. Split the group into subsections once it passes a few dozen entries, or replace the tail with a link to the category archive and keep only the entry points on the sitemap page.

The second is usually better. A sitemap page is a map, and a map that shows every street is less useful than one that shows the districts and lets the reader zoom.

## Keep it current without manual edits

The failure mode of a hand-written sitemap is that it stops being updated. The failure mode of a generated one is that it includes drafts.

Both are solvable in the same place. Filter by the same predicate the blog index uses, so a draft is excluded everywhere at once. And sort within each group by date descending, so the most recent work is visible without a separate "new" section.

A page that lists 300 articles in publication order and groups them by section is current by construction. There is nothing to remember.

## Link it from somewhere

A sitemap page with no inbound links is a page only its author knows about. That defeats the purpose.

Two placements work. The footer, which is on every page and is where readers look when navigation fails. And the 404 page, which is precisely the moment a reader is lost.

The second is the more valuable one. A reader who lands on a missing URL has already demonstrated that they cannot find what they wanted, and a link to the index is the most useful thing that page can offer.

## What it does not replace

It does not replace navigation. A reader should not have to reach the sitemap to find the main sections; that is what the header is for.

It does not replace the XML sitemap. The two serve different consumers and neither is redundant.

And it does not fix a site with no structure. A sitemap page over a pile of unrelated articles makes the absence of structure more visible, not less.

## Verification

Check four things after adding the page.

Every published article appears exactly once. No draft, tag archive, or pagination URL appears. The groups match the sections a reader would expect from the navigation. And the page is linked from the footer and the 404 page.

```bash
grep -c 'href="/blog/' dist/sitemap/index.html 2>/dev/null || echo "page not built"
```

A count lower than the number of published articles means a group is missing or a filter is too narrow.

## Limitations and recommendation

This guide covers a human-readable sitemap for a content site. It does not cover XML sitemap structure, sitemap index files, or the discovery of pages that are not linked from anywhere.

The recommendation is to generate the list, write the grouping, link it from the footer and the 404 page, and fail the build when a category is unmapped. A sitemap page is a navigation aid, not an inventory.

Continue with [internal linking](/blog/astro-internal-linking-guide/) and the [indexability checklist](/blog/indexability-checklist-content-sites/).
