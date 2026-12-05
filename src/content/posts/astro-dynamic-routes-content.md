---
title: "Generate Useful Category, Tag, and Pagination Routes in Astro"
description: "Build crawlable Astro archive routes from one published collection without creating empty or duplicate pages."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Astro Guides"
articleType: "tutorial"
tags: ["Astro", "Internal Links"]
draft: false
seoTitle: "Generate Useful Category, Tag, and Pagination Routes in Astro"
seoDescription: "Build crawlable Astro archive routes from one published collection without creating empty or duplicate pages."
---

Archive routes are the cheapest pages to generate and the easiest to regret. `getStaticPaths` will happily produce a page for every distinct tag string in your collection, including the ones that appear on a single article and the ones that differ only by capitalisation.

This tutorial builds category, tag, and paginated routes from one filtered collection, then adds the checks that keep the archive set from growing faster than the article set.

## Prerequisites

- A working post collection with `category` and `tags` in frontmatter
- A slugify helper shared by links and routes
- Node 20 or newer

The single rule that governs everything below: archives are derived from published articles, never from a separate list. One source of truth, three outputs.

## Slugify once and import everywhere

A category called `Astro Guides` becomes `astro-guides` in the URL. That transformation must happen identically in the route generator, the breadcrumb, the post card, and the sitemap. Four implementations will disagree on the third hyphen eventually.

```ts
// src/lib/slug.ts
export function slugify(value: string): string {
  return value
    .toLowerCase()
    .trim()
    .replace(/[^a-z0-9]+/g, "-")
    .replace(/^-|-$/g, "");
}
```

Note that this collapses runs of non-alphanumeric characters into a single hyphen, which means `Astro  Guides` and `Astro Guides` produce the same slug. That is desirable: it prevents near-duplicate archives created by a stray space.

## Generate category routes from the closed enum

Categories come from a fixed list in `siteConfig`, so the route set is known and small. Generate one page per category that actually has published articles.

```ts
// src/pages/category/[category].astro
import { getCollection } from "astro:content";
import { isPublished, sortPosts } from "../../lib/content";
import { slugify } from "../../lib/slug";

export async function getStaticPaths() {
  const posts = (await getCollection("posts")).filter(isPublished);
  const categories = [...new Set(posts.map((post) => post.data.category))];
  return categories.map((category) => ({
    params: { category: slugify(category) },
    props: {
      label: category,
      posts: sortPosts(posts.filter((post) => post.data.category === category))
    }
  }));
}
```

Deriving categories from posts rather than from the config means an empty category produces no page and no broken link. The trade-off is that a category can disappear from the site when its last article is removed, which is usually correct behaviour but worth knowing.

## Generate tag routes only for tags that earn a page

The tag route is the same shape, with one addition: a minimum article count. A tag used once creates a page with one link, which adds nothing for a reader and dilutes the archive set.

```ts
// src/pages/tag/[tag].astro
export async function getStaticPaths() {
  const posts = (await getCollection("posts")).filter(isPublished);
  const counts = new Map<string, number>();
  for (const post of posts) {
    for (const tag of post.data.tags) counts.set(tag, (counts.get(tag) ?? 0) + 1);
  }
  return [...counts.entries()]
    .filter(([, count]) => count >= 2)
    .map(([tag]) => ({
      params: { tag: slugify(tag) },
      props: { label: tag, posts: sortPosts(posts.filter((post) => post.data.tags.includes(tag))) }
    }));
}
```

There is a consequence to be honest about: an article can display a tag that has no archive page. Either accept the dead label, or render tags as plain text below the minimum count and as links above it. Rendering a link to a route that was not generated produces a 404 in your own navigation.

## Add pagination without duplicating page one

Pagination is where archive routes start competing with each other. The model that avoids it: page one lives at the bare archive path, and numbered pages start at two.

```ts
// src/pages/blog/[...page].astro
import { getCollection } from "astro:content";
import { isPublished, sortPosts } from "../../lib/content";

export async function getStaticPaths({ paginate }) {
  const posts = sortPosts((await getCollection("posts")).filter(isPublished));
  return paginate(posts, { pageSize: 10 });
}

const { page } = Astro.props;
```

Astro's `paginate` helper creates `/blog/`, `/blog/2/`, `/blog/3/` and provides `page.url.prev` and `page.url.next`. It does not create `/blog/1/`, which is exactly the behaviour you want.

Two details still need attention. Each paginated page should be self-canonical, not canonical to page one, because pages two and three contain different articles. And the sitemap will include all of them by default; decide whether that is intended rather than discovering it later.

## Handle a category rename without losing the old URL

Renaming a category changes its slug, which changes every archive URL under it. If the category has ever been indexed, the old URL needs a redirect, and the internal links in breadcrumbs need to point at the new one.

Because categories are a closed enum, a rename is a schema change: edit `siteConfig.categories`, update the frontmatter in every affected article, rebuild, and add one redirect rule per retired slug. The redirect belongs in `public/_redirects`, not in a page-level meta refresh.

The failure to watch for is a partial rename: some articles updated, others not. The build still succeeds, and the site now has two categories that mean the same thing, each with a subset of the articles. A grep for the old label across the content directory catches it before deploy.

```bash
grep -rl 'category: "Old Category"' src/content/posts | wc -l
```

That count should be zero after the migration.

## Check the archive set against the article set

The archive is healthy when it is smaller than the article set and every page has at least two links. Both are measurable.

```bash
npm run build
find dist/tag -maxdepth 1 -type d | wc -l
find dist/category -maxdepth 1 -type d | wc -l
grep -c "<loc>" dist/sitemap-0.xml
```

If the tag directory count approaches or exceeds the article count, the taxonomy is too granular. On a 22-article site, more than twelve tag pages is a warning sign; more than thirty means the tags are being used as keywords rather than as navigation.

A second check reads the generated HTML for tag pages that link to only one article:

```bash
for d in dist/tag/*/; do
  n=$(grep -o 'class="post-card"' "$d/index.html" | wc -l)
  [ "$n" -lt 2 ] && echo "$n $d"
done
```

Anything printed by that loop is a thin archive that should be merged or removed.

<figure class="evidence-figure"><img src="/images/evidence/astro-dynamic-routes-content/evidence.png" alt="Astro build output listing generated blog, category, and tag routes"><figcaption>Recorded build for this site. The route list shows the archive set produced from a single published collection; comparing the tag count with the article count is the fastest signal that the taxonomy is too granular.</figcaption></figure>

## Verification

Open one category page and one tag page and confirm three things: the listed articles match the filter you intended, the canonical is the archive's own URL, and the pagination links resolve. Then check a tag that appears on only one article and confirm it renders as text rather than a link, or that no such tag exists in the taxonomy.

Finally, confirm that removing an article does not leave an empty archive. Delete a test post, rebuild, and check that its single-use tag page disappeared rather than rendering an empty list.

## Limitations and recommendation

Derived archives are correct but not curated. A category page ordered by date is a reverse-chronological list, not a reading path; if a topic deserves a guided sequence, that is an editorial page, not a generated archive.

The recommendation is to cap the tag vocabulary before the archive grows, and to treat the tag count as a build metric rather than an editorial preference. A taxonomy that is reviewed once and then left alone will drift back to one tag per article within a quarter, because inventing a tag is always easier than choosing an existing one.

Continue with [auditing internal links across the site](/blog/astro-internal-linking-guide/) and [validating collections before production](/blog/astro-content-collections-tutorial/).
