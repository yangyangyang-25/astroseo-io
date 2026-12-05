---
title: "Add Structured Data to an Astro Blog Without Unsupported Claims"
description: "Create article and breadcrumb JSON-LD from page data, validate the generated script, and understand when FAQ markup is inappropriate."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "SEO Fundamentals"
articleType: "tutorial"
tags: ["Structured Data", "Technical SEO"]
draft: false
seoTitle: "Add Structured Data to an Astro Blog Without Unsupported Claims"
seoDescription: "Create article and breadcrumb JSON-LD from page data, validate the generated script, and understand when FAQ markup is inappropriate."
---

Structured data is the part of technical SEO most likely to be filled with claims that are not true. `aggregateRating` on a page with no reviews, `FAQPage` on a page that answers nothing, `HowTo` on an article that never shows the steps — all of these are machine-readable statements, and a search engine that checks them can act on the discrepancy.

The useful subset for a content site is small: `Article`, `BreadcrumbList`, and `WebSite`. This tutorial builds those three from data the page already has, then validates the output.

## Prerequisites

- An Astro post layout with access to the post and its headings
- A site URL in `siteConfig`
- A JSON-LD validation step you can run locally

## Build Article schema from the post object

Every value should come from frontmatter or the build, never from a second hand-maintained copy.

```astro
---
// src/components/ArticleSchema.astro
import { siteConfig } from "../config/site";

const { post } = Astro.props;
const url = `${siteConfig.siteUrl.replace(/\/$/, "")}/blog/${post.slug}/`;

const schema = {
  "@context": "https://schema.org",
  "@type": "Article",
  headline: post.data.title,
  description: post.data.description,
  datePublished: post.data.pubDate.toISOString(),
  dateModified: (post.data.modDate ?? post.data.pubDate).toISOString(),
  author: { "@type": "Person", name: post.data.author },
  publisher: { "@type": "Organization", name: siteConfig.name },
  mainEntityOfPage: { "@type": "WebPage", "@id": url },
  url
};
---
<script type="application/ld+json" set:html={JSON.stringify(schema)} />
```

Four fields do the work. `headline` should match the page's title closely but need not be identical — a search-facing title is acceptable. `dateModified` must be a real modification date; using the build date makes every article claim it changed today. `author` should name a real person or organisation. `mainEntityOfPage` must equal the canonical URL.

The `set:html` directive is required because the JSON must be emitted as raw script content, not escaped text. If the output shows `&quot;` instead of quotes, the directive is missing.

## Add breadcrumbs that mirror the visible trail

`BreadcrumbList` is only worth emitting when the page actually displays breadcrumbs. Markup for a trail the reader cannot see is a mismatch between the page and its description.

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://example.com/" },
    { "@type": "ListItem", "position": 2, "name": "Blog", "item": "https://example.com/blog/" },
    { "@type": "ListItem", "position": 3, "name": "Astro Guides", "item": "https://example.com/category/astro-guides/" },
    { "@type": "ListItem", "position": 4, "name": "Article title", "item": "https://example.com/blog/article-slug/" }
  ]
}
```

Positions must be sequential starting at one, and every `item` must be an absolute URL that returns 200. A breadcrumb pointing at a category page that does not exist is a crawlable error introduced by the markup itself.

## Decide whether the site needs WebSite schema

`WebSite` is useful for a site with a search function, where it can declare a `SearchAction`. For a static site with no search, it adds little and risks describing a capability that does not exist.

If you do add it, the `url` must be the site root and the `name` should match the visible site name. Do not add `potentialAction` unless a search endpoint actually exists.

## Do not emit FAQ markup for headings that are not questions

`FAQPage` requires question-and-answer pairs where the answer is visible on the page. A page with an H2 phrased as a question and a paragraph beneath it technically qualifies; a page that lists six headings and calls them FAQs does not.

The distinction matters because FAQ markup is one of the most commonly abused types, and the consequence of abuse is a manual action against the site rather than against one page. If the article is not structured as a question-and-answer document, skip the type entirely.

The same caution applies to `HowTo`. It requires named steps with a total time or supply list; an article that describes a process in prose is an `Article`, not a `HowTo`.

## Choose the author type honestly

`author` accepts a `Person` or an `Organization`. The choice is not cosmetic: a `Person` implies a named individual who can be held responsible for the content, while an `Organization` implies the site as a whole.

A single-author publication should use `Person` with the name that appears on the About page. A site with multiple contributors should use `Person` per article, drawn from frontmatter, not a hardcoded organisation name. Using `Organization` to avoid naming an author is technically valid and editorially evasive, and it removes the one piece of markup that ties a claim to a person.

If the site genuinely has no named author, omit `author` rather than inventing one. A missing field is a gap; a fabricated author is a false statement in a machine-readable format.

## Keep the schema graph small

It is tempting to add `Organization`, `WebSite`, `Person`, and `ImageObject` nodes to every page. Each addition is another place where a value can disagree with the visible page.

Two types per article — `Article` and `BreadcrumbList` — cover the cases that matter for a content site. Site-level types belong on the homepage, emitted once, not repeated in every article's JSON-LD.

## Validate the generated output, not the source

The component can be correct and the output wrong, usually because of escaping or because a value is undefined at render time.

```bash
npm run build
python3 - <<'PY'
import json, re, pathlib
for f in pathlib.Path("dist/blog").glob("*/index.html"):
    html = f.read_text()
    for m in re.findall(r'<script type="application/ld\+json">(.*?)</script>', html, re.S):
        try:
            json.loads(m)
        except json.JSONDecodeError as e:
            print("invalid json:", f, e)
            continue
        data = json.loads(m)
        for key in ("headline", "datePublished", "author"):
            if key not in data and data.get("@type") == "Article":
                print("missing", key, "in", f)
PY
```

That script catches the two failures that actually occur: malformed JSON and a missing required field. It will not catch a semantically wrong value, which is why the next check exists.

## Cross-check the canonical

The most consequential mismatch is between `mainEntityOfPage` and the canonical tag. If they differ, the markup describes a different page than the one being indexed.

```bash
canon=$(grep -o 'rel="canonical" href="[^"]*"' dist/blog/example/index.html | sed 's/.*href="//;s/"//')
grep -o '"mainEntityOfPage":{"@type":"WebPage","@id":"[^"]*"' dist/blog/example/index.html
echo "canonical: $canon"
```

The two strings should be identical. A trailing slash difference is enough to make them disagree.

<figure class="evidence-figure"><img src="/images/evidence/schema-markup-static-blog/evidence.png" alt="Astro build output used to validate generated structured data"><figcaption>Recorded build for this site. Structured data is generated during the same render as the article HTML, so validating the built output is equivalent to validating what a crawler receives.</figcaption></figure>

## Verification

Build the site and run the JSON validation script above; it should print nothing. Then take one article and confirm four values by eye: `headline` matches the page title, `dateModified` is not today's date unless the article actually changed, `mainEntityOfPage` equals the canonical, and `author` names a real person.

Finally, paste one page's JSON-LD into a validator and confirm no errors. Warnings about missing optional fields are acceptable; errors about required fields are not.

## Limitations and recommendation

Structured data does not guarantee a rich result. It makes a page eligible for one, and the search engine decides. Adding markup for a type that does not match the content is a net negative: it consumes review attention and can produce a manual action.

The recommendation is to emit `Article` and `BreadcrumbList` on every article, skip everything else, and validate in the build. Two types that are accurate are worth more than six that are aspirational.

Continue with [building a blog with verifiable technical SEO](/blog/astro-blog-seo-tutorial/) and [running a technical SEO audit](/blog/technical-seo-audit-static-site/).
