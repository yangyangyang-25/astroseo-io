---
title: "Verify Astro Sitemap, RSS, and Canonical URLs Together"
description: "Generate and inspect discovery files so every published Astro article advertises one consistent production URL."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "SEO Fundamentals"
articleType: "tutorial"
tags: ["Technical SEO", "Deployment"]
draft: false
seoTitle: "Verify Astro Sitemap, RSS, and Canonical URLs Together"
seoDescription: "Generate and inspect discovery files so every published Astro article advertises one consistent production URL."
---

Sitemap, RSS, and canonical tags are three descriptions of the same inventory. When they disagree, the disagreement is diagnostic: it tells you exactly which layer built its own URL instead of reading the shared one.

This tutorial wires all three to a single article list, then checks the output with commands that produce a number you can compare rather than an impression you have to trust.

## Prerequisites

- `@astrojs/sitemap` and `@astrojs/rss` installed
- `site` set in `astro.config.mjs`
- A published-article filter in `src/lib/content.ts`

## Set the origin once

The sitemap integration reads `site` from the Astro config. The RSS route reads `context.site`, which derives from the same value. The canonical tag reads whatever your component decides.

```js
// astro.config.mjs
export default defineConfig({
  site: "https://example.com",
  base: "/",
  trailingSlash: "always",
  integrations: [sitemap()]
});
```

If `site` is missing, the sitemap integration emits relative URLs or fails depending on version, and the RSS feed produces links that resolve against the feed's own location. Both are silent failures in local development, because a browser with a dev server resolves relative URLs happily.

## Filter drafts in one place

The three outputs must use the same filter. A draft that appears in RSS but not the sitemap is a page that exists publicly but is not advertised; the reverse is a 404 in a search console report.

```ts
// src/lib/content.ts
export function isPublished(post) {
  return post.data.draft !== true;
}

export async function getPublishedPosts() {
  const { getCollection } = await import("astro:content");
  const posts = (await getCollection("posts")).filter(isPublished);
  return posts.sort((a, b) => b.data.pubDate.valueOf() - a.data.pubDate.valueOf());
}
```

Importing from `astro:content` inside a helper works in Astro's build context. If your version complains, move the collection read to the caller and keep only the sort and filter in the helper.

## Exclude what should not be advertised

The sitemap integration includes every generated page by default, which means tag archives, pagination, and the 404 page can all appear. Some of that is intentional; some is not.

```js
sitemap({
  filter: (page) =>
    !page.includes("/404") &&
    !page.includes("/tag/") &&
    !page.includes("/category/")
})
```

Removing archives from the sitemap is a judgment call. On a small site they provide crawl paths; on a site with many single-use tag pages they consume attention on thin content. Whichever you choose, decide it explicitly and write it down, because the default will change when you add routes.

The 404 page should never be in the sitemap. It is a valid HTML document at build time and a dead end for a reader.

## Emit RSS from the same list

```ts
// src/pages/rss.xml.ts
import rss from "@astrojs/rss";
import { getPublishedPosts } from "../lib/content";
import { siteConfig } from "../config/site";

export async function GET(context) {
  const posts = await getPublishedPosts();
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

The `link` is relative and `site` provides the origin, which is the pattern the integration expects. Hardcoding an absolute URL in `link` produces a feed whose entries point at a different host after a domain change.

## Compare counts, not samples

The fastest verification is arithmetic. Three numbers should reconcile: published article files, sitemap article URLs, and RSS items.

```bash
npm run build
echo "files:    $(ls src/content/posts/*.md* | wc -l)"
echo "sitemap:  $(grep -c '/blog/' dist/sitemap-0.xml)"
echo "rss:      $(grep -o '<item>' dist/rss.xml | wc -l)"
```

`grep -c '/blog/'` counts lines containing the pattern, which works when the sitemap is formatted with one URL per line. If your output is minified onto one line, use `grep -o` instead:

```bash
grep -o '<loc>[^<]*/blog/[^<]*</loc>' dist/sitemap-0.xml | wc -l
```

All three counts should be equal for a site with no excluded article routes. A difference of one usually means a draft flag or a file extension the collection does not cover.

## Check canonical uniqueness

Two pages sharing a canonical is a defect that no count will reveal.

```bash
grep -ho 'rel="canonical" href="[^"]*"' dist/blog/*/index.html | sort | uniq -d
```

An empty result means every article claims a distinct canonical. A result with duplicates usually points at a layout that passes the site root instead of the article URL, which makes every article compete with the homepage.

## Confirm the canonical matches the sitemap entry

The two must be byte-identical. A trailing slash difference is enough to split the signal.

```bash
canon=$(grep -o 'rel="canonical" href="[^"]*"' dist/blog/astro-sitemap-rss-canonical/index.html | sed 's/.*href="//;s/"//')
echo "$canon"
grep -F "$canon" dist/sitemap-0.xml || echo "NOT IN SITEMAP"
```

If the canonical is missing from the sitemap, the sitemap is advertising a different URL for the same page, and one of them is wrong.

<figure class="evidence-figure"><img src="/images/evidence/astro-sitemap-rss-canonical/evidence.png" alt="Astro build output and generated discovery files for a static blog"><figcaption>Recorded build for this site. All three discovery outputs are generated from the same collection in one build, which is what makes count comparison a valid check rather than a coincidence.</figcaption></figure>

## Keep lastmod honest or omit it

A sitemap can include `<lastmod>` for each URL. It is useful when it reflects a real content change, and harmful when it is generated from the build timestamp, because every deploy then claims every page changed.

If you cannot derive `lastmod` from an actual edit — a `modDate` in frontmatter that a writer updates, or a git commit date for that file — leave it out. A sitemap without `lastmod` is treated as unknown; a sitemap with a false `lastmod` teaches the crawler to distrust the signal.

The same discipline applies to the RSS feed. An entry's `pubDate` should be the publication date, not the build date, or every article appears to be new on every deploy.

## Split the sitemap before it reaches the limit

A single sitemap file is capped at 50,000 URLs and 50 MB uncompressed. Most content sites never approach that, but the cap is not the practical limit: a sitemap with thousands of entries is slow to fetch and hard to diagnose when one URL is wrong.

The integration emits a sitemap index once the URL count crosses its threshold, and search engines accept that transparently. The thing to check is that the index references only sitemap files you intend, not a stale file left from a previous configuration.

```bash
cat dist/sitemap-index.xml | grep -o "<loc>[^<]*"
```

If that lists more than one sitemap, confirm each one corresponds to a current route group rather than an artifact of an old build.

## Verification

Run the three counts and confirm they match. Run the canonical uniqueness check and confirm it is empty. Take one article and confirm its canonical appears verbatim in the sitemap and that its RSS entry links to the same path. Finally, fetch the production sitemap and confirm the host is the production domain, not a preview hostname.

Repeat the counts after any content change, not only after a configuration change. A draft flip is a content change that affects all three outputs.

## Limitations and recommendation

Matching counts prove internal consistency, not correctness. A site can consistently advertise the wrong origin, or consistently include pages that should be excluded. The checks catch drift between layers; they do not catch a wrong decision applied uniformly.

The recommendation is to keep the filter in one function and the origin in one constant, then run the count comparison in CI. It takes about a second and it catches the class of mistake that is otherwise found weeks later, when a search console report shows a sitemap full of URLs that redirect.

Continue with [diagnosing a page that is not indexed](/blog/indexability-checklist-content-sites/) and [making content quality a CI gate](/blog/ci-build-checks-astro/).
