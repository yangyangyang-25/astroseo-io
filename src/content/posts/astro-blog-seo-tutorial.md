---
title: "Build an Astro Blog with Verifiable Technical SEO"
description: "Implement titles, descriptions, canonicals, breadcrumbs, stable slugs, archives, feeds, and indexability checks in one Astro blog."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "SEO Fundamentals"
articleType: "pillar"
tags: ["Technical SEO", "Astro", "Structured Data"]
draft: false
seoTitle: "Build an Astro Blog with Verifiable Technical SEO"
seoDescription: "Implement titles, descriptions, canonicals, breadcrumbs, stable slugs, archives, feeds, and indexability checks in one Astro blog."
---

Technical SEO on a static site is mostly a consistency problem. The framework will happily generate a page whose title tag says one thing, whose canonical points at a slightly different URL, and whose sitemap lists a third variant. None of those individually breaks a build, and all of them together make indexing unpredictable.

This guide covers the elements that must agree with each other, in the order they are easiest to verify: identity, then metadata, then archives, then feeds, then the checks that prove it all holds.

## Start with one URL identity per article

An article's canonical URL is the address you want indexed. Everything else — internal links, sitemap entries, RSS items, social previews — should resolve to that same string. In Astro the slug comes from the filename, so the filename is effectively part of your public contract.

Two rules prevent most canonical bugs. Do not rename a published file without adding a redirect, and do not let a second route render the same content. A `/blog/slug/` page and a `/tag/slug/` page that both contain the full article will compete with each other, and the canonical tag is a hint rather than a fix.

```ts
// src/lib/urls.ts
import { siteConfig } from "../config/site";

export function articleUrl(slug: string): string {
  return `${siteConfig.siteUrl.replace(/\/$/, "")}/blog/${slug}/`;
}
```

Use that helper in the sitemap, in the RSS feed, in the SEO component, and in structured data. If four files each build the string by hand, four files can each be wrong in a different way.

## Make the head component the only place metadata is written

A `Seo.astro` component should receive the article and emit every head tag from it. That keeps title length policy, description fallback, canonical, and social tags in one reviewable file.

```astro
---
// src/components/Seo.astro
import { articleUrl } from "../lib/urls";
const { title, description, slug, image } = Astro.props;
const canonical = articleUrl(slug);
---
<title>{title}</title>
<meta name="description" content={description} />
<link rel="canonical" href={canonical} />
<meta property="og:type" content="article" />
<meta property="og:title" content={title} />
<meta property="og:description" content={description} />
<meta property="og:url" content={canonical} />
{image && <meta property="og:image" content={new URL(image, Astro.site)} />}
```

The important discipline is that `title` here is the SEO title, not necessarily the on-page H1. A post can have a conversational headline and a search-facing title; both are legitimate, but they must be chosen deliberately rather than emerging from whichever string was nearest.

Descriptions deserve a length floor and a uniqueness check. Duplicate descriptions across twenty articles is a common symptom of bulk generation, and it is detectable in a build step: read every frontmatter description, put them in a set, and fail on a collision. The same check applies to titles and SEO titles.

## Generate archives that only contain published articles

Category and tag routes are where thin pages accumulate. The route itself is fine; the problem is generating an archive for every tag string that ever appeared, including ones used once.

```ts
// src/pages/tag/[tag].astro
import { getCollection } from "astro:content";
import { isPublished, sortPosts } from "../../lib/content";

export async function getStaticPaths() {
  const posts = (await getCollection("posts")).filter(isPublished);
  const tags = [...new Set(posts.flatMap((post) => post.data.tags))];
  return tags.map((tag) => ({
    params: { tag },
    props: { posts: sortPosts(posts.filter((post) => post.data.tags.includes(tag))) }
  }));
}
```

That code is correct and still produces thin archives if the tag vocabulary is loose. The fix belongs upstream: constrain tags to a reviewed list, and add a build check that counts how many tags appear on a single article. A useful threshold for a small site is three; beyond that, the archive set is noise rather than navigation.

Categories are different. Because they are a closed enum in the schema, every category exists on purpose, and each one should have enough articles to justify a page. If a category holds two articles, either merge it or write the missing coverage.

## Build breadcrumbs that match the URL structure

Breadcrumbs are a navigation aid and a structured-data input, so they must describe the actual hierarchy. For an article at `/blog/slug/` inside category `Astro Guides`, the trail is Home, Blog, Category, Article — not Home, Article.

```astro
---
const crumbs = [
  { name: "Home", href: "/" },
  { name: "Blog", href: "/blog/" },
  { name: post.data.category, href: `/category/${slugify(post.data.category)}/` },
  { name: post.data.title, href: `/blog/${post.slug}/` }
];
---
<nav aria-label="Breadcrumb">
  <ol>{crumbs.map((c) => <li><a href={c.href}>{c.name}</a></li>)}</ol>
</nav>
```

If the breadcrumb's category link does not resolve, you have created a crawlable 404 in your primary navigation. Generate the link from the same slugify function used by the category route, and check one category link per build.

## Emit sitemap and RSS from the same article list

The sitemap and the feed should be two renderings of one query. When they are written independently, they drift: the feed includes a draft, or the sitemap omits the newest post because the filter ran before the date comparison.

```ts
// src/pages/rss.xml.ts
import rss from "@astrojs/rss";
import { getCollection } from "astro:content";
import { isPublished, sortPosts } from "../lib/content";
import { siteConfig } from "../config/site";

export async function GET(context) {
  const posts = sortPosts((await getCollection("posts")).filter(isPublished));
  return rss({
    title: siteConfig.title,
    description: siteConfig.description,
    site: context.site,
    items: posts.map((post) => ({
      title: post.data.title,
      pubDate: post.data.pubDate,
      description: post.data.description,
      link: `/blog/${post.slug}/`
    }))
  });
}
```

The sitemap integration handles its own output, so the check is comparative rather than generative: count sitemap URLs, count published articles plus intended static pages, and reconcile the difference. A gap of one or two is usually a policy page; a gap of twenty means the sitemap is including archives you did not intend to expose.

## Structured data without unsupported claims

Article schema is worth adding because it clarifies authorship and dates. It is not worth inflating. Emit `Article` with headline, description, datePublished, dateModified, author, and image. Do not add `aggregateRating` or `review` unless real ratings exist; fabricated review markup is a manual-action risk, not an optimization.

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Build an Astro Blog with Verifiable Technical SEO",
  "datePublished": "2026-06-07",
  "dateModified": "2026-12-04",
  "author": { "@type": "Person", "name": "Jun Yang" },
  "mainEntityOfPage": "https://example.com/blog/astro-blog-seo-tutorial/"
}
```

The `mainEntityOfPage` value must equal the canonical. If they disagree, the structured data describes a page that is not the one being indexed.

## Handle pagination without splitting the archive

Once an archive exceeds one page, pagination creates a duplicate-content question that most templates answer by accident. Three decisions have to be made explicitly, and they interact.

The first is whether page one lives at `/blog/` or at `/blog/page/1/`. Pick the bare path and redirect the numbered first page to it; two URLs serving identical lists will compete, and the canonical tag only partly mitigates that.

The second is what canonical each paginated page declares. A page that lists articles 11 through 20 is not a duplicate of page one, so it should be self-canonical rather than pointing at the root. Pointing every page at page one tells a crawler the deeper pages are redundant, which is usually not what you want if those articles are only linked from there.

The third is whether paginated pages belong in the sitemap. For a small site they add crawl paths to articles that might otherwise be orphaned, so include them. For a large archive they consume crawl budget on pages with no unique content, so exclude them and rely on category pages for discovery. Either choice is defensible; leaving the sitemap to include them by default is not a decision.

Whichever model you choose, verify it once with a crawl of the archive: every paginated URL should return 200, its canonical should be itself, and the "next" link should resolve to the following page rather than looping back.

## The checks that make this verifiable

Metadata consistency is testable without a browser. A small script that reads the content collection and the built output catches the majority of problems:

```bash
npm run build
grep -o '<link rel="canonical" href="[^"]*"' dist/blog/*/index.html | sort | uniq -d
grep -c "<loc>" dist/sitemap-0.xml
grep -c "<item>" dist/rss.xml
```

An empty result from the first grep means no two pages share a canonical. The sitemap and feed counts should match your published inventory. Run these after every content change, not once at launch.

<figure class="evidence-figure"><img src="/images/evidence/astro-blog-seo-tutorial/evidence.png" alt="Build output listing generated routes for an Astro blog with archives and feeds"><figcaption>Recorded build output for this site. The generated route list is the inventory the sitemap and feed must agree with; comparing counts against it is faster than auditing URLs by hand.</figcaption></figure>

## Verification

Open three URLs after a deploy: the homepage, one article, and one category archive. For each, confirm the canonical uses the production origin, the title and description are unique, the breadcrumb links resolve, and the page appears in the sitemap. Then fetch `/rss.xml` and confirm the newest published article is present with a working link.

For indexability specifically, check that `robots.txt` does not block the paths you want crawled, that no article carries a `noindex` directive by accident, and that the sitemap does not list redirect sources. A sitemap full of 301s is a signal that the consolidation map and the content set have diverged.

## Limitations and recommendation

Nothing here guarantees ranking. Technical consistency removes a class of avoidable problems; it does not create demand, and it will not rescue content that does not answer the query. Treat these checks as hygiene, not as a growth strategy.

The recommendation is to automate the three consistency checks — duplicate metadata, canonical uniqueness, and sitemap-to-inventory reconciliation — in the build pipeline. They are cheap, deterministic, and they fail loudly at the moment a mistake is introduced rather than months later in a search console report.

Continue with [verifying sitemap, RSS, and canonical together](/blog/astro-sitemap-rss-canonical/) and [diagnosing a page that is not indexed](/blog/indexability-checklist-content-sites/).
