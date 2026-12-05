---
title: "hreflang Setup for a Multilingual Astro Site"
description: "How to pair translated pages with hreflang: the return-link rule, x-default, the codes that are actually valid, and why a sitemap is a safer source than head tags."
pubDate: 2026-12-05
modDate: 2026-12-05
author: "Jun Yang"
category: "SEO Fundamentals"
articleType: "tutorial"
tags: ["Technical SEO", "Astro"]
draft: false
seoTitle: "hreflang Setup for a Multilingual Astro Site"
seoDescription: "How to pair translated pages with hreflang: the return-link rule, x-default, the codes that are actually valid, and why a sitemap is a safer source than head tags."
---

```bash
grep -n "lang=" src/layouts/BaseLayout.astro | head -3
```

<figure class="evidence-figure"><img src="/images/evidence/astro-hreflang-i18n-seo/evidence.png" alt="Terminal output showing which templates emit hreflang annotations" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. Annotations that exist on one template and not its translations are the most common reason a language cluster is ignored.</figcaption></figure>

hreflang tells a search engine that several URLs are the same page in different languages. It is a hint, not a directive, and it is ignored entirely when the cluster is incomplete.

The incompleteness is the usual failure. A site adds `hreflang` tags to the English page, forgets the return links from the translations, and concludes the feature does not work.

## The rule that decides everything

Every page in a cluster must reference every other page in the cluster, including itself.

That is the return-link requirement, and it is not optional. If the German page does not point back at the English page, the pair is not a cluster, and search engines treat the annotations as unconfirmed and ignore them.

The self-reference matters too. Each page lists its own language as well as the others, which is what makes the set symmetric rather than a set of one-way claims.

A cluster of three languages produces nine links across the three pages. That is the correct shape, not a bug.

## Valid codes and the ones that are not

The `hreflang` value is a language code, optionally with a region: `en`, `en-GB`, `pt-BR`, `zh-Hant`.

Three things are invalid and common.

A region without a language, such as `UK`, is not a language code. Neither is a country code used alone. An underscore instead of a hyphen, such as `en_GB`, is invalid syntax.

A code that does not match the actual content is worse than a missing one. Tagging a machine-translated page as `de` when it is English text on a German URL produces a cluster where the language signal is a lie.

The same applies to a language that exists but is not translated. A locale added to the configuration so the switcher looks complete, backed by pages that serve the English text under a new path, creates a set of near-duplicate URLs competing with the original. Adding a language is a content commitment before it is a routing one.

The practical rule: use the shortest code that is accurate. `en` rather than `en-US` unless the content is genuinely US-specific, because a region tag narrows the audience for no benefit.

## x-default is the fallback, not a language

`x-default` marks the page to serve when no language matches the visitor. It is usually the English version, or a language selector.

It belongs in the same cluster as the others and follows the same return-link rule. A page tagged `x-default` must be referenced by every other page in the cluster, and it must reference them back.

The mistake is treating `x-default` as an extra that can be added later. A cluster with an `x-default` that only appears on one page is malformed, and the fallback will not be used.

## Head tags or sitemap, not both

Two mechanisms can carry the annotations: `<link rel="alternate" hreflang="...">` in the head, or `<xhtml:link>` entries in the sitemap.

Both work. Mixing them is where errors appear, because the two sources can disagree and there is no rule for which wins.

For a static site the sitemap is usually the safer choice. It is generated from the same data that generates the pages, so a missing translation is a build error rather than a silently missing tag. And it keeps the head of every page shorter, which matters for the critical path.

If the head is used instead, the annotations must be generated from the same list that generates the language switcher, or the two will drift.

## Build the cluster from one source of truth

The reliable implementation keeps a list of locales in one place and derives everything from it: routes, switcher, head tags, sitemap entries.

In Astro, an i18n configuration with a `locales` array and a helper that returns the translated path for a given slug makes the cluster a pure function of the content. Adding a language becomes a data change rather than a template change.

The failure mode to avoid is a per-template `hreflang` block with hand-written URLs. It works for two languages and breaks at three, because the third has to be added in every template that already exists.

## Verify the cluster, not the page

Checking one page tells you almost nothing. The check that matters is whether the cluster is symmetric.

Three checks cover it. Every page lists itself. Every page lists the same set of URLs. And every listed URL returns `200` rather than a redirect.

```bash
curl -s https://example.com/de/blog/example/ | grep -o 'hreflang="[^"]*"' | sort
```

The output should match the equivalent command on the English page, apart from the page's own position in the list. A set that differs between pages means the annotations are generated per template rather than per cluster.

## Verification

Check four things after adding a language.

The number of annotations on each page equals the number of locales. Each annotation resolves to a `200`. The self-reference is present on every page. And the sitemap, if it carries alternates, agrees with the head.

```bash
grep -c "hreflang" dist/blog/example/index.html
```

A count lower than the number of locales means the template is rendering a partial list, which usually means the locale array and the URL builder disagree.

## Limitations and recommendation

This guide covers hreflang for a static multilingual Astro site. It does not cover automatic language detection, which should not be used to redirect crawlers, or the interaction between hreflang and canonical tags when translations are near-duplicates.

The recommendation is to build the cluster from one locale list, include self-references, and verify symmetry rather than individual pages. A one-way annotation is the same as no annotation.

Continue with [dynamic routes for content](/blog/astro-dynamic-routes-content/) and [sitemap setup](/blog/astro-sitemap-rss-canonical/).
