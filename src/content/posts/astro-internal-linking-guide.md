---
title: "Audit Internal Links in an Astro Content Site"
description: "Build deliberate topic paths, detect orphan pages, and generate related posts without turning every article into a link directory."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Astro Guides"
articleType: "tutorial"
tags: ["Internal Links", "Technical SEO"]
draft: false
seoTitle: "Audit Internal Links in an Astro Content Site"
seoDescription: "Build deliberate topic paths, detect orphan pages, and generate related posts without turning every article into a link directory."
---

Internal linking fails in two opposite ways. A site with no links leaves articles unreachable except through the archive, so crawlers visit them rarely and readers never do. A site with generated "related posts" blocks everywhere adds dozens of links per page, most of them irrelevant, which is noise rather than navigation.

The useful position is in between: a small number of deliberate links inside the argument, plus a bounded related-post list that reflects real topical overlap.

## Prerequisites

- A post collection with categories and tags
- A build you can inspect
- Node 20 or newer

## Count what you have before changing anything

Link audits start with measurement. Two numbers matter: how many internal links each article receives, and whether any article receives none.

```bash
# Inbound link count per article, from the built HTML
for f in dist/blog/*/index.html; do
  slug=$(basename $(dirname $f))
  n=$(grep -o 'href="/blog/[^"]*"' $f | grep -v "$slug" | wc -l)
  echo "$n $slug"
done | sort -n | head -10
```

The bottom of that list is your orphan risk. An article with zero inbound links from other articles is reachable only through archives, and archives are weak signals compared with contextual links inside prose.

## Link inside the argument, not at the end

The most common internal-linking mistake is a "Further reading" list appended to every article. Readers who reach the end have usually decided whether the page answered their question; a list of five links at that point is a menu, not a recommendation.

Useful links appear where the reader needs the adjacent concept. A tutorial that says "verify the redirect before promoting the deployment" should link to the redirect-verification page at that sentence, because that is the moment the reader needs it.

A working pattern is two to four contextual links per article, placed at three specific points:

- Where a prerequisite is assumed and covered elsewhere.
- Where a failure mode is mentioned but not diagnosed in this article.
- Where the next step in a sequence begins.

Everything beyond that belongs in the related-post block, which has a different job.

## Generate related posts from category first, tags second

Tag overlap alone produces poor related lists on small sites, because a tag shared by two articles says little about whether they belong together. Weight the signals.

```ts
// src/lib/content.ts
export function getRelatedPosts(current, all, limit = 3) {
  return all
    .filter((post) => post.slug !== current.slug)
    .map((post) => {
      const sameCategory = post.data.category === current.data.category ? 3 : 0;
      const sharedTags = post.data.tags.filter((tag) => current.data.tags.includes(tag)).length;
      return { post, score: sameCategory + sharedTags };
    })
    .filter((entry) => entry.score > 0)
    .sort((a, b) => b.score - a.score || b.post.data.pubDate.valueOf() - a.post.data.pubDate.valueOf())
    .slice(0, limit)
    .map((entry) => entry.post);
}
```

The `score > 0` filter matters. Without it, an article with no topical neighbours still gets three links, chosen by date, which is how unrelated pages end up in a "related" block.

## Write anchor text that survives being read alone

Link text is read in two contexts: inside the sentence, and as an isolated list in a crawl report. It should make sense in both.

"Click here" fails the second context. "This guide" fails it too, unless the surrounding heading supplies the topic. The pattern that works is a noun phrase naming the destination's subject: "base-path 404s on GitHub Pages," "rolling back a static deployment," "validating collections."

Avoid exact-match keyword anchors repeated across the site. Twenty links all reading "technical SEO audit" look like manipulation and read poorly. Variation is both safer and more useful to a reader scanning for the relevant link.

## Detect broken and redirected links in the build

An internal link that resolves to a 301 is not broken, but it is a small waste: the reader pays an extra round trip and the crawler sees a chain. An internal link that resolves to a 404 is a defect.

```bash
# List every internal href in the build output
grep -rho 'href="/[^"#]*"' dist --include="*.html" | sort -u | sed 's/href="//;s/"//' > /tmp/links.txt
wc -l /tmp/links.txt
```

Then check each path against the build tree:

```bash
while read -r p; do
  target="dist${p%/}/index.html"
  [ -f "$target" ] || [ -f "dist$p" ] || echo "MISSING $p"
done < /tmp/links.txt
```

Anything printed is a link to a page that does not exist. On a static site this check is exact, with no server routing to hide behind.

## Do not let the link graph become a directory

Three constraints keep a link-heavy site readable.

First, cap the related block at three items. A list of six is a category page rendered in the wrong place.

Second, exclude the navigation and footer from your link counts when evaluating topical linking. A header link to `/blog/` appears on every page and inflates the numbers without adding a topical signal.

Third, do not link the same target twice on one page. A repeated link to the same article, once in prose and once in the related block, is redundant for readers and adds nothing for crawlers.

<figure class="evidence-figure"><img src="/images/evidence/astro-internal-linking-guide/evidence.png" alt="Astro build output listing generated routes used to audit internal link targets"><figcaption>Recorded build for this site. The generated route list is the authority for link validation: any internal href not present here will 404, regardless of whether the link text sounds plausible.</figcaption></figure>

## Verification

After a linking change, rerun the inbound count and confirm the bottom of the list changed. Then run the missing-target check and confirm it prints nothing. Finally, open one article and follow each contextual link to confirm the destination answers the question the sentence promised.

A link that resolves but disappoints is worse than a missing link, because it teaches the reader that your links are unreliable.

## Measure again after a month, not after a deploy

Link changes have a delayed effect. A newly reachable article shows up in crawl data weeks later, and the inbound count you changed today will not move until the next full crawl. Judging a linking change by next-day traffic produces the wrong conclusion in both directions: an improvement looks like nothing happened, and a regression looks like noise.

Record the inbound count before the change and compare it at thirty days. That interval is long enough for a crawl cycle and short enough that you still remember which links you edited.

## Limitations and recommendation

Internal linking does not create topical authority on its own. It distributes whatever authority a page has and helps crawlers discover content; it cannot make a thin page rank. On a 22-article site the effect is small and mostly about discoverability.

The recommendation is to keep contextual links editorial and the related block generated but bounded. Automating the contextual links — inserting them by keyword match — produces sentences that read like they were assembled, which is the failure this whole approach is meant to avoid.

Continue with [generating archive routes from one collection](/blog/astro-dynamic-routes-content/) and [running a technical SEO audit](/blog/technical-seo-audit-static-site/).
